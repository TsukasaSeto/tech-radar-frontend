# エラー追跡のベストプラクティス

> **層責任**: このファイルは**観測 / 集計層**（Sentry での捕捉、サンプリング、個人情報の除去、Source Map、ノイズ削減）を扱う。
> - **UI 層**（Error Boundary、`error.tsx`、回復 UI）→ [`architecture/error-handling.md`](../architecture/error-handling.md)
> - **HTTP / API 層**（4xx・5xx の分類、リトライ判定）→ [`api-client/error-handling.md`](../api-client/error-handling.md)
> - **本番エラーを AI エージェントに渡す方法** → [`ai-agent/claude-code.md`](../ai-agent/claude-code.md) #10

## ルール

### 1. Sentry を Next.js の全ランタイムで初期化し、本番と同じ起動方法でエラーの到着を確かめる

ブラウザ・Node.js・Edge を個別に初期化する。`npx @sentry/wizard@latest -i nextjs` で土台を作り、次の 3 つの捕捉経路がそろっているかを確認する。

| 経路 | 捕捉するもの |
|---|---|
| ブラウザ SDK の既定のハンドラ | イベントハンドラやタイマーの例外、未処理の Promise 拒否 |
| `app/global-error.tsx` | 下位の `error.tsx` で処理されなかったレンダリングエラー |
| `instrumentation.ts` の `onRequestError` | Server Components、Route Handler、proxy などサーバー側のエラー |

**根拠**:
- `try/catch` や `error.tsx` で処理したエラーは自動では届かない。調査が必要なものだけ `Sentry.captureException()` で送る。`console.error` だけでは、利用者のブラウザで起きたことを開発者は見られない
- 入力の誤りのような想定内の失敗は送らない。調査の手がかりになる操作は `Sentry.addBreadcrumb()` で残し、個人情報を含む値は渡さない（#3）
- イベント ID が返っても、送信に成功したとは限らない。導入後と大きなアップグレードの後は、本番と同じ起動方法（standalone なら `server.js`）で、ブラウザ・Node.js・Edge のそれぞれからテストエラーを送り、Sentry の画面で到着を確かめる
- Supabase のクエリも計測するなら `Sentry.supabaseIntegration({ supabaseClient })` を使う。計測されるのは渡したクライアントだけなので、ブラウザ用とサーバー用を分けて確認する

**コード例**:
```ts
// instrumentation-client.ts（sentry.server.config.ts と sentry.edge.config.ts も同じ形で作る）
import * as Sentry from '@sentry/nextjs';
import { beforeSend, dataCollection } from '@/lib/sentry-privacy'; // #3

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NEXT_PUBLIC_APP_ENV, // NODE_ENV ではステージングと本番を区別できない
  tracesSampleRate: 0.1, // #2
  dataCollection,
  beforeSend,
});

export const onRouterTransitionStart = Sentry.captureRouterTransitionStart;
```

```ts
// instrumentation.ts
import * as Sentry from '@sentry/nextjs';

export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') await import('./sentry.server.config');
  if (process.env.NEXT_RUNTIME === 'edge') await import('./sentry.edge.config');
}

export const onRequestError = Sentry.captureRequestError;
```

```tsx
// app/global-error.tsx
'use client';
import * as Sentry from '@sentry/nextjs';
import { useEffect } from 'react';

type Props = { error: Error & { digest?: string }; retry: () => void };

export default function GlobalError({ error, retry }: Props) {
  useEffect(() => {
    Sentry.captureException(error);
  }, [error]);

  return (
    <html lang="ja">
      <body>
        <h2>エラーが発生しました</h2>
        <button onClick={() => retry()}>再試行</button>
      </body>
    </html>
  );
}
```

**出典**:
- [Manual Setup](https://docs.sentry.io/platforms/javascript/guides/nextjs/manual-setup/) (Sentry公式、初期化ファイルと `onRequestError`) ※2026-12-29 確認
- [error.js](https://nextjs.org/docs/app/api-reference/file-conventions/error) (Next.js公式、`retry` は 16.3 で安定版。再取得しない `reset` より優先) ※2026-12-29 確認
- [GlobalHandlers](https://docs.sentry.io/platforms/javascript/guides/nextjs/configuration/integrations/globalhandlers/) (Sentry公式) ※2026-10-25 確認
- [Supabase](https://docs.sentry.io/platforms/javascript/guides/nextjs/configuration/integrations/supabase/) (Sentry公式) ※2026-12-29 確認
- [Sentry never ran on my Next.js server, and the dashboard looked fine](https://dev.to/asermu/sentry-never-ran-on-my-nextjs-server-and-the-dashboard-looked-fine-1gpa) (dev.to、standalone 出力でサーバー側が初期化されなかった 1 件の報告) ※2026-10-31 fetch

**バージョン**: @sentry/nextjs 11.x、Next.js 16.3+（`retry`。それ以前は `reset`）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. トレースのサンプリング率は予算と流量から決め、上流の判定を引き継ぐ

本番は 0.05〜0.1 程度から始め、必要な件数と費用を見て調整する。流量の少ないサービスでは、より高い率でもよい。一部の経路だけ率を変えるときは `tracesSampler` を使い、それ以外は `inheritOrSampleWith()` で上流の判定を引き継ぐ。

**根拠**:
- `tracesSampler` で固定値を返すと上流の判定を上書きし、サービスをまたぐトレースが途中で欠ける
- エラーは `tracesSampleRate` の影響を受けない。エラーの件数は `sampleRate` やフィルタ（#6）で調整する
- `tracesSampler` に渡る `name` は開始時の名前で、`/users/123` のように ID を含むことがある。完全一致で比べない
- トンネル（#7）を使うと、送信のたびに自社サーバーの実行コストもかかる。サンプリング率 1.0 のまま使い、アクセスの増加で請求が跳ね上がった事例がある

**コード例**:
```ts
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  tracesSampler: ({ name, inheritOrSampleWith }) => {
    if (name.includes('/api/health')) return 0;
    if (name.includes('/checkout')) return 1; // 意図して上書きする経路は最小限にする
    return inheritOrSampleWith(0.1);
  },
});

// Bad: 上流の判定を無視する
// tracesSampler: () => 0.1
```

**出典**:
- [Sampling](https://docs.sentry.io/platforms/javascript/guides/nextjs/sampling/) (Sentry公式、`inheritOrSampleWith` と優先順位) ※2026-12-29 確認
- [Sentryの設定2行でVercel代が月10万円→35万円になった話](https://zenn.dev/slotana777/articles/sentry-tunnel-route-2400usd) (Zenn、トンネルと高いサンプリング率の組み合わせ) ※2026-08-03 fetch

**バージョン**: @sentry/nextjs 9+（`inheritOrSampleWith`）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. Sentry に送るデータは `dataCollection` で絞り、手動で付けた情報は `beforeSend` で除去する

SDK v11 の既定は、Cookie・IP アドレス・リクエスト本文などを収集する。カテゴリごとに収集するかを明示し、`setUser()` や `extra` で付けたデータは送信の直前に検査する。同じ設定を、ブラウザ・Node.js・Edge のすべてで使う。

| 段階 | 手段 | 対象 |
|---|---|---|
| 収集時 | `dataCollection` | SDK が自動で集めるデータ |
| 付与時 | 渡す値を絞る | `setUser()` は `id` だけにする |
| 送信直前 | `beforeSend` | `user`、`extra`、`contexts`、パンくず |

**根拠**:
- v10 までの `sendDefaultPii` は v11 で廃止された。`false` を残したまま上げると、設定は無視され、収集する側の既定になる
- `setUser()` などで付けたデータは、`dataCollection` の設定に関係なく送られる
- 名前に `auth` や `token` などを含むヘッダーとクエリの値は SDK が伏せるが、本文や独自のデータは対象外
- スタックトレースには、既定で変数の値も付く。パスワードなどを受け取る関数で例外が起きると、その値が送られる
- 呼び出す場所ごとに伏せると、漏れが出る。ブラウザから外部へ送る経路が複数あるなら（監視、アクセス解析、独自のログ）、それぞれの送信の直前で同じ検査を通す
- URL のパスは必ず送られる。パスにメールアドレスやトークンを入れない
- `ExhaustiveDataCollection` 型を付けると、SDK の更新で収集カテゴリが増えたときに型エラーで気づける

**コード例**:
```ts
// lib/sentry-privacy.ts
import type { ErrorEvent, ExhaustiveDataCollection } from '@sentry/nextjs';

export const dataCollection = {
  userInfo: false,
  cookies: false,
  httpHeaders: { request: { allow: ['user-agent'] }, response: false },
  httpBodies: [],
  urlQueryParams: false,
  graphQL: { document: false, variables: false },
  genAI: { inputs: false, outputs: false },
  mcp: { inputs: false, outputs: false },
  databaseQueryData: false,
  queues: false,
  stackFrameVariables: false, // 例外が起きた時点の変数の値
  frameContextLines: 5,
} satisfies ExhaustiveDataCollection;

const SENSITIVE_KEY = /pass(word)?|token|secret|auth|cookie|api[-_]?key|e-?mail|phone/i;

function redact(value: unknown, depth = 0): unknown {
  if (value === null || typeof value !== 'object') return value;
  if (depth > 5) return '[REDACTED]';
  if (Array.isArray(value)) return value.map((v) => redact(v, depth + 1));
  return Object.fromEntries(
    Object.entries(value).map(([k, v]) => [k, SENSITIVE_KEY.test(k) ? '[REDACTED]' : redact(v, depth + 1)]),
  );
}

export function beforeSend(event: ErrorEvent): ErrorEvent {
  if (event.user) event.user = { id: event.user.id };
  event.extra = redact(event.extra) as ErrorEvent['extra'];
  event.contexts = redact(event.contexts) as ErrorEvent['contexts'];
  event.breadcrumbs = event.breadcrumbs?.map((b) => ({ ...b, data: redact(b.data) as typeof b.data }));
  return event;
}
```

**アンチパターン**:
- キー名の検査だけに頼る。例外メッセージやパンくずの本文に入った個人情報は残るので、そもそも書き込まない
- ブラウザ側だけに設定し、サーバー側の初期化に入れ忘れる

**出典**:
- [Data Collected](https://docs.sentry.io/platforms/javascript/guides/nextjs/data-management/data-collected/) (Sentry公式、カテゴリごとの既定と `setUser()` の扱い) ※2026-12-29 確認
- [Options: dataCollection](https://docs.sentry.io/platforms/javascript/guides/nextjs/configuration/options/#dataCollection) (Sentry公式、`ExhaustiveDataCollection`) ※2026-12-29 確認
- [Migrate from v10 to v11](https://docs.sentry.io/platforms/javascript/guides/nextjs/migration/v10-to-v11/) (Sentry公式、`sendDefaultPii` の廃止) ※2026-12-29 確認

**バージョン**: @sentry/nextjs 11.26+（`ExhaustiveDataCollection`）。`dataCollection` は 10.57+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 4. Source Map は Sentry にアップロードし、公開される `.map` を残さない

`withSentryConfig` でビルド時にアップロードし、ブラウザ向けの `.map` は `sourcemaps.delete: true` で必ず消す。

| ブラウザ向け `.map` の扱い | 設定 |
|---|---|
| 公開しない（基本） | `sourcemaps.delete: true` |
| 本番の DevTools でもチームだけが読む | `delete: false` にし、Vercel の Protected Source Maps などで認証をかける |

**根拠**:
- `delete` を省いたときの動きはバンドラーで違う。Turbopack で `productionBrowserSourceMaps` を自分で有効にしていると、`.map` は消えずに公開される
- `true` なら、アップロードに失敗したときも、自分で有効にした `.map` も消える
- `deleteSourcemapsAfterUpload` は非推奨になった
- Protected Source Maps は、認証のない取得に 404 を返す。新規の Vercel プロジェクトでは既定で有効だが、既存のプロジェクトでは設定が要る

**コード例**:
```ts
// next.config.ts
import { withSentryConfig } from '@sentry/nextjs/config';
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {};

export default withSentryConfig(nextConfig, {
  org: 'your-org',
  project: 'your-project',
  authToken: process.env.SENTRY_AUTH_TOKEN, // CI のシークレットに置く
  sourcemaps: { delete: true },
});
```

```bash
# デプロイ後の確認: 200 が返ったら公開されている
curl -s -o /dev/null -w '%{http_code}\n' "https://example.com/_next/static/chunks/<chunk>.js.map"
```

**出典**:
- [Build Options](https://docs.sentry.io/platforms/javascript/guides/nextjs/configuration/build/) (Sentry公式、`sourcemaps.delete` とバンドラーごとの既定) ※2026-12-29 確認
- [Restrict access to production source maps](https://vercel.com/docs/deployment-protection/protected-source-maps) (Vercel公式) ※2026-10-25 確認

**バージョン**: @sentry/nextjs 11.18+（`sourcemaps.delete`）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. `fingerprint` は、既定の分類で問題が起きたエラーにだけ設定する

Sentry はスタックトレースなどをもとに、同じ原因のエラーを 1 つの Issue にまとめる。1 つの原因が複数の Issue に散らばっていると確認できた場合だけ、`beforeSend` で上書きする。

**根拠**:
- まとめすぎるほうが危険なことが多い。`fetch` を含む `TypeError` をすべて同じ値にすると、別の API の障害が 1 つの Issue に隠れる
- 値には、ステータスコードやエラーコードのような決まった種類のものを使う。URL や ID を入れると、逆に細かく分かれる
- 既定の分類に条件を足すだけなら `{{ default }}` を含める

**コード例**:
```ts
import { ApiError } from '@/lib/api-error'; // api-client/error-handling.md #1

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  beforeSend(event, hint) {
    const error = hint.originalException;
    // Good: 決まった種類の値だけで分類する
    if (error instanceof ApiError) {
      event.fingerprint = ['api-error', String(error.status), error.code];
    }
    // Bad: event.fingerprint = ['network-error']（原因の違うエラーが 1 つにまとまる）
    return beforeSend(event); // #3 の除去処理も必ず通す
  },
});
```

**出典**:
- [Fingerprint Rules](https://docs.sentry.io/concepts/data-management/event-grouping/fingerprint-rules/) (Sentry公式)

**バージョン**: @sentry/nextjs 8+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 6. ノイズの除外は無害と確かめたものに限り、第三者のエラーはタグ付けで検証してから捨てる

ブラウザ拡張などのエラーは `thirdPartyErrorFilterIntegration` で判定する。設定を誤ると自社のエラーまで捨てるので、次の順で入れる。

1. `withSentryConfig` の `applicationKey` と、`filterKeys` に同じ値を設定する
2. 最初はタグ付けだけにし、`third_party_code:true` に自社のエラーが混ざっていないかを確かめる
3. 問題がなければ、破棄する設定に切り替える

**根拠**:
- `filterKeys` はドメインではなく、ビルド時に自社コードへ埋め込んだキーと照合する。一致しないと、自社のエラーもすべて第三者の扱いになる
- `exclusively` の付く設定を使う。付かないほうは、自社コードを経由するエラーも対象になる
- 通信エラーとチャンクの読み込み失敗は、`ignoreErrors` で一律に除外しない。API の障害やデプロイの不整合に気づけなくなる。自動で回復できた場合だけ送らないようにする（[`architecture/error-handling.md`](../architecture/error-handling.md) #5）
- `ignoreErrors` の文字列は部分一致なので、短い語を入れると広く消える

**コード例**:
```ts
// next.config.ts の withSentryConfig に applicationKey: 'my-app' を指定しておく
Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  ignoreErrors: [/^ResizeObserver loop/], // Good: 無害と確かめたものだけ
  // Bad: [/Network request failed/, /Loading chunk/]
  integrations: [
    Sentry.thirdPartyErrorFilterIntegration({
      filterKeys: ['my-app'],
      // 検証後に 'drop-error-if-exclusively-contains-third-party-frames' へ切り替える
      behaviour: 'apply-tag-if-exclusively-contains-third-party-frames',
    }),
  ],
});
```

**出典**:
- [Filtering](https://docs.sentry.io/platforms/javascript/guides/nextjs/configuration/filtering/) (Sentry公式、`filterKeys` と `behaviour`) ※2026-12-29 確認
- [Build Options](https://docs.sentry.io/platforms/javascript/guides/nextjs/configuration/build/) (Sentry公式、`applicationKey`) ※2026-12-29 確認

**バージョン**: @sentry/nextjs 11.x
**確信度**: 高
**最終更新**: 2026-12-29

---

### 7. 広告ブロッカー対策のトンネルは SDK の機能で作り、転送先と費用を制限する

広告ブロッカーは Sentry への送信を止めるため、一部の利用者のエラーが届かない。欠落が問題になるなら、自社のドメインを経由するトンネルを使う。ブラウザに `tunnel: true`、サーバーに `serveTunnelIntegration()` を設定する。

**根拠**:
- パスは DSN から決まるので、`/monitoring` のような定番の固定パスよりブロックされにくい
- 許可した DSN 宛てのイベントだけを転送する。自作する場合もこの検査を必ず入れる。ないと、誰でも使える中継サーバーになる
- ブラウザとサーバーで DSN が違うなら `allowedDsns` に足す。DSN を替えるときは、古い画面が残っている間、新旧の両方を許可する
- 利用者の IP アドレスは転送される（Cookie と認証ヘッダーは転送されない）。#3 の方針と合わせて判断する
- サーバー側の SDK が無効だと、ブラウザのイベントも失われる
- `withSentryConfig` の `tunnelRoute` は非推奨で、v12 で削除される予定

**コード例**:
```ts
// instrumentation-client.ts
Sentry.init({ dsn: process.env.NEXT_PUBLIC_SENTRY_DSN, tunnel: true });

// sentry.server.config.ts（Edge を使うなら sentry.edge.config.ts にも）
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  integrations: [Sentry.serveTunnelIntegration({ allowedDsns: [process.env.NEXT_PUBLIC_SENTRY_DSN!] })],
});
```

Vercel では、トンネルより先に `proxy.ts` が動く。未ログインのリクエストを止める proxy があるなら、固定パスにそろえて対象から外す。

```ts
// ブラウザ: tunnel: '/monitoring'、サーバー: serveTunnelIntegration({ path: '/monitoring' })
// proxy.ts
export const config = {
  matcher: ['/((?!monitoring|_next/static|_next/image|favicon.ico).*)'],
};
```

導入後は、広告ブロッカーを有効にしたブラウザでエラーを起こし、自社ドメインへの POST が 200 を返すことを確かめる。

**出典**:
- [Tunneling](https://docs.sentry.io/platforms/javascript/guides/nextjs/configuration/tunneling/) (Sentry公式、転送される内容、Vercel での proxy との順序) ※2026-12-29 確認
- [Digging better tunnels](https://blog.sentry.io/sentry-tunnel-ad-blockers/) (Sentry公式ブログ、DSN から決まるパスにした理由) ※2026-12-01 fetch

**バージョン**: @sentry/nextjs 11.13+
**確信度**: 高
**最終更新**: 2026-12-29

---
