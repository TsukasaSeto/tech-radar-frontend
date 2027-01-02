# Next.js セキュリティヘッダーのベストプラクティス

> 静的なセキュリティヘッダーの値は、このファイルの #1 を正本とする。CSP の設計と nonce は [`security/csp.md`](../security/csp.md) を参照。

## ルール

### 1. 値が変わらないセキュリティヘッダーは `next.config.ts` の `headers()` で全ルートに付け、実際の応答で確かめる

`source: '/:path*'` で全ルートに付ける。リクエストごとに nonce が変わる CSP は `proxy.ts` で付けるので、ここには書かない（[`security/csp.md`](../security/csp.md) #3）。

| ヘッダー | 値 | 注意 |
|---|---|---|
| `X-Content-Type-Options` | `nosniff` | - |
| `X-Frame-Options` | `DENY` | CSP の `frame-ancestors 'none'` とそろえる。自サイトに埋め込むなら `SAMEORIGIN` と `'self'` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | `no-referrer` は #2 を参照 |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | 使う機能は外す |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains` | 全サブドメインが HTTPS で配信できることを先に確かめる |

**根拠**:
- `includeSubDomains` を付けると、HTTP でしか配信していないサブドメインを開けなくなる
- HSTS の `preload` は、ブラウザの一覧に登録する場合だけ付ける。登録を取り消しても、利用者に届くまで数か月かかる
- `X-XSS-Protection` と `Expect-CT` は非推奨なので付けない。古い設定に残っていたら消す
- CDN やホスティングが値を上書きすることがある。設定ファイルではなく、応答を見る

**コード例**:
```ts
// next.config.ts
const securityHeaders = [
  { key: 'X-Content-Type-Options', value: 'nosniff' },
  { key: 'X-Frame-Options', value: 'DENY' },
  { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
  { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' },
  { key: 'Strict-Transport-Security', value: 'max-age=63072000; includeSubDomains' },
];

const nextConfig: NextConfig = {
  async headers() {
    return [{ source: '/:path*', headers: securityHeaders }];
  },
};
```

```bash
# 200 と 404 の両方を、本番の URL で確かめる
curl -sSI https://example.com/
curl -sSI https://example.com/not-found
```

**出典**:
- [headers](https://nextjs.org/docs/app/api-reference/config/next-config-js/headers) (Next.js公式、設定方法と各ヘッダーの説明) ※2026-12-29 確認
- [HSTS Preload List Submission](https://hstspreload.org/) (preload list の登録要件と、取り消しに時間がかかる点・`preload` を既定では付けない推奨) ※2026-10-25 確認
- [OWASP HTTP Headers Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/HTTP_Headers_Cheat_Sheet.md) (OWASP CheatSheetSeries 公式、Referrer-Policy の明示と、`Expect-CT` を消す推奨) ※2027-01-02 確認

**バージョン**: Next.js 15+
**確信度**: 高
**最終更新**: 2027-01-02

---

### 2. Server Actions を使う画面に `Referrer-Policy: no-referrer` を付けない

`no-referrer` を付けると、フォームの POST の `Origin` が `null` になる。Server Actions は `Origin` をアプリのホストと比べるので、送信が拒否される。URL のパスやクエリを外に出したくないだけなら、`strict-origin` で足りる。

**根拠**:
- `null` になるのは、CORS モードではない POST。JavaScript が動く前のフォーム送信などが当たる。`fetch()` による同一オリジンの送信は、本物の `Origin` が付く
- 画面には無関係なエラーが出るので、ヘッダーが原因だと気づきにくい。サーバーのログで `origin header with value` を探す
- `allowedOrigins` に `'null'` を足して通さない。`null` はどのサイトからでも送れるので、CSRF の対策が無くなる

**コード例**:
```ts
// next.config.ts の headers() で使う
// Good: 送るのはオリジンだけ。パスとクエリは送らない
const referrerPolicy = { key: 'Referrer-Policy', value: 'strict-origin' };

// Bad: フォームの POST の Origin が null になる
// const referrerPolicy = { key: 'Referrer-Policy', value: 'no-referrer' };
```

**出典**:
- [Referrer-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Referrer-Policy) (MDN、`Origin` が `null` になる条件) ※2026-11-08に実際にfetch成功
- [serverActions](https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions) (Next.js公式、`Origin` とホストの比較) ※2026-12-29 確認
- [Referrer-Policy: no-referrer を付けたら、Next.jsのServer Actionsが500になった](https://zenn.dev/snape_works/articles/nextjs-no-referrer-origin-null) (Zenn snape_works、再現した症状・原因特定・`strict-origin` への修正) ※2026-11-08に実際にfetch成功

**バージョン**: Next.js 14+（Server Actions）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. Route Handler の CORS は固定の一覧と完全一致で許可し、認可は別に行う

別のオリジンのブラウザから読ませる Route Handler にだけ付ける。CORS はブラウザに読み取りを許す仕組みで、呼び出しを止めるものではない。

**根拠**:
- 届いた `Origin` をそのまま返して資格情報も許可すると、どのサイトからでもログイン中の利用者のデータを読める
- 後方一致で調べると、`example.com` のつもりが `attackerexample.com` にも一致する
- 許可した相手にだけヘッダーを付けるときも、`Vary: Origin` は常に付ける。無いと、CDN が別のオリジン向けの応答を返すことがある
- 401 や 500 にも同じ CORS ヘッダーを付ける。無いと、呼び出し側はエラーの内容を読めない
- フォームの POST のように、事前確認（プリフライト）なしで届くリクエストは、CORS を設定していなくても処理される。CSRF の対策は別に要る

**コード例**:
```ts
// app/api/orders/route.ts
const ALLOWED = new Set(['https://app.example.com', 'https://admin.example.com']);

function responseHeaders(request: Request) {
  const headers = new Headers({ Vary: 'Origin', 'Cache-Control': 'private, no-store' });
  const origin = request.headers.get('origin');
  if (origin && ALLOWED.has(origin)) {
    headers.set('Access-Control-Allow-Origin', origin);
    headers.set('Access-Control-Allow-Credentials', 'true');
  }
  return headers;
}

export function OPTIONS(request: Request) {
  const headers = responseHeaders(request);
  headers.set('Access-Control-Allow-Methods', 'GET');
  headers.set('Access-Control-Max-Age', '600');
  return new Response(null, { status: 204, headers });
}

export async function GET(request: Request) {
  const headers = responseHeaders(request);
  const session = await verifySession(); // Good: CORS とは別に認証する
  if (!session) return Response.json({ error: 'unauthorized' }, { status: 401, headers });
  return Response.json(await getOrders(session.userId), { headers });
}

// Bad: 届いた Origin をそのまま許可する
// headers.set('Access-Control-Allow-Origin', request.headers.get('origin') ?? '*');
```

**出典**:
- [CORS Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/CORS_Security_Cheat_Sheet.html) ※2026-11-17に実際にfetch成功（raw.githubusercontent.com 経由で本文取得）
- [Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) (MDN) ※2026-12-29 確認

**バージョン**: Next.js 15+（Route Handlers）
**確信度**: 高
**最終更新**: 2026-12-29

---
