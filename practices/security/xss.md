# XSS 対策のベストプラクティス

> `nosniff` などの静的なヘッダーは [`nextjs/security-headers.md`](../nextjs/security-headers.md) #1、CSP は [`csp.md`](./csp.md) を参照。

## ルール

### 1. HTML を直接埋め込まず、必要なときだけ DOMPurify を通した値を渡す

React は `{value}` を文字として表示するが、`dangerouslySetInnerHTML` と、ref 経由の `innerHTML` は守らない。まず、テキストや構造化したデータで表示できないかを考える。

**根拠**:
- 危険なのは `<script>` だけではない。`<img onerror>` などの属性でもスクリプトが動く。正規表現での除去は抜けられる
- LLM の出力、CMS の本文、リッチエディターの出力も、信頼できない入力として扱う
- Markdown を HTML に変換するライブラリは、サニタイズをするとは限らない。変換した後の HTML に DOMPurify をかける
- サニタイズは表示の直前に行う。保存する前だけだと、後の加工や古いデータで抜ける
- サーバーで使うときは jsdom と組み合わせる。DOMPurify は、happy-dom との組み合わせは安全ではないとしている
- `id` や `name` を許可するなら、`SANITIZE_NAMED_PROPS: true` で、スクリプトの変数を上書きされるのを防ぐ

**コード例**:
```tsx
import DOMPurify from 'isomorphic-dompurify'; // サーバーでは jsdom を使う

// Good: 必要なタグと属性だけを残す
export function ArticleBody({ html }: { html: string }) {
  const clean = DOMPurify.sanitize(html, {
    ALLOWED_TAGS: ['p', 'a', 'strong', 'em', 'ul', 'ol', 'li', 'h2', 'h3', 'blockquote', 'code', 'pre'],
    ALLOWED_ATTR: ['href', 'title'],
  });
  return <div dangerouslySetInnerHTML={{ __html: clean }} />;
}

// Bad: 届いた HTML をそのまま渡す
// <div dangerouslySetInnerHTML={{ __html: html }} />
```

**出典**:
- [React Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/React_Security_Cheat_Sheet.html) (OWASP、`innerHTML` と `SANITIZE_NAMED_PROPS`) ※2026-12-29 確認
- [DOMPurify](https://github.com/cure53/DOMPurify#readme) (DOMPurify公式、サーバーで使う DOM の注意) ※2026-12-29 確認

**バージョン**: DOMPurify 3+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. 外から来た URL は、使い道ごとに許可する範囲を決めて検証する

React 19 は `href` や `src` の `javascript:` を止めるが、行き先が正しいかまでは見ない。同じ「安全な URL」でも、使い道によって条件が違う。

| 使い道 | 確かめること |
|---|---|
| 外部へのリンク | スキームが `https:` など許可したものか |
| 「戻る」やログイン後の移動先 | 自分のサイトの中か |
| 画像 | スキームとホスト（[`performance/image-optimization.md`](../performance/image-optimization.md) #3） |
| サーバーから取得する先（SSRF） | 許可したホストの一覧。URL は自分で組み立てる |

**根拠**:
- `//evil.example` や `/\evil.example` は `/` で始まるが、別のサイトへ移動する。文字列の前方一致ではなく、`URL` で解釈したオリジンを比べる。`/.//evil.example` はオリジンの検査を通るが、パスだけを取り出すと `//evil.example` になるので、完全な URL のまま使う
- SVG は、`<img>` で表示する限りスクリプトは動かない。URL を直接開く、`<iframe>` や `<object>` で読む、HTML に埋め込む場合は動きうる
- 利用者がアップロードしたファイルは、アプリとは別のオリジンから、中身に合った `Content-Type` と `nosniff` を付けて配る。HTML や SVG を開かせる必要がなければ `Content-Disposition: attachment` にする
- サーバーから取得する場合、スキームやユーザー名の検査だけでは、内部のアドレスへの接続を防げない。解決後の IP アドレスとリダイレクト先まで確かめる必要があり、通信の出口での制限と組み合わせる

**コード例**:
```ts
// Good: 外部リンク。スキームだけを許可する
export function externalHref(value: string): string | undefined {
  const url = URL.parse(value);
  return url && ['https:', 'http:', 'mailto:'].includes(url.protocol) ? url.href : undefined;
}

// Good: サイト内の移動先。オリジンを比べ、解釈した後の完全な URL を返す
export function internalUrl(value: string, origin: string): string {
  const url = URL.parse(value, origin);
  return url?.origin === origin ? url.href : origin;
}

// Bad: //evil.example を通してしまう
// if (next.startsWith('/')) redirect(next);
```

**出典**:
- [React Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/React_Security_Cheat_Sheet.html) (OWASP、React 19 の動作と URL の検証) ※2026-12-29 確認
- [SVG as an image](https://developer.mozilla.org/en-US/docs/Web/SVG/Guides/SVG_as_an_image) (MDN、画像として読む SVG の制限) ※2026-12-29 確認
- [Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) (OWASP) ※2026-12-29 確認

**バージョン**: 全モダンブラウザ（`URL.parse()` は Node.js 22.1+。無ければ `new URL()` を `try` で囲む）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. `<script>` に JSON を埋め込むときは、`<` を `\u003c` に置き換える

`JSON.stringify` は、`</script>` をそのまま出力する。CMS の説明文などに含まれると、そこでタグが閉じ、続きが HTML として解釈される。JSON-LD も同じ。

**根拠**:
- `<` を `\u003c` にしても、JSON としての意味は変わらない
- Client Component に値を渡すだけなら、props を使う。Next.js が安全な形にする
- 値を JavaScript のコードに文字列でつなげると、`'; alert(1); //` のような値でコードになる。引用符で囲んでも防げない
- JSON-LD は実行するコードではないので、`next/script` ではなく、普通の `<script>` を Server Component で出力する

**コード例**:
```tsx
// Good
export function JsonLd({ data }: { data: Record<string, unknown> }) {
  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(data).replace(/</g, '\\u003c') }}
    />
  );
}

// Bad: </script> を含む値で、タグを抜けられる
// dangerouslySetInnerHTML={{ __html: JSON.stringify(data) }}
```

**出典**:
- [JSON-LD](https://nextjs.org/docs/app/guides/json-ld) (Next.js公式、`<` の置き換え) ※2026-12-29 確認

**バージョン**: Next.js 13+（考え方は共通）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. 信頼できない値は出力する場所に合わせて扱い、JSX のテキストには手動のエスケープを重ねない

JSX のテキストと普通の属性は、React がエスケープする。自分でもエスケープすると、`&amp;` のような文字が画面に出る。

| 出力する場所 | 扱い方 |
|---|---|
| JSX のテキスト、`title` や `alt` | そのまま渡す |
| `href`、`src`、`formAction` | URL を検証する（#2） |
| URL のクエリの値 | `URLSearchParams` で組み立てる |
| `style` | プロパティ名を固定し、値は許可した中から選ぶ |
| `onclick="..."` などの属性、`<style>` の中身 | 入れない |
| React の外で作る HTML（メールなど） | 自動でエスケープするテンプレートを使う |

**根拠**:
- イベント属性の値は、HTML として復号された後に JavaScript として実行される。HTML のエスケープでは守れない
- `style` に `url(...)` を入れられると、外部への通信が起きる
- 自作のエスケープ関数は、順序や文字の漏れを起こしやすい。React のメール用ライブラリや、テンプレートエンジンに任せる

**コード例**:
```tsx
const ALIGN = { left: 'left', center: 'center', right: 'right' } as const;

export function SearchHeading({ q, align }: { q: string; align: string }) {
  const params = new URLSearchParams({ q, page: '2' });
  return (
    <>
      {/* Good: テキストはそのまま、style は許可した値から選ぶ */}
      <h1 style={{ textAlign: Object.hasOwn(ALIGN, align) ? ALIGN[align as keyof typeof ALIGN] : 'left' }}>
        「{q}」の検索結果
      </h1>
      <a href={`/search?${params}`}>次のページ</a>
    </>
  );
}

// Bad: 任意の CSS の値を渡す
// <div style={{ background: `url(${q})` }} />
```

**出典**:
- [Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) (OWASP、出力する場所ごとの対策) ※2026-12-29 確認

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. 信頼できないオブジェクトを JSX に展開せず、渡す props を書き並べる

`<Card {...data} />` のように API の応答や利用者の入力を展開すると、`dangerouslySetInnerHTML`、`href`、`formAction` など、想定していない props を差し込まれる。

**根拠**:
- 受け取ったコンポーネントが残りの props をそのまま DOM 要素に渡していると、離れた場所で効いてしまう
- 項目が動的に決まるときは、許可する名前の一覧で絞る。禁止する名前の一覧は、知らない名前を通す
- 名前だけでなく値も確かめる。`<input>` の `type` に `image` を許すと、`src` と `formAction` が効くようになる

**コード例**:
```tsx
// Good: 使う項目だけを渡す
export function ProductCard({ product }: { product: { name: string; description: string } }) {
  return <Card title={product.name} description={product.description} />;
}

// Bad: 応答に含まれる項目を、すべて渡す
// <Card {...product} />
```

**出典**:
- [React Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/React_Security_Cheat_Sheet.md) (OWASP CheatSheetSeries、2026-11-24 公開コミット #3039。allow list と block list の違い・`type` の制限) ※2026-11-25 fetch

**バージョン**: React 全バージョン
**確信度**: 高
**最終更新**: 2026-12-29

---

### 6. Trusted Types を CSP で強制し、サニタイズを通していない HTML の代入をブラウザに止めさせる

`innerHTML` などに文字列を直接渡すとエラーになり、サニタイズの呼び忘れに気づける。DOMPurify は `TrustedHTML` を直接返せるので、自分でポリシーを書かずに済む。

**根拠**:
- Trusted Types は、ポリシーを通ったことを確かめるだけで、無害化はしない。入力をそのまま返すポリシーを書くと意味がない
- DOMPurify は、内部で `dompurify` という名前のポリシーを使う。CSP の `trusted-types` で許可する。許可しない場合や `TRUSTED_TYPES_POLICY: null` を渡した場合、強制した環境では、内部の解析まで止まって結果が空になった（DOMPurify 3.5.2 と Chrome で確認）
- フレームワークや外部のスクリプトも対象になる。`Report-Only` で違反を洗い出し、必要なポリシー名を許可してから強制する（`csp.md` #2）
- `default` という名前のポリシーを作ると、文字列の代入もそこを通る。移行の途中だけに使う

**コード例**:
```ts
// Content-Security-Policy: require-trusted-types-for 'script'; trusted-types dompurify
import DOMPurify from 'dompurify';

// Good: TrustedHTML を受け取って代入する。対応していないブラウザでは、無害化した文字列が返る
export function setHtml(element: Element, html: string) {
  element.innerHTML = DOMPurify.sanitize(html, { RETURN_TRUSTED_TYPE: true }) as unknown as string;
}

// Bad: 何もしないポリシーで、違反だけを消す
// trustedTypes.createPolicy('app-html', { createHTML: (html) => html });
```

**出典**:
- [Trusted Types API](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API) (MDN) ※2026-12-29 確認
- [What about DOMPurify and Trusted Types?](https://github.com/cure53/DOMPurify#what-about-dompurify-and-trusted-types) (DOMPurify公式、内部のポリシーと `RETURN_TRUSTED_TYPE`) ※2026-12-29 確認

**バージョン**: Trusted Types に対応したブラウザ（Baseline 2026）、DOMPurify 3+
**確信度**: 高
**最終更新**: 2026-12-29

---
