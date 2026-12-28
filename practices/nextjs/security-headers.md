# Next.js セキュリティヘッダーのベストプラクティス

`next.config.ts` の `headers()` API を使った静的セキュリティヘッダーの設定と、実レスポンスでの検証方法。静的セキュリティヘッダーの値はこのファイルの #1 を正本とする。リクエストごとに nonce が変わる CSP はこのファイルの対象外（`proxy.ts` で付与する。`../security/csp.md` #6 を参照）。リクエストの `Origin` によって変わる Route Handler の CORS ヘッダーは #3 で扱う。

## ルール

### 1. `next.config.ts` の `headers()` で全ルートに静的セキュリティヘッダーを設定し、実レスポンスで検証する

Next.js では `next.config.ts` の `async headers()` に `source: "/:path*"` を指定することで、CSP を除く静的セキュリティヘッダー（X-Content-Type-Options / X-Frame-Options / Referrer-Policy / Permissions-Policy / Strict-Transport-Security）を全ルート（404 含む）に一括適用できる。設定を書いただけで終わらせず、`curl -sSI` で 200 / 404 それぞれの実レスポンスにヘッダーが付与されているかを必ず確認する。

**根拠**:
- `next.config.ts` の `headers` 配列 + `async headers()` の `source: "/:path*"` で全ルートに適用する具体構成が公式 API として提供されている
- 設定して終わりではなく「プロダクションビルドで確認する」「`curl` で 200 と 404 を確認する」という検証まで含めることで、設定ミスや意図しないルートの除外を防げる
- `X-XSS-Protection` は MDN で非推奨・非標準とされているため、意図的に対象から除外する
- CSP は nonce をリクエストごとに生成する必要があるので `headers()` では設定せず、`proxy.ts` で付与する（`../security/csp.md` #6）。CSP を両方に書くと nonce が食い違ってポリシーが壊れる
- `X-Frame-Options` は CSP の `frame-ancestors` に置き換えられつつあり、対応ブラウザでは `frame-ancestors` が優先される（公式）。値は CSP 側とそろえる。このリポジトリの CSP（`csp.md` #6）は `frame-ancestors 'none'` なので、`X-Frame-Options` は `DENY` にする。自サイト内で iframe 埋め込みが必要な場合だけ、`SAMEORIGIN` と `frame-ancestors 'self'` の組み合わせにする
- HSTS は値をコピーするだけでは危険なので、影響を確認してから入れる。`max-age=63072000; includeSubDomains`（2 年・サブドメイン含む）を基本値にする。`includeSubDomains` は HTTP でしか配信できないサブドメインを開けなくするので、全サブドメインが HTTPS で配信できることを先に確認する。`preload` はブラウザの preload list に登録する場合だけ付ける。登録は簡単には取り消せず、削除がユーザーに届くまで数か月かかる（hstspreload.org）
- `Referrer-Policy` はモダンブラウザの既定値（`strict-origin-when-cross-origin`）と同じ値でも、既定に頼らず明示的に設定する（OWASP HTTP Headers Cheat Sheet）
- 実装時のチェックリスト: 未使用ブラウザ機能の確認（`Permissions-Policy` の値）、CDN によるヘッダー上書きの確認、複数ステータスコード・本番URLでのテスト
- 埋め込みを一切許さないページでは、`frame-ancestors 'none'` に加えて、`Sec-Fetch-Dest` が `iframe` / `frame` / `object` / `embed` のリクエストをサーバー側で拒否する層を足せる（OWASP XS Leaks）。一部のオリジンに埋め込みを許すページでは、許可した相手まで止めるのでこの検査を入れない。応答を `Sec-Fetch-Dest` で変えるなら `Vary: Sec-Fetch-Dest` を付け、ヘッダーを送らないブラウザを拒否しない

**コード例**:
```typescript
// next.config.ts
import type { NextConfig } from "next";

const securityHeaders = [
  { key: "X-Content-Type-Options", value: "nosniff" },
  { key: "X-Frame-Options", value: "DENY" }, // CSP の frame-ancestors 'none' とそろえる
  { key: "Referrer-Policy", value: "strict-origin-when-cross-origin" },
  {
    key: "Permissions-Policy",
    value: "camera=(), microphone=(), geolocation=()",
  },
  // 全サブドメインを HTTPS で配信できることを確認してから入れる。preload list に登録する場合だけ "; preload" を足す
  { key: "Strict-Transport-Security", value: "max-age=63072000; includeSubDomains" },
  // Content-Security-Policy はここに書かない（proxy.ts で nonce 付きで付与する。security/csp.md #6）
];

const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: "/:path*",
        headers: securityHeaders,
      },
    ];
  },
};

export default nextConfig;
```

```bash
# プロダクションビルドで実レスポンスを検証する（200 と 404 の両方）
curl -sSI https://example.com/            # 200 ルート
curl -sSI https://example.com/not-found   # 404 ルートでもヘッダーが付与されているか確認
```

**出典引用**:
> "ビルドが通り、想定した各レスポンスにヘッダーが付き、既存機能を壊していないところまで確認して完了です。"
> ([Next.jsの全ルートに4つのセキュリティヘッダーを設定し、実レスポンスで確認する](https://zenn.dev/nadarakainc/articles/666ae312dc336e), セクション "`curl`で200と404を確認する") ※2026-08-24に実際にfetch成功

> "MDNでは`X-XSS-Protection`を非推奨かつ非標準としており、使用を推奨していません。"
> ([Next.jsの全ルートに4つのセキュリティヘッダーを設定し、実レスポンスで確認する](https://zenn.dev/nadarakainc/articles/666ae312dc336e), セクション本文) ※2026-08-24に実際にfetch成功

> "CSPとHSTSも重要ですが、値をコピーするだけでは危険です。"
> ([Next.jsの全ルートに4つのセキュリティヘッダーを設定し、実レスポンスで確認する](https://zenn.dev/nadarakainc/articles/666ae312dc336e), セクション本文) ※2026-08-24に実際にfetch成功

> "This header has been superseded by CSP's `frame-ancestors` option, which has better support in modern browsers"
> ([Next.js Docs: headers](https://nextjs.org/docs/app/api-reference/config/next-config-js/headers), セクション "X-Frame-Options") ※2026-10-25 確認

> "Be aware that inclusion in the preload list cannot easily be undone."
> ([HSTS Preload List Submission](https://hstspreload.org/)) ※2026-10-25 確認

> "Modern browsers default to `strict-origin-when-cross-origin`: same-origin requests include the origin, path, and query string in the `Referer` header; cross-origin requests include only the origin, except HTTPS-to-HTTP requests, which omit the header. Set the header explicitly rather than relying on browser defaults."
> ([HTTP Headers Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/HTTP_Headers_Cheat_Sheet.md), セクション "Referrer-Policy" > "Recommendation") ※2026-10-03に実際にfetch成功（`security/xss.md` #5 から移した引用）

**出典**:
- [Next.jsの全ルートに4つのセキュリティヘッダーを設定し、実レスポンスで確認する](https://zenn.dev/nadarakainc/articles/666ae312dc336e) (Zenn nadarakainc、next.config.ts の headers() 実装と curl による実レスポンス検証) ※2026-08-24 fetch
- [Next.js Docs: headers](https://nextjs.org/docs/app/api-reference/config/next-config-js/headers) (Next.js 公式、`headers()` の設定方法と各セキュリティヘッダーの説明) ※2026-10-25 確認
- [HSTS Preload List Submission](https://hstspreload.org/) (preload list の登録要件と、取り消しに時間がかかる点・`preload` を既定では付けない推奨) ※2026-10-25 確認
- [OWASP HTTP Headers Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/HTTP_Headers_Cheat_Sheet.md) (OWASP CheatSheetSeries 公式、Referrer-Policy を明示設定する推奨) ※2026-10-03 fetch
- [OWASP XS Leaks Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/XS_Leaks_Cheat_Sheet.md) (OWASP CheatSheetSeries 公式、`frame-ancestors` と `Sec-Fetch-Dest` の使い分け。[2026-12-28 の更新](https://github.com/OWASP/CheatSheetSeries/commit/5b3bc5b040cae80d637acc537497c18e49d6a6bd)) ※2026-12-28 fetch
  > "If selected origins may embed the page, list them in `frame-ancestors` and skip this blanket check so it does not block approved embeds."
  > (セクション "Fetch metadata (Sec-Fetch-Dest)")

**バージョン**: Next.js 16.2.1（React 19.2.3, Node.js 26.7.0 で検証）
**確信度**: 中（ヘッダーの一括設定と curl での検証は単一の非公式記事。`headers()` の API と各ヘッダーの説明は公式ドキュメントで確認）
**最終更新**: 2026-12-28

---

### 2. `Referrer-Policy: no-referrer` はフォーム POST の `Origin` を `null` にし、Server Actions の CSRF チェックで 500 になる — Referer を絞りたいときは `strict-origin` を使う

URL にトークンを載せる画面で Referer 漏えいを避けるために `Referrer-Policy: no-referrer` を付けると、フォーム送信のような CORS モードでない POST は `Origin` ヘッダーが `null` になる。Server Actions は `Origin` のホストと `x-forwarded-host` / `Host` を比較して不一致なら拒否するため、そのフォームが 500 で失敗する。パスやクエリを Referer に載せないことが目的なら `strict-origin`（オリジンのみ送る）で足りる。

**根拠**:
- MDN によると、`Origin` は GET / HEAD と cors モードのリクエストでは影響を受けず、フォーム送信など他のリクエストでは `no-referrer` のとき `null` になる。`fetch()` は既定が `mode: "cors"` なので同一オリジンの POST は本物の `Origin` を送り、`null` になるのは主にナビゲーション型のフォーム送信（記事の「GET と HEAD 以外は null」という説明は MDN と照合して cors モードを除く形に直している）
- Next.js 公式は、Server Actions が CSRF 対策として `Origin` のホストとアプリ自身のホスト（`x-forwarded-host` / `host`）を比較し、異なれば Action を拒否すると説明している
- 記事（Next.js 16.3.8 / Vercel）の症状は 500 だが画面には「リンクが無効か期限切れです」と表示され、画面の文言とは無関係なヘッダー設定が原因だった。ログの `x-forwarded-host ... does not match origin header with value null` で特定している
- `allowedOrigins` に `"null"` を足して通す回避は勧められない。記事は、古い Next.js に `null` Origin が CSRF チェックをすり抜ける報告（CVE-2026-27978）があり、修正版が `null` を明示許可しない限り拒否するのは正しい動作だと述べている（CVE 番号は記事の記述で、一次情報は未確認）
- 再発防止として `next.config.ts` の `headers()` の値をテストで固定する（`no-referrer` になっていたら失敗させる）

**コード例**:
```ts
// next.config.ts
// Good: パス・クエリを Referer に載せず、Origin は本物が付く
{ key: "Referrer-Policy", value: "strict-origin" },

// Bad: フォーム POST の Origin が null になり、Server Actions が拒否する
{ key: "Referrer-Policy", value: "no-referrer" },
```

**アンチパターン**:
- トークン入りの確認画面に `no-referrer` を付け、Server Actions を使うフォームの動作確認をしない
- Server Actions の拒否を `allowedOrigins: ["null"]` で黙らせる
- `strict-origin` も https から http への遷移では `Origin` が `null` になる（MDN）。https のみの運用を前提にする

**出典引用**:
> "Because fetch() defaults to mode: \"cors\", a same-origin fetch() POST always sends its real Origin, even under Referrer-Policy: no-referrer."
> ([Referrer-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Referrer-Policy), セクション "Effect on the Origin header") ※2026-11-08に実際にfetch成功

> "トークンがRefererに載らないことが目的なら、strict-origin で足ります。"
> ([Referrer-Policy: no-referrer を付けたら、Next.jsのServer Actionsが500になった](https://zenn.dev/snape_works/articles/nextjs-no-referrer-origin-null), セクション "直し方:strict-origin にする") ※2026-11-08に実際にfetch成功

**出典**:
- [Referrer-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Referrer-Policy) (MDN、`Origin` が `null` になる条件) ※2026-11-08に実際にfetch成功
- [Next.js Docs: serverActions](https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions) (Next.js 公式、Server Actions の Origin / host 比較による CSRF 対策と `allowedOrigins`) ※2026-11-08に実際にfetch成功
- [Referrer-Policy: no-referrer を付けたら、Next.jsのServer Actionsが500になった](https://zenn.dev/snape_works/articles/nextjs-no-referrer-origin-null) (Zenn snape_works、再現した症状・原因特定・`strict-origin` への修正) ※2026-11-08に実際にfetch成功

**バージョン**: Next.js 16.3.8 で報告（Origin 比較は Server Actions の CSRF 対策として公式 docs に記載）
**確信度**: 中（パターン1c。`Origin` の `null` 化条件と Server Actions の比較は MDN / Next.js 公式で確認済み。500 になる実機再現は 1 記事）
**最終更新**: 2026-11-08

---

### 3. Route Handler の CORS は固定 allowlist と `Origin` の完全一致で返し、`Vary: Origin` を付け、認可の代わりにしない

別オリジンから読ませる必要がある Route Handler だけに CORS ヘッダーを付け、`Origin` リクエストヘッダーをスキーム・ホスト・ポートまで含めた固定の allowlist と完全一致で照合し、一致したときだけ `Access-Control-Allow-Origin` に返す。CORS はブラウザが強制する読み取り許可にすぎないので、各リクエストの認証・認可はサーバー側で CORS が無いものとして行う。

**根拠**:
- CORS ヘッダーを送らないのが安全な既定。許可したオリジンはユーザーのデータを読めるので、許可リストは「ユーザーのデータを任せるオリジンの一覧」として扱う
- `Origin` を検査せずに反射すると、`Access-Control-Allow-Credentials: true` と組み合わさって任意のサイトが認証済みレスポンスを読める。前方一致・後方一致・ゆるい正規表現（`example.com` の後方一致は `attackerexample.com` も通す）、`null`、`http://` オリジン、サブドメインの一括許可も避ける
- CORS は CSRF を防がない。フォームの `POST` のようにプリフライト無しで送られるリクエストは、レスポンスが読めなくてもサーバーで処理される（Server Actions の CSRF は #2 と `practices/nextjs/server-actions.md` を参照）
- `Access-Control-Allow-Origin` が `Origin` によって変わるなら `Vary: Origin` を付ける。無いと CDN などのキャッシュが別オリジン向けのヘッダー付きレスポンスを返しうる
- プリフライトの `OPTIONS` は資格情報を含まないので、セッションを要求せず、処理も行わず、実際のリクエストで認可する。`Access-Control-Max-Age` はブラウザ側で上限（Chromium 2 時間・Firefox 24 時間）があり、ポリシー変更が反映される程度に短くする
- ローカルの開発サーバーや社内サービスから `Access-Control-Allow-Origin: *` を返さない。公開サイトがユーザーのブラウザ経由でそれらのレスポンスを読めてしまう

**コード例**:
```ts
// app/api/orders/route.ts — Good: 固定 allowlist の完全一致 + Vary: Origin
const ALLOWED_ORIGINS = new Set(['https://app.example.com', 'https://admin.example.com']);

function corsHeaders(origin: string | null): Headers {
  const headers = new Headers({ Vary: 'Origin' });
  if (origin && ALLOWED_ORIGINS.has(origin)) {
    headers.set('Access-Control-Allow-Origin', origin);
    headers.set('Access-Control-Allow-Credentials', 'true');
  }
  return headers;
}

// プリフライト: セッションを要求せず、何も実行しない
export async function OPTIONS(request: Request) {
  const headers = corsHeaders(request.headers.get('origin'));
  headers.set('Access-Control-Allow-Methods', 'GET');
  headers.set('Access-Control-Allow-Headers', 'Content-Type');
  headers.set('Access-Control-Max-Age', '600');
  return new Response(null, { status: 204, headers });
}

export async function GET(request: Request) {
  const session = await verifySession(); // CORS とは独立に認証・認可する
  if (!session) return new Response('Unauthorized', { status: 401 });
  const orders = await getOrders(session.userId);
  return Response.json(orders, { headers: corsHeaders(request.headers.get('origin')) });
}

// Bad: Origin をそのまま反射し、資格情報も許可する（任意のサイトが認証済みレスポンスを読める）
// headers.set('Access-Control-Allow-Origin', request.headers.get('origin') ?? '*');
// headers.set('Access-Control-Allow-Credentials', 'true');
// Bad: 後方一致（attackerexample.com も通る）
// if (origin?.endsWith('example.com')) { ... }
```

**アンチパターン**:
- `next.config.ts` の `headers()` で全ルートに `Access-Control-Allow-Origin: *` を付ける（読ませる必要のないエンドポイントまで開く）
- CORS で許可したオリジンからのリクエストだからと、認証・認可を省く
- 資格情報付きリクエストでワイルドカードが拒否されるのを回避するために `Origin` を反射する

**出典引用**:
> "CORS is not access control. The browser enforces it, and only for scripts running in the browser."
> ([CORS Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/CORS_Security_Cheat_Sheet.html), OWASP Cheat Sheet Series, セクション "What CORS Does and Doesn't Protect") ※2026-11-17に実際にfetch成功（raw.githubusercontent.com 経由で本文取得）

> "Compare the `Origin` request header against a fixed allowlist of full origins (scheme, host and port), and only echo it back in `Access-Control-Allow-Origin` if it matches exactly."
> ([CORS Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/CORS_Security_Cheat_Sheet.html), セクション "Allowing Origins") ※2026-11-17に実際にfetch成功

**出典**:
- [New CS: CORS Security Cheat Sheet (#2969)](https://github.com/OWASP/CheatSheetSeries/commit/a4c8b96f4cb9a5a16402726273639d36dd6ab385) (OWASP CheatSheetSeries、2026-11 に新設されたチートシートのコミット) ※2026-11-17 フィードで確認
- [CORS Security Cheat Sheet（原稿）](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/CORS_Security_Cheat_Sheet.md) (OWASP、allowlist・資格情報・プリフライトとキャッシュ・社内サービスの各節) ※2026-11-17 fetch

**バージョン**: Next.js App Router（Route Handlers）。CORS は Fetch Standard 準拠の全モダンブラウザ
**確信度**: 高
**最終更新**: 2026-11-17

---
