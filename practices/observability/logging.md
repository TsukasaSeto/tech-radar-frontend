# ロギングの実装ガイド

> **役割分担**: 「どの層が何をログするか」は [`architecture/logging.md`](../architecture/logging.md) が定める。このファイルは実装（Pino、ログレベル、リクエスト ID、シグナルの使い分け）を扱う。
> ブラウザのエラーは [`error-tracking.md`](./error-tracking.md) #1、分散トレーシングは [`tracing.md`](./tracing.md) を参照。

## ルール

### 1. Pino で構造化ログを出し、記録する項目を選んだうえで `redact` を保険にする

サーバー側のログは Pino で JSON として出力する。リクエストやエラーのオブジェクトを丸ごと渡さず、必要な項目だけを書く。`redact` は書き間違いに備える最後の手段とする。

**根拠**:
- `redact` は指定したパスだけを伏せる。大文字と小文字を区別するので、`authorization` を指定しても `Authorization` は残る。`*.token` が一致するのは 1 階層下だけで、さらに深い `token` は残る
- `{ err }` で渡したエラーは、`message` と `stack` に加えて独自のプロパティも出力される。HTTP クライアントのエラーは、送信ヘッダーを含む `config` を持つことがあり、API キーがログに出る
- スタックトレースを残すにはキーを `err` にする。`{ error }` では既定の変換が効かない
- `console.log` は `redact` を通らない
- ID をハッシュ化しても、元の値を推測できれば個人を特定できる。匿名化とはみなさない

**コード例**:
```ts
// lib/logger.ts
import pino from 'pino';

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  base: { service: process.env.SERVICE_NAME, env: process.env.APP_ENV },
  redact: {
    paths: [
      'password', 'token', 'authorization', 'email',
      '*.password', '*.token', '*.authorization', '*.email',
      'err.config', 'err.request', 'err.response', // HTTP クライアントのエラーが持つ送受信の情報
    ],
    censor: '[REDACTED]',
  },
});
```

```ts
// Good: 必要な項目だけを書く
logger.info({ orderId: order.id, itemCount: order.items.length }, 'order created');
logger.error({ err: error, orderId: order.id }, 'order creation failed');

// Bad: 何が入っているか分からないものを丸ごと渡す
logger.info({ headers: request.headers, body }, 'request');
console.log(error);
```

**出典**:
- [Redaction](https://github.com/pinojs/pino/blob/main/docs/redaction.md) (Pino公式、パスの書き方と大文字小文字の区別) ※2026-12-29 確認
- [pino-std-serializers: err.js](https://github.com/pinojs/pino-std-serializers/blob/master/lib/err.js) (Pino公式リポジトリ、独自プロパティの出力) ※2026-12-29 確認（Pino 10 で動作も確認）
- [axios のエラーを console.log(err) すると API キーが丸見え](https://qiita.com/supportapp3/items/2c356f155beca1fbf153) (Qiita、実例) ※2026-11-09 fetch

**バージョン**: Pino 9+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. ログレベルをデータの重要度と緊急度で設計する

`debug` / `info` / `warn` / `error` の使い分けを明確にする。
出力するレベルとアラートを発火させる条件は分けて決める。本番の出力は `info` 以上（#1 の `level: 'info'`）とし、業務イベントの `info` も残す。アラートは `error` と、`warn` の件数がしきい値を超えた場合に限る（しきい値の決め方は [`metrics.md`](./metrics.md) #3）。

**根拠**:
- ログレベルを間違えるとアラートが誤作動（warn の乱用）したり、問題の発見が遅れる（error の使い不足）
- 本番環境で `debug` ログを出力するとコストと I/O が無駄になる
- 出力レベルをアラート対象のレベルまで絞ると、事後調査に必要な `info` の業務イベントが本番に残らない
- ログ集計ツールでレベルフィルタリングを使うためにレベルの一貫性が重要
- 検査の結果は、成功・失敗・未完了を別のイベント名にする。時間切れで終わらなかったウイルス検査を成功や失敗に混ぜると、検査していないファイルを見落とす

**コード例**:
```ts
// ログレベルの使い分け指針

// debug: 開発時のみ。内部状態・リクエスト詳細
logger.debug({ route, page: queryParams.page }, 'Incoming request details'); // ヘッダーを丸ごと渡さない（#1）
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

**出典**:
- [Pino Docs: Levels](https://getpino.io/#/docs/api?id=levels) (Pino公式)
- [Logging Vocabulary Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Vocabulary_Cheat_Sheet.html) (OWASP、結果ごとのイベント名) ※2026-12-31 確認

**バージョン**: Pino 9+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. リクエスト ID を入口で決め、すべてのログに trace ID と一緒に記録する

`proxy.ts` でリクエスト ID を決めて、後段とレスポンスの両方に付ける。利用者が問い合わせで伝えられる ID になる。サービスをまたぐ追跡には trace ID を使う。

**根拠**:
- リクエスト ID と W3C の trace ID は別物なので、片方で代用しない。ログに両方を書けば、問い合わせからトレースへたどれる
- 外から届いた ID をそのまま使わない。長さや文字種を確かめ、合わなければ作り直す。改行や巨大な値をログに書かせないため
- `next/headers` の `headers()` は読み取り専用。レスポンスには `NextResponse` で付ける

**コード例**:
```ts
// proxy.ts
import { NextResponse, type NextRequest } from 'next/server';

const VALID_ID = /^[\w-]{8,64}$/;

export function proxy(request: NextRequest) {
  const incoming = request.headers.get('x-request-id');
  const requestId = incoming && VALID_ID.test(incoming) ? incoming : crypto.randomUUID();

  const headers = new Headers(request.headers);
  headers.set('x-request-id', requestId);

  const response = NextResponse.next({ request: { headers } });
  response.headers.set('x-request-id', requestId);
  return response;
}
```

```ts
// lib/request-logger.ts
import { trace } from '@opentelemetry/api';
import { headers } from 'next/headers';
import { logger } from '@/lib/logger';

export async function getRequestLogger() {
  return logger.child({
    requestId: (await headers()).get('x-request-id'),
    traceId: trace.getActiveSpan()?.spanContext().traceId,
  });
}
```

**出典**:
- [proxy.js](https://nextjs.org/docs/app/api-reference/file-conventions/proxy) (Next.js公式、ヘッダーの設定) ※2026-10-25 確認
- [headers](https://nextjs.org/docs/app/api-reference/functions/headers) (Next.js公式、読み取り専用)
- [Trace Context](https://www.w3.org/TR/trace-context/) (W3C)

**バージョン**: Next.js 16+（v15 以前は `middleware.ts`）、@opentelemetry/api 1.x
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. エラー・トレース・ログ・メトリクスを、答えたい問いで使い分ける

| 種類 | 答える問い | 間引き |
|---|---|---|
| エラー | 今、何が壊れているか | 原則しない |
| トレース | どこで時間がかかったか、どこを通ったか | する（[`error-tracking.md`](./error-tracking.md) #2） |
| ログ | その時点で、なぜその結果になったか | 監査と判断の記録は全件残す。`debug` や大量の `info` は間引いてよい |
| メトリクス | 全体の傾向は変わっているか | 集計値なので間引かない |

**根拠**:
- 1 件の問題を調べるのはログとトレース、全体の変化に気づくのはメトリクスの役割。数を数えるためだけに全件をログに出すと、費用が無駄になる
- エラー・トレース・ログには同じ trace ID を付け、相互にたどれるようにする
- 時系列データベース（Prometheus など）のメトリクスには、trace ID やユーザー ID を付けない。リクエストごとに新しい時系列が作られる。メトリクスとログの間は、イベント名と属性名をそろえてたどる

**コード例**:
```ts
// 同じ出来事を、役割ごとに記録する
trace.getActiveSpan()?.setAttribute('app.ranking.version', rankingVersion);  // この 1 件の文脈
log.info({ outcome, rankingVersion }, 'recommendations.served');             // なぜこの結果か
recommendationsServed.add(1, { outcome });                                   // 全体の傾向

// Bad: リクエストごとに時系列が増える
// recommendationsServed.add(1, { traceId, userId });
```

**出典**:
- [Errors, traces, logs, metrics: when to reach for what](https://blog.sentry.io/errors-traces-logs-metrics-when-to-reach-for-what/) (Sentry公式ブログ) ※2026-06-05 fetch
- [Metric and label naming](https://prometheus.io/docs/practices/naming/) (Prometheus公式、値の種類が多いラベルを避ける)

**バージョン**: ツール非依存
**確信度**: 中
**最終更新**: 2026-12-29

---
