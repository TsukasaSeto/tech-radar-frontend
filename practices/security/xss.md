# XSS 対策のベストプラクティス

React は標準で文字列を自動エスケープするが、それを迂回する API（`dangerouslySetInnerHTML`・`href` 等）や境界（URL パラメータ・JSON 埋め込み）に攻撃面がある。

## ルール

### 1. `dangerouslySetInnerHTML` は最終手段とし、DOMPurify でサニタイズする

ユーザー由来の HTML を表示する必要があるなら、必ず DOMPurify 等のサニタイザーで通してから渡す。
**信頼できないソースを生で `dangerouslySetInnerHTML` に渡してはならない**。

**根拠**:
- React の JSX 内 `{expression}` は標準でテキストとしてエスケープされ XSS が起きない
- `dangerouslySetInnerHTML` はエスケープを完全にバイパスするため、攻撃者の HTML がそのまま DOM に入る。SSR の HTML に含まれた `<script>` はそのまま実行され、クライアント側で挿入された場合も（`<script>` は実行されないが）`<img onerror>` などのイベントハンドラ属性で任意のスクリプトが実行される
- DOMPurify は 250+ の攻撃ベクトルを既知パターンとして弾く、業界標準のサニタイザー
- 自前の正規表現でサニタイズすると必ず迂回される（`<scr<script>ipt>` 等）
- AI チャット UI などで LLM の出力を `innerHTML` に直接代入すると XSS になる（OWASP LLM05: Improper Output Handling）。LLM の出力もユーザー入力と同等の「信頼できないソース」として扱う
- OWASP React Security Cheat Sheet は、React はどの経路でも HTML をサニタイズしないため、ref 経由の `.innerHTML` / `.outerHTML` / `.insertAdjacentHTML()` への書き込みは同じ入力の `dangerouslySetInnerHTML` と同じだけ危険だとしている（対策は API の選択ではなくサニタイズ。HTML が不要なら JSX のテキストか `textContent`）。また DOMPurify の既定設定は組み込み DOM API との衝突による DOM Clobbering しか除かないため、`SANITIZE_NAMED_PROPS: true` で `id` / `name` に接頭辞を付け、独自の変数・プロパティへの clobbering も防ぐ

**コード例**:
```tsx
// Bad: 信頼できない HTML をそのまま埋め込む（XSS）
function ArticleBody({ html }: { html: string }) {
  return <div dangerouslySetInnerHTML={{ __html: html }} />;
}

// Good: DOMPurify でサニタイズ
import DOMPurify from 'isomorphic-dompurify';

function ArticleBody({ html }: { html: string }) {
  const clean = DOMPurify.sanitize(html, {
    ALLOWED_TAGS: ['p', 'a', 'strong', 'em', 'ul', 'ol', 'li', 'h1', 'h2', 'h3', 'blockquote', 'code', 'pre'],
    ALLOWED_ATTR: ['href', 'title'],
    ALLOW_DATA_ATTR: false,
  });
  return <div dangerouslySetInnerHTML={{ __html: clean }} />;
}

// Better: そもそも HTML ではなく構造化データを使う
import ReactMarkdown from 'react-markdown';

function ArticleBody({ markdown }: { markdown: string }) {
  return <ReactMarkdown>{markdown}</ReactMarkdown>;
}
```

**サニタイズはサーバー側でも実施**:
```ts
// Server Action / API でも保存前にサニタイズ（多層防御）
'use server';
import DOMPurify from 'isomorphic-dompurify';

export async function savePost(formData: FormData) {
  const rawHtml = formData.get('content') as string;
  const cleanHtml = DOMPurify.sanitize(rawHtml, { /* config */ });
  await db.post.create({ data: { content: cleanHtml } });
}
```

**判断軸**:
- HTML を表示する必要があるか？ → 多くの場合 Markdown / structured content で代替可能
- ユーザー由来か？ → 自分のチームが書いた CMS コンテンツでも、CMS 経由でユーザー入力が混入する可能性があれば信頼しない
- リッチエディタの出力か？ → エディタ自体（TipTap / Slate）がサニタイズしていても、表示時に再度 DOMPurify
- LLM（AI モデル）の出力か？ → `innerHTML = llmResponse` は XSS になる。`textContent` を使うか、HTML 変換が必要なら marked + DOMPurify で二重防衛する

**出典引用**:
> "LLMの出力は「信頼できないユーザー入力」と同じ扱いをするべき"
> ([LLMの出力をそのまま使うと危ない？OWASP LLM05 Improper Output Handlingを解説](https://zenn.dev/mapellion/articles/b4e061e030ab7c), セクション "LLM05とは") ※2026-06-12に実際にfetch成功

**出典**:
- [OWASP: XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) (OWASP)
- [DOMPurify](https://github.com/cure53/DOMPurify) (cure53)
- [React Docs: dangerouslySetInnerHTML](https://react.dev/reference/react-dom/components/common#dangerously-setting-the-inner-html) (React 公式)
- [LLMの出力をそのまま使うと危ない？OWASP LLM05 Improper Output Handlingを解説](https://zenn.dev/mapellion/articles/b4e061e030ab7c) (Zenn、LLM 出力を innerHTML に代入するとXSSになる事例と対策) ※2026-06-12に実際にfetch成功
- [React Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/React_Security_Cheat_Sheet.md) (OWASP CheatSheetSeries、2026-11-24 公開コミット #3039。ref 経由の innerHTML と `SANITIZE_NAMED_PROPS`) ※2026-11-25 fetch
  > "React does not sanitize HTML on any path."
  > (セクション "Avoid Direct DOM Manipulation")

**バージョン**: DOMPurify 3+
**確信度**: 高
**最終更新**: 2026-11-25

---

### 2. ユーザー入力をそのまま `href` / `src` に渡さない（`javascript:` スキーム XSS）

`<a href={userUrl}>` のようにユーザー入力を URL に渡すと、`javascript:alert(1)` のようなスキームで XSS が発生する。
URL のスキームを必ず allow list で検証する。

**根拠**:
- React は `href` を文字列としてエスケープするが、スキームの検証はアプリの allow list の代わりにならない（React 19 の `javascript:` URL ブロックについては下記の OWASP の記述を参照）
- `javascript:` `data:` `vbscript:` 等はクリックでスクリプト実行に直結する
- OWASP は「React 19 は `src` / `href` の `javascript:` URL をブロックするが、アプリ固有の URL 検証の代わりにはならない」と明記している。ブロックの有無はバージョン・属性・文脈に依存するため、バージョンに頼らず allow list 検証を必ず行う
- URL parser を使うのが最も確実。スキームと host を分離して検証する

**コード例**:
```tsx
// Bad: ユーザー入力を href に直接渡す
function ProfileLink({ url }: { url: string }) {
  return <a href={url}>プロフィール</a>;  // <a href="javascript:steal()">
}

// Good: スキーム allow list で検証
const ALLOWED_SCHEMES = ['http:', 'https:', 'mailto:', 'tel:'];

function isSafeUrl(url: string): boolean {
  try {
    const u = new URL(url, 'https://example.com');  // 相対URL対応のため base 指定
    return ALLOWED_SCHEMES.includes(u.protocol);
  } catch {
    return false;
  }
}

function ProfileLink({ url }: { url: string }) {
  if (!isSafeUrl(url)) return <span>無効なURL</span>;
  return <a href={url} rel="noopener noreferrer">プロフィール</a>;
}

// 外部リンクには noopener noreferrer を付ける（target="_blank" 時の opener 攻撃対策）
<a href={externalUrl} target="_blank" rel="noopener noreferrer">
```

**`src` 属性も同様**:
```tsx
// Bad: ユーザー入力画像 URL
<img src={userImageUrl} />  // <img> 経由の画像（SVG・data: URL を含む）ではスクリプトは実行されないが、任意のホストへのリクエスト（閲覧者の IP・Referer の送信、GET による CSRF）や想定外の画像表示につながる

// Good: 信頼できる CDN ドメインのみ許可
function isSafeImageUrl(url: string): boolean {
  try {
    const u = new URL(url);
    if (!['https:'].includes(u.protocol)) return false;
    const ALLOWED_HOSTS = ['cdn.example.com', 'images.example.com'];
    return ALLOWED_HOSTS.includes(u.host);
  } catch {
    return false;
  }
}
```

**Next.js Image の場合**:
```ts
// next.config.ts で remotePatterns を明示
export default {
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'cdn.example.com' },
      { protocol: 'https', hostname: 'images.example.com' },
    ],
  },
};
// 上記以外のドメインは <Image> が拒否する（追加の URL 検証層になる）
```

**SVG ファイルの注意**:
- ユーザーがアップロードした SVG を `<img>` で表示する → SVG 内の `<script>` は実行されない（safe）
- 同 SVG を `dangerouslySetInnerHTML` で **インライン埋め込み** すると `<script>` が実行される → XSS
- `<object>` / `<embed>` / `<iframe>` で読み込む、または SVG の URL を直接開かせると、SVG が文書として読み込まれてスクリプトが実行される。アプリと同じオリジンから配信していれば stored XSS になる
- ユーザーの SVG は `<img src>`（または CSS の `background-image`）でだけ表示する。文書として開かせる必要がある場合は、アプリと別のオリジン（できれば別の登録可能ドメイン）から配信し、レスポンスに `Content-Disposition: attachment` か `Content-Security-Policy: sandbox` を付ける

**サーバーサイドでの URL 検査（SSRF 対策）**:

同じ `new URL()` による正規化は、Next.js API ルート等でサーバーサイドが外部 URL へリクエストを行う場合にも必須。
文字列の見た目だけで IP やホストを判定すると、`http://0x7f000001/` （16進IPv4）や `http://2130706433/` （10進IPv4）、`http://expected.com@attacker.com/` （userinfo偽装）等のバイパスが成立する。
OWASP の SSRF Prevention Cheat Sheet はさらに踏み込み、**ホストだけを抽出して allowlist と照合し、リクエスト自体はアプリケーション側のスキーム・ポート・パスで組み立て直す**ことを推奨している。加えて、`new URL()`（WHATWG パーサー）とサーバー側の別実装（RFC 3986 パーサー等）でホストの解釈が食い違うケース（例: `http://example.com\@evil.com` のようなユーザー情報偽装）では、その**パーサー間の不一致自体を拒否理由として扱う**。
検査は受け取った URL 1 回で終わらせず、リクエストの各ホップに掛ける。HTTP クライアントの自動リダイレクトを切ってリダイレクト先ごとに同じ検査を通し、ホスト名ではなく実際に接続する解決後の IP アドレスを検査する（OWASP MCP Security Cheat Sheet）。ブラウザを操作するツールでは、ページが起こすリクエストやツールが返った後のリクエストをブラウザ内のリクエスト傍受では捕捉しきれないため、全トラフィックが通る egress プロキシ / ファイアウォールで検査する。

```typescript
// サーバーサイド SSRF 対策: 必ず new URL() で正規化してから検査
function validateExternalUrl(userInput: string): URL {
  const u = new URL(userInput);  // malformed URL は例外になる
  if (u.protocol !== 'https:') throw new Error('https: only');
  if (u.username || u.password) throw new Error('userinfo prohibited');
  // さらに DNS 解決・リダイレクト先検証・egress 制御と組み合わせる
  return u;
}

// fetch はリダイレクトを自動で追わせず、Location ごとに同じ検査をやり直す
// Bad: await fetch(validateExternalUrl(input)) — 最初の URL だけ検査し、302 先の内部アドレスへ追従する
const res = await fetch(validateExternalUrl(input), { redirect: 'manual' });
if (res.status >= 300 && res.status < 400) {
  const next = validateExternalUrl(new URL(res.headers.get('location') ?? '', res.url).href);
  // next に対して同じ手順を上限回数まで繰り返す（接続先 IP の検査は egress 層で行う）
}

// OWASP 推奨: ホストを allowlist と照合し、リクエストは自前で組み立て直す
const ALLOWED_UPSTREAM_ORIGINS = new Map([
  ['api.partner.example.com', 'https://api.partner.example.com'],
]);

function buildAllowedUpstreamRequest(userInput: string): URL {
  const parsed = new URL(userInput);
  const origin = ALLOWED_UPSTREAM_ORIGINS.get(parsed.host);
  if (!origin) throw new Error('host not in allowlist');

  // 固定オリジンの URL に pathname / search を代入する。new URL(`${pathname}`, base) で組み立てると、
  // `//attacker.example/x`（`/\attacker.example/x` も同じ）がプロトコル相対 URL として解釈され別ホストに化ける
  const upstream = new URL(origin);
  upstream.pathname = parsed.pathname;
  upstream.search = parsed.search;
  if (upstream.origin !== origin) throw new Error('upstream origin mismatch');
  return upstream;
}

// Bad: https://api.partner.example.com//attacker.example/collect が allowlist を通ったあと
// https://attacker.example/collect に化ける
// new URL(`${parsed.pathname}${parsed.search}`, `https://${parsed.host}`);
```

**出典**:
- [OWASP: DOM-based XSS](https://owasp.org/www-community/attacks/DOM_Based_XSS) (OWASP)
- [React Docs: javascript: URL warning](https://react.dev/reference/react-dom/components/common#applying-css-styles) (React 公式)
- [Cross Site Scripting Prevention Cheat Sheet — commit "Qualify React URL protection by version and context"](https://github.com/OWASP/CheatSheetSeries/commit/2691c6bb814dc4b2261334049929a9031207e368) (OWASP、React 19 のブロック挙動の限定記述への修正。旧記述「警告のみで動く」を訂正) ※2026-10-05に実際にfetch成功
- [MDN: URL constructor](https://developer.mozilla.org/en-US/docs/Web/API/URL/URL) (MDN Web Docs)
- [MDN: SVG as an image](https://developer.mozilla.org/en-US/docs/Web/SVG/Guides/SVG_as_an_image) (MDN Web Docs、画像として使う SVG では JavaScript が無効になり、`<iframe>` / `<object>` / `<embed>` や直接表示ではその制限がかからない) ※2026-10-25 確認
- [SSRF 対策では URL を `new URL()` で正規化してから検査する](https://qiita.com/mori-dev@github/items/53a9d7598bb102af69bb) (Qiita、サーバーサイド SSRF への同パターンの適用とバイパス例) ※2026-05-25に実際にfetch成功
- [OWASP CheatSheetSeries commit: SSRF は allowlist で検証しパーサー不一致を拒否する](https://github.com/OWASP/CheatSheetSeries/commit/e2d422148bebd737e7d85e45347ae85ae5e878ba) (OWASP公式、SSRF Prevention Cheat Sheet への allowlist 照合・パーサー不一致拒否の追記) ※2026-09-14に実際にfetch成功
- [MCP Security Cheat Sheet](https://raw.githubusercontent.com/OWASP/CheatSheetSeries/master/cheatsheets/MCP_Security_Cheat_Sheet.md) (OWASP公式、commit [46540f9](https://github.com/OWASP/CheatSheetSeries/commit/46540f9d38947b84fa60be04375cbc4b8313719f) "apply the SSRF check to redirects and to the resolved IP" で追記されたリダイレクトごとの検査と解決後 IP の検査、ブラウザ駆動ツールは egress で検査) ※2026-12-19に実際にfetch成功
  > "Turn off automatic redirects or validate each redirect target before following it, and validate the IP address the connection is made to rather than only the hostname"
  > (セクション "5. Input and Output Validation")

> "URL を検査するときは、文字列の見た目だけで判断しない方が安全です。"
> ([SSRF 対策では URL を `new URL()` で正規化してから検査する](https://qiita.com/mori-dev@github/items/53a9d7598bb102af69bb), セクション "なぜ文字列検査だけでは不十分か") ※2026-05-25に実際にfetch成功

> "Match the host against an allowlist, and build the request yourself." / "Treat parser disagreement as a rejection."
> ([OWASP CheatSheetSeries commit e2d4221](https://github.com/OWASP/CheatSheetSeries/commit/e2d422148bebd737e7d85e45347ae85ae5e878ba), セクション "Application Layer") ※2026-09-14に実際にfetch成功

**バージョン**: React 18+（React 19 は `javascript:` URL をブロックするが検証の代替にならない）
**確信度**: 高
**最終更新**: 2026-12-19

---

### 3. JSON は `<script>` に直接埋め込まず、エスケープしてから埋め込む

Server Component から Client にデータを渡す目的で `<script type="application/json">` 等にデータを埋め込む際、
`</script>` 文字列を含む JSON はタグを早期終了させて XSS を発生させる。`<` `>` `&` `'` をエスケープする。
SEO 用の JSON-LD（`<script type="application/ld+json">`）も同じで、CMS 由来の説明文などを `JSON.stringify` しただけで埋め込まない。

**根拠**:
- `JSON.stringify({ name: '</script><script>alert(1)</script>' })` の出力には `</script>` がそのまま含まれる
- ブラウザは `</script>` を見つけた時点で `<script>` を終了するため、後続のスクリプトが実行される
- `<` `>` `&` を Unicode エスケープ（`\u003c` `\u003e` `\u0026`）すると JSON としては有効なまま、HTML としては安全になる
- Next.js 公式の JSON-LD ガイドも、`JSON.stringify` は XSS 用の悪意ある文字列を無害化しないとして `<` を `\u003c` に置き換える例を示し、JSON-LD は実行コードではないので `next/script` ではなくネイティブの `<script>` を Server Component で出力するよう案内している（初期 HTML に入るため、JavaScript を実行しないクローラーにも届く）
- Next.js の `<Script>`（`next/script`）はインラインの中身（children / `dangerouslySetInnerHTML`）をエスケープせず、JavaScript としてそのまま実行する。Next.js がエスケープするのは自分が出力するデータ（RSC Payload の `self.__next_f.push(...)`、App Router の `beforeInteractive` を包む `self.__next_s.push(...)`、Pages Router の `__NEXT_DATA__`）だけで、Pages Router の `beforeInteractive` のインライン中身は HTML の `<script>` にそのまま出力される
- App Router の `beforeInteractive` を包む部分のエスケープも 16.2.5 / 15.5.16 の修正で入ったもので、13.0.0 以降の未修正版では信頼できない値で `<script>` を抜けられた（GHSA-gx5p-jg67-6x7h / CVE-2026-44580）。修正版でもエスケープされるのは包む部分だけで、中身のコードに文字列連結した値は守られない

**コード例**:
```tsx
// Bad: そのまま埋め込む
function StateScript({ state }: { state: unknown }) {
  return (
    <script
      id="__APP_STATE__"
      type="application/json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(state) }}
    />
  );
}
// state に '</script><script>alert(1)</script>' が含まれると XSS

// Good: HTML として危険な文字をエスケープ
function escapeJsonForHtml(json: string): string {
  return json
    .replace(/</g, '\\u003c')
    .replace(/>/g, '\\u003e')
    .replace(/&/g, '\\u0026')
    .replace(/'/g, '\\u0027')
    .replace(/\u2028/g, '\\u2028')  // 行区切り
    .replace(/\u2029/g, '\\u2029'); // 段落区切り
}

function StateScript({ state }: { state: unknown }) {
  const safeJson = escapeJsonForHtml(JSON.stringify(state));
  return (
    <script
      id="__APP_STATE__"
      type="application/json"
      dangerouslySetInnerHTML={{ __html: safeJson }}
    />
  );
}

// クライアント側での読み取り
const script = document.getElementById('__APP_STATE__');
const state = JSON.parse(script?.textContent ?? '{}');
```

**ライブラリでの対策**:
- `serialize-javascript`: 上記エスケープに加え、Date / RegExp / 関数のシリアライズを安全に行う
- Next.js `<Script>`: 中身はエスケープされない。信頼できない値をインラインスクリプトに入れるなら、文字列連結でコードに埋め込まず、`JSON.stringify` で JSON リテラルにしてから上の `escapeJsonForHtml` を通す。Client Component の props で渡せるならそちらを使う

```tsx
import Script from 'next/script';
import { escapeJsonForHtml } from '@/lib/escape-json-for-html'; // 上の escapeJsonForHtml を切り出したもの

// Bad: 値をコードに文字列連結する。name に `'; alert(1); //` が入ると任意コードになる
// （Pages Router の beforeInteractive では `</script>` でもタグを抜けられる）
export function UserInitBad({ name }: { name: string }) {
  return <Script id="user-init">{`window.__USER_NAME__ = '${name}';`}</Script>;
}

// Good: JSON リテラルにしてから HTML 向けにエスケープする
export function UserInit({ name }: { name: string }) {
  return (
    <Script id="user-init">
      {`window.__USER_NAME__ = ${escapeJsonForHtml(JSON.stringify(name))};`}
    </Script>
  );
}
```

**判断軸（そもそも埋め込みが必要か）**:
- Next.js では Server Component から Client Component へは props 経由でデータが渡せる
- 「初期データを HTML に埋め込み、クライアントで読み取る」パターンは hydration 用の限定ケース
- App Router では React Server Components が自動的にこのシリアライズを安全に行う

**出典**:
- [OWASP: XSS Prevention Cheat Sheet - HTML JavaScript Encoding](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html#output-encoding-rules-summary) (OWASP)
- [serialize-javascript](https://github.com/yahoo/serialize-javascript) (Yahoo)
- [JSON.stringify pitfalls](https://v8.dev/features/subsume-json) (V8)
- [Next.js Docs: Scripts — Inline Scripts](https://nextjs.org/docs/app/guides/scripts#inline-scripts) (Next.js 公式、インラインの中身は JavaScript として書く。エスケープの記述はない) ※2026-10-25 確認
- [vercel/next.js: packages/next/src/client/script.tsx](https://github.com/vercel/next.js/blob/canary/packages/next/src/client/script.tsx) / [pages/_document.tsx](https://github.com/vercel/next.js/blob/canary/packages/next/src/pages/_document.tsx) / [shared/lib/htmlescape.ts](https://github.com/vercel/next.js/blob/canary/packages/next/src/shared/lib/htmlescape.ts) (GitHub、中身は `innerHTML` / `textContent` でそのまま実行、`htmlEscapeJsonString` は Next.js 自身のデータにだけ使う) ※2026-10-25 確認
- [GHSA-gx5p-jg67-6x7h: Cross-site scripting in beforeInteractive scripts with untrusted input](https://github.com/vercel/next.js/security/advisories/GHSA-gx5p-jg67-6x7h) (Next.js 公式アドバイザリ、CVE-2026-44580。影響 >=13.0.0 <15.5.16 / >=16.0.0 <16.2.5) ※2026-10-25 確認
- [Next.js Docs: How to implement JSON-LD in your Next.js application](https://nextjs.org/docs/app/guides/json-ld) (Next.js 公式、JSON-LD の `<` エスケープとネイティブ `<script>` の推奨) ※2026-11-19 fetch
  > "The following snippet uses JSON.stringify, which does not sanitize malicious strings used in XSS injection."
  > (セクション "How to implement JSON-LD in your Next.js application")
- [JSON-LD in the Next.js App Router: typed, safe, in the initial HTML, and in sync with the page](https://dev.to/liaxim/json-ld-in-the-nextjs-app-router-typed-safe-in-the-initial-html-and-in-sync-with-the-page-42jm) (dev.to、CMS の説明文に `</script>` が入る例と `JsonLd` コンポーネントでの `\u003c` 置換) ※2026-11-19 fetch
  > "JSON.stringify alone is not safe inside a script tag."
  > (セクション "Escape it properly")

**バージョン**: 全モダンブラウザ（`next/script` の挙動は Next.js 16.4.3 のソースで確認）
**確信度**: 高
**最終更新**: 2026-11-19

---

### 4. URL パラメータの reflection は必ずエスケープする

`useSearchParams()` で取得した値は、JSX のテキストや通常の属性値（`title` / `alt` / `value` 等）に入れる限り React がエスケープするので安全で、手で HTML エスケープすると二重エスケープになる。
URL を受ける属性・`style`・スクリプトに展開する場合と、React の外で HTML を組み立てる場合は、コンテキストごとに別の対策が要る。
React の外（メール本文・OGP・ログビューア・自前テンプレート等）で手動エスケープ関数を書く場合は、**`&` を必ず最初に置換する**。他のエンティティがすべて `&` で始まるため、順序を誤ると `<` → `&lt;` → `&amp;lt;` の二重エスケープが発生する。

**根拠**:
- JSX 内 `{searchParam}` のテキスト埋め込みと通常の属性値は安全（React がエスケープするので、`?q=" onerror="alert(1)` のような属性ブレイクアウトは JSX では成立しない）
- コンテキスト別の対策: URL を受ける属性（`href` / `src` / `action` / `formAction`）はスキーム検証（Rule 2）、`style` はプロパティ名を固定し、値をそのプロパティ用の許可リストで絞る（`url(...)` や任意の CSS を入れない）、React 外のテンプレート（メール本文・OGP・自前 HTML 生成）は手動エスケープ（下記）
- 属性ブレイクアウトは、React の外で HTML 文字列を組み立てる場合に起きる
- Reflected XSS は OWASP Top 10 で最も多い XSS 種別
- （手動エスケープの例外条件）HTML エスケープの対象は `& < > " '` の5文字。すべてのエンティティが `&` で始まるため、`&` を最初に置換しないと `&lt;` が `&amp;lt;` になる二重エスケープが起きる。アンエスケープは逆順で、`&amp;` を最後に戻す
- （エンティティ選択）シングルクォートは名前付き参照の `&apos;` ではなく数値参照の `&#39;` を使う。`&apos;` は XML / HTML5 で定義されたエンティティで、HTML4 等の古い仕様では未定義のため、レガシーパーサでは復元されない
- （URL を組み立てる側）JavaScript で URL を構築するときは、信頼できないクエリパラメータの**値ごとに** `encodeURIComponent()` を適用する。これは URL の構成要素をエンコードするだけで、組み立てた URL 全体の安全性（スキームの検証＝Rule 2）は保証しない。さらに `<a href>` に入れる場面では「URL エンコード → HTML 属性エンコード」の2段階が必要になる（OWASP XSS Prevention Cheat Sheet）
- （属性・インラインスクリプト側）属性値のエンコードは「全ての非英数字を `&#xHH;` 化する」方式ではなく、フレームワーク／ライブラリのエンコーダで引用符付き属性に対して行う（値は必ず `"` か `'` で囲む）。`onclick` 等のイベントハンドラ属性は HTML パーサが文字参照をデコードしてから JavaScript として解釈されるため、HTML 属性エンコードだけでは守れない。信頼できる関数を `addEventListener()` で登録し、ユーザー値はデータとして渡す
- （CSS 側）信頼できない値を、セレクター・プロパティ名・宣言ブロックを含む CSS のソースに直接埋め込まない。プロパティの値に置いただけでは安全にならない。動的なスタイルが必要なら、固定したプロパティ名と許可リストの値で `element.style.setProperty()` を使う。この API は値が適切かどうかを検証せず、`background-image` のように外部を読み込むプロパティではスキームと接続先の検証も要る。CSS エンコードも値が妥当かを確かめないので、`width` などの値の対策にはならない（OWASP、2026-12-25 改訂）

**コード例**:
```tsx
'use client';
import { useSearchParams } from 'next/navigation';
import { isSafeUrl } from '@/lib/url'; // Rule 2 の isSafeUrl

function SearchPage() {
  const params = useSearchParams();
  const q = params.get('q') ?? '';

  return (
    <>
      {/* Safe: テキストとして表示（React 自動エスケープ） */}
      <p>「{q}」の検索結果</p>

      {/* Bad: スタイル属性に展開（CSS injection） */}
      <div style={{ background: `url(${q})` }}>...</div>

      {/* Good: プロパティ名は固定し、値は許可リストから選ぶ */}
      <div style={{ textAlign: q === 'center' || q === 'right' ? q : 'left' }}>...</div>

      {/* Bad: 属性に展開せざるを得ない場合のあり方 */}
      <a href={q}>戻る</a>

      {/* Good: 検証してから使う */}
      {isSafeUrl(q) && <a href={q}>戻る</a>}

      {/* Good: 必要なら whitelist 形式 */}
      <a href={['/', '/about', '/contact'].includes(q) ? q : '/'}>戻る</a>
    </>
  );
}
```

**Server Component での扱い**:
```tsx
// page.tsx
import type { Metadata } from 'next';

type Props = { searchParams: Promise<{ q?: string }> };

export default async function SearchPage({ searchParams }: Props) {
  const { q = '' } = await searchParams;

  // Safe: テキスト表示
  return <h1>{q}</h1>;

  // Bad: meta タグに展開（HTML injection）
  // <head> に動的に title を入れたい場合
}

// Good: generateMetadata は内部で適切にエスケープされる
export async function generateMetadata({ searchParams }: Props): Promise<Metadata> {
  const { q = '' } = await searchParams;
  return {
    title: `${q} の検索結果`,  // Next.js が自動エスケープ
  };
}
```

**チェックポイント**:
- URL パラメータを `<a href>` / `<img src>` に渡す → スキーム検証（Rule 2）
- URL パラメータを `style` に渡す → プロパティ名を固定し、値は許可リストから選ぶ
- URL パラメータを `className` / `data-*` に渡す → 値の文字種を validate
- URL パラメータを SQL / API クエリに渡す → そちらでも別途エスケープ（サーバー責務）
- URL パラメータをエラーメッセージ等で reflect する → React の `{}` 経由のみ
- React 外で自前エスケープ関数を書く → `&` を最初に置換しているか、シングルクォートが `&#39;` かを確認する
- JS で URL を組み立てる → クエリ値ごとに `encodeURIComponent()`、URL 全体やパス断片には使わない。`encodeURIComponent()` は URL の検証ではない
- ユーザー値をイベントハンドラ属性（`onclick="..."` 等）に展開しない → `addEventListener()` で登録し、値は `data-*` かクロージャで渡す

**React 外で手動エスケープする場合**:
```typescript
// Good: & を最初に置換する
function escapeHtml(text: string): string {
  return text
    .replace(/&/g, '&amp;')   // ← 必ず最初
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#39;');  // &apos; ではなく数値参照
}

// Good: アンエスケープは逆順（& を最後に戻す）
function unescapeHtml(text: string): string {
  return text
    .replace(/&lt;/g, '<')
    .replace(/&gt;/g, '>')
    .replace(/&quot;/g, '"')
    .replace(/&#39;/g, "'")
    .replace(/&#x27;/g, "'")
    .replace(/&apos;/g, "'")
    .replace(/&amp;/g, '&');  // ← 必ず最後
}

// Bad: < を先に置換すると &lt; の & が後段で再変換され &amp;lt; になる
```

**出典**:
- [OWASP: Reflected XSS](https://owasp.org/www-community/attacks/xss/#reflected-xss-attacks) (OWASP)
- [Next.js Docs: useSearchParams](https://nextjs.org/docs/app/api-reference/functions/use-search-params) (Next.js 公式)
- [HTMLエスケープの5文字と処理順序 — なぜ「&」を最初に変換しないと二重エスケープになるか](https://zenn.dev/sktt_panda/articles/html-escape-entity-order-xss-browser) (Zenn sktt_panda、手動エスケープ時の置換順序と `&#39;` / `&apos;` の使い分けという追加観点) ※2026-08-28 fetch

> "`&apos;` はXMLとHTML5で定義されたエンティティで、**HTML4など古い仕様では未定義**"
> ([HTMLエスケープの5文字と処理順序 — なぜ「&」を最初に変換しないと二重エスケープになるか](https://zenn.dev/sktt_panda/articles/html-escape-entity-order-xss-browser), セクション "シングルクォートのエンコード") ※2026-08-28に実際にfetch成功
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.md) (OWASP CheatSheetSeries 公式、PR #2504 / #2518 で明確化された `encodeURIComponent()` の守備範囲と属性・JavaScript コンテキスト別エンコード) ※2026-10-03 fetch

> "When using JavaScript to construct a URL, use `encodeURIComponent()` to encode each untrusted query parameter value. It encodes a URL component; it does not validate a complete URL."
> ([Cross Site Scripting Prevention Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.md), セクション `Output Encoding for "URL Contexts"` > "Common Mistake") ※2026-10-03に実際にfetch成功

> "HTML attribute encoding alone does not protect JavaScript in an event-handler attribute: the HTML parser decodes character references before the JavaScript is interpreted."
> ([Cross Site Scripting Prevention Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.md), セクション `Output Encoding for "HTML Attribute Contexts"`) ※2026-10-03に実際にfetch成功
- [Fix the CSS advice and a missing appendix in the XSS cheat sheet (#3348)](https://github.com/OWASP/CheatSheetSeries/commit/46b98ebb964aaa15ac3cd72276e6c1ef88d0eb85) (OWASP、CSS に値を入れるときの対策を「固定プロパティ + 許可リスト」に統一。フィードの説明と更新後の本文で確認) ※2026-12-26に実際にfetch成功
  > "Placing data inside a CSS property value does not by itself make arbitrary input safe, because the input may alter the intended CSS syntax."
  > (セクション "Output Encoding for “CSS Contexts”")

**バージョン**: Next.js 13+
**確信度**: 高
**最終更新**: 2026-12-26

---

### 5. Content-Type を明示し、MIME sniffing 経由の XSS を塞ぐ

レスポンスには `Content-Type` を明示し、`X-Content-Type-Options: nosniff` ヘッダーで MIME sniffing を無効化する。
ブラウザが Content-Type を推測すると、画像として保存した HTML が `<img>` 経由で実行されるパターンが発生する。

**根拠**:
- IE / 旧 Chrome は Content-Type が `text/plain` でも内容が HTML っぽければ HTML として解釈する（MIME sniffing）
- これにより、ユーザーアップロードファイルから XSS が発生する経路があった（画像アップロード機能）
- `X-Content-Type-Options: nosniff` で MIME sniffing を無効化し、Content-Type を尊重させる
- 全モダンブラウザがサポート、デフォルト推奨ヘッダー

**コード例**:
```ts
// next.config.ts（他の静的ヘッダと合わせた一括設定は practices/nextjs/security-headers.md #1）
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [{ key: 'X-Content-Type-Options', value: 'nosniff' }],
      },
    ];
  },
};

export default nextConfig;
```

**API レスポンスでも Content-Type を明示**:
```ts
// app/api/data/route.ts
export async function GET() {
  return new Response(JSON.stringify({ ok: true }), {
    status: 200,
    headers: {
      'Content-Type': 'application/json; charset=utf-8',
      'X-Content-Type-Options': 'nosniff',
    },
  });
}
```

**ユーザーアップロードファイルの配信**:
- ユーザーアップロード画像は **別ドメイン** から配信する（`uploads.example.com` 等）
- 配信時は `Content-Disposition: attachment` を付けて inline 表示を防ぐ
- ファイル名は uuid 化し、拡張子だけで Content-Type を決めない（中身を検証）

**関連セキュリティヘッダー**: `X-Frame-Options` / `Referrer-Policy` / `Permissions-Policy` などの静的ヘッダの値と実レスポンスでの検証は `practices/nextjs/security-headers.md` #1、CSP は `csp.md`（配信レイヤの分担は `csp.md` #6）を参照。

**出典**:
- [MDN: X-Content-Type-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options) (MDN Web Docs)
- [OWASP: Secure Headers Project](https://owasp.org/www-project-secure-headers/) (OWASP)
- [Next.js Docs: Security Headers](https://nextjs.org/docs/app/building-your-application/configuring/content-security-policy#applying-the-csp-header) (Next.js 公式)
- [OWASP HTTP Headers Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/HTTP_Headers_Cheat_Sheet.md) (OWASP CheatSheetSeries 公式) ※2026-10-03 fetch

**バージョン**: 全モダンブラウザ
**確信度**: 高
**最終更新**: 2026-10-25

---

### 6. 信頼できないオブジェクトを JSX 要素へスプレッド（`{...untrusted}`）せず、渡す props を明示的に列挙する

React は JSX で描画するテキストを既定でエスケープするが、生 HTML や URL を持つ props（`href` / `src` / `dangerouslySetInnerHTML` 等）には追加の対策が必要になる。
API レスポンスやユーザー入力のオブジェクトを `<input {...data} />` のようにスプレッドすると、攻撃者が想定外の属性を差し込める。
受け取る props は分割代入で明示し、許可した属性だけを要素に渡す。

**根拠**:
- OWASP React Security Cheat Sheet が、信頼できないオブジェクトのスプレッドを避けて明示的な分割代入を使うことを推奨している（2026-11-25 に公開版の cheat sheet 本体で確認）。スプレッドされたキーがラッパーコンポーネント経由で DOM 要素に届くと、`dangerouslySetInnerHTML` で HTML を、`href` / `formAction` で任意の URL を差し込める
- props の集合が書く時点で決まらない場合だけ、コンポーネントごとの allow list を使う。allow list は想定外のキーを落とす（fail closed）が、block list は通してしまう（fail open）。入力要素の allow list に `type` を入れるなら値も制限する（`type="image"` の input は `src` と `formAction` を受け付ける）
- 同シートは `dangerouslySetInnerHTML` の DOMPurify 利用（Rule #1）、`javascript:` / `data:` スキームの遮断（Rule #2）と並べて、ref 経由の `innerHTML` 直接操作や `eval()` / `new Function()` の回避も挙げている

**コード例**:
```jsx
// Good: 許可する props を明示する
function Field({ placeholder, disabled, value, onChange }) {
  return <input placeholder={placeholder} disabled={disabled} value={value} onChange={onChange} />;
}

// Bad: 信頼できないオブジェクトをそのまま展開する
function Field(untrusted) {
  return <input {...untrusted} />;
}
```

**出典引用**:
> "React escapes text values rendered through JSX by default, but raw HTML and URL-bearing props require additional controls"
> ([Feat react security cheat sheet (#2196)](https://github.com/OWASP/CheatSheetSeries/commit/0c4931d2d305a6eeb872c063ebddd55a02f8975b), OWASP CheatSheetSeries コミット, 追加された React Security Cheat Sheet 冒頭) ※2026-10-01に実際にfetch成功

**出典**:
- [Feat react security cheat sheet (#2196)](https://github.com/OWASP/CheatSheetSeries/commit/0c4931d2d305a6eeb872c063ebddd55a02f8975b) (OWASP CheatSheetSeries 公式リポジトリ、React Security Cheat Sheet 追加コミット) ※2026-10-01 fetch
- [React Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/React_Security_Cheat_Sheet.md) (OWASP CheatSheetSeries、2026-11-24 公開コミット #3039。allow list と block list の違い・`type` の制限) ※2026-11-25 fetch
  > "Allow-lists fail closed: an unexpected key is dropped. Block-lists fail open: an unexpected key passes through."
  > (セクション "Avoid Prop Injection via Spread Syntax")

**バージョン**: React 全バージョン
**確信度**: 中
**最終更新**: 2026-11-25

---

---

### 7. CSP の `require-trusted-types-for 'script'` で DOM XSS シンクへの生文字列代入をブラウザに拒否させる

`dangerouslySetInnerHTML` や `innerHTML` に渡す HTML は Rule #1 のとおり DOMPurify でサニタイズするが、サニタイズ関数の呼び忘れまでは防げない。
Trusted Types を CSP で強制（`require-trusted-types-for 'script'`）し、サニタイズを Trusted Types ポリシー内（`createHTML`）に集約すると、ポリシーを経由しない文字列の代入をブラウザ側で拒否できる。
Trusted Types 自体はサニタイズ機能を持たない。`TrustedHTML` は「ポリシーを通った」ことしか示さないため、入力をそのまま返すポリシーを書かない。導入時は `Content-Security-Policy-Report-Only` で違反を洗い出してから強制に切り替える。

**根拠**:
- Trusted Types は、インジェクションシンクに渡す値が開発者の指定した変換関数を通ったことを保証する仕組みで、クライアントサイド（DOM-based）XSS の対策になる（MDN）
- 変換関数を書くだけでは、シンクに文字列を直接渡すコードは止められない。CSP の `require-trusted-types-for` を併用して初めて「必ず型付きの値を渡す」ことを強制できる（MDN）
- Zenn の記事は、Trusted Types は DOMPurify などによるサニタイズの代替ではなく、DOMPurify（`RETURN_TRUSTED_TYPE: true`）と組み合わせてサニタイズの強制だけを担わせる構成を示している（記事の主張。React 19.3 で `dangerouslySetInnerHTML` が `TrustedHTML` を直接受け取れるという記述は公式未確認のため採用していない）
- MDN は Trusted Types を Baseline 2026（2026-02 以降、最新のブラウザで動作）と表示している。未対応の古いブラウザではポリシーが文字列を返すだけなので、ポリシー内のサニタイズは必ず実行される

**コード例**:
```ts
// Good: サニタイズをポリシーに集約し、HTML シンクへはポリシー経由の値だけを渡す
// Content-Security-Policy: require-trusted-types-for 'script'; trusted-types app-html
import DOMPurify from 'dompurify';

const policy = window.trustedTypes
  ? window.trustedTypes.createPolicy('app-html', {
      createHTML: (input: string) => DOMPurify.sanitize(input),
    })
  : { createHTML: (input: string) => DOMPurify.sanitize(input) };

element.innerHTML = policy.createHTML(userInput) as string;

// Bad: ポリシーを通さずに文字列を直接代入する（強制時は TypeError）
element.innerHTML = userInput;

// Bad: 入力をそのまま返すポリシー（TrustedHTML でもサニタイズされない）
window.trustedTypes?.createPolicy('app-html', { createHTML: (input: string) => input });
```

**アンチパターン**:
- `require-trusted-types-for` だけを設定し、ポリシーの中身（サニタイズ）を実装しない
- Trusted Types の導入をもって `dangerouslySetInnerHTML` の利用基準（Rule #1）を緩める

**出典引用**:
> "In order to enforce that a trusted type must always be passed, you include the require-trusted-types-for directive in your CSP."
> ([Trusted Types API](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API), MDN, セクション "Using a CSP to enforce trusted types") ※2026-10-28に実際にfetch成功

> "Trusted Types自体にサニタイズ機能はありません。"
> ([ReactのHTML表示とDOM-based XSS対策：Trusted TypesとSanitizer API](https://zenn.dev/chot/articles/a383b983ac3ad6), Zenn, セクション "Trusted Types") ※2026-10-28に実際にfetch成功

**出典**:
- [Trusted Types API](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API) (MDN) ※2026-10-28 fetch
- [ReactのHTML表示とDOM-based XSS対策：Trusted TypesとSanitizer API](https://zenn.dev/chot/articles/a383b983ac3ad6) (Zenn、chot Inc. tech blog、補足出典) ※2026-10-28 fetch

**バージョン**: Trusted Types は Baseline 2026（MDN 表記）
**確信度**: 高
**最終更新**: 2026-10-28
