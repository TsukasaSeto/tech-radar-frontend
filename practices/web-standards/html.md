# HTML のベストプラクティス

## ルール

### 1. ページの大きな区切りは、意味のある要素で組む

本文は `<main>`、主なリンク集は `<nav>`、単独で読める記事やカードは `<article>` で書く。当てはまる要素がないときだけ `<div>` を使う。

**根拠**:
- スクリーンリーダーの利用者は、`<main>` や `<nav>` へ直接移動できる
- 見えている `<main>` は、ページに 1 つにする
- `<nav>` が 2 つ以上あるなら、`aria-label` で区別する
- `<section>` は見出しのあるまとまりに使う。見た目の箱が欲しいだけなら `<div>` でよい

**コード例**:
```html
<!-- Good -->
<header>
  <nav aria-label="メイン">
    <ul><li><a href="/products">商品</a></li></ul>
  </nav>
</header>
<main>
  <article>
    <h1>リネンシャツの洗い方</h1>
    <p>30 度以下の水で洗います。</p>
  </article>
</main>
<footer><nav aria-label="フッター"><a href="/terms">利用規約</a></nav></footer>

<!-- Bad: 区切りが伝わらない -->
<div class="header"><div class="nav">…</div></div>
<div class="main">…</div>
```

**出典**:
- [HTML Living Standard: Semantics](https://html.spec.whatwg.org/multipage/semantics.html) (WHATWG)
- [MDN: HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element) (MDN Web Docs)

**バージョン**: HTML Living Standard
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. 入力欄にはラベルと `autocomplete` を付け、選択肢には翻訳されない `value` を書く

すべての入力欄に `<label>` を結び付ける。氏名やメールアドレスなど利用者自身の情報には `autocomplete` を、入力の種類には合う `type` を指定する。

**根拠**:
- `placeholder` は入力すると消えるので、ラベルの代わりにならない
- `autocomplete` があると、ブラウザが保存した値で補える。WCAG 1.3.5 でも求められる
- `autocomplete` には標準の名前だけを書く。`zip` や `city` のような標準にない名前だと、Chrome はその欄の自動入力を止める。属性を書かないより悪い
- 郵便番号は `postal-code`、都道府県は `address-level1`、市区町村は `address-level2`、認証コードは `one-time-code`
- `type` によって、スマートフォンで出るキーボードが変わる。会員番号のように計算しない数字は、`type="number"` ではなく `inputmode="numeric"` を使う
- 電話番号を `pattern="[0-9]{10,11}"` で縛ると、国番号やハイフンが入力できない。受け取ってからサーバーで揃える
- `<option>` の `value` を省くと、表示の文字がそのまま送られる。翻訳や文言の変更で、保存する値まで変わる

**コード例**:
```html
<!-- Good -->
<label for="email">メールアドレス</label>
<input id="email" name="email" type="email" autocomplete="email" required>

<label for="tel">電話番号</label>
<input id="tel" name="tel" type="tel" autocomplete="tel">

<label for="postal">郵便番号</label>
<input id="postal" name="postal" inputmode="numeric" autocomplete="postal-code">

<label for="status">状態</label>
<select id="status" name="status">
  <option value="open">対応中</option>
</select>

<!-- Bad: ラベルがなく、値が表示の文字になる -->
<input name="email" placeholder="メールアドレス">
<select name="status"><option>対応中</option></select>
```

**出典**:
- [web.dev: Create Amazing Forms](https://web.dev/learn/forms/) (web.dev)
- [`<option>`: The HTML Option element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/option) (MDN、`value` を省略したときの値) ※2026-12-28 fetch
- [Labeling Controls](https://www.w3.org/WAI/tutorials/forms/labels/) (W3C WAI) ※2026-12-29 確認
- [autocomplete="zip" turns off autofill in Chrome](https://dev.to/bedirhandev/autocompletezip-turns-off-autofill-in-chrome-nll) (dev.to bedirhandev、書きがちな名前と標準の名前の対応表) ※2027-01-01 確認

**バージョン**: HTML Living Standard
**確信度**: 高
**最終更新**: 2027-01-01

---

### 3. モーダルは `<dialog>` の `showModal()` で開き、名前と閉じ方を決める

確認や入力など、答えるまで後ろを操作させない画面には `<dialog>` を使う。`aria-labelledby` で名前を付け、開くときは `showModal()` を呼ぶ。

**根拠**:
- 後ろの操作の禁止、Esc で閉じる動き、最前面の表示、閉じたあとのフォーカスの復帰をブラウザが行う
- `show()` や `open` 属性で開くと、モーダルにならない。`show()` で開いたまま `showModal()` を呼ぶと例外になる
- 最初のフォーカスは、中の最初の操作できる要素に移る。削除などの取り消せないボタンを最初に置かない
- 呼び出し元の要素が消える場合は、フォーカスの戻り先を自分で決める
- `returnValue` は、値を渡さずに閉じると前の値が残ることがある。再利用する確認画面では、押されたボタンの処理で判断する
- 外側のクリックで閉じるなら `closedby="any"` を使う。入力中の内容が消える画面では付けない

**コード例**:
```tsx
'use client';
import { useEffect, useId, useRef } from 'react';

type Props = { open: boolean; title: string; onConfirm: () => void; onClose: () => void };

// Good: 閉じる操作はすべて close イベントにまとめる
export function DeleteDialog({ open, title, onConfirm, onClose }: Props) {
  const ref = useRef<HTMLDialogElement>(null);
  const titleId = useId();

  useEffect(() => {
    const dialog = ref.current;
    if (!dialog) return;
    if (open && !dialog.open) dialog.showModal();
    if (!open && dialog.open) dialog.close();
  }, [open]);

  return (
    <dialog ref={ref} aria-labelledby={titleId} onClose={onClose}>
      <h2 id={titleId}>{title}</h2>
      <button type="button" onClick={() => ref.current?.close()}>キャンセル</button>
      <button
        type="button"
        onClick={() => {
          onConfirm();
          ref.current?.close();
        }}
      >
        削除する
      </button>
    </dialog>
  );
}

// Bad: 後ろも Tab で操作でき、Esc でも閉じない
// <div role="dialog" className="fixed inset-0 z-50">...</div>
```

**出典**:
- [The dialog element - HTML Living Standard](https://html.spec.whatwg.org/multipage/interactive-elements.html#the-dialog-element) (WHATWG)
- [HTMLDialogElement: showModal() method](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/showModal) (MDN、非モーダルで開いているときの例外) ※2026-12-21に実際にfetch成功
- [`<dialog>`: The Dialog element — closedby](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog) (MDN、`closedby` の 3 値と未指定時の既定) ※2026-12-15 fetch
- [Dialog (Modal) Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) (W3C WAI、名前と最初のフォーカス) ※2026-12-29 確認

**バージョン**: Chrome 37+, Firefox 98+, Safari 15.4+（`closedby` は Chrome 134+ / Firefox 141+ / Safari 27.3+）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. 後ろを操作できる一時的な表示には `popover` を使い、読み上げの意味は別に付ける

メニューや補足の表示など、ページの操作を止めない部品は `popover` で作る。答えが必要な画面は `<dialog>` を使う（#3）。

**根拠**:
- 最前面の表示、Esc と外側のクリックで閉じる動きをブラウザが行う
- `auto`（既定）はほかの `auto` を閉じる。`manual` は自動で閉じないので、閉じるボタンを付ける。`hint` は開いているメニューを閉じずに重ねられる
- `popover` は開閉だけの機能で、メニューや通知としての意味は付かない。保存の結果などは `role="status"` で知らせ、大事な内容を数秒で消さない（[`accessibility.md`](./accessibility.md) #4）
- `interestfor` を付けると、ホバーやフォーカスで `popover` を開ける。対応は Chrome だけなので、リンク先でも同じ内容を読めるようにする
- ホバーで出す内容は、Esc で閉じられ、マウスを中へ移しても消えないようにする（WCAG 1.4.13）

**コード例**:
```html
<!-- Good: JavaScript なしで開閉できる -->
<button type="button" popovertarget="account-links">アカウント</button>
<div id="account-links" popover>
  <a href="/profile">プロフィール</a>
  <a href="/settings">設定</a>
</div>

<!-- Good: 未対応のブラウザでは、ふつうのリンクとして動く -->
<a href="/users/alice" interestfor="alice-card">Alice</a>
<div id="alice-card" popover="hint">フロントエンド担当</div>

<!-- Bad: マウスでしか開けず、Esc でも閉じない -->
<a href="/users/alice" onmouseenter="showCard()" onmouseleave="hideCard()">Alice</a>
```

表示する位置は [`css.md`](./css.md) #7 を参照。

**出典**:
- [popover](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/popover) (MDN、`auto`・`manual`・`hint` の違い) ※2026-12-29 確認
- [Using interest invokers - MDN](https://developer.mozilla.org/en-US/docs/Web/API/Popover_API/Using_interest_invokers) (MDN、起点要素・`popover="hint"`・`interest-delay`・Esc・機能検出・非対応ブラウザでの漸進的拡張) ※2026-12-07 fetch
- [Content on Hover or Focus](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html) (W3C WAI、WCAG 1.4.13) ※2026-12-29 確認

**バージョン**: Chrome 114+, Firefox 125+, Safari 17+（`popover="hint"` は Chrome 151+ / Firefox 153+ / Safari 27.3+、`interestfor` は Chrome 142+ のみ）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. 見出しの番号は、大きさではなく内容の階層で選ぶ

ページの題名を `h1`、その下を `h2`、さらに下を `h3` にする。文字の大きさは CSS で変える。

**根拠**:
- スクリーンリーダーの利用者は、見出しを一覧して移動する。番号が飛ぶと、間の内容を見落としたように感じる
- `h1` は 1 ページに 1 つにすると、題名が分かりやすい。複数あるだけで WCAG 違反になるわけではない
- `<section>` で囲んでも、見出しの階層は自動では変わらない
- 置き場所で階層が変わる部品は、番号を props で受け取る。階層をずらす `headingoffset` は Chrome の安定版で使えないので、頼らない

**コード例**:
```tsx
// Good: 階層は使う側が決め、大きさはクラスで決める
type Props = { level: 2 | 3 | 4; title: string };

export function CardTitle({ level, title }: Props) {
  const Heading = `h${level}` as const;
  return <Heading className="text-lg font-bold">{title}</Heading>;
}

// Bad: 小さく見せたいので h4 を選ぶ。h1 の次が h4 になる
<h1>注文の一覧</h1>
<h4>今月の注文</h4>
```

**出典**:
- [Headings](https://www.w3.org/WAI/tutorials/page-structure/headings/) (W3C WAI、階層と番号の飛び) ※2026-12-29 確認
- [headingoffset HTML global attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/headingoffset) (MDN、計算上の見出しレベル・`headingreset`・未対応ブラウザでの扱い) ※2026-12-21に実際にfetch成功

**バージョン**: HTML Living Standard（`headingoffset` は Firefox 162+ / Safari 27.3+）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 6. 入力の検証は HTML の属性から始め、エラー文を入力欄に結び付ける

必須や形式は `required`、`type="email"`、`maxlength` などで指定する。エラー文は `aria-describedby` で入力欄に結び付け、`aria-invalid` で誤りを示す。

**根拠**:
- 属性による検証は、JavaScript の読み込み前でも働く。ただし利用者が外せるので、サーバーでも必ず検証する
- 文を表示しただけでは、どの入力欄のエラーかが読み上げで伝わらない
- 「未入力」と「形式の誤り」は別の文にし、直し方を書く
- 見た目だけを変えるなら `:user-invalid` を使う。`:invalid` は、操作する前の必須欄にも当たる
- `setCustomValidity()` で付けたエラーは、空文字を渡して消すまで送信を止め続ける
- `pattern` は `type="number"` では働かない

**コード例**:
```tsx
'use client';
import { useId, useState } from 'react';

function messageFor({ validity }: HTMLInputElement) {
  if (validity.valueMissing) return 'メールアドレスを入力してください';
  if (validity.typeMismatch) return 'name@example.com の形で入力してください';
  return '';
}

// Good: 検証は属性に任せ、文と状態を入力欄に結び付ける
export function EmailField() {
  const [error, setError] = useState('');
  const id = useId();

  return (
    <div>
      <label htmlFor={id}>メールアドレス</label>
      <input
        id={id}
        name="email"
        type="email"
        autoComplete="email"
        required
        aria-invalid={error ? true : undefined}
        aria-describedby={error ? `${id}-error` : undefined}
        onBlur={(e) => setError(messageFor(e.currentTarget))}
        onInvalid={(e) => setError(messageFor(e.currentTarget))}
        onChange={(e) => error && setError(messageFor(e.currentTarget))}
      />
      {error && <p id={`${id}-error`}>{error}</p>}
    </div>
  );
}

// Bad: どの入力欄のエラーか伝わらず、JavaScript が動かないと何も検証されない
// <input type="text" onBlur={validateEmail} /><p className="text-red-600">エラー</p>
```

**出典**:
- [MDN: Client-side form validation](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation) (MDN Web Docs)
- [MDN: :user-invalid](https://developer.mozilla.org/en-US/docs/Web/CSS/:user-invalid) (MDN Web Docs)
- [User Notifications](https://www.w3.org/WAI/tutorials/forms/notifications/) (W3C WAI、エラー文の結び付け) ※2026-12-29 確認
- [<input type="number">](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/number) (MDN、`pattern` に対応しないこと) ※2026-12-29 確認

**バージョン**: HTML Living Standard
**確信度**: 高
**最終更新**: 2026-12-29

---

### 7. ページの言語を `<html lang>` で示し、別の言語の文には個別に `lang` を付ける

日本語のページには `<html lang="ja">` を書く。引用など、途中で別の言語になる文にはその要素に `lang` を付ける。

**根拠**:
- スクリーンリーダーは `lang` で読み方を選ぶ。日本語のページが `en` だと、正しく読まれない
- ブラウザの翻訳や、日本語の改行（[`css.md`](./css.md) #19）、字形の選択にも使われる
- 固有名詞や、日本語の文に定着した技術用語には付けなくてよい
- Google は、ページの言語の判定に `lang` を使わない。検索の対策としては書かない

**コード例**:
```html
<!-- Good -->
<html lang="ja">
  <p>公式ドキュメントには次のように書かれている。</p>
  <blockquote lang="en">
    <p>No ARIA is better than bad ARIA.</p>
  </blockquote>
</html>

<!-- Bad: 日本語のページに、ひな形の en が残っている -->
<html lang="en">
  <p>お問い合わせ</p>
</html>
```

右から左に書く言語の `dir` は [`i18n/rtl.md`](../i18n/rtl.md) #2 を参照。

**出典**:
- [WCAG 2.1 SC 3.1.1: Language of Page](https://www.w3.org/TR/WCAG21/#language-of-page) (W3C WCAG)
- [Language of Parts](https://www.w3.org/WAI/WCAG22/Understanding/language-of-parts.html) (W3C WAI、付けなくてよい例外) ※2026-12-29 確認
- [Localized versions](https://developers.google.com/search/docs/specialty/international/localized-versions) (Google 検索セントラル、`lang` を使わないこと) ※2026-12-29 確認

**バージョン**: HTML Living Standard / WCAG 2.1
**確信度**: 高
**最終更新**: 2026-12-29

---

### 8. `preload` と `preconnect` は、計測で遅れが分かったものだけに使う

ブラウザが見つけるのが遅い大事なファイルには `preload`、接続に時間がかかる大事な外部の配信元には `preconnect` を使う。

**根拠**:
- 増やすほど、ほかの大事な通信と取り合いになる。使わない接続やファイルも無駄になる
- 名前解決だけを先に済ませたいなら、負担の軽い `dns-prefetch` を使う
- 実際の取得と条件が違うと、2 回取得される。フォントには、同じサイトから取る場合も `crossorigin` を付ける
- レスポンシブ画像を先読みするなら、`imagesrcset` と `imagesizes` を `<img>` と揃える
- `next/font` は必要なフォントを自動で先読みする。手で足さない

**コード例**:
```html
<!-- Good: CSS の中で指定され、見つかるのが遅いフォント -->
<link rel="preload" as="font" type="font/woff2" href="/fonts/heading.woff2" crossorigin>
<!-- Good: 最初の表示で使う画像の配信元 -->
<link rel="preconnect" href="https://images.example.com">

<!-- Bad: 計測せずに並べる。crossorigin がないフォントは 2 回取得される -->
<link rel="preload" as="image" href="/photo-1.jpg">
<link rel="preload" as="image" href="/photo-2.jpg">
<link rel="preload" as="font" type="font/woff2" href="/fonts/heading.woff2">
```

最初に見える大きな画像は [`performance/core-web-vitals.md`](../performance/core-web-vitals.md) #1、フォントの表示は [`performance/font-loading.md`](../performance/font-loading.md) を参照。

**出典**:
- [Assist the browser with resource hints](https://web.dev/learn/performance/resource-hints) (web.dev、使い分けと `crossorigin`) ※2026-12-29 確認
- [MDN: rel="preload"](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel/preload) (MDN Web Docs)

**バージョン**: すべてのモダンブラウザ
**確信度**: 高
**最終更新**: 2026-12-29

---

### 9. 画面の外の画像だけを `loading="lazy"` にする

開いた直後に見えない画像には `loading="lazy"` と、`width`・`height` を付ける。最初から見える画像には付けない。

**根拠**:
- 最初の画面の画像を遅らせると、配置が決まるまで取得が始まらず、表示が遅くなる
- `width` と `height` がないと、読み込まれたときに下の内容がずれる
- 一覧では、1 行目など最初に見える件数だけを通常の読み込みにする。件数は、主な画面幅で確かめる
- `next/image` は、何も書かなければ遅延読み込みになる。最初に見える画像には `loading="eager"` を付ける
- どの画像が LCP になるかは、大きさや位置で決めつけず計測する。優先度の上げ方は [`performance/core-web-vitals.md`](../performance/core-web-vitals.md) #1 を参照

**コード例**:
```tsx
// Good: 最初の行だけ通常どおり読み込む
{products.map((product, index) => (
  <img
    key={product.id}
    src={product.image}
    alt={product.name}
    width={400}
    height={300}
    loading={index < firstRowCount ? 'eager' : 'lazy'}
  />
))}

// Bad: 最初に見える画像まで遅らせ、領域も確保しない
<img src="/hero.webp" alt="夏の新作" loading="lazy" />
```

**出典**:
- [web.dev: Browser-level image lazy-loading](https://web.dev/articles/browser-level-image-lazy-loading) (web.dev)
- [Next.js Docs: Image Component](https://nextjs.org/docs/app/api-reference/components/image) (Next.js 公式、v16 での `priority` 非推奨と `preload` / `loading` / `fetchPriority` の使い分け、`loading` の既定値) ※2026-10-25 確認

**バージョン**: Chrome 77+, Firefox 75+, Safari 15.4+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 10. 折りたたむ本文は `<details>` で作り、検索や JavaScript の失敗時にも読めるようにする

「続きを読む」や FAQ には、まず `<details>` を使う。自作する場合は、はじめは本文を見せておき、準備ができてから `hidden="until-found"` で隠す。

**根拠**:
- `<details>` は、JavaScript がなくても開ける。キーボードの操作と、開閉の状態の読み上げも付く
- `display: none` や `hidden` で隠した本文は、ページ内検索で見つからない
- `hidden="until-found"` は、検索で見つかると `beforematch` を発火して開く。ボタンの `aria-expanded` もここで合わせる
- HTML の時点で隠すと、JavaScript が動かないときに開けない
- Safari は検索への対応が一部だけ。見つかる、開く、その場所まで動く、をそれぞれ確かめる
- 同じ `name` を付けた `<details>` は、開けるのが 1 つまでになる。すべて閉じることもできる。見比べたい FAQ では付けない

**コード例**:
```html
<!-- Good -->
<details>
  <summary>返品できますか？</summary>
  <p>購入から 30 日以内なら返品できます。</p>
</details>

<!-- Bad: JavaScript が動かないと開けず、検索でも見つからない -->
<button type="button" id="toggle">返品できますか？</button>
<div id="answer" hidden>購入から 30 日以内なら返品できます。</div>
```

```html
<!-- Good: 自作する場合。HTML では本文を見せておく -->
<h3><button type="button" id="toggle" aria-controls="answer" aria-expanded="true">返品できますか？</button></h3>
<div id="answer">購入から 30 日以内なら返品できます。</div>
<script type="module">
  const button = document.querySelector('#toggle');
  const panel = document.querySelector('#answer');
  const setOpen = (open) => {
    button.setAttribute('aria-expanded', String(open));
    if (open) panel.removeAttribute('hidden');
    else panel.setAttribute('hidden', 'until-found');
  };
  button.addEventListener('click', () => setOpen(panel.hasAttribute('hidden')));
  panel.addEventListener('beforematch', () => setOpen(true));
  setOpen(false); // 準備ができてから折りたたむ
</script>
```

**出典**:
- [<details>](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details) (MDN、`name` による排他) ※2026-12-29 確認
- [hidden - HTML | MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/hidden) (MDN、`until-found` の状態・一致時の `beforematch` → 属性削除 → スクロール・`display` 値による無効化) ※2026-12-05 fetch
- [Element: beforematch event - MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/beforematch_event) (MDN、Baseline 2025・未対応ブラウザでは通常の `hidden` として隠れる) ※2026-12-05 fetch
- [global_attributes.json](https://github.com/mdn/browser-compat-data/blob/main/html/global_attributes.json) (MDN BCD、`until-found` の対応の差) ※2026-12-29 確認

**バージョン**: `<details name>` は Chrome 120+ / Firefox 130+ / Safari 17.2+、`until-found` は Chrome 102+ / Firefox 148+ / Safari 26.2+（一部のみ）
**確信度**: 高
**最終更新**: 2026-12-29

---
