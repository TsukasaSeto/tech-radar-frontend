# 分散トレーシングのベストプラクティス

> リクエスト ID との関係は [`logging.md`](./logging.md) #3、トレースの抽出率は [`error-tracking.md`](./error-tracking.md) #2 を参照。

## ルール

### 1. OpenTelemetry の初期化は 1 か所にまとめ、送信先は環境変数で切り替える

計装には OpenTelemetry の API を使い、特定の製品に依存させない。SDK の初期化は `instrumentation.ts` から 1 回だけ行い、トレースとメトリクスの設定を同じ場所に置く。

| 構成 | 使うもの |
|---|---|
| Vercel、または Edge でも計装する | `@vercel/otel` の `registerOTel()` |
| 自前の Node.js で、細かく設定する | `NodeSDK`（Edge では動かない） |
| Sentry が中心 | Sentry SDK に任せる（#4） |

**根拠**:
- 初期化が複数あると、後から登録した側が無視されたり、同じ処理のスパンが二重に記録されたりする
- `OTEL_EXPORTER_OTLP_ENDPOINT` は共通の URL で、SDK が `/v1/traces` や `/v1/metrics` を補う。コードの `url` に渡すと補われないので、環境変数のまま使う
- Datadog の OTLP 受信口に直接送る場合、Counter と Histogram は delta 形式にする。既定の cumulative のままだと、成功応答が返るのにデータは捨てられる
- W3C Trace Context の伝播は `NodeSDK` の既定に含まれるので、設定しなくてよい

**コード例**:
```ts
// instrumentation.ts
export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') await import('./instrumentation.node');
}
```

```ts
// instrumentation.node.ts
import { OTLPMetricExporter } from '@opentelemetry/exporter-metrics-otlp-http';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { resourceFromAttributes } from '@opentelemetry/resources';
import { PeriodicExportingMetricReader } from '@opentelemetry/sdk-metrics';
import { NodeSDK } from '@opentelemetry/sdk-node';

new NodeSDK({
  serviceName: 'web',
  resource: resourceFromAttributes({ 'deployment.environment.name': process.env.APP_ENV ?? 'local' }),
  traceExporter: new OTLPTraceExporter(),
  metricReaders: [new PeriodicExportingMetricReader({ exporter: new OTLPMetricExporter() })],
}).start();
```

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=https://collector.example.com
# Datadog に直接送る場合
OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta
```

**出典**:
- [OpenTelemetry](https://nextjs.org/docs/app/guides/open-telemetry) (Next.js公式、`@vercel/otel` と手動の構成) ※2026-12-29 確認
- [OTLP Exporter Configuration](https://opentelemetry.io/docs/specs/otel/protocol/exporter/) (OpenTelemetry公式、URL の扱い)
- [OTLP Metrics Ingestion](https://docs.datadoghq.com/opentelemetry/setup/otlp_ingest/metrics/) (Datadog公式、delta 形式の必須条件) ※2026-12-29 確認
- [Upgrade to OpenTelemetry JS SDK 3.x](https://github.com/open-telemetry/opentelemetry-js/blob/main/doc/3.x/migration-guide.md) (OpenTelemetry公式、`metricReaders`) ※2026-12-29 確認

**バージョン**: Next.js 15+、OpenTelemetry JS SDK 3.x（sdk-node 0.300+）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. サービス間のトレースは `traceparent` で自動的につなぎ、親子関係を実際のトレースで確かめる

HTTP の計装に任せ、手動でヘッダーを付けるのは計装の対象外の通信だけにする。導入後は 1 つの操作を実行し、画面からバックエンドまでが同じ trace ID で、正しい親子になっているかを確認する。

**根拠**:
- `@vercel/otel` は、既定では自分のデプロイの URL にしか `traceparent` を付けない。別のドメインの API へつなぐには `propagateContextUrls` に加える
- `traceparent` を外部の第三者には送らない。送信先は自社のドメインに限る
- `startSpan()` はスパンを有効にしないので、その中の通信は子にならない。`startActiveSpan()` を使う
- `getActiveSpan()` が値を返すだけでは、つながっている証明にならない。親のスパン ID まで見る
- 自動計装があるのに受信側で `extract()` し直すと、作成済みのサーバーのスパンを飛ばして、その親に直接つながる
- ブラウザ側の OpenTelemetry は、`async/await` をまたぐと文脈が切れやすい。ブラウザは Sentry などの SDK に任せるのが簡単（#4）

**コード例**:
```ts
// instrumentation.ts: 自社の別ドメインにも伝播する
import { registerOTel } from '@vercel/otel';

export function register() {
  registerOTel({
    serviceName: 'web',
    instrumentationConfig: { fetch: { propagateContextUrls: ['https://api.example.com'] } },
  });
}
```

```ts
// 計装されない通信（メッセージキューなど）だけ手動で付ける
import { context, propagation, SpanKind, trace } from '@opentelemetry/api';

export function publish(topic: string, payload: unknown) {
  return trace.getTracer('queue').startActiveSpan(`publish ${topic}`, { kind: SpanKind.PRODUCER }, async (span) => {
    try {
      const headers: Record<string, string> = {};
      propagation.inject(context.active(), headers);
      await queue.send(topic, payload, headers);
    } finally {
      span.end();
    }
  });
}

// Bad: スパンが有効にならず、fetch は別のトレースか、1 つ上の親につながる
// const span = tracer.startSpan('checkout'); await fetch(url); span.end();
```

**出典**:
- [Trace Context](https://www.w3.org/TR/trace-context/) (W3C)
- [Propagation](https://opentelemetry.io/docs/languages/js/propagation/) (OpenTelemetry公式、手動の伝播)
- [@vercel/otel](https://www.npmjs.com/package/@vercel/otel) (Vercel公式、`propagateContextUrls` の既定) ※2026-12-29 確認

**バージョン**: @opentelemetry/api 1.x、@vercel/otel 2.x
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. スパンには検索に使う業務の属性を付け、標準の属性と名前を分ける

注文 ID やプランなど、問い合わせから調べるときに使う値を付ける。HTTP などの標準属性は規約の定数を使い、独自の属性は `app.` のような自社の接頭辞を付ける。

**根拠**:
- trace ID が分からなくても、「この注文で何が起きたか」を属性で絞り込める
- 標準属性の名前は変わることがある（`http.method` → `http.request.method`）。古い名前を送るサービスが混ざると、検索から漏れる
- 接頭辞がないと、後から規約に追加された同じ名前と意味が衝突する
- メールアドレスや氏名は付けない。ユーザー ID はハッシュ化しても、推測できれば個人を特定できるので、付けるかどうか自体を判断する
- 自動計装が付けた属性を付け直さない。有効なスパンに、業務の属性だけを足す

**コード例**:
```ts
import { SpanStatusCode, trace } from '@opentelemetry/api';

export async function submitOrder(order: Order) {
  const span = trace.getActiveSpan();
  span?.setAttributes({
    'app.order.id': order.id,
    'app.order.item_count': order.items.length,
    // Bad: 'user.email': order.email / 'http.method': 'POST'
  });

  try {
    return await orderApi.create(order);
  } catch (error) {
    span?.recordException(error as Error);
    span?.setStatus({ code: SpanStatusCode.ERROR });
    throw error;
  }
}
```

**出典**:
- [Naming](https://opentelemetry.io/docs/specs/semconv/general/naming/) (OpenTelemetry公式、独自属性の名前)
- [Handling sensitive data](https://opentelemetry.io/docs/security/handling-sensitive-data/) (OpenTelemetry公式)
- [Naming is hard, semantics are hard(er)](https://blog.sentry.io/sentry-conventions/) (Sentry公式ブログ、古い属性名が検索から漏れる問題) ※2026-11-16 fetch

**バージョン**: @opentelemetry/api 1.x
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. Sentry と OpenTelemetry を併用するときは、スパンを記録する側を 1 つに決める

ブラウザは Sentry SDK に任せ、サーバーは次のどれか 1 つを選ぶ。

| サーバーの構成 | 設定 |
|---|---|
| Sentry だけを使う | `tracesSampleRate` を設定する |
| OpenTelemetry の API で書いたスパンも Sentry に送る | 上に加えて `enableOpenTelemetrySetup: true`（`@sentry/nextjs` では既定） |
| 既存の OpenTelemetry にトレースを任せる | `enableOpenTelemetrySetup: false` と `openTelemetryIntegration()`。`tracesSampleRate` と `tracesSampler` は設定しない |

**根拠**:
- 両方がスパンを記録すると、同じ処理が二重に出る
- 3 つ目の構成では、Sentry のエラーに OpenTelemetry の trace ID が付き、エラーからトレースへたどれる。抽出率は OpenTelemetry 側で決める
- ブラウザの Sentry は既定では `traceparent` を付けないので、`propagateTraceparent: true` にする。付ける相手は `tracePropagationTargets` で自社の API に限る
- 別のドメインの API では、CORS で `traceparent`、`sentry-trace`、`baggage` を許可する。許可しないと、リクエスト自体が失敗する
- Sentry の OTLP 受信はトレースとログだけで、メトリクスは受け取らない

**コード例**:
```ts
// instrumentation-client.ts
Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.1,
  propagateTraceparent: true,
  tracePropagationTargets: [/^\/api\//, /^https:\/\/api\.example\.com\//],
});
```

```ts
// サーバー: OpenTelemetry にトレースを任せる。プロバイダーの初期化（#1）を先に済ませる
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  enableOpenTelemetrySetup: false,
  integrations: [Sentry.openTelemetryIntegration()],
});
```

スパンも Sentry に送るなら、#1 の `traceExporter` に `new OTLPTraceExporter(Sentry.getOtlpTracesEndpoint(dsn))` を渡す。

**出典**:
- [Use Your Own OpenTelemetry Pipeline](https://docs.sentry.io/platforms/javascript/guides/node/opentelemetry/custom-setup/) (Sentry公式) ※2026-12-29 確認
- [Upgrading from 10.x to 11.x](https://github.com/getsentry/sentry-javascript/blob/develop/MIGRATION.md) (Sentry公式リポジトリ、3 つの構成) ※2026-12-29 確認
- [Options](https://docs.sentry.io/platforms/javascript/guides/nextjs/configuration/options/) (Sentry公式、`propagateTraceparent` と CORS) ※2026-12-29 確認
- [OpenTelemetry Protocol (OTLP)](https://docs.sentry.io/concepts/otlp/) (Sentry公式、対応する種類) ※2026-12-29 確認

**バージョン**: Sentry JavaScript SDK 11.x
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. AI エージェントの実行は会話 ID 付きで記録し、人が定期的に読む

自動評価（eval）で分かるのは、想定した失敗だけ。実際のやり取りを人が読み、見つけた失敗を評価ケースに加える。入出力の全文を残すのは、社内ツールなど許可された範囲に限る。

**進め方**:
1. 会話 ID・モデル・使ったツールを属性に付け、エラーやログと同じ場所で検索できるようにする
2. 低評価、途中終了、ツールの失敗、費用の大きい会話と、無作為に選んだ会話を定期的に読む
3. 見つけた失敗を分類し、再発を防ぎたいものを評価ケースにする。うまくいった例も残し、直したときに悪くなっていないかを比べる

**根拠**:
- AI SDK 7 は、テレメトリの連携を登録すると、すべての呼び出しを既定で記録する。入出力も対象なので、残したくない機能では `recordInputs` と `recordOutputs` を `false` にする
- 会話には個人情報や秘密の値が入りうる。保存期間と閲覧できる人を決めておく
- Sentry で受ける場合は、`dataCollection.genAI` でも入出力の収集を止められる（[`error-tracking.md`](./error-tracking.md) #3）

**コード例**:
```ts
// 起動時に連携を登録しておく（AI SDK の Telemetry を参照）
const result = await generateText({
  model,
  prompt,
  telemetry: {
    functionId: 'support-agent.reply',
    // Good: 顧客向けの機能では本文を残さない
    recordInputs: false,
    recordOutputs: false,
  },
});
```

**出典**:
- [Telemetry](https://ai-sdk.dev/docs/ai-sdk-core/telemetry) (AI SDK公式、既定の動作と `recordInputs` / `recordOutputs`) ※2026-12-29 確認
- [Migrate AI SDK 6.x to 7.0](https://ai-sdk.dev/docs/migration-guides/migration-guide-7-0) (AI SDK公式、`experimental_telemetry` からの変更) ※2026-12-29 確認
- [Reading the agent traces is how you make the call your eval can't](https://blog.sentry.io/spot-checking-ai-agents/) (Sentry公式ブログ) ※2026-07-01 fetch

**バージョン**: AI SDK 7+
**確信度**: 中
**最終更新**: 2026-12-29

---

### 6. Node.js で Sentry SDK v11 を使うときは、`--import` で計装対象より先に初期化する

SDK は、ライブラリを読み込む時点で計装を差し込む。先に読み込まれたライブラリは、エラーも出ないままトレースから欠ける。Next.js では `instrumentation.ts` から初期化するので、この設定は要らない。

**根拠**:
- v11 では `--require` での初期化がサポートされなくなった。CommonJS のアプリでも `--import` を使う
- ES Modules の `import` は先に実行されるので、同じファイルの先頭に `Sentry.init()` を書いても間に合わない
- DSN を実行時に取得するなど、先に初期化できない場合だけ、`--import @sentry/node/import` で差し込みの準備だけを先に行う。`Sentry.init()` までのエラーは送られない
- `debug: true` で起動すると、どのモジュールに計装が入ったかを確認できる

**コード例**:
```bash
# Good: instrument.mjs に Sentry.init() を書く
node --import ./instrument.mjs app.mjs

# Bad: v11 では初期化されない
node --require ./instrument.js app.js
```

**出典**:
- [Installation](https://docs.sentry.io/platforms/javascript/guides/node/install/) (Sentry公式、`--import`) ※2026-10-25 確認
- [Late Initialization](https://docs.sentry.io/platforms/javascript/guides/node/install/late-initialization/) (Sentry公式) ※2026-10-25 確認
- [Upgrading from 10.x to 11.x](https://github.com/getsentry/sentry-javascript/blob/develop/MIGRATION.md) (Sentry公式リポジトリ、`--require` のサポート終了) ※2026-12-29 確認

**バージョン**: @sentry/node 11+
**確信度**: 高
**最終更新**: 2026-12-29

---
