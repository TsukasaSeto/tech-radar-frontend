# CSS のベストプラクティス

## ルール

### 1. 色は用途ごとの変数にし、背景色と文字色を組で切り替える

色は `--color-surface` のような用途の名前で定義する。テーマを切り替えるときは、背景と文字の色を必ず組で上書きする。

**根拠**:
- 片方だけを上書きすると、明るいテーマの文字色が暗い背景に残る
- 「手前の面ほど明るい」のような関係は、暗いテーマで逆になることがある。テーマごとに組を決め、コントラスト比を確かめる
- チェックボックスやラジオボタンの色だけを変えたいなら、作り直さずに `accent-color` を使う。キーボード操作や読み上げがそのまま残る
- `color-scheme: light` だけでは、暗い表示を求める利用者に対して、ブラウザがページの色を変えることがある（Safari の Adaptive Dark Mode など）。暗い配色を用意したうえで利用者が明るいほうを選んだときは、`light only` にして止める
- 標準の部品と自作の部品は、同じ変数で色を揃える。システムカラーの `AccentColor` は、`accent-color` に従わないブラウザがある

**コード例**:
```css
/* Good: 面と、その上の文字を組にする */
:root {
  color-scheme: light only;
  --color-surface: #ffffff;
  --color-on-surface: #111827;
  --color-accent: #1d4ed8;
  --color-on-accent: #ffffff;
  accent-color: var(--color-accent);
}
[data-theme="dark"] {
  color-scheme: dark;
  --color-surface: #111827;
  --color-on-surface: #f9fafb;
  --color-accent: #93c5fd;
  --color-on-accent: #111827;
}
.button {
  background-color: var(--color-accent);
  color: var(--color-on-accent);
}

/* Bad: 背景だけを変える。暗い背景に暗い文字が残る */
[data-theme="dark"] {
  --color-surface: #111827;
}
```

**出典**:
- [MDN: CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) (MDN Web Docs)
- [ダークモード対応で同じ穴を2回踏んだ——ライトで決めた「明暗の関係」は逆転する](https://zenn.dev/matsutake_prgrm/articles/dark-mode-contrast-inversion) (Zenn、色の関係を列挙ではなく相対関係としてトークン化する設計指針) ※2026-08-15に実際にfetch成功
- [accent-color](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/accent-color) (MDN、対象の部品) ※2026-12-29 確認
- [CSS Color Adjustment Module Level 1](https://github.com/w3c/csswg-drafts/blob/main/css-color-adjust-1/Overview.bs) (W3C CSSWG、`only` が配色の上書きを禁じること) ※2027-01-02 確認

**バージョン**: CSS Custom Properties（`color-scheme` の `only` は Chrome 98+、Firefox 96+、Safari 13+）
**確信度**: 高
**最終更新**: 2027-01-02

---

### 2. 置き場所で見た目が変わる部品は、画面幅ではなくコンテナの幅で切り替える

カードのように、本文にもサイドバーにも置く部品は `@container` で切り替える。ページ全体の配置は、これまでどおりメディアクエリで決める。

**根拠**:
- メディアクエリは画面の幅しか見ない。広い画面の狭いサイドバーでは、切り替えがずれる
- 問い合わせの対象は、`container-type` を付けた祖先。その要素自身の見た目は変えられないので、外側に 1 つ箱を置く
- 狭い場合の見た目を基本にし、広い場合だけ上書きする。`max-width: 400px` と `min-width: 401px` で分けると、400.5px がどちらにも当たらない。メディアクエリも同じで、表示の拡大などで幅は小数になる。上下に分けるなら `(width < 768px)` と `(width >= 768px)` を組にする
- 幅に合わせて少しずつ変えるなら `cqi` と `clamp()` を使う。段階的に変えるなら `@container` を使う
- 長さどうしの割り算（`100cqi / 480px`）は単位のない数値になり、角度や拡大率の計算に使える。新しい機能なので、`@supports (opacity: calc(1px / 1px))` で分ける

**コード例**:
```css
/* Good: 縦並びを基本にし、置き場所が広いときだけ横に並べる */
.card-container {
  container: card / inline-size;
}
.card {
  display: flex;
  flex-direction: column;
}
.card-title {
  font-size: clamp(1rem, 0.75rem + 2cqi, 1.5rem);
}
@container card (width >= 400px) {
  .card {
    flex-direction: row;
  }
}

/* Bad: 画面が広ければ、狭いサイドバーの中でも横に並ぶ */
@media (width >= 768px) {
  .card {
    flex-direction: row;
  }
}
```

**出典**:
- [CSS container queries - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries) (MDN Web Docs / 2023)
- [Container queries observe the component, not the viewport](https://dev.to/leobaniak/container-queries-observe-the-component-not-the-viewport-3chn) (dev.to、Container Query Units によるフルードタイポグラフィと実採用率ギャップの指摘) ※2026-09-19 fetch
- [Using CSS typed arithmetic - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Values_and_units/Using_typed_arithmetic) (MDN、割り算の規則と型の変換) ※2026-12-23に実際にfetch成功
- [Media Queries Level 4](https://github.com/w3c/csswg-drafts/blob/main/mediaqueries-4/Overview.bs) (W3C CSSWG、小数の幅で `min-` と `max-` の間にすき間ができる説明) ※2027-01-02 確認

**バージョン**: Chrome 105+, Firefox 110+, Safari 16+（同じ型の割り算は Chrome 140+ / Firefox 158+ / Safari 26+）
**確信度**: 高
**最終更新**: 2027-01-02

---

### 3. CSS のネストでは `&` の有無で対象が変わる

その要素自身の状態は `&:hover` のように `&` を付けて書く。付けないと、子孫が対象になる。

**根拠**:
- `.card { :hover {} }` は `.card :hover` と同じで、ホバーした子孫に当たる。`.card { &:hover {} }` は `.card` 自身に当たる
- クラスや属性の条件も同じ。`&.is-active` は自身、`.is-active` は子孫
- Sass の `&__title` のような文字列の連結はできない。クラス名をそのまま書く
- 深く重ねると、詳細度が上がって上書きしにくくなる。2 段程度にとどめる

**コード例**:
```css
/* Good */
.card {
  padding: 1rem;

  &:hover {
    border-color: var(--color-accent);
  }
  .card__title {
    font-weight: 700;
  }
  @media (width >= 768px) {
    padding: 1.5rem;
  }
}

/* Bad */
.card {
  :hover { /* .card ではなく、中の要素に当たる */
    border-color: var(--color-accent);
  }
  &__title { /* .card__title にはならない */
    font-weight: 700;
  }
}
```

**出典**:
- [& nesting selector](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/Nesting_selector) (MDN、`&` を省いたときの意味) ※2026-12-29 確認
- [CSS Nesting - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting) (MDN Web Docs)

**バージョン**: Chrome 120+, Firefox 117+, Safari 17.2+（Chrome 112〜119 は、要素名で始まるネストに `&` が必要）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. 中の状態に合わせた見た目は `:has()` で付け、操作の可否は HTML で決める

チェックされた項目の枠など、子の状態を親の見た目に映すだけなら `:has()` を使う。送信できるかどうかは、フォームの検証や `disabled` で決める。

**根拠**:
- 見た目のためだけの状態を JavaScript で持たずに済む
- 薄く見せても、`pointer-events: none` にしても、キーボードでは操作できる。無効に見せるだけの指定をしない
- `:invalid` は、何も入力していない必須欄にも最初から当たる。操作のあとに示すなら `:user-invalid` を使う

**コード例**:
```css
/* Good: 選ばれた項目の枠を変える */
.option:has(input:checked) {
  border-color: var(--color-accent);
}
/* Good: 誤りのある入力欄の見出しを目立たせる */
.field:has(input:user-invalid) label {
  color: var(--color-error);
}

/* Bad: 無効に見えるだけで、Enter キーなどで送信できる */
form:has(:invalid) button {
  opacity: 0.5;
  pointer-events: none;
}
```

**出典**:
- [:has() CSS pseudo-class - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/:has) (MDN Web Docs)
- [:user-invalid](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:user-invalid) (MDN) ※2026-12-29 確認

**バージョン**: Chrome 105+, Firefox 121+, Safari 15.4+（`:user-invalid` は Chrome 119+ / Firefox 88+ / Safari 16.5+）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. `@layer` でCSSカスケードの優先順位を明示的に管理する

`@layer` でスタイルをレイヤーに分割し、CSSの詳細度（specificity）や `!important` に頼らずに
スタイルの適用優先順位をコードで明示する。

**根拠**:
- CSS 詳細度の衝突は大規模プロジェクトで管理困難になり `!important` の連鎖を招く
- `@layer` はレイヤーの宣言順序で優先順位が決まるため、詳細度ハックが不要になる
- Tailwind CSS v4 は内部的にカスケードレイヤーを使用しており、サードパーティCSSとの競合を防ぐ構造が標準化された
- 通常の宣言では、`@layer` 外に書かれたスタイルがすべてのレイヤーより優先されるため、緊急の上書きもシンプルに書ける
- `!important` を付けた宣言では順序が逆転する。レイヤー内の `!important` はレイヤー外の `!important` に勝ち、レイヤー同士では先に宣言したレイヤーの `!important` ほど強い。サードパーティ CSS の `!important` は、レイヤーに入れると自前の `!important` より強くなる点に注意する
- サードパーティ CSS は `@import url(...) layer(vendor);` でレイヤーに読み込む。`@import` は `@charset` と `@layer` の宣言文以外のすべてのルールより前に書く必要があり、`@layer vendor { ... }` のブロック内に書いた `@import` は無効として無視される

**コード例**:
```css
/* レイヤーの優先順位を最初に宣言（先に宣言したレイヤーほど優先度が低い）。
   vendor を先頭に置き、サードパーティ CSS を自前のスタイルに負けさせる */
@layer vendor, base, components, utilities;

/* サードパーティ CSS を vendor レイヤーに読み込む。
   @import は @layer 宣言文の直後、ほかのルールより前のトップレベルに書く */
@import url('vendor-library.css') layer(vendor);

/* base レイヤー: リセット・デフォルトスタイル */
@layer base {
  *, *::before, *::after {
    box-sizing: border-box;
  }
  body {
    font-family: var(--font-sans);
    color: var(--color-text);
  }
}

/* components レイヤー: UIコンポーネント */
@layer components {
  .btn {
    padding: 0.5rem 1rem;
    border-radius: 0.375rem;
    background-color: var(--color-primary);
    color: white;
  }
}

/* utilities レイヤー: ユーティリティクラス（最も優先度が高いレイヤー） */
@layer utilities {
  .hidden { display: none; }
  .sr-only { /* スクリーンリーダーのみ表示 */ }
}

/* レイヤー外は全レイヤーより優先（通常の宣言の場合。例外的な上書きに使用） */
.critical-override {
  color: red;
}
```

```css
/* Bad: @import はブロック内に書けないので無視され、vendor CSS は読み込まれない。
   また先頭の宣言に vendor がないため、このブロックで初めて作られる vendor は
   最後尾（最優先）のレイヤーになり、「自前スタイルに負けさせる」意図と逆になる */
@layer base, components, utilities;

@layer vendor {
  @import url('vendor-library.css');
}
```

**出典**:
- [最近のCSS、全然追えてなかった。ここ1、2年で使えるようになった機能10選](https://zenn.dev/seekseek/articles/css-new-features-catch-up-2026) (Zenn seekseek / 2026) ※2026-05-06に実際にfetch成功
- [MDN: @layer](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer) (MDN Web Docs、宣言順による優先度・レイヤー外の宣言・`!important` での逆転) ※2026-10-25 確認
- [MDN: @import](https://developer.mozilla.org/en-US/docs/Web/CSS/@import) (MDN Web Docs、`@import` を置ける位置と `layer()` 構文) ※2026-10-25 確認

**バージョン**: Chrome 99+, Firefox 97+, Safari 15.4+（`@layer` と `@import ... layer()` の両方。Widely Available）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 6. 動かすのは `transform` と `opacity` にし、`will-change` は必要な要素だけに付ける

位置や大きさの演出は `transform`、出し入れは `opacity` で書く。`width` や `top` を動かすと、毎回の配置の計算が増える。

**根拠**:
- `transform` と `opacity` は、周りの配置を計算し直さずに動かせることが多い
- `opacity: 0` は見えないだけで、クリックもフォーカスもできる。閉じた部品は `hidden` や `<dialog>` で操作できない状態にする（開閉の動きは #16）
- `transform`・`filter` を指定した要素や、`will-change` にそれらを指定した要素は、中にある `position: fixed` の基準になる。固定表示が画面ではなく、その要素に付いてずれる
- `will-change` はメモリーを使う。実測して必要だった要素にだけ付け、固定表示の要素は外に出す

**コード例**:
```css
/* Good: 動く要素にだけ付ける */
.card {
  transition: transform 0.2s ease-out;
}
.card:hover {
  transform: translateY(-4px);
}

/* Bad: 周りの配置まで毎回計算し直す */
.card {
  position: relative;
  top: 0;
  transition: top 0.2s;
}
.card:hover {
  top: -4px;
}

/* Bad: 中の fixed 要素が、画面ではなく .page を基準に置かれる */
.page {
  will-change: transform;
}
.page .floating-button {
  position: fixed;
  bottom: 16px;
}
```

動きを減らす設定への対応は [`accessibility.md`](./accessibility.md) #8 を参照。

**出典**:
- [Animations and performance](https://web.dev/articles/animations-guide) (web.dev、`transform` と `opacity` を使う理由) ※2026-12-29 確認
- [will-change](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/will-change) (MDN、使いすぎへの注意) ※2026-12-29 確認
- [will-changeとtransform: translateZ(0)の落とし穴 - position:fixedが効かなくなる理由と対策](https://zenn.dev/sarap422/articles/cbdf96f215bbda) (Zenn) ※2026-08-07に実際にfetch成功

**バージョン**: 全モダンブラウザ
**確信度**: 高
**最終更新**: 2026-12-29

---

### 7. 吹き出しやメニューの位置は CSS Anchor Positioning で決める

基準の要素に `anchor-name` を付け、表示する側を `position-area` で置く。画面の端に当たったときの代わりの位置は `position-try-fallbacks` に書く。

**根拠**:
- スクロールや画面幅の変化に合わせた、JavaScript での位置の計算が要らない
- `popover` と組み合わせると、開閉と重なり順もブラウザに任せられる（[`html.md`](./html.md) #4）。位置だけを決める機能なので、読み上げの意味は別に付ける
- 中央揃えに `transform: translateX(-50%)` を使うと、代わりの位置に移ったときも残ってずれる
- 三角の飾りは、本体が反対側に移っても向きが変わらない。向きを合わせる `@container anchored()` は Chrome だけなので、ほかのブラウザでは三角を出さない
- 古いブラウザも対象なら、`@supports` で分け、位置が決まらなくても読める表示にする

**コード例**:
```css
/* Good: 上に置き、入らなければ下に移す */
.trigger {
  anchor-name: --hint;
}
.tooltip {
  position: fixed;
  inset: auto;
  margin: 0;
  position-anchor: --hint;
  position-area: block-start;
  position-try-fallbacks: flip-block;
}

/* Bad: 代わりの位置に移っても transform が残る */
.tooltip-bad {
  position: fixed;
  position-anchor: --hint;
  bottom: anchor(top);
  left: anchor(center);
  transform: translateX(-50%);
  position-try-fallbacks: --right;
}
```

**出典**:
- [MDN: position-try-fallbacks](https://developer.mozilla.org/en-US/docs/Web/CSS/position-try-fallbacks) (MDN Web Docs、try-tactic と `@position-try` の参照方法、ブラウザ対応版) ※2026-10-25 確認
- [web-features: anchor-positioning](https://github.com/web-platform-dx/web-features/blob/main/features/anchor-positioning.yml) (W3C WebDX CG、個別機能ごとの Baseline 到達日) ※2026-10-25 確認
- [Using anchored container queries - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Anchor_positioning/Anchored_container_queries) (MDN、代替配置に合わせた三角の切り替え) ※2026-12-24に実際にfetch成功

**バージョン**: Chrome 129+, Firefox 147+, Safari 26+（2026-12 に全体が Baseline Newly available。`@container anchored()` は Chrome 143+ のみ）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 8. `oklch()` などの CSS カスタムプロパティに対するフォールバックは `@supports` で分岐する（`var()` 側では失敗しない）

CSS カスタムプロパティ（`--foo: oklch(...)`）はほぼ任意のトークン列を受理し、ブラウザが `oklch()` を解釈できなくても文字列としてそのまま保持してしまう。値を実際に使う `color` などのプロパティで初めて無効値として扱われるため、`var()` 側にフォールバック値を書いても機能しない。`@supports (color: oklch(...))` でブロックごと分岐させる必要がある。

**根拠**:
- カスタムプロパティは型を持たず、パース可能かどうかのチェックは「値を消費する側」で初めて行われる
- そのため「未対応ブラウザでは前の宣言にフォールバックする」という期待通りの挙動にならず、無効値が保持されたまま `color` に渡って描画が壊れる
- `@supports` でカスタムプロパティの再定義自体を丸ごとガードすれば、未対応ブラウザには不正なトークン列を渡さずに済む
- `light-dark()` も同じ扱いになる: 未対応ブラウザは `color: light-dark(...)` の宣言をまるごと無視するため、直接書くなら直前に通常の色の宣言を置き、カスタムプロパティに入れるなら `@supports` で分岐する。`light-dark()` を効かせるには `color-scheme: light dark` が必要（MDN）だが、`color-scheme` だけ対応して `light-dark()` が未対応のブラウザでは、ダークモードの利用者に「ブラウザの暗い背景 + 暗いフォールバック文字色」が出ると報告されている。`color-scheme: light dark` 自体を `@supports (color: light-dark(black, white))` の中で宣言すると、そうしたブラウザは明るい背景のままになる

**コード例**:
```css
/* Good: light-dark() が使えるときだけ color-scheme を有効にし、使えないブラウザには通常の色を残す */
:root {
  color: #0b0c0c;
  background-color: white;
}
@supports (color: light-dark(black, white)) {
  :root {
    color-scheme: light dark;
    color: light-dark(#0b0c0c, white);
    background-color: light-dark(white, #111);
  }
}

/* Bad: var() 側にフォールバックを書いても機能しない */
:root {
  --brand: #6d28d9;
}
:root {
  --brand: oklch(50% 0.2 300); /* 未対応ブラウザでも文字列として保持されてしまう */
}
.button {
  background: var(--brand, #6d28d9); /* フォールバックは発火しない */
}

/* Good: @supports でブロックごと分岐する */
:root {
  --brand: #6d28d9;
}
@supports (color: oklch(50% 0 0)) {
  :root {
    --brand: oklch(50% 0.2 300);
  }
}
```

**出典**:
- [Why OKLCH CSS variables need @supports for a real fallback](https://dev.to/ivan_kulkin_1522025957eee/why-oklch-css-variables-need-supports-for-a-real-fallback-2fgp) (dev.to) ※2026-08-21 fetch
- [light-dark() fails silently, so decide what the failure looks like](https://dev.to/leobaniak/light-dark-fails-silently-so-decide-what-the-failure-looks-like-2d13) (dev.to、`light-dark()` 未対応時は宣言ごと無視される・`color-scheme` を `@supports` で有効化する) ※2026-11-28 fetch
- [light-dark() - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/light-dark) (MDN、`light-dark()` には `color-scheme: light dark` が必要) ※2026-11-28 fetch

**バージョン**: CSS Custom Properties（CSS Variables）仕様、全モダンブラウザ共通の挙動
**確信度**: 中
**最終更新**: 2026-12-29

---

### 9. Tailwind v4 では、画面幅ごとの `text-*` を変えても `leading-*` が残る

`leading-tight md:text-5xl` と書くと、広い画面でも行間は `leading-tight` のまま。文字の大きさごとに行間を変えたいなら、`md:text-5xl/16` のように組で指定する。

**根拠**:
- v4 の `text-*` は、`leading-*` の値があればそれを使う。v3 では、あとから出力される `md:text-*` が行間を上書きした
- `text-5xl/16` のような指定は行間を直接書くので、`leading-*` に左右されない
- v3 から移すときは、`leading-*` と `md:text-*` を一緒に使う見出しを確かめる

**コード例**:
```html
<!-- Good: すべての幅で同じ行間にしたい -->
<h1 class="text-4xl leading-tight md:text-5xl">見出し</h1>

<!-- Good: 幅ごとに行間も変えたい -->
<h1 class="text-4xl/12 md:text-5xl/16">見出し</h1>

<!-- Bad: md では text-5xl の既定の行間になると考えている（v4 では leading-10 のまま） -->
<h1 class="text-4xl leading-10 md:text-5xl">見出し</h1>
```

**出典**:
- [Line height](https://tailwindcss.com/docs/line-height) (Tailwind CSS公式) ※2026-12-29 確認
- [utilities.ts](https://github.com/tailwindlabs/tailwindcss/blob/main/packages/tailwindcss/src/utilities.ts) (Tailwind CSS公式リポジトリ、`text-*` が `--tw-leading` を参照する実装) ※2026-12-29 確認

**バージョン**: Tailwind CSS v4+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 10. 点や番号を消したリストで、項目のまとまりを伝えたいときは `role="list"` を付ける

`list-style: none` のリストは、Safari の読み上げでリストとして扱われない。Tailwind の Preflight は、すべてのリストをこの状態にする。

**根拠**:
- 件数や「何番目か」が伝わらなくなる。検索結果のように、数が意味を持つリストで困る
- Safari の意図した動きで、不具合ではない。`<nav>` の中のリストは対象外なので、付けなくてよい
- Preflight は見出しの大きさも消す。大きく見せるために見出しの階層を変えず、クラスで大きさを決める

**コード例**:
```html
<!-- Good: 点を消しても、リストとして伝える -->
<ul role="list" class="grid gap-4">
  <li>リネンシャツ</li>
  <li>デニムパンツ</li>
</ul>

<!-- Good: 点を残すなら、role は要らない -->
<ul class="list-disc pl-6">
  <li>送料無料</li>
</ul>

<!-- Bad: Safari では、2 件のリストだと伝わらない -->
<ul class="grid gap-4">
  <li>リネンシャツ</li>
  <li>デニムパンツ</li>
</ul>
```

**出典**:
- [list-style](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/list-style) (MDN、Safari での扱いと `nav` の例外) ※2026-12-29 確認
- [Preflight](https://tailwindcss.com/docs/preflight) (Tailwind CSS公式、リストの点が消えることと `role="list"`) ※2026-12-29 確認

**バージョン**: Tailwind CSS v3+、Safari
**確信度**: 高
**最終更新**: 2026-12-29

---

### 11. 実行時に CSS を作るライブラリは、計測で遅さが出ていたら静的な CSS に移す

styled-components のように、描画のときに JavaScript で CSS を作る方式は、描画の時間を増やす。計測して問題になっているなら、CSS Modules やビルド時に CSS を書き出す方式へ段階的に移す。

**根拠**:
- 静的な CSS では、スタイルを作って差し込む JavaScript が要らない。CSS の読み込みと計算は残る
- CSS-in-JS でも、ビルド時に CSS を書き出すものには当てはまらない
- 値が動くところは、CSS 変数を `style` で渡せば静的な CSS のまま扱える
- 部品ごとに移し、画像の比較テストで見た目の違いを確かめる。遅さが出ていなければ、急いで移さない

**コード例**:
```tsx
// Good: 形は静的な CSS に置き、変わる値だけを渡す
import styles from './Progress.module.css';

export function Progress({ value }: { value: number }) {
  return (
    <div className={styles.track}>
      <div className={styles.bar} style={{ '--value': `${value}%` } as React.CSSProperties} />
    </div>
  );
}
// Progress.module.css: .bar { inline-size: var(--value); }

// Bad: 値が変わるたびに CSS を作り、クラスを差し込む
const Bar = styled.div<{ $value: number }>`
  width: ${(p) => p.$value}%;
`;
```

**出典**:
- [Improving site performance by shipping more CSS](https://github.blog/engineering/architecture-optimization/improving-site-performance-by-shipping-more-css/) ※2026-09-25に実際にfetch成功

**バージョン**: フレームワーク非依存
**確信度**: 中
**最終更新**: 2026-12-29

---

### 12. スクロールに連動する動きは `animation-timeline` で書き、`animation` より後に置く

読み進めた量の表示や、画面に入ったときの動きは、`scroll()` や `view()` で書く。未対応のブラウザと、動きを減らす設定では、最初から完成した見た目にする。

**根拠**:
- `animation` の一括指定は `animation-timeline` を `auto` に戻す。先に書くと、時間で動くただのアニメーションになる
- 基準は、最も近いスクロールする祖先。親の `overflow: hidden` もこれに当たるので、切り取るだけなら `overflow: clip` を使う（#13）
- 完成した見た目を基本にすれば、動かない環境でも内容が消えない
- 透明な状態から出す対象に、リンクやボタンを入れない。見えないままフォーカスが当たる

**コード例**:
```css
/* Good: 基本は表示した状態。使えるときだけ動かす */
@media (prefers-reduced-motion: no-preference) {
  @supports (animation-timeline: view()) {
    .figure {
      animation: fade-up linear both;
      animation-timeline: view(); /* animation より後 */
      animation-range: entry 0% entry 100%;
    }
  }
}
@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(24px);
  }
}

/* Bad: 後の animation が timeline を auto に戻す。未対応の環境では透明のまま残る */
.figure-bad {
  opacity: 0;
  animation-timeline: view();
  animation: fade-up 1s both;
}
```

**出典**:
- [animation-timeline - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-timeline) (MDN、Baseline 2026・reset-only・`view()` は最も近い祖先のスクロールコンテナを基準にする) ※2026-11-12 fetch

**バージョン**: Chrome 115+, Firefox 159+, Safari 26+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 13. はみ出しを切り取るだけなら、`overflow: hidden` ではなく `clip` を使う

`overflow: hidden` の要素はスクロールの基準になる。中にある `position: sticky` が、ページのスクロールに付いてこなくなる。

**根拠**:
- `sticky` は、最も近いスクロールの仕組みを持つ祖先に付く。`hidden` も、見た目はスクロールしないが対象になる
- `clip` はスクロールの仕組みを作らず、`scrollTop` でも動かせない
- `clip` は、float やマージンを内側に閉じ込めない。必要なら `display: flow-root` を併せて使う
- 切り取られた部分のボタンにフォーカスが移っても、見える位置まで動かない。操作できる要素を、切り取られる場所に置かない
- フォーカスの枠も切り取られる。端に接するボタンには、枠の分の余白を取る

**コード例**:
```css
/* Good: 角の画像だけを切り取る。中の sticky はページに付いてくる */
.card {
  border-radius: 16px;
  overflow: clip;
}
.card .jump-bar {
  position: sticky;
  top: 0;
}

/* Bad: .jump-bar が、動かない .card に付く */
.card-bad {
  border-radius: 16px;
  overflow: hidden;
}
```

`sticky` が効かないときは、祖先の要素の `overflow` を順に確かめる。

**出典**:
- [overflow](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow) (MDN、`hidden` と `clip` の違い) ※2026-12-29 確認
- [position](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position) (MDN、`sticky` の基準になる祖先) ※2026-12-29 確認

**バージョン**: Chrome 90+, Firefox 81+, Safari 16+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 14. `data-*` の数値を CSS で使うときは、型を付けた `attr()` で読む

要素ごとに違う数値や色を見た目に使うなら、`attr(data-value type(<number>), 0)` のように型を書く。値の意味は、本文や `<meter>` など HTML でも伝える。

**根拠**:
- 型を書かないと文字列になり、`width` などでは宣言が無効になる
- `attr(data-w px)` は、単位のない数値を前提にする。`data-w="50px"` なら `type(<length>)` を使う
- `url()` の中では使えない。画像の切り替えには向かない
- 未対応のブラウザでは効かない。見た目の飾りにとどめ、`@supports` の外側だけでも内容が分かるようにする

**コード例**:
```html
<!-- Good: 値は文字と meter で伝え、色だけを CSS で足す -->
<p class="score" data-hue="140">
  <label for="score">達成度</label>
  <meter id="score" min="0" max="100" value="64">64%</meter> 64%
</p>
```

```css
/* Good */
.score {
  border-inline-start: 4px solid gray;
}
@supports (x: attr(x type(*))) {
  .score {
    border-color: oklch(0.6 0.15 attr(data-hue type(<number>), 0));
  }
}

/* Bad: 型がないので文字列になり、宣言が無効になる */
.bar {
  width: attr(data-width);
}
```

**出典**:
- [attr()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/attr) (MDN、型の書き方・`url()` の制限・検出方法) ※2026-12-29 確認

**バージョン**: Chrome 133+, Firefox 155+, Safari 27.3+（2026-12 に Baseline Newly available）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 15. 固定ヘッダーがあるページでは、`scroll-padding-top` で移動先を隠さない

ヘッダーを画面の上に固定するなら、`html` に同じ高さの `scroll-padding-top` を指定する。ページ内リンクの移動先が、ヘッダーの裏に入らなくなる。

**根拠**:
- 見出しだけに `scroll-margin-top` を付けると、ほかの要素への移動で漏れる
- キーボードで戻ったときに、フォーカスがヘッダーに隠れるのも防ぎやすくなる（WCAG 2.4.11）。Shift + Tab で確かめる
- ヘッダーの高さが内容や文字の拡大で変わるなら、実際の高さを測って余白だけに使う。同じ値をヘッダーの `height` に戻すと、伸びなくなる

**コード例**:
```css
/* Good: ヘッダー自身の高さは内容に任せる */
.site-header {
  position: sticky;
  top: 0;
}
html {
  scroll-padding-top: var(--header-offset, 4rem);
}

/* Bad: 見出し以外への移動や、フォーカスの移動で隠れる */
h2 {
  scroll-margin-top: 64px;
}
```

```ts
// 高さが変わるヘッダーでは、枠線と余白を含む高さを測る
const header = document.querySelector<HTMLElement>('.site-header');
if (header) {
  new ResizeObserver(([entry]) => {
    const height = entry?.borderBoxSize[0]?.blockSize;
    if (height) document.documentElement.style.setProperty('--header-offset', `${height}px`);
  }).observe(header, { box: 'border-box' });
}
```

**出典**:
- [scroll-padding-top](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/scroll-padding-top) (MDN) ※2026-12-29 確認
- [Focus Not Obscured (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html) (W3C WAI、WCAG 2.4.11) ※2026-12-29 確認

**バージョン**: 全モダンブラウザ
**確信度**: 高
**最終更新**: 2026-12-29

---

### 16. `<dialog>` の開閉の動きは `@starting-style` と `allow-discrete` で付ける

開くときの始まりの値は `@starting-style` に書く。閉じるときは、`display` と `overlay` に `allow-discrete` を付けて、動き終わるまで表示を残す。

**根拠**:
- `display` は途中の値がない。`opacity` だけを指定すると、閉じた瞬間に消える
- `@starting-style` は、元のルールより後に書く。詳細度が同じなので、先に書くと負ける
- `overlay` を入れると、閉じる動きの間も最前面に残る。対応は Chrome だけ
- Firefox は `display` を遅らせる指定に対応せず、閉じるとすぐ消える。閉じる処理やフォーカスの移動を `transitionend` に頼らない

**コード例**:
```css
/* Good: 未対応のブラウザでは、動きなしで開閉する */
dialog {
  opacity: 0;
}
dialog[open] {
  opacity: 1;
}
@media (prefers-reduced-motion: no-preference) {
  dialog {
    transition:
      opacity 0.2s,
      display 0.2s allow-discrete,
      overlay 0.2s allow-discrete;
  }
  @starting-style {
    dialog[open] {
      opacity: 0;
    }
  }
}

/* Bad: 閉じた瞬間に display: none になり、動きが見えない */
dialog {
  transition: opacity 0.2s;
}
```

**出典**:
- [@starting-style](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@starting-style) (MDN、書く順番) ※2026-12-29 確認
- [transition-behavior](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/transition-behavior) (MDN、`allow-discrete`) ※2026-12-29 確認
- [overlay](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overlay) (MDN) ※2026-12-29 確認

**バージョン**: `@starting-style` は Chrome 117+ / Firefox 129+ / Safari 17.5+。`display` の遷移は Chrome 117+ / Safari 18+、`overlay` は Chrome 117+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 17. 入力に合わせて伸びる `<textarea>` / `<input>` は JavaScript で高さを測らず `field-sizing: content` で書き、`min-*` / `max-*` で上下限を付ける

`input` イベントで `scrollHeight` を測って `style.height` を書き換える自動伸長は、`field-sizing: content` に置き換える。サイズの上下限は `rows` / `size` 属性や固定の `height` ではなく、`min-block-size` / `max-block-size`（`min-height` / `max-height`）などで指定し、上限に達したらスクロールさせる。

**根拠**:
- `field-sizing: content` はフォーム部品の既定の推奨サイズを上書きし、入力に合わせて縮み・伸びる。`<textarea>` は幅が制約されると高さ方向に伸び、高さの制約に達するとスクロールバーを出す（MDN）
- `field-sizing: content` を指定した `<textarea>` では `rows` / `cols`、テキスト系 `<input>` では `size` 属性が効かない。初期の高さを `rows` で決めていた既存コードは、`min-block-size` などの CSS に移す（MDN）
- 固定の `width` / `height` を指定すると固定サイズに戻ってしまう。`min-width` / `max-width` などの上下限と組み合わせるのが有効（MDN）
- 古いブラウザでは通常の固定サイズの入力欄として表示されるだけなので、上限の `max-block-size` + `overflow: auto` があれば入力は続けられる

**コード例**:
```css
/* Good: CSS だけで入力に合わせて伸び、上限でスクロールする */
#comment {
  box-sizing: border-box;
  display: block;
  inline-size: 100%;
  field-sizing: content;
  min-block-size: 3.5rem; /* 初期の高さ（rows は効かなくなる） */
  max-block-size: 12rem;  /* 上限。超えたらスクロール */
  overflow: auto;
}
```

```js
// Bad: 入力のたびに高さを測り直す（field-sizing: content で不要になる）
const comment = document.querySelector('#comment');
comment.addEventListener('input', () => {
  comment.style.height = 'auto';
  comment.style.height = `${comment.scrollHeight}px`;
});
```

**アンチパターン**:
- `field-sizing: content` と固定の `height` を同時に指定する（固定サイズに戻る）
- 初期の高さを `rows="2"` だけで決め、`field-sizing: content` を足して「最初の高さが変わった」と戸惑う（`rows` は無視される）

**出典**:
- [field-sizing - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/field-sizing) (MDN、Baseline 2026・対象要素・`rows` / `cols` / `size` が無効になる・固定サイズとの干渉) ※2026-12-05 fetch
- [2026年の CSS の進化はすごい！textarea 勝手に伸びるようになったんやで！](https://qiita.com/tanimoto-hikari/items/92eb671c776f51e1bf6a) (Qiita、`scrollHeight` で高さを測る従来実装からの置き換え例とブラウザ対応状況) ※2026-12-05に実際にfetch成功

**バージョン**: Chrome 123+, Firefox 152+, Safari 26.2+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 18. 開いた直後に収めたい要素は `min-height: 100svh`、画面に固定する要素は `100dvh` にする

モバイルの `100vh` は、アドレスバーが隠れたときの高さと同じ。開いた直後は下の部分が隠れるので、最初の画面には `svh` を使う。

**根拠**:
- `svh` はバーが出ているときの高さで、スクロール中に変わらない。`dvh` はバーの出入りに合わせて変わるので、一緒に流れる要素に使うと下の内容が動く
- 横向きや文字の拡大では、中身が画面より高くなる。`height` ではなく `min-height` にする
- 画面に固定するメニューは `dvh` に合わせ、中をスクロールできるようにする。閉じるボタンに届かなくなるのを防ぐ

**コード例**:
```css
/* Good: 最初の画面 */
.hero {
  min-height: 100svh;
}
/* Good: 固定するメニュー */
.drawer {
  position: fixed;
  inset-block-start: 0;
  height: 100dvh;
  overflow-y: auto;
}

/* Bad: 開いた直後に下が隠れ、中身が多いとはみ出す */
.hero-bad {
  height: 100vh;
}
```

**出典**:
- [<length> - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/length) ※2026-12-11に実際にfetch成功

**バージョン**: Chrome 108+, Firefox 101+, Safari 15.4+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 19. 日本語の見出しは `word-break: auto-phrase` で文節ごとに折り、はみ出しも防ぐ

ブラウザは日本語をどの文字の間でも折る。見出しなど短い文には `auto-phrase` を指定し、`lang="ja"` を付ける。

**根拠**:
- `auto-phrase` は、言語の指定をもとに文節を判断する。`lang` がないと働かない
- 未対応のブラウザでは、ふつうの折り方になる。必ず決まった位置で折りたいときは、`keep-all` と `<wbr>` を使う
- `keep-all` は長い見出しではみ出す。`overflow-wrap: anywhere` を併せて指定する。`break-word` は、Flex の中で枠が縮まないことがある
- `white-space: nowrap` は、狭い画面ではみ出す
- 文節の判断は間違うことがある。幅 320px から実際の表示で確かめる

**コード例**:
```css
/* Good: html に lang="ja" があるページ */
h1,
h2 {
  word-break: auto-phrase;
  overflow-wrap: anywhere;
}
/* Good: 折る位置を自分で決める */
.catch {
  word-break: keep-all;
  overflow-wrap: anywhere;
}

/* Bad: 狭い画面ではみ出す */
.catch-bad {
  white-space: nowrap;
}
```

```html
<p class="catch">暮らしを<wbr>支える<wbr>リフォーム</p>
```

**出典**:
- [word-break](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/word-break) (MDN、`auto-phrase` と `keep-all`) ※2026-12-29 確認
- [overflow-wrap](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow-wrap) (MDN、`anywhere` と `break-word` の違い) ※2026-12-29 確認

**バージョン**: `auto-phrase` は Chrome 119+（Firefox / Safari の安定版は未対応）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 20. 和文と英数字の間は、スペースを入れずに `text-autospace: normal` で空ける

見た目のために半角スペースを打たない。`body` に `text-autospace: normal` を書くと、文字列を変えずに間が空く。

**根拠**:
- 利用者が入力した名前や題名にも、同じ間隔が付く。検索やコピーにも余分なスペースが混ざらない
- 主要なブラウザの初期値は `no-autospace` で、書かないと空かない
- すでにスペースがある場所には足されない。手打ちのスペースが混ざると、間隔が揃わない
- 英文、製品名、利用者の入力に元からあるスペースは、意味があるので消さない
- `」「` のように続く括弧の余白は、`text-spacing-trim` の初期値で詰まる。折り返した行の先頭も詰めるなら `space-first` にする。`palt` は、かなの幅まで変わるので代わりに使わない
- `text-spacing-trim` は継承される。桁をそろえるコードや入力欄は `space-all` で戻す。対応は Chrome と Edge だけで、フォントが `halt` か `chws` を持たないと効かない

**コード例**:
```css
/* Good */
body {
  text-autospace: normal;
  text-spacing-trim: space-first;
}
pre, code, kbd, samp, textarea {
  text-spacing-trim: space-all;
}
```

```html
<!-- Good -->
<p>CSSの書き方</p>

<!-- Bad: 見た目のためにスペースを打つ -->
<p>CSS の書き方</p>
```

**出典**:
- [text-autospace](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-autospace) (MDN、値の意味) ※2026-12-29 確認
- [text-autospace.json](https://github.com/mdn/browser-compat-data/blob/main/css/properties/text-autospace.json) (MDN BCD、各ブラウザの初期値) ※2026-12-29 確認
- [MDN: text-spacing-trim](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-spacing-trim) (値の意味とフォントの条件) ※2026-12-31 確認

**バージョン**: Chrome 140+, Firefox 145+, Safari 18.4+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 21. `if()` と `@function` は `@supports` の内側で使い、外側だけでも表示できるようにする

条件で値を選ぶ `if()` と、計算をまとめる `@function` は、Firefox が未対応。外側に基本の値を書き、使えるブラウザだけで置き換える。

**根拠**:
- `var()` を含む宣言は、値が使えなくても前の宣言に戻らず、初期値や継承した値になる（#8）
- `if()` に `else` がないと、どの条件にも当たらないときに同じことが起きる
- `else` に通常の値を書き写すと、片方だけを直して食い違う。`revert-rule` を書くと、このルールがない場合の値になる。同じルールの中の、1 つ前の宣言に戻す機能ではない
- `revert-rule` は `if()` と対応の範囲が違う。両方使うなら、両方を検出する。`revert-layer` はレイヤー全体の指定を外すので、代わりにならない
- `@function` の `result` は、後に書いたものが使われる。既定の値を先に書く

**コード例**:
```css
/* Good: 外側の値だけでも成り立つ */
.button {
  background-color: #ddd0f0;
}
@supports (color: revert-rule) and (color: if(else: red)) {
  .button.is-special {
    background-color: if(style(--emphasis: on): #ffe2ad; else: revert-rule);
  }
}

/* Good: @function の検出 */
@function --space(--n <number>) returns <length> {
  result: calc(var(--n) * 8px);
}
.card {
  padding: 24px;
}
@supports at-rule(@function) {
  .card {
    padding: --space(var(--density, 3));
  }
}

/* Bad: 条件に当たらないと、24px ではなく 0 になる */
.card-bad {
  padding: 24px;
  padding: if(style(--compact: on): 8px);
}
```

**出典**:
- [if()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/if) (MDN、条件に当たらないときの扱い) ※2026-12-29 確認
- [@function](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@function) (MDN) ※2026-12-29 確認
- [revert-rule](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/revert-rule) (MDN) ※2026-12-29 確認

**バージョン**: `if()` は Chrome 137+ / Safari 27.3+、`@function` は Chrome 139+ / Safari 27.3+、`revert-rule` は Chrome 148+ / Firefox 150+ / Safari 27+、`@supports at-rule()` は Chrome 148+ / Firefox 157+ / Safari 27.3+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 22. Grid や Flex の区切り線は `row-rule` / `column-rule` で描き、消えても困らない飾りにする

列の数が変わる一覧では、項目の `border` ではなく、入れ物に線を指定する。対応は Chrome だけなので、線がなくても区切りが分かるように余白や見出しを使う。

**根拠**:
- 項目に `border` を付ける方法では、列の数ごとに行の端の線を消す指定が要る
- 対応は `row-rule` で調べる。`column-rule` は段組みで以前から使えるので、Grid に描けるかは分からない
- 線の種類を省くと `none` になり、描かれない
- 線は配置に影響しない。間隔より太いと、項目に重なる

**コード例**:
```css
/* Good: 列の数が変わっても、線が合わせて動く */
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 220px), 1fr));
  gap: 28px;
  row-rule: 1px solid #c9d2c4;
  column-rule: 1px solid #c9d2c4;
}

/* Bad: 3 列のときしか合わない */
.cards-bad > :not(:nth-child(3n)) {
  border-inline-end: 1px solid #c9d2c4;
}
```

**出典**:
- [row-rule](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule) (MDN) ※2026-12-29 確認
- [CSS Gap Decorations Module Level 1](https://drafts.csswg.org/css-gaps-1/) (CSSWG、線の描き方) ※2026-12-29 確認

**バージョン**: Chrome 149+（Firefox / Safari は未対応）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 23. 本文の先頭と末尾の余白は `margin-trim: block` で消し、Flex と Grid では `gap` を使う

中身が決まっていない入れ物では、`margin-trim: block` で端の余白を消す。`:first-child` / `:last-child` は、隠れた要素や `<script>` があると外れる。

**根拠**:
- 消えるのは、入れ物の上下の端に接する余白だけ。項目の間の余白は残る
- Flex と Grid では効かない。`@supports` は真になるので、対応の判定にも使えない。間隔は `gap` で付ける
- Firefox は未対応。余白が残るだけなので、困る場所にだけ代わりの指定を足す

**コード例**:
```css
/* Good: CMS の本文 */
.article-body {
  padding: 24px;
  margin-trim: block;
}
@supports not (margin-trim: block) {
  .article-body > :first-child {
    margin-block-start: 0;
  }
  .article-body > :last-child {
    margin-block-end: 0;
  }
}

/* Good: Flex の間隔 */
.stack {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

/* Bad: Flex では効かない */
.stack-bad {
  display: flex;
  flex-direction: column;
  margin-trim: block;
}
```

**出典**:
- [margin-trim](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/margin-trim) (MDN、対象になる入れ物) ※2026-12-29 確認
- [margin-trim.json](https://github.com/mdn/browser-compat-data/blob/main/css/properties/margin-trim.json) (MDN BCD) ※2026-12-29 確認

**バージョン**: Chrome 155+, Safari 16.4+（Firefox は未対応）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 24. 飾りのばらつきは CSS の `random()` で付け、そろえたい値には同じ名前を付ける

星や紙吹雪の位置を、描画のたびに `Math.random()` で決めると、再描画で位置が変わり、サーバーとブラウザの HTML も食い違う。`random()` なら、CSS だけで要素ごとに値が決まる。

**根拠**:
- `random()` は、書いた場所ごとに別の値になる。幅と高さをそろえるなら、両方に同じ `--名前 element-scoped` を書く。名前だけだと、すべての要素が同じ値になる
- 登録していない CSS 変数に入れても、値は固定されない。使う場所ごとに選び直される
- ページを読み込み直すと、値は変わる。文字の色や、抽選、トークンの生成には使わない
- 未対応のブラウザのために、固定の値を先に置き、`@supports` の中で上書きする

**コード例**:
```css
/* Good */
.star {
  position: absolute;
  inset: 50% auto auto 50%;
  width: 2px;
  height: 2px;
}
@supports (width: random(1px, 2px)) {
  .star {
    left: random(0%, 100%);
    top: random(0%, 100%);
    width: random(--size element-scoped, 1px, 4px);
    height: random(--size element-scoped, 1px, 4px);
  }
}

/* Bad: 幅と高さが別の値になり、正方形にならない */
.star-bad {
  width: random(1px, 4px);
  height: random(1px, 4px);
}
```

**出典**:
- [MDN: random()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random) (名前と範囲の指定、CSS 変数での扱い) ※2026-12-31 確認

**バージョン**: Chrome / Edge 156+、Firefox 161+、Safari 26.2+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 25. 移動距離が変わる動きは、時間を固定せず、距離を速さで割って決める

`animation-duration` が決めるのは時間で、速さではない。同じ `0.3s` でも、短い距離ではのろく、長い距離では急に見える。距離と速さを変数にし、`calc()` で割って時間を出す。

**根拠**:
- 長さを「長さ ÷ 時間」で割ると、単位が打ち消し合って時間になる
- `--speed` を使う側は、`(var(--speed))` とかっこで囲む。囲まないと左から順に割られて無効になり、時間が `0s` になる
- `--distance` に `%` は使えない。親の幅に合わせるなら、親をコンテナにして `100cqi` と書く
- 新しい機能なので、固定の時間を先に置き、`@supports` の中で上書きする

**コード例**:
```css
/* Good: 320px は 0.4 秒、640px は 0.8 秒になり、速さがそろう */
.drawer {
  --distance: 320px;
}
.drawer-wide {
  --distance: 640px;
}
@media (prefers-reduced-motion: no-preference) {
  .drawer {
    animation: slide-in 0.3s linear;
  }
  @supports (animation-duration: calc(1px / (1px / 1s))) {
    .drawer {
      --speed: 800px / 1s;
      animation-duration: calc(var(--distance) / (var(--speed)));
    }
  }
}
@keyframes slide-in {
  from {
    translate: calc(-1 * var(--distance)) 0;
  }
}
```

```css
/* Bad: かっこが無く、時間が 0s になって動かない */
.drawer-bad {
  --distance: 320px;
  --speed: 800px / 1s;
  animation-name: slide-in-bad;
  animation-duration: calc(var(--distance) / var(--speed));
}
@keyframes slide-in-bad {
  from {
    translate: -320px 0;
  }
}
```

**出典**:
- [Using CSS typed arithmetic](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Values_and_units/Using_typed_arithmetic) (MDN、単位どうしの割り算) ※2027-01-01 確認
- [animation-duration sets the time, not the speed](https://dev.to/leobaniak/animation-duration-sets-the-time-not-the-speed-typed-arithmetic-fills-the-gap-3bbp) (dev.to leobaniak、距離を速さで割る書き方) ※2027-01-01 確認

**バージョン**: Chrome / Edge 140+、Firefox 158+、Safari 26+
**確信度**: 中
**最終更新**: 2027-01-01

---
