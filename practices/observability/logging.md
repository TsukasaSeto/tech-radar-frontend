# ロギングの実装ガイド

> **役割分担**: 「どの層が何をログするか」という責任分担は [`architecture/logging.md`](../architecture/logging.md) が定義する。このファイルは**実装パターン**（Pino 設定 / redact / ログレベル / Correlation ID 伝播）を集約する。
> エラー特化の経路は [`observability/error-tracking.md`](./error-tracking.md)、分散トレーシングは [`observability/tracing.md`](./tracing.md) を参照。

## ルール

### 1. Pino でサーバーサイドの構造化ログを設定し、`redact` で PII を自動マスクする

Next.js の Route Handler・Server Actions・サーバーコンポーネントのログには
Pino を使い、`redact` オプションで機密フィールドを自動マスクする。

**根拠**:
- Pino は Node.js 向け最速のロガーの1つで、ゼロコスト JSON ログを実現する
- `redact` オプションはログオブジェクトの特定パスを自動的に `[REDACTED]` に置換する
- Datadog・CloudWatch・Loki などのログサービスで構造化 JSON を検索・集計できる
- `pino-pretty` は開発時のみ使用し、本番では JSON のまま出力する
- 捕捉した例外オブジェクトを丸ごと `console.log(err)` / `JSON.stringify(err)` に渡さない。1 記事（Node.js 24 / axios で実機確認と報告、ダミー値）は、axios のエラーに送信ヘッダーを含む `config` が入っているため `Authorization: Bearer ...` がログに出たと報告している。`err.message` だけならキーは出なかったとされ、同記事の `redact` 設定は `JSON.stringify` には効いたが `console.log` には効かなかったと報告している。ロガーを通さない出力は `redact` の対象外なので、例外は `{ err: error }` 形式で Pino のシリアライザ経由で記録し、HTTP クライアントのエラーは出力するフィールドを選ぶ

**コード例**:
```ts
// lib/logger.ts
import pino from 'pino';

const isDev = process.env.NODE_ENV !== 'production';

export const logger = pino({
  level: isDev ? 'debug' : 'info',

  // 本番: JSON 出力、開発: 人間が読みやすい形式
  transport: isDev
    ? { target: 'pino-pretty', options: { colorize: true, translateTime: 'SYS:standard' } }
    : undefined,

  // サービス情報を全ログに付与
  base: {
    service: process.env.SERVICE_NAME ?? 'frontend',
    env: process.env.NODE_ENV,
    version: process.env.NEXT_PUBLIC_APP_VERSION,
  },

  // 機密フィールドの自動マスク
  redact: {
    paths: [
      'password',
      'token',
      'secret',
      'authorization',
      '*.password',
      '*.token',
      '*.secret',
      '*.authorization',
      'req.headers.authorization',
      'req.headers.cookie',
      'user.email',   // PII: メールアドレスをマスク
      'user.phone',   // PII: 電話番号をマスク
    ],
    censor: '[REDACTED]',
  },
});

// 子ロガーでコンテキストを付与（リクエスト単位）
export function createRequestLogger(requestId: string, userId?: string) {
  return logger.child({
    requestId,
    userId: userId ? hashUserId(userId) : undefined,  // ハッシュ化してPII回避
  });
}

// lib/hash.ts
import { createHash } from 'crypto';
function hashUserId(userId: string): string {
  return createHash('sha256').update(userId).digest('hex').slice(0, 16);
}
```

```ts
// app/api/users/route.ts
import { logger } from '@/lib/logger';
import { nanoid } from 'nanoid';

export async function GET(request: Request) {
  const requestId = nanoid();
  const log = logger.child({ requestId, path: '/api/users' });

  log.info('Handling request');

  try {
    const users = await db.user.findMany();
    log.info({ count: users.length }, 'Users fetched');
    return Response.json(users);
  } catch (error) {
    // 既定のシリアライザは `err` キーにだけ効く。`{ error }` と書くとスタックトレースが `{}` になる
    log.error({ err: error }, 'Failed to fetch users');
    return Response.json({ error: 'Internal Server Error' }, { status: 500 });
  }
}
```

**出典**:
- [Pino Docs: Redaction](https://getpino.io/#/docs/redaction) (Pino公式)
- [Pino Docs: Child Logger](https://getpino.io/#/docs/child-loggers) (Pino公式)
- [Pino Docs: API（`serializers` / `errorKey`）](https://getpino.io/#/docs/api) (Pino公式、既定のシリアライザは `{ err: pino.stdSerializers.err }`、`errorKey` の既定は `'err'`) ※2026-10-25 確認
- [axios のエラーを console.log(err) すると API キーが丸見え](https://qiita.com/supportapp3/items/2c356f155beca1fbf153) (Qiita、axios エラーのログ出力でヘッダーのキーが出る実機検証。1 記事の報告で、バージョンは記事内の記載) ※2026-11-09 fetch

> "err.message だけなら Request failed with status code 401 で、キーは出ませんでした。"
> ([axios のエラーを console.log(err) すると API キーが丸見え](https://qiita.com/supportapp3/items/2c356f155beca1fbf153), セクション "結論") ※2026-11-09に実際にfetch成功

**バージョン**: Pino 9+, Next.js 13+
**確信度**: 高
**最終更新**: 2026-11-09

---

### 2. ログレベルをデータの重要度と緊急度で設計する

`debug` / `info` / `warn` / `error` の使い分けを明確にする。
出力するレベルとアラートを発火させる条件は分けて決める。本番の出力は `info` 以上（#1 の `level: 'info'`）とし、業務イベントの `info` も残す。アラートは `error` と、`warn` の件数がしきい値を超えた場合に限る。

**根拠**:
- ログレベルを間違えるとアラートが誤作動（warn の乱用）したり、問題の発見が遅れる（error の使い不足）
- 本番環境で `debug` ログを出力するとコストと I/O が無駄になる
- 出力レベルをアラート対象のレベルまで絞ると、事後調査に必要な `info` の業務イベントが本番に残らない
- ログ集計ツールでレベルフィルタリングを使うためにレベルの一貫性が重要
- 検証の結果は、成功・失敗・未完了を 1 つのイベント名にまとめず、結果ごとに分けてレベルを付ける。OWASP は `upload_validation` を非推奨にし、`upload_validation_success`（INFO）/ `_fail`（マルウェア検知は CRITICAL、それ以外は WARN）/ `_incomplete`（WARN）に分けた。検査が終わらなかったファイルを検証済みとして扱わないためで、未完了を成功や失敗に混ぜると見落とす

**コード例**:
```ts
// ログレベルの使い分け指針

// debug: 開発時のみ。内部状態・リクエスト詳細
logger.debug({ queryParams, headers }, 'Incoming request details');
logger.debug({ cacheKey, hit: false }, 'Cache miss');

// info: 正常な業務フロー。主要なビジネスイベント
logger.info({ userId, orderId }, 'Order created successfully');
logger.info({ userId }, 'User logged in');
logger.info({ count: items.length }, 'Items loaded');

// warn: 異常だが回復可能。1 件ごとのアラートは不要（件数がしきい値を超えたらアラート）
logger.warn({ retryCount: 2, url }, 'API request retried');
logger.warn({ userId, planId }, 'User on deprecated plan');
logger.warn({ cacheHitRate: 0.3 }, 'Low cache hit rate');

// error: 回復不能なエラー。アラート必要
logger.error({ err: error, userId, operation: 'payment' }, 'Payment processing failed');
logger.error({ err: error, requestId }, 'Unhandled exception in route handler');

// Bad: error レベルを乱用する
logger.error('User not found');  // これは warn か info が適切
logger.error('Validation failed');  // 予期されるエラーは warn
```

```ts
// Good: 結果ごとにイベント名とレベルを分ける
type ScanResult = 'clean' | 'malware' | 'timeout';

function logScanResult(fileId: string, result: ScanResult) {
  const fields = { fileId, check: 'virusscan' };
  switch (result) {
    case 'clean':
      logger.info({ ...fields, event: 'upload_validation_success' }, 'Validation passed');
      break;
    case 'malware': // OWASP の CRITICAL。ここではアラート対象の error に割り当てる
      logger.error({ ...fields, event: 'upload_validation_fail' }, 'Malware detected');
      break;
    case 'timeout':
      logger.warn({ ...fields, event: 'upload_validation_incomplete' }, 'Validation did not finish');
      break;
  }
}
```

**出典**:
- [Pino Docs: Levels](https://getpino.io/#/docs/api?id=levels) (Pino公式)
- [OWASP Logging Vocabulary Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Logging_Vocabulary_Cheat_Sheet.md) (OWASP 公式、アップロード検証イベントを結果ごとに分割した 2026-12-29 の[更新](https://github.com/OWASP/CheatSheetSeries/commit/7b985053553067acbba123c49394f1beef20ffef)) ※2026-12-30に実際にfetch成功
  > "Log this event when a required validation check does not finish, so the file cannot be treated as validated." (セクション "upload_validation_incomplete")

**バージョン**: Pino 9+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 3. クライアントサイドのエラーログは console ではなくエラー追跡サービスに集約する

ブラウザ側のエラーは `console.error` で出力するだけでなく、
Sentry などのサービスに送信して集計・アラートを設定する。

**根拠**:
- `console.error` はクライアントのブラウザコンソールに出力されるだけで、開発者は見ることができない
- Sentry はエラーの発生頻度・影響ユーザー数・スタックトレースを集計・アラートできる
- クライアントサイドのログは PII（個人情報）を含まない設計にする必要がある
- アーキテクチャのロギングルールと矛盾しないよう、詳細ガイドはこちらに集約する

**コード例**:
```ts
// lib/client-logger.ts
import * as Sentry from '@sentry/nextjs';

type LogLevel = 'info' | 'warn' | 'error';

interface LogOptions {
  extra?: Record<string, unknown>;
  tags?: Record<string, string>;
}

export const clientLogger = {
  info(message: string, options?: LogOptions) {
    if (process.env.NODE_ENV === 'development') {
      console.info(`[INFO] ${message}`, options?.extra);
    }
    // Sentry にブレッドクラムとして記録（エラー発生時のコンテキストになる）
    Sentry.addBreadcrumb({ level: 'info', message, data: options?.extra });
  },

  warn(message: string, options?: LogOptions) {
    console.warn(`[WARN] ${message}`, options?.extra);
    Sentry.addBreadcrumb({ level: 'warning', message, data: options?.extra });
  },

  error(message: string, error?: unknown, options?: LogOptions) {
    console.error(`[ERROR] ${message}`, error);

    // エラーオブジェクトがあれば例外として送信
    if (error instanceof Error) {
      Sentry.captureException(error, {
        extra: { message, ...options?.extra },
        tags: options?.tags,
      });
    } else {
      Sentry.captureMessage(message, {
        level: 'error',
        extra: { error, ...options?.extra },
        tags: options?.tags,
      });
    }
  },
};

// 使用例
try {
  await checkout();
} catch (error) {
  clientLogger.error('Checkout failed', error, {
    tags: { feature: 'checkout' },
    extra: { cartItemCount: cart.items.length },
  });
}
```

**出典**:
- [Sentry Docs: Capture Exception](https://docs.sentry.io/platforms/javascript/usage/) (Sentry公式)

**バージョン**: @sentry/nextjs 8+
**確信度**: 高
**最終更新**: 2026-05-05

---

### 4. リクエスト ID（Correlation ID）を全ログに付与してトレースと相関させる

全てのリクエストに一意の ID を付与し、フロントエンド・BFF・バックエンドのログを横断して追跡できるようにする。

**根拠**:
- 分散システムでは単一リクエストが複数サービスをまたぐため、ID なしではログの紐付けが困難
- リクエスト ID を OpenTelemetry の Trace ID と同期させることで、トレーシングツールとの連携も可能
- Next.js の `headers()` API でリクエスト ID をレスポンスヘッダーに付与し、クライアントも受け取れる

**コード例**:
```ts
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';
import { nanoid } from 'nanoid';

export function middleware(request: NextRequest) {
  // リクエスト ID がなければ生成（ロードバランサーが付与する場合はそちらを優先）
  const requestId = request.headers.get('X-Request-ID') ?? nanoid();

  const response = NextResponse.next({
    request: {
      headers: new Headers({
        ...Object.fromEntries(request.headers),
        'X-Request-ID': requestId,
      }),
    },
  });

  // レスポンスヘッダーにも付与（クライアントがサポートチケットと紐付けできる）
  response.headers.set('X-Request-ID', requestId);
  return response;
}

// app/api/orders/route.ts
import { headers } from 'next/headers';
import { logger } from '@/lib/logger';

export async function POST(request: Request) {
  const headersList = await headers();
  const requestId = headersList.get('X-Request-ID') ?? 'unknown';
  const log = logger.child({ requestId });

  log.info('Creating order');
  // バックエンド API 呼び出し時にリクエスト ID を伝播
  const res = await fetch('https://api.example.com/orders', {
    method: 'POST',
    headers: { 'X-Request-ID': requestId },
    body: await request.text(),
  });

  log.info({ status: res.status }, 'Order creation response');
  return Response.json(await res.json(), { status: res.status });
}
```

**出典**:
- [Next.js Docs: Middleware](https://nextjs.org/docs/app/building-your-application/routing/middleware) (Next.js公式)

**バージョン**: Next.js 13+, Pino 9+
**確信度**: 高
**最終更新**: 2026-05-05

---

### 5. エラー・トレース・ログ・メトリクスを用途別に使い分け、`trace_id` で相関させる

観測性の4シグナルはそれぞれ異なる問いに答える。目的に合わないシグナルを選ぶと、計装が無駄になるか重要な証拠を失う。

| シグナル | 答える問い | サンプリング方針 |
|----------|-----------|----------------|
| **エラー** | 「今何が壊れたか？」— 例外を Issue として記録・重複排除 | 全件（デフォルト） |
| **トレース** | 「リクエストは設計通り流れたか？時間はどこへ？」— 横断ウォーターフォール | 本番は 0.05〜0.1 を基本に、重要フローだけ上げる（[`error-tracking.md`](./error-tracking.md) #2） |
| **ログ** | 「この分岐点でシステム状態は何だったか？」— コードが選んだ理由を記録 | 監査ログ・決定ログは全件保持。運用ログ（`debug`、高頻度の `info`）はレベルとサンプリングで間引いてよい |
| **メトリクス** | 「これはトレンドとして変化しているか？」— カウンタ/分布を集約 | `beforeSendMetric` でフィルタ・除外 |

**根拠**:
- 決定点のログ（なぜその結果になったか）と監査ログは「1件の問題リクエスト」を探す手がかりなので、サンプリングすると必要な証拠が消える
- 一方で、運用テレメトリとしての大量のログはサンプリングとカーディナリティの管理が要る（[`architecture/logging.md`](../architecture/logging.md) #1）。全件保持する対象は決定ログ・監査ログに絞る
- スパン属性は「1リクエストのコンテキスト」、メトリクスは「全リクエストの集計傾向」という役割を明確に分担する
- 全シグナルに同一の `trace_id` を付与することで「メトリクスのスパイク → 影響トレース → 決定ログ」へドリルダウンできる
- オートインストルメンテーションで全スパンの 80% が自動取得されるため、カスタムスパンは「意味のある分岐点」にのみ配置する

**コード例**:
```typescript
import * as Sentry from "@sentry/nextjs";
import { trace } from "@opentelemetry/api";

// スパン属性: リクエスト固有のコンテキスト（1リクエストの文脈）
trace.getActiveSpan()?.setAttribute("ranking_version", rankingVersion);

// ログ: 決定点での状態（決定ログなので全件保持する）
// Sentry.logger は (message, attributes) の順。#1 の Pino は (object, message) の順なので混同しない
Sentry.logger.info("recommendations lookup", {
  user_id: userId,
  outcome,         // なぜこの結果になったかを記録
});

// メトリクス: 集計傾向（beforeSendMetric でフィルタ可能）
Sentry.metrics.count("recommendations.served", 1, {
  attributes: { outcome },
});
```

**アンチパターン**:
- 決定ログ・監査ログまでサンプリングして「まれなリクエスト」の証拠を失う
- スパン（リクエスト固有）とメトリクス（全体傾向）を混同して計装が重複する
- 各シグナルに `trace_id` を付与せず、シグナル間のドリルダウンができない

**出典**:
- [Errors, traces, logs, metrics: when to reach for what](https://blog.sentry.io/errors-traces-logs-metrics-when-to-reach-for-what/) (Sentry Blog) ※2026-06-05に実際にfetch成功
- [Sentry Docs: Metrics（Next.js）](https://docs.sentry.io/platforms/javascript/guides/nextjs/metrics/) (Sentry公式、`attributes` と `beforeSendMetric`、SDK 10.25.0+) ※2026-10-25 確認
- [Sentry Docs: Logs（Next.js）](https://docs.sentry.io/platforms/javascript/guides/nextjs/logs/) (Sentry公式、`Sentry.logger.info(message, attributes)`) ※2026-10-25 確認

**出典引用**:
> "Each signal exists because it answers a different question, and feeds a different workflow once it lands."
> ([Errors, traces, logs, metrics: when to reach for what](https://blog.sentry.io/errors-traces-logs-metrics-when-to-reach-for-what/), セクション "The short answer") ※2026-06-05に実際にfetch成功

> "Logs are the opposite: you keep all of them, because the entire point is to find the one rare request that went sideways."
> ([同上], セクション "Logs answer what was true at a decision point") ※2026-06-05に実際にfetch成功

**バージョン**: @sentry/nextjs 10.25+（`Sentry.metrics` の `attributes` 形式。[`metrics.md`](./metrics.md) #6 と同じ）、OpenTelemetry（言語非依存）
**確信度**: 中（シグナルの使い分けは Sentry Blog の 1 記事。API は Sentry 公式 docs で確認）
**最終更新**: 2026-10-25

---

## 関連プラクティス

- [`architecture/logging.md`](../architecture/logging.md) - ロギングの基本ルール（構造化ログ採用・console.log 排除・PII 保護）
- [`observability/error-tracking.md`](./error-tracking.md) - Sentry によるエラー追跡
- [`observability/tracing.md`](./tracing.md) - リクエスト ID と OpenTelemetry Trace ID の連携
