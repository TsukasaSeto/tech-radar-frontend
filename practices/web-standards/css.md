# CSS のベストプラクティス

## ルール

### 1. Tailwind CSS ではユーティリティクラスを直接使い、カスタムCSSを最小化する

コンポーネントに直接ユーティリティクラスを記述し、
カスタム CSS は Tailwind のシステムで表現できない場合のみ書く。

**根拠**:
- ユーティリティファーストでCSSファイルの肥大化を防ぐ
- クラス名を読むだけでスタイルが把握できる
- Tailwind 3 以降は JIT エンジンがソース中で使われているクラスだけを生成するため、未使用のスタイルは出力されない

**コード例**:
```tsx
// Bad: カスタム CSS クラスを作成
// styles.module.css
.card {
  display: flex;
  flex-direction: column;
  padding: 1rem;
  border-radius: 0.5rem;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
  background-color: white;
}

// components/Card.tsx
<div className={styles.card}>...</div>

// Good: Tailwind ユーティリティを直接使用
<div className="flex flex-col p-4 rounded-lg shadow-sm bg-white">...</div>

// デザイントークンの再利用には @apply または CSS 変数（最小限に）
// globals.css
@layer components {
  /* 複数箇所で同じスタイルが必要な場合のみ */
  .btn-primary {
    @apply rounded-lg bg-blue-600 px-4 py-2 text-white hover:bg-blue-700;
  }
}

// cn() ユーティリティで条件付きクラスを管理（clsx + tailwind-merge）
import { cn } from '@/lib/utils';

function Button({ variant, className, ...props }: ButtonProps) {
  return (
    <button
      className={cn(
        'rounded-lg px-4 py-2 font-medium',
        variant === 'primary' && 'bg-blue-600 text-white',
        variant === 'outline' && 'border border-gray-300 text-gray-700',
        className  // 外部からの上書き
      )}
      {...props}
    />
  );
}
```

**出典**:
- [Tailwind CSS Docs: Utility-First Fundamentals](https://tailwindcss.com/docs/utility-first) (Tailwind CSS公式)

**バージョン**: Tailwind CSS 3+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 2. CSS カスタムプロパティ（変数）でデザイントークンを管理する

カラー・スペーシング・フォントサイズなどのデザイントークンは
CSS カスタムプロパティで定義し、テーマ切り替えに対応する。

**根拠**:
- CSS カスタムプロパティはJavaScriptで動的に変更でき、テーマ切り替えが容易
- プリプロセッサ（Sass）の変数と異なりカスケードとスコープが効く
- `prefers-color-scheme` メディアクエリと組み合わせてダークモードを実装できる
- トークンを「色そのもの」ではなく「関係」として設計する。ライトモードで決めた「どちらが手前か」「どちらが暗いか」という視覚的関係は、ダークモードで色を反転すると崩れることがある。個別の例外を色ごとに列挙する設計は、想定していない組み合わせで漏れが発生しやすい

> "トークンに持たせるべきは『色』ではなく『関係』"
> ([ダークモード対応で同じ穴を2回踏んだ——ライトで決めた「明暗の関係」は逆転する](https://zenn.dev/matsutake_prgrm/articles/dark-mode-contrast-inversion), セクション "一般則") ※2026-08-15に実際にfetch成功

**コード例**:
```css
/* globals.css */
:root {
  /* カラートークン */
  --color-primary: #2563eb;
  --color-primary-hover: #1d4ed8;
  --color-text: #111827;
  --color-text-muted: #6b7280;
  --color-background: #ffffff;
  --color-surface: #f9fafb;

  /* スペーシング */
  --spacing-xs: 0.25rem;
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --spacing-lg: 1.5rem;

  /* フォント */
  --font-size-sm: 0.875rem;
  --font-size-base: 1rem;
  --font-size-lg: 1.125rem;
}

/* ダークモード（OS 設定）。background / surface / text / muted は必ず組で上書きする
   （一部だけ上書きすると、ライト用の text とダーク用の surface のような組み合わせが残る） */
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --color-text: #f9fafb;
    --color-text-muted: #9ca3af;  /* #111827 に対して 6.99:1、#1f2937 に対して 5.78:1 */
    --color-background: #111827;
    --color-surface: #1f2937;
  }
}

/* data 属性でのテーマ切り替え（JS 制御）。値は上の @media 版と同じ組にそろえる */
[data-theme="dark"] {
  --color-text: #f9fafb;
  --color-text-muted: #9ca3af;
  --color-background: #111827;
  --color-surface: #1f2937;
}
```

```tsx
// Tailwind v3 での CSS 変数活用
// tailwind.config.ts
export default {
  theme: {
    extend: {
      colors: {
        primary: 'var(--color-primary)',
        background: 'var(--color-background)',
      },
    },
  },
};
```

**出典**:
- [MDN: CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) (MDN Web Docs)
- [ダークモード対応で同じ穴を2回踏んだ——ライトで決めた「明暗の関係」は逆転する](https://zenn.dev/matsutake_prgrm/articles/dark-mode-contrast-inversion) (Zenn、色の関係を列挙ではなく相対関係としてトークン化する設計指針) ※2026-08-15に実際にfetch成功

**バージョン**: CSS Living Standard
**確信度**: 高
**最終更新**: 2026-10-25

---

### 3. レスポンシブデザインはモバイルファーストで実装する

スタイルはモバイル向けをベースに書き、`min-width` メディアクエリで
画面が広くなるにつれてスタイルを上書きする。

**根拠**:
- モバイルユーザーが多い現代ではモバイルを優先することが自然
- メディアクエリは詳細度を変えないので、上書きはソース順で決まる。`min-width`（モバイルファースト）で狭い順に書けば、上書きの向きが「広い画面ほど後から足す」の一方向にそろう
- Tailwind CSS のブレークポイントがモバイルファーストを前提としている（`sm:` = 640px以上）

**コード例**:
```tsx
// Tailwind CSS でモバイルファースト
function ProductGrid({ products }: { products: Product[] }) {
  return (
    <div className={`
      grid
      grid-cols-1      /* モバイル: 1列 */
      sm:grid-cols-2   /* 640px以上: 2列 */
      md:grid-cols-3   /* 768px以上: 3列 */
      lg:grid-cols-4   /* 1024px以上: 4列 */
      gap-4
    `}>
      {products.map(product => (
        <ProductCard
          key={product.id}
          className="
            p-3 sm:p-4      /* モバイルは小さいパディング */
            text-sm sm:text-base  /* モバイルは小さいフォント */
          "
        />
      ))}
    </div>
  );
}

// CSS でモバイルファースト
// Bad: max-width（デスクトップファースト）
@media (max-width: 768px) {
  .grid { grid-template-columns: 1fr; }
}

// Good: min-width（モバイルファースト）
.grid { grid-template-columns: 1fr; }  /* デフォルト: モバイル */

@media (min-width: 640px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}
@media (min-width: 1024px) {
  .grid { grid-template-columns: repeat(4, 1fr); }
}
```

**出典**:
- [MDN: Responsive design](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design) (MDN Web Docs)
- [Tailwind CSS Docs: Responsive Design](https://tailwindcss.com/docs/responsive-design) (Tailwind CSS公式)

**バージョン**: CSS Living Standard, Tailwind CSS 3+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 4. CSS Container Queries でコンポーネント単位のレスポンシブを実装する

Viewport幅ではなく親コンテナの幅に応じてスタイルを変化させる `@container` クエリを活用する。
サイドバーに配置されるカードや、再利用コンポーネントのような「置かれる場所によって見た目が変わる」UIに最適。

**根拠**:
- メディアクエリはビューポート幅に依存するため、コンポーネントの再利用時にスタイルが崩れやすい
- Container Queries はコンポーネントが置かれたコンテキスト（親の幅）を基準にできる
- Chrome 105+、Firefox 110+、Safari 16+ でサポートされておりモダンブラウザでは実用段階
- Container Query Units（`cqi` / `cqw` 等）を使うと、コンテナ幅に対して相対的にフォントサイズ等をフルード化できる（例: `clamp(1rem, .5rem + 3cqi, 2rem)`）。認知度に対して実採用率が低いというギャップがあり、メディアクエリのブレークポイントをそのまま流用してしまう書き方の慣性が主因

**コード例**:
```css
/* Good: コンテナを定義し、子要素からクエリする */
.card-wrapper {
  container-type: inline-size;  /* 横幅をクエリ対象に */
  container-name: card;         /* 名前付きコンテナ（省略可） */
}

/* コンテナ幅が 400px 以下のとき縦積みレイアウト */
@container card (max-width: 400px) {
  .card {
    flex-direction: column;
  }
  .card__image {
    width: 100%;
  }
}

/* コンテナ幅が 401px 以上のとき横並びレイアウト */
@container card (min-width: 401px) {
  .card {
    flex-direction: row;
  }
  .card__image {
    width: 200px;
    flex-shrink: 0;
  }
}

/* Bad: ビューポート幅でのメディアクエリ（コンテキスト依存で崩れる） */
@media (max-width: 768px) {
  .card {
    flex-direction: column;  /* サイドバー配置時も誤発動する */
  }
}
```

```tsx
// React コンポーネントでの使用例
function ProductCard() {
  return (
    // wrapper に container-type を付与
    <div className="[container-type:inline-size]">  {/* Tailwind arbitrary value */}
      <div className="flex @[400px]:flex-row flex-col">
        <img className="@[400px]:w-48 w-full" src="..." alt="..." />
        <div className="p-4">
          <h2>商品名</h2>
          <p>説明文</p>
        </div>
      </div>
    </div>
  );
}
// ※ Tailwind v3.2+ では @tailwindcss/container-queries プラグインで @[] 構文を使用
```

**出典**:
- [CSS Containment Module Level 3: Container queries](https://www.w3.org/TR/css-contain-3/#container-queries) (W3C Spec)
- [CSS container queries - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries) (MDN Web Docs / 2023)
- [Container queries observe the component, not the viewport](https://dev.to/leobaniak/container-queries-observe-the-component-not-the-viewport-3chn) (dev.to、Container Query Units によるフルードタイポグラフィと実採用率ギャップの指摘) ※2026-09-19 fetch
  > "Media queries answer the browser. Container queries answer the box."

**バージョン**: Chrome 105+, Firefox 110+, Safari 16+
**確信度**: 高
**最終更新**: 2026-09-19

---

### 5. CSS Nesting のネイティブサポートを活用する

プリプロセッサ（Sass/Less）を使わずに、CSS ネイティブのネスト構文で
セレクタを階層的に記述する。

**根拠**:
- Chrome 112+、Firefox 117+、Safari 17.2+ でサポート済み（2024年時点でモダンブラウザは全対応）
- **2026年6月11日に Baseline Widely Available に到達**。すべてのモダンブラウザで「広く安定して使える」と公式認定されたため、プロジェクトへの採用判断が容易になった
- Sass のネスト記法と互換性が高く、移行コストが低い
- ビルドステップなしでネスト構造が使え、コンポーネントスタイルの見通しが良くなる
- **`&` の省略ルール**: 子セレクタ（`>`/`+`/`~`）や型セレクタは `&` なしで書ける。修飾子（`.card.-subtle`）・擬似クラス（`:hover`）・属性セレクタは `&` が必須。文字列連結（`&__title` のような BEM 構文）は不可——フラットなクラス名（`.card__title`）で代替する
- **Sass との共存**: ネスト目的のみで Sass を使っていた場合、ネイティブ CSS への移行で Sass のプリプロセスが不要になる。ただし Sass の変数・ミックスイン・ロジック機能は引き続き価値があるため「脱 Sass」は目的ではなく「脱ネスト用途 Sass」が正確

**コード例**:
```css
/* Good: CSS ネイティブネスト */
.card {
  padding: 1rem;
  border-radius: 0.5rem;
  background: white;

  /* 子要素のスタイル */
  & .card__title {
    font-size: 1.25rem;
    font-weight: bold;
  }

  /* 擬似クラス */
  &:hover {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  }

  /* メディアクエリもネスト可能 */
  @media (max-width: 640px) {
    padding: 0.75rem;
  }

  /* 状態バリアント */
  &.is-featured {
    border: 2px solid var(--color-primary);
  }
}

/* Bad: フラットな記述（Sass なしの従来手法） */
.card { padding: 1rem; }
.card .card__title { font-size: 1.25rem; }
.card:hover { box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
.card.is-featured { border: 2px solid var(--color-primary); }
```

**出典**:
- [CSS Nesting - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting) (MDN Web Docs)
- [CSS Nesting Module Level 1](https://www.w3.org/TR/css-nesting-1/) (W3C Spec)
- [CSS Nesting が Baseline WA に到達](https://zenn.dev/shunei/articles/css-nesting-baseline-scss) (Zenn、Baseline WA 到達・`&` 省略ルール・Sass 移行判断) ※2026-06-10 fetch

> "ネスト目的だけで Sass を使っていたなら、要らなくなりつつあります。ただし Sass の真価は、ネストではありません。"
> ([CSS Nesting が Baseline WA に到達](https://zenn.dev/shunei/articles/css-nesting-baseline-scss), セクション "脱 Sass の判断基準") ※2026-06-10に実際にfetch成功

**バージョン**: Chrome 112+, Firefox 117+, Safari 17.2+（Baseline Widely Available: 2026-06-11）
**確信度**: 高
**最終更新**: 2026-06-10

---

### 6. `:has()` 疑似クラスで親要素を条件スタイリングする

`:has()` を使い、子要素の状態に応じて親要素のスタイルを変更する。
「チェックされたチェックボックスを含むラベル」や「画像を含むカード」のような
従来 JavaScript が必要だったパターンを純粋な CSS で実現できる。
ただし置き換えてよいのは「見た目の同期」であり、フォームの送信可否判定や
他ロジックが参照する「状態そのもの」の管理までは `:has()` に置き換えるべきではない。

**根拠**:
- CSS の長年の課題だった「親セレクタ」がネイティブで実現された
- Chrome 105+、Firefox 121+、Safari 15.4+ でサポート済み
- フォームのバリデーション状態など、動的なスタイル変更をJSなしで実装できる
- `:has()` はあくまで見た目の同期に使うべきで、送信可否の判定結果を他のロジックが参照するような「状態そのもの」の管理まで CSS に寄せると、状態の単一の真実源が UI 側に分散してしまう

**コード例**:
```css
/* Good: チェックボックスが checked の親 label をハイライト */
.option-label:has(input[type="checkbox"]:checked) {
  background-color: var(--color-primary-light);
  border-color: var(--color-primary);
  font-weight: bold;
}

/* 画像を含む場合と含まない場合でカードのレイアウトを切り替え */
.card:has(img) {
  grid-template-columns: 200px 1fr;
}
.card:not(:has(img)) {
  grid-template-columns: 1fr;
}

/* フォームが不正な入力を含む間、送信ボタンを薄く表示する（見た目の同期だけ）
   - pointer-events: none ではポインタ操作しか止まらず、Enter キーでの送信やフォーカスは止まらない。
     送信の無効化は disabled 属性やフォームの状態（ネイティブバリデーション）で行う
   - :invalid は未入力の required 項目にも初期表示から一致するので、操作後だけ一致する :user-invalid を使う */
form:has(input:user-invalid) .submit-button {
  opacity: 0.5;
}

/* 入力済みの input を持つフィールドのラベルを浮かせる（Floating Label） */
.field:has(input:not(:placeholder-shown)) .field__label {
  transform: translateY(-1.5rem) scale(0.85);
  color: var(--color-primary);
}

/* Bad: 同等の処理を JS で行う（避けるべき） */
// checkbox.addEventListener('change', e => {
//   label.classList.toggle('is-checked', e.target.checked);
// });
```

**出典**:
- [:has() CSS pseudo-class - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/CSS/:has) (MDN Web Docs)
- [CSS Selectors Level 4: :has()](https://www.w3.org/TR/selectors-4/#relational) (W3C Spec)

**バージョン**: Chrome 105+, Firefox 121+, Safari 15.4+（`:user-invalid` は Chrome 119+, Firefox 88+, Safari 16.5+）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 7. `@layer` でCSSカスケードの優先順位を明示的に管理する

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
**最終更新**: 2026-10-25

---

### 8. `scrollbar-gutter: stable` でスクロールバー出現によるレイアウトシフトを防ぐ

`scrollbar-gutter: stable` を `:root` に設定し、スクロールバーが出現・消失する際にページレイアウトがガタつく CLS を防ぐ。

**根拠**:
- モーダル表示時の `overflow: hidden` 切り替えなど、スクロールバーの表示・非表示でページ幅が変化し CLS が発生する
- `scrollbar-gutter: stable` はコンテンツが overflow しない場合でもスクロールバー分のスペースを確保し、幅の変動を防ぐ
- CSS 1行で解決でき、JavaScript での `padding-right` 補正など回避策のハックが不要になる
- 横スクロールが数 px 出る原因として、`100vw` がスクロールバーが無いものとして計算され、縦スクロールバーぶん（Chromium 実測で 15px）`100%` より広くなる点が報告されている。全幅要素は `100%` で指定し、`body { overflow-x: hidden }` で隠さず `scrollWidth === clientWidth` を複数の画面幅で確かめる。同じ記事は、ルートに `scrollbar-gutter: stable` を当てると Chromium で `100vw` が `clientWidth` と一致したと報告している（Firefox / Safari は未確認）
- Chrome 94+、Firefox 97+、Safari 18.2+ でサポート済み（Baseline Newly available: 2024-12。Safari 18.2 未満では無視されるだけで害はない）

**コード例**:
```css
/* globals.css */
:root {
  scrollbar-gutter: stable;
}
```

```css
/* モーダル表示時もレイアウトシフトが発生しない */

/* Bad: overflow: hidden でスクロールバーが消えてページ幅が変化する */
body.modal-open {
  overflow: hidden;
  /* スクロールバー分（約17px）ページ幅が広がり、コンテンツが右にシフト */
}

/* Good: scrollbar-gutter: stable でスクロールバー分のスペースを常に確保 */
:root {
  scrollbar-gutter: stable;
}

body.modal-open {
  overflow: hidden;
  /* スクロールバーが消えても gutter（余白）が維持されるためレイアウト不変 */
}
```

```tsx
// Next.js での推奨設定: app/globals.css に追加するだけ
// layout.tsx で globals.css をインポートすれば全ページに適用される

// useEffect での padding 補正（アンチパターン）が不要になる
// Bad:
// useEffect(() => {
//   document.body.style.paddingRight =
//     `${window.innerWidth - document.documentElement.clientWidth}px`;
// }, [isModalOpen]);
```

**出典**:
- [The Most Underrated CSS Property Nobody Talks About: scrollbar-gutter](https://medium.com/@konstantinkeylin/the-most-underrated-css-property-nobody-talks-about-scrollbar-gutter-2ca598352675) (Medium konstantinkeylin / 2026-05) ※2026-05-06に実際にfetch成功
- [MDN: scrollbar-gutter](https://developer.mozilla.org/en-US/docs/Web/CSS/scrollbar-gutter) (MDN Web Docs、Baseline 2024 / Newly available と各ブラウザの対応版) ※2026-10-25 確認
- [横スクロールが数px出るときの4つの原因。body に overflow-x: hidden を当てる前に測る](https://zenn.dev/seamlessly/articles/fix-horizontal-scroll-100vw) (Zenn、`100vw` がスクロールバー幅を含むことによる横はみ出しと、`scrollbar-gutter: stable` 適用時の Chromium 実測) ※2026-11-27 fetch
  > "100vw は縦スクロールバーが無いものとして計算された幅を返します。"（セクション "原因1：100vw はスクロールバーの幅を含む"）

**バージョン**: Chrome 94+, Firefox 97+, Safari 18.2+（Baseline Newly available: 2024-12）
**確信度**: 高
**最終更新**: 2026-11-27

---

### 9. UIライブラリ配布時は CSSをJavaScriptにバンドルせず、明示的インポートで提供する

npm パッケージとして配布する UIライブラリでは、CSS を JavaScript ファイルに自動インポートする形式を避け、利用者がアプリ側で明示的に CSS ファイルをインポートする設計にする。

**根拠**:
- `import './button.css'` のような静的 CSS インポートが JavaScript に含まれると、バンドラを通さずに Node.js がライブラリの JS を直接読み込む環境（Node 単体での SSR やテスト実行など）で `Unknown file extension ".css"` エラーが発生する
- Next.js の App Router 自体は、`app` 内のどのコンポーネントからでも CSS（npm パッケージが配布する CSS を含む）を import できる。問題になるのは上記のようにバンドラを通らない実行環境に限られる
- 利用者がアプリの `globals.css` で `@import` するか `<link>` タグで読み込む設計にすることで、CSS の適用タイミングとバンドル方式を利用者が制御できる（Next.js では CSS の順序が import の順序で決まる）
- `package.json` の `exports` フィールドで CSS ファイルの存在を明示する

**コード例**:
```tsx
// Bad: ライブラリコンポーネント内で CSS を静的インポート（バンドラを通さない Node.js 実行でクラッシュ）
// packages/my-ui-lib/src/Button.tsx
import './button.css'; // Node.js: Unknown file extension ".css"
export function Button({ children }: { children: React.ReactNode }) {
  return <button className="btn">{children}</button>;
}

// Good: CSS をビルド成果物として別ファイルで提供
// packages/my-ui-lib/dist/styles.css （ビルド出力）

// package.json の exports フィールドで明示
// {
//   "exports": {
//     ".": "./dist/index.js",
//     "./styles.css": "./dist/styles.css"
//   }
// }

// 利用側アプリで明示的にインポート（exports で公開したパスを使う。dist/ を直接指すと exports を尊重するリゾルバで解決できない）
// app/globals.css
// @import '@my-ui-lib/styles.css';

// または layout.tsx でインポート
import '@my-ui-lib/styles.css';
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return <html><body>{children}</body></html>;
}
```

**出典**:
- [Why UI Libraries Still Need Explicit CSS Imports](https://dev.to/ddtamn/why-ui-libraries-still-need-explicit-css-imports-5b6o) (dev.to ddtamn / 2026-05)
- [Next.js Docs: CSS](https://nextjs.org/docs/app/getting-started/css) (Next.js 公式、global CSS と外部パッケージの CSS は `app` 内のどこからでも import できること、CSS の順序は import 順で決まること) ※2026-10-25 確認

**バージョン**: Next.js 14+, Node.js 20+
**確信度**: 中（ライブラリ設計の主張は 1 記事。Next.js の挙動は公式で確認）
**最終更新**: 2026-10-25

---

### 10. Modern CSS の3大原則（論理プロパティ・`:focus-visible`・opacity/transform アニメーション）を適用する

Google の Modern Web Guidance（2026）に基づき、RTL/i18n 対応のための論理プロパティ、フォーカスリングの `:focus-visible`、リフローを起こさないコンポジタレイヤアニメーション（opacity/transform）の3つを一貫して使う。
論理プロパティの詳細は `practices/i18n/rtl.md` #1、`:focus-visible` の詳細は `practices/web-standards/accessibility.md` #5 を参照。このルールでは opacity/transform アニメーションを扱う。

**根拠**:
- **opacity/transform アニメーション**: `height`・`width`・`top` 等はアニメーション時にレイアウト再計算（リフロー）が発生する。`opacity`・`transform` はコンポジタレイヤで処理されリフローが不要。GPU 加速により 60fps を維持しやすい

**コード例**:
```css
/* Good: コンポジタレイヤのアニメーション（リフローなし） */
.modal {
  opacity: 0;
  transform: translateY(-8px);
  transition: opacity 200ms ease, transform 200ms ease;
}
.modal.is-visible {
  opacity: 1;
  transform: translateY(0);
}

/* Bad: リフローが発生するアニメーション */
.modal {
  height: 0;
  overflow: hidden;
  transition: height 200ms ease;  /* レイアウト再計算が毎フレーム発生 */
}
```

**アンチパターン**:
- `top` / `height` をアニメーション対象にする → パフォーマンス問題が発生する

**出典引用**:
> "論理プロパティを使う" / "フォーカスリングは`:focus-visible`で定義する" / "OpacityとTransformを優先する"
> ([Googleの「Modern Web Guidance」で学ぶModern CSSのDo's and Don'ts](https://zenn.dev/ubie_dev/articles/modern-css-dos-donts), セクション "Modern CSSのDo's and Don'ts") ※2026-05-21に実際にfetch成功

**バージョン**: CSS Living Standard（全モダンブラウザで対応済み）
**確信度**: 中（Google の Modern Web Guidance を紹介する 1 記事が出典）
**最終更新**: 2026-10-25

---

### 11. CSS Anchor Positioning でツールチップ・ポップオーバーを JavaScript なしで配置する

`anchor-name` / `position-anchor` / `anchor()` / `position-try-fallbacks` を使い、
ツールチップ・ドロップダウン・ポップオーバーの配置計算を JavaScript ライブラリに頼らず CSS ネイティブで実現する。

**根拠**:
- Floating UI / Popper.js のような外部ライブラリが不要になり、バンドルサイズと実行時オーバーヘッドが削減できる
- `position-try-fallbacks` によりビューポート端でのはみ出しを CSS だけで自動回避できる
- 対応版: `anchor-name` / `anchor()` / `@position-try` は Chrome / Edge 125+、`position-try-fallbacks` は Chrome / Edge 128+（125〜127 は旧名 `position-try-options`）、Firefox 147+、Safari 26+（W3C Candidate Recommendation）
- Baseline: web-features のデータでは、主要な個別機能が 2026-01 に Newly available になり、2026-09 に `position-anchor` の全値（Chrome / Edge 151・Firefox 151・Safari 27）がそろった。ただし `position-visibility` の一部の値が Safari だけの対応のため、「Anchor positioning」機能全体はまだ Baseline ではない（caniuse でも Safari 27 以外は部分対応の扱い）
- `position-area` と論理値（`block-end span-inline-end`）を使えば RTL 対応も追加 CSS なしで得られる（古い環境ではフォールバック配置に劣化する）
- `@position-try` に書けるのは inset・margin・サイズ・self-alignment・`position-anchor` / `position-area` だけで、`transform` は上書きできない。中央寄せを `transform: translateX(-50%)` で行うと、すべての候補に同じ transform が残って位置がずれるので、`anchor-center` で揃える

- 吹き出しの三角は、本体が代替配置に移っても自動では向きが変わらない。本体に `container-type: anchored` を付け、`@container anchored(fallback: flip-block)` の中で三角の位置と向きを切り替える（Chrome / Edge 143+。Firefox・Safari は未対応で、本体だけが移り三角は元の向きのまま残る）。クエリーで変えられるのは子孫と本体の疑似要素だけなので、本体の背景色や角丸も変えるなら内側に見た目用の要素を置く。`fallback:` には `position-try-fallbacks` に書いたのと同じ候補を書く（`flip-block` で移った配置は `block-end` には一致しなかったと報告されている）

**コード例**:
```css
/* Good: CSS Anchor Positioning */
.trigger {
  anchor-name: --tooltip-anchor;
}

.tooltip {
  position: absolute;
  position-anchor: --tooltip-anchor;
  /* 既定: アンカーの上に置き、横方向はアンカーの中央に揃える */
  bottom: calc(anchor(top) + 8px);
  justify-self: anchor-center;

  /* ビューポート端に当たったら 下 → 右 → 左 の順で試す
     （flip-block は上下の inset と anchor() の辺を入れ替える組み込みの候補） */
  position-try-fallbacks: flip-block, --right, --left;
}

/* 候補ごとに、既定の配置で使った bottom / justify-self を打ち消してから位置を指定する */
@position-try --right {
  bottom: auto;
  left: calc(anchor(right) + 8px);
  justify-self: normal;
  align-self: anchor-center;
}

@position-try --left {
  bottom: auto;
  right: calc(anchor(left) + 8px);
  justify-self: normal;
  align-self: anchor-center;
}
```

```css
/* Good: 上下に反転する吹き出しの三角を、実際に選ばれた配置に合わせる（Chrome / Edge 143+） */
.tooltip {
  position: absolute;
  position-anchor: --tooltip-anchor;
  bottom: calc(anchor(top) + 12px);
  justify-self: anchor-center;
  position-try-fallbacks: flip-block;
  container-type: anchored;
}

.tooltip::after { /* 既定: 下辺から下向き */
  content: "";
  position: absolute;
  inset: 100% auto auto 50%;
  translate: -50%;
  inline-size: 18px;
  block-size: 10px;
  background: #225748;
  clip-path: polygon(0 0, 100% 0, 50% 100%);
}

@container anchored(fallback: flip-block) {
  .tooltip::after { /* 下に移ったとき: 上辺から上向き */
    inset: auto auto 100% 50%;
    rotate: 0.5turn;
  }
}
```

**アンチパターン**:
- `position: fixed` + JavaScript で `getBoundingClientRect()` を使った手動配置 → スクロール・リサイズのたびに再計算が必要
- Floating UI / Popper.js を CSS で代替できる場面でも使い続ける → 不要なバンドルサイズ増加

**出典引用**:
> "CSS Anchor PositioningとはJavaScriptを使わず、CSSのみでツールチップやドロップダウンメニューなどの配置を実現する機能"
> ([CSS Anchor Positioningでカスタムツールチップを実装する](https://zenn.dev/mk668a/articles/980bc733fd9e0d), Zenn) ※2026-06-04に実際にfetch成功

**出典**:
- [Dropdowns That Position Themselves: CSS Anchor Positioning Is Baseline Now](https://dev.to/rashadmehtab/dropdowns-that-position-themselves-css-anchor-positioning-is-baseline-now-450d) (dev.to、Baseline 到達と `position-area` の論理値記法) ※2026-10-05 fetch
  > "CSS anchor positioning reached Baseline in September 2026... the current release of every major browser supports it, while older installs do not." (セクション "Browser Support")
- [MDN: position-try-fallbacks](https://developer.mozilla.org/en-US/docs/Web/CSS/position-try-fallbacks) (MDN Web Docs、try-tactic と `@position-try` の参照方法、ブラウザ対応版) ※2026-10-25 確認
- [MDN: @position-try](https://developer.mozilla.org/en-US/docs/Web/CSS/@position-try) (MDN Web Docs、`@position-try` に書けるプロパティ) ※2026-10-25 確認
- [web-features: anchor-positioning](https://github.com/web-platform-dx/web-features/blob/main/features/anchor-positioning.yml) (W3C WebDX CG、個別機能ごとの Baseline 到達日) ※2026-10-25 確認
- [Using anchored container queries - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Anchor_positioning/Anchored_container_queries) (MDN、代替配置に合わせた三角の切り替え) ※2026-12-24に実際にfetch成功
  > "When the tooltip moves to a different position, the position and orientation of the arrow must also change, otherwise it will look wrong."
  > (セクション "Feature summary")
- [mdn/browser-compat-data `css/at-rules/container.json`](https://github.com/mdn/browser-compat-data/blob/main/css/at-rules/container.json) (MDN BCD、`anchor_position_queries` の対応バージョン) ※2026-12-24に実際にfetch成功
- [CSSの@container anchored()で吹き出しの三角を配置に合わせる](https://qiita.com/hiro_ghap1/items/3a05aa27eabc4fb25a1a) (Qiita hiro_ghap1、`fallback` の一致条件と未対応ブラウザでの表示の実測) ※2026-12-24に実際にfetch成功
  > "anchored() が調べるのは、基準の座標ではなく、実際に適用されている代替配置です。"
  > (セクション "上下どちらにも収まるときは、直前の配置を維持する")

**バージョン**: Chrome / Edge 128+（`position-try-fallbacks`。125〜127 は旧名 `position-try-options`）, Firefox 147+, Safari 26+（W3C CSS Anchor Positioning Module Level 1 CR）。`@container anchored()` は Chrome / Edge 143+ のみ
**確信度**: 高（W3C Candidate Recommendation + 主要ブラウザの現行版が対応）
**最終更新**: 2026-12-24

---

### 12. `will-change` / `transform: translateZ(0)` は子要素の `position: fixed` を壊すことを踏まえて配置する

パフォーマンス最適化のために親要素へ `will-change: transform`（`transform` や `filter` など、指定すると包含ブロックを作るプロパティを挙げた `will-change`）や `transform: translateZ(0)` を指定すると、その要素は子孫要素にとっての containing block（包含ブロック）になる。結果として子要素の `position: fixed` がビューポート基準ではなく、その親要素基準で配置されてしまい、意図せず固定表示が壊れる。

**根拠**:
- CSS 仕様上、`transform` に `none` 以外の値を指定した要素は、すべての子孫要素に対して containing block となり、新しいスタッキングコンテキストを作成する
- `will-change: transform` も同様の副作用（先行してスタッキングコンテキストを作る挙動）を持ちうるため、GPU アクセラレーションの意図しか無くても `position: fixed` の基準がずれる
- 対策は3通り: (1) 最適化を本当に必要な要素にのみ適用しコンテナ全体には貼らない、(2) 最適化を `::before` / `::after` 疑似要素に移し子要素の配置に影響させない、(3) アニメーション層と `fixed` 要素を別の DOM 階層に分離する
- パフォーマンス最適化は「とりあえず全部に付ける」デフォルト運用にせず、計測して必要な箇所にだけ適用する

**コード例**:
```css
/* Bad: 親要素全体に will-change を貼り、子要素の position: fixed が親基準になる */
.card {
  will-change: transform;
}
.card .fixed-badge {
  position: fixed; /* ビューポートではなく .card 基準で配置されてしまう */
  top: 8px;
  right: 8px;
}

/* Good: 最適化を疑似要素に移し、子要素の配置に影響させない */
.card {
  position: relative;
}
.card::before {
  content: "";
  position: absolute;
  inset: 0;
  will-change: transform;
  /* アニメーション対象はこの疑似要素側にまとめる */
}
.card .fixed-badge {
  position: fixed; /* ビューポート基準のまま */
  top: 8px;
  right: 8px;
}
```

**アンチパターン**:
- 最適化のためだけに親要素全体へ `will-change` や `translateZ(0)` を貼り、意図せず子孫の `fixed` 配置を壊す
- `position: fixed` が効かなくなった原因調査をせず、`position: absolute` に変更してレイアウトの意味を変えてしまう

**出典引用**:
> "transformにnone以外の値を指定すると、その要素はすべての子孫要素に対して「包含ブロック（containing block）」となる"
> ([will-changeとtransform: translateZ(0)の落とし穴 - position:fixedが効かなくなる理由と対策](https://zenn.dev/sarap422/articles/cbdf96f215bbda), セクション 原因の解説) ※2026-08-07に実際にfetch成功

**出典**:
- [will-changeとtransform: translateZ(0)の落とし穴 - position:fixedが効かなくなる理由と対策](https://zenn.dev/sarap422/articles/cbdf96f215bbda) (Zenn) ※2026-08-07に実際にfetch成功

**バージョン**: CSS仕様（Stacking Context / Containing Block、全モダンブラウザ共通の挙動）
**確信度**: 中（CSS仕様上の一般的挙動の解説だが、出典は1記事）
**最終更新**: 2026-10-25

---

### 13. `oklch()` などの CSS カスタムプロパティに対するフォールバックは `@supports` で分岐する（`var()` 側では失敗しない）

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

**出典引用**:
> "A custom property accepts almost any token sequence. A browser can preserve `oklch(...)` as the value of `--brand` even if it cannot use that function as a color."
> ([Why OKLCH CSS variables need @supports for a real fallback](https://dev.to/ivan_kulkin_1522025957eee/why-oklch-css-variables-need-supports-for-a-real-fallback-2fgp), 本文) ※2026-08-21に実際にfetch成功

**出典**:
- [Why OKLCH CSS variables need @supports for a real fallback](https://dev.to/ivan_kulkin_1522025957eee/why-oklch-css-variables-need-supports-for-a-real-fallback-2fgp) (dev.to) ※2026-08-21 fetch
- [light-dark() fails silently, so decide what the failure looks like](https://dev.to/leobaniak/light-dark-fails-silently-so-decide-what-the-failure-looks-like-2d13) (dev.to、`light-dark()` 未対応時は宣言ごと無視される・`color-scheme` を `@supports` で有効化する) ※2026-11-28 fetch
  > "Browsers with the mismatch skip the block, so the fallback text stays on the normal light background."
- [light-dark() - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/light-dark) (MDN、`light-dark()` には `color-scheme: light dark` が必要) ※2026-11-28 fetch

**バージョン**: CSS Custom Properties（CSS Variables）仕様、全モダンブラウザ共通の挙動。`light-dark()` は記事によると 2024 年半ばに主要ブラウザで対応
**確信度**: 中（CSS仕様上の一般的挙動の解説だが、出典は個人記事。`light-dark()` と `color-scheme` の関係は MDN）
**最終更新**: 2026-11-28

---

### 14. Tailwind CSS v4 では `leading-*` がレスポンシブな `text-*` に勝つ（v3 とカスケード優先順位が逆転している）

Tailwind CSS v3 では `text-{size}` ユーティリティが行間（line-height）を直接 CSS プロパティとして出力していたため、レスポンシブバリアント（`md:text-5xl` 等）が後から出力されて `leading-*` を上書きすることがあった。v4 では `text-*` の line-height が `var(--tw-leading, var(--text-*--line-height))` というカスタムプロパティ経由のフォールバック形式に変わり、`leading-*` が明示的に `--tw-leading` を設定するため、宣言順に関わらず `leading-*` が常に優先される。バージョンアップ時にこの優先順位の逆転に気づかず「効かなくなった」と誤診しないよう注意する。

**根拠**:
- v3 は `text-{size}` が `line-height` を直接代入するため、CSSの宣言順（レスポンシブバリアントが後に出力される）で上書きが発生していた
- v4 は `text-{size}` の line-height が `var(--tw-leading, var(--text-{size}--line-height))` というフォールバック形式になり、`leading-*` が `--tw-leading` カスタムプロパティを明示的に設定することで、宣言順ではなく変数の有無で優先順位が決まる構造に変わった

**コード例**:
```html
<h1 class="text-4xl font-bold leading-tight md:text-5xl lg:text-6xl">…</h1>
```
```css
/* Tailwind v4 が生成する CSS（抜粋） */
.text-6xl {
  font-size: var(--text-6xl);
  line-height: var(--tw-leading, var(--text-6xl--line-height));
}
.leading-tight {
  --tw-leading: var(--leading-tight);
  line-height: var(--leading-tight);
}
```

**アンチパターン**:
- Tailwind v3→v4 移行時に「`leading-*` が効かなくなった／急に効くようになった」を Tailwind のバグと誤診し、実際にはカスケード優先順位の仕様変更であることに気づかない

**出典引用**:
> "v4 では `leading-*` がレスポンシブな `text-*` に勝つ。v3 は逆で、後から出力されるレスポンシブ変種が行間を上書きしていた"
> ([Tailwind v4 で leading-* が勝つようになった](https://zenn.dev/ukintech/articles/tailwind-v4-leading-vs-responsive-text), セクション "なぜ変わったのか — 生成 CSS を見ると分かる") ※2026-08-23に実際にfetch成功

**バージョン**: Tailwind CSS v4+
**確信度**: 中（公式ツールのバージョン間挙動差を検証した単独記事、パターン1c採用）
**最終更新**: 2026-08-23

---

### 15. Tailwind CSS の Preflight は「タグ名で見た目を決める」習慣を意図的に壊す — 何がリセットされるかを把握してから外す

Tailwind CSS の Preflight（base layer）は `h1`〜`h6` の `font-size`/`font-weight` を `inherit` にリセットし、`ol`/`ul`/`menu` の `list-style` を `none` にし、全要素の `margin`/`padding` を 0 にする。これは「バグでリセットされている」のではなく、タグ名だけで見た目が決まる状態を防ぎ、スタイリングを常にユーティリティクラスで明示させるための設計。ただし `list-style: none` は VoiceOver 等のスクリーンリーダーからリスト要素の意味論を奪うため、`role="list"` を明示しないとアクセシビリティが壊れる。

**根拠**:
- ブラウザ既定の `h1` サイズ（2em 等）は多くの場合デザイナーのタイプスケールに存在せず、無自覚に使うとスケール体系が崩れる
- 「大きく見せたいから `h1` を使う」という動機は見た目上正しくても文書構造を破壊し、支援技術の利用者に影響する
- Preflight は margin/padding も含めて全称リセットするため、コンポーネント側は常に明示的なユーティリティクラスでスタイルを当てる前提になる
- `list-style: none` は見た目のリセットである一方、一部のスクリーンリーダー（VoiceOver など）ではリストの意味論も同時に失われるため、意味を残したい場合は `role="list"` の追加が必要

**コード例**:
```css
/* Tailwind CSS Preflight が実際に出力するリセット（抜粋） */
h1, h2, h3, h4, h5, h6 {
  font-size: inherit;
  font-weight: inherit;
}
ol, ul, menu {
  list-style: none;
}
*, ::after, ::before, ::backdrop, ::file-selector-button {
  margin: 0;
  padding: 0;
}
```
```html
<!-- list-style: none でVoiceOverのリスト読み上げが外れるため、意味を残すなら role="list" を明示する -->
<ul role="list">
  <li>One</li>
  <li>Two</li>
  <li>Three</li>
</ul>
```

**アンチパターン**:
- `<h1>` を「大きな見出しを出すタグ」として使い、Preflight のリセットに気づかず「なぜか大きくならない」と誤診する
- `list-style: none` だけ適用して `role="list"` を付け忘れ、スクリーンリーダー利用者からリストの構造情報を奪う

**出典引用**:
> "list-style: none はVoiceOverでの"リスト扱い"を外す"
> ([h1が大きくならないのはバグではなく、タグで見た目を決める癖を折る設計だった](https://zenn.dev/matsutake_prgrm/articles/preflight-breaks-the-habit-of-styling-by-tag), Zenn, セクション "ただし、意味まで無傷ではなかった") ※2026-09-05に実際にfetch成功

**バージョン**: Tailwind CSS v3+ (Preflight)
**確信度**: 中（公式ツールの base layer 挙動を検証した単独記事、パターン1c採用）
**最終更新**: 2026-09-05

---

### 16. CSS-in-JS をランタイムで解決させず、CSS Modules 等の静的抽出方式に移行する

CSS-in-JS ライブラリ（styled-components 等）はスタイルを実行時に生成・注入する（props に依存する動的なスタイルはレンダーごとに計算し、静的なスタイルも初回に生成してキャッシュする）ため、SSR とクライアント初期化の両方に実行時コストを持ち込む。GitHub は本番の CSS-in-JS を CSS Modules へ段階移行し、SSR 時間 55%減・コンポーネント初期化 25%高速化を達成した。

**根拠**:
- CSS-in-JS はスタイルを実行時に生成・注入する（動的なスタイルはレンダーのたびに計算する）ため、SSR・クライアント初期化の双方でJS実行コストが発生する
- CSS Modules はビルド時にスタイルを静的なCSSファイルへ抽出するため、ランタイムでのスタイル計算が不要になる
- 大規模移行は feature flag による段階的ロールアウト（社内→社員→一般ユーザー）と Visual Regression Testing での出力比較を組み合わせることで安全に進められる
- codemod や AI支援ツールによる自動書き換えで、数千箇所規模の移行も現実的な工数で実行できる
- 移行期間中はブリッジパッケージ（GitHub の例では `@primer/styled-react`）で移行済み・未移行のコンポーネントを共存させると、画面単位で段階的に切り替えられる

**コード例**:
```tsx
// Bad: CSS-in-JS は実行時にスタイルを生成・注入する（props に依存する場合はレンダーごとに計算する）
const Button = styled.button`
  padding: 8px 16px;
  border-radius: 4px;
`;

// Good: CSS Modules はビルド時に静的CSSへ抽出され、ランタイムコストがゼロになる
// Button.module.css
// .button { padding: 8px 16px; border-radius: 4px; }
import styles from './Button.module.css';
function Button() {
  return <button className={styles.button}>...</button>;
}
```

**アンチパターン**:
- 大規模な CSS-in-JS 移行を一括切り替えで行い、Visual Regression Testing なしでデプロイする（本番で見た目の差分に気づけない）
- feature flag を使わず全ユーザーに一斉ロールアウトし、問題発生時に切り戻せない状態を作る
- 性能上の問題が出ていない小規模なコードベースで既存の CSS-in-JS 基盤を書き換える（移行コストも大きく、投資対効果が出るのは大規模化してから）

**出典引用**:
> "With CSS Modules, styles would be authored in a CSS file alongside the JavaScript source for the component."
> ([Improving site performance by shipping more CSS](https://github.blog/engineering/architecture-optimization/improving-site-performance-by-shipping-more-css/), GitHub Blog, セクション "Introducing CSS (Modules)") ※2026-09-25に実際にfetch成功

**バージョン**: フレームワーク非依存（CSS Modules は Webpack/Vite 等のバンドラでネイティブサポート）
**確信度**: 中（公式 GitHub Engineering Blog の 1 記事）
**最終更新**: 2026-10-25

---

### 17. スクロール連動の表示アニメーションは JavaScript ではなく `animation-timeline: scroll()` / `view()` で書き、`animation` 一括指定の後に置く

Scroll-driven Animations（`animation-timeline` / `animation-range`）は 2026 年 10 月に Baseline（Newly available）になった。スクロールで要素をフェードインさせる・読了プログレスバー・スクロール量でヘッダー背景を切り替える、といった演出は scroll イベントや IntersectionObserver + クラス付け替え、AOS のようなライブラリを使わず CSS だけで書く。`animation` 一括指定は `animation-timeline` を `auto` にリセットするため、`animation-timeline` は必ず一括指定より後に書く。Newly available なので、演出は `@supports` と `prefers-reduced-motion` の内側に入れ、未対応ブラウザでは「演出なしで最初から読める」状態を既定にする。

**根拠**:
- MDN の `animation-timeline` は「Baseline 2026 / Newly available（2026 年 10 月以降、最新のブラウザで動作）」と表示しており、Firefox 159 で Scroll-driven Animations が既定で有効になった
- `animation-timeline` は `animation` 一括指定に reset-only の値として含まれる。一括指定を後に書くと `auto`（時間ベース）に戻り、スクロールに連動せずページ表示時に 1 回再生されて終わる（MDN 明記。記事も Chrome で同じ症状を確認）
- `view()` は最も近い祖先のスクロールコンテナを基準にする。はみ出しを隠すために親へ `overflow: hidden` を付けると親がスクロールコンテナになり、子の `view()` がページのスクロールを見なくなる。隠すだけなら `overflow: clip` を使う（記事の検証）
- 未対応ブラウザで「スクロール前用の特別な見た目」（透明ヘッダーなど）が既定スタイルだと、そのまま残って読めなくなる。既定スタイルはスクロール後の見た目にし、対応ブラウザでだけ `from` キーフレームで初期状態を作る（記事の検証）
- JavaScript とライブラリの読み込みが不要になる（記事の比較では AOS 2.3.4 は gzip 後に JS 約 4.7KB + CSS 約 2.2KB）。時間ではなくスクロール量で進むので、「遅延」は `animation-range` の開始位置をずらして表現する

**コード例**:
```css
/* Good: 未対応・視差効果を減らす設定では演出なし（最初から表示） */
@keyframes fade-up {
  from { opacity: 0; transform: translateY(60px); }
}
@keyframes grow-progress {
  from { transform: scaleX(0); }
}

@supports (animation-timeline: view()) {
  @media (prefers-reduced-motion: no-preference) {
    .fade-up {
      animation: fade-up linear both;   /* 一括指定を先に */
      animation-timeline: view();       /* 後に書く（一括指定が auto にリセットするため） */
      animation-range: entry 0% cover 30%;
    }
    .fade-up.delay-1 { animation-range: entry 10% cover 40%; } /* 遅延は開始位置で表す */

    .progress {
      transform-origin: 0 50%;          /* 左端から伸ばす */
      animation: grow-progress linear both;
      animation-timeline: scroll(root); /* ページ全体のスクロール量 */
    }
  }
}

/* Good: はみ出しを隠すだけなら clip（スクロールコンテナにならない） */
.hero { overflow: clip; }

/* Bad: animation-timeline を一括指定より前に書く → 時間ベースに戻り、表示時に 1 回再生されて終わる */
.sample {
  animation-timeline: view();
  animation: fade-up 1s linear both;
}

/* Bad: overflow: hidden の子で view() を使う → 親自身がスクロールコンテナになり、ページのスクロールに連動しない */
/* .hero { overflow: hidden; } */
```

**アンチパターン**:
- スクロール位置を scroll イベントで読み、クラスを付け替えて表示アニメーションを起動する（CSS で書けるようになった）
- `@supports` なしで `from { opacity: 0 }` 系の演出を当て、未対応環境での表示を確認しない
- `prefers-reduced-motion` を確認せずに視差効果（パララックス）を入れる（`web-standards/accessibility.md` Rule #8 も参照）

**出典引用**:
> "The animation-timeline property is included in the animation shorthand as a reset-only value."
> ([animation-timeline - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-timeline), セクション "Description") ※2026-11-12に実際にfetch成功

> "Since October 2026, this feature works across the latest devices and browser versions."
> ([animation-timeline - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-timeline), Baseline 表示) ※2026-11-12に実際にfetch成功

> "Scroll-driven animations are now enabled by default."
> ([Firefox 159 release notes for developers](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/159), セクション "CSS") ※2026-11-12に実際にfetch成功

> "animation-timeline は、animation の一括指定より後に書けば大丈夫です。"
> ([【CSSだけ】スクロールでふわっと表示するアニメーションを作る](https://zenn.dev/h_aso/articles/css-scroll-driven-animations-baseline), セクション "気をつけたいこと1：animation-timelineを書く順番") ※2026-11-12に実際にfetch成功

**出典**:
- [animation-timeline - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-timeline) (MDN、Baseline 2026・reset-only・`view()` は最も近い祖先のスクロールコンテナを基準にする) ※2026-11-12 fetch
- [Firefox 159 release notes for developers](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/159) (MDN、Firefox 159 で Scroll-driven Animations が既定で有効) ※2026-11-12 fetch
- [【CSSだけ】スクロールでふわっと表示するアニメーションを作る](https://zenn.dev/h_aso/articles/css-scroll-driven-animations-baseline) (Zenn、AOS の置き換え実装と、書く順番・`overflow: hidden`・未対応ブラウザの初期状態の 3 つの落とし穴を Chrome / Firefox 149 で検証) ※2026-11-12 fetch

**バージョン**: Baseline 2026（Chrome / Safari / Firefox 159+ の最新版）
**確信度**: 高（MDN で確認。`overflow: hidden` と初期状態の落とし穴は記事の検証）
**最終更新**: 2026-11-12

---

### 18. はみ出しを切り取るだけなら `overflow: hidden` ではなく `overflow: clip` を使い、子孫の `position: sticky` を壊さない

`position: sticky` は、実際にスクロールするかどうかに関係なく、最も近い「スクロールの仕組みを持つ祖先」（`overflow` が `hidden` / `scroll` / `auto` / `overlay`）に対して貼り付く。角丸からの画像のはみ出し対策などで共通コンポーネントに `overflow: hidden` を足すと、その内側の sticky 要素はスクロールしないその要素に貼り付き、ビューポートに追従しなくなる。切り取りが目的なら、スクロールコンテナを作らない `overflow: clip` を使う。

**根拠**:
- `overflow: hidden` と `clip` はどちらもはみ出しを切り取るが、`clip` はスクロールコンテナを作らないため、ブラウザが最も近いスクロールコンテナの祖先を探すときに飛ばされる（MDN）
- sticky の基準は「最も近い実際にスクロールしている祖先」ではなく「スクロールの仕組みを持つ最も近い祖先」である（MDN）。このため sticky 要素のファイルを変更しなくても、別ファイルの共通コンポーネントへの `overflow: hidden` 追加だけで sticky が効かなくなり、警告も出ない（記事）
- `clip` ではプログラムからのスクロール（`scrollTop` の代入など）もできない（MDN）。切り取った領域をスクロールさせたい、またはスクロールコンテナとして扱いたい場合は `hidden` / `auto` のままにする
- `clip` は新しいブロック整形コンテキスト（BFC）も作らない（MDN）。`hidden` で float を内包したり子のマージン相殺を止めたりしていた要素を `clip` に置き換えるとレイアウトが変わるため、BFC が要るなら `display: flow-root` を併用する。また `clip` で切り取られた範囲にあるフォーカス可能な要素は、フォーカスしても見える位置にスクロールされない（MDN）
- `animation-timeline: view()` / `scroll()`（既定の `nearest`）も最も近い祖先のスクロールコンテナを基準にするため、`overflow: hidden` の祖先があると同じようにページのスクロールに連動しなくなる（#17）
- sticky が効かないときは、sticky 要素の各祖先の `getComputedStyle(el).overflow` を確認すると原因の祖先を特定できる（記事）
- `clip` も `hidden` と同じく、境界に接した子の外側に描かれるフォーカスリング（`box-shadow` / `outline`）を切り落とす。Card と Button が単体では正しくても、余白なしの Card に Button を置くとリングが消え、computed style の確認だけでは見つからなかったと報告されている（WCAG 2.4.7）。リングの太さ以上の余白を取るか、`overflow-clip-margin` で切り取り境界を広げる（MDN では Limited availability で、全ブラウザでは効かない）

**コード例**:
```css
/* Good: 角丸からのはみ出しだけを切り取る。スクロールコンテナを作らないので内側の sticky はページに追従する */
.card {
  border-radius: 16px;
  overflow: clip;
}
.card .jump-bar {
  position: sticky;
  top: 0;
}

/* Bad: .card がスクロールコンテナになり、.jump-bar はスクロールしない .card に貼り付く（ページに追従しない） */
.card {
  border-radius: 16px;
  overflow: hidden;
}
```

```js
// sticky が効かない原因の祖先を探す（DevTools のコンソールで実行）
let el = document.querySelector('.jump-bar').parentElement;
while (el) {
  const { overflow } = getComputedStyle(el);
  if (/hidden|scroll|auto|overlay/.test(overflow)) console.log(el, overflow); // clip はスクロールコンテナにならないので除く
  el = el.parentElement;
}
```

**アンチパターン**:
- 共通コンポーネント（Card / Panel 等）に「念のため」 `overflow: hidden` を付ける
- sticky が効かない原因を `top` の指定や `z-index` に求め、祖先の `overflow` を確認しない

**出典引用**:
> "With both hidden and clip, the overflow gets clipped, but overflow: clip doesn't create a scroll container, so clipped elements are skipped when the user agent goes up the DOM tree looking for the nearest ancestor scroll container."
> ([overflow - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow), セクション "Understanding overflow values") ※2026-11-15に実際にfetch成功

> "the CSS Overflow spec defines `clip` so that it never creates a scroll container."
> ([overflow: hidden breaks position: sticky. overflow: clip doesn't.](https://dev.to/parsajiravand/overflow-hidden-breaks-position-sticky-overflow-clip-doesnt-2ilh), セクション "The fix that doesn't ask you to restructure anything") ※2026-11-15に実際にfetch成功

**出典**:
- [overflow - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow) (MDN、`clip` はスクロールコンテナを作らずプログラムからのスクロールも不可) ※2026-11-15に実際にfetch成功
- [position - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/position) (MDN、sticky はスクロールの仕組みを持つ最も近い祖先に貼り付く) ※2026-11-15に実際にfetch成功
- [overflow: hidden breaks position: sticky. overflow: clip doesn't.](https://dev.to/parsajiravand/overflow-hidden-breaks-position-sticky-overflow-clip-doesnt-2ilh) (dev.to、共通コンポーネントの `overflow: hidden` で sticky が壊れる事例と調べ方) ※2026-11-15に実際にfetch成功
- [overflow - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow) (MDN、`clip` は新しい整形コンテキストを作らない・切り取られたフォーカス可能な要素はスクロールで見える位置に出ない) ※2026-11-22 確認
- [Block formatting context - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Display/Block_formatting_context) (MDN、`overflow` が `visible` / `clip` 以外のブロック要素と `display: flow-root` が BFC を作る) ※2026-11-22 確認
- [view() - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-timeline/view) / [scroll() - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-timeline/scroll) (MDN、どちらも最も近い祖先のスクロールコンテナを基準にする) ※2026-11-22 確認
- [AI 生成したコンポーネントの単体のテストだけではアクセシビリティ違反を見つけられなかった…。](https://qiita.com/tanimoto-hikari/items/5c89d8335790aa687161) (Qiita、`overflow: clip` の Card 内で Button のフォーカスリングが消えた事例と、余白・内側のリング・`overflow-clip-margin` の対処) ※2026-12-20に実際にfetch成功
  > "computed style は、Button にどの CSS が適用されたかを確認するうえで有効です。しかし、そのピクセルが祖先要素にクリップされず、最終的に見えることまでは保証しません。"
  > (セクション "computed style が正しくても表示が正しいとは限らない")
- [overflow-clip-margin - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow-clip-margin) (MDN、`overflow: clip` の要素が切り取られる前にどこまで描けるかを決める。Baseline ではない) ※2026-12-20に実際にfetch成功

**バージョン**: `overflow: clip` は Chrome 90+ / Firefox 81+ / Safari 16+（MDN browser-compat-data）
**確信度**: 高（挙動は MDN。事例と調べ方は個人記事）
**最終更新**: 2026-12-20

---

### 19. 数値・長さ・色を `data-*` 属性から CSS に渡すときは型付き `attr()` を使い、`@supports` で未対応ブラウザ向けの代替を残す

`attr()` は `content` 以外のプロパティでも使えるようになり、`attr(data-value type(<number>), 0)` や `attr(data-size px, 0px)` のように属性値を数値・長さ・色・`<custom-ident>` として解釈できる。要素ごとに値が違うだけのスタイルは、インラインスタイルや要素ごとのクラス・`:nth-child()` を並べず、属性 1 つと CSS ルール 1 つで書く。未対応ブラウザでは宣言全体が無効になるため、MDN の `@supports (x: attr(x type(*)))` で検出して代替を用意する。

**根拠**:
- MDN: `<attr-type>` には `raw-string`・`type(<syntax>)`・単位（`%` や `px`・`rem`・`deg`・`s` など）を書ける。省略すると従来どおり文字列（`raw-string`）として扱われ、属性が無いか型に合わないときは `<fallback-value>` が使われる
- 単位を書く形（`attr(data-w px)`）は属性値が単位なしの数値であることを前提とする。`data-w="50px"` のように単位付きの値はフォールバックになるので、その場合は `type(<length>)` を使う（記事の検証）
- 型を書かない `width: attr(data-w)` は文字列を返すので宣言が無効になり、既定値に戻る。「効かない」原因の多くはこれと報告されている
- MDN: `attr()` を使った値は "attr()-tainted" として扱われ、`url()` の中で使うと宣言が無効になる（セキュリティ上の制約。`type(<url>)` も使えない）。画像の切り替えには使えない
- MDN browser-compat-data（`css.types.attr.type_function`）: Chrome 133 / Firefox 155 / Safari 27.3 で対応。MDN の注記では `content` 以外での利用はまだ実験的扱いのため、代替を残す

**コード例**:
```html
<!-- 値は属性だけに持たせ、読み上げ用の値は aria-label にも書く -->
<button class="bar" data-value="64" data-hue="200" aria-label="64"></button>
```

```css
/* Good: 属性を型付きで読み、要素ごとの値をルール 1 つで扱う */
@supports (x: attr(x type(*))) {
  .bar {
    --v: attr(data-value type(<number>), 0);
    --hue: attr(data-hue type(<number>), 30);
    height: calc(var(--v) * 1%);
    background: oklch(0.7 0.15 var(--hue));
  }
}

/* 未対応ブラウザ: JS で style 属性やカスタムプロパティを設定するなどの代替 */
@supports not (x: attr(x type(*))) {
  .bar { height: var(--v-fallback, 50%); }
}

/* Bad: 型を書かないと文字列になり、宣言ごと無効になる */
.bar { height: attr(data-value); }

/* Bad: attr() の値は url() で使えない（宣言が無効になる） */
.icon { background-image: url(attr(data-icon)); }
```

**アンチパターン**:
- 単位付きの属性値（`"50px"`）に単位形式（`attr(data-w px)`）を使う
- `content: attr(...)` で表示した文字だけに意味のある値を持たせる（記事は生成コンテンツを値の唯一の置き場所にしないよう勧めている。`aria-label` などにも書く）

**出典引用**:
> "Values that use attr() get marked as attr()-tainted, and using them as or in a <url> makes a declaration become "invalid at computed value time" (IACVT)."
> ([attr() CSS function - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/attr), セクション "Limitations and security") ※2026-11-23に実際にfetch成功

> "A unit means "the attribute is a bare number"."
> ([Typed CSS attr(): HTML attributes that style anything](https://dev.to/richicodes/typed-css-attr-html-attributes-that-style-anything-2kfj), セクション "Browser support and gotchas") ※2026-11-23に実際にfetch成功

**出典**:
- [attr() CSS function - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/attr) (MDN、`<attr-type>` の構文・フォールバック・attr()-tainted・`@supports` での機能検出) ※2026-11-23 fetch
- [mdn/browser-compat-data `css/types/attr.json`](https://github.com/mdn/browser-compat-data/blob/main/css/types/attr.json) (MDN BCD、`type_function` の対応バージョン) ※2026-11-23 fetch
- [Typed CSS attr(): HTML attributes that style anything](https://dev.to/richicodes/typed-css-attr-html-attributes-that-style-anything-2kfj) (dev.to、単位形式と `type(<length>)` の違い・型なしで無効になる例の検証) ※2026-11-23 fetch

**バージョン**: Chrome 133+ / Firefox 155+ / Safari 27.3+（型付き `attr()`、MDN BCD）
**確信度**: 中（構文と制約は MDN。単位形式のつまずきは単一記事の検証。`content` 以外での利用は MDN 上で実験的扱い）
**最終更新**: 2026-11-23

---

### 20. 固定ヘッダーがあるページでは `html` に `scroll-padding-top` をヘッダー高さと同じ変数で指定し、ページ内リンクとフォーカスの移動先を隠さない

`position: sticky` / `fixed` のヘッダーがあると、`#id` へのページ内リンクや `scrollIntoView()` で移動した見出しがヘッダーの裏に入る。スクロールコンテナー（ページ全体なら `html`）に `scroll-padding-top` を指定して「上から N px は見えない領域」とブラウザーに伝え、その値はヘッダーの高さと同じ CSS 変数から読む。要素ごとに `scroll-margin-top` を付ける方法は、`id` を持つ要素の種類が増えるたびに漏れるので、特定の要素だけ余白を足したいときの補助に使う。

**根拠**:
- MDN は `scroll-padding-top` を、スクロールポートの「最適な表示領域」の上端のオフセットと定義し、固定配置のツールバーなどで隠れる領域を除外するためのプロパティとしている（Baseline: Widely available）
- `scroll-margin-top` を `h2` だけに付けると、`id` を持つ `h3` / `dt` / `div` への移動ではまた隠れる。CMS で本文を入力するサイトではどの要素に `id` が付くかを制作側で制御できない、と報告されている
- Chromium 158 での検証では、ヘッダーの裏（上端から 20px）にあるリンクへ Shift+Tab でフォーカスを移したとき、指定なしではスクロールせずフォーカスリングが隠れたままで、`html { scroll-padding-top: 64px }` でリンクが見える位置までスクロールした、と報告されている（WCAG 2.2 の達成基準 2.4.11 Focus Not Obscured (Minimum)（AA）に関わる）。`h2 { scroll-margin-top: 64px }` だけの場合はリンクが隠れたままだった
- ブレークポイントでヘッダーの高さを変えたのに `scroll-padding-top` を固定値のまま残すと、見出しの上部が部分的に隠れ、確認時に見落としやすい（PC でヘッダー 88px・指定 64px で 24px 隠れた例）。お知らせ帯などで内容によってヘッダーの高さが変わる場合は、`ResizeObserver`（`browser-apis.md` Rule #2）で実測した高さを変数に書き戻す
- 見出しの前に空要素を置いて負のマージンでずらす方法や、クリックを横取りして `window.scrollTo()` で位置を計算する古い対処が残っていると余白が二重になるので、先に外す

**コード例**:
```css
/* Good: ヘッダーの高さとスクロールの余白を同じ変数から読む */
:root {
  --header-h: 64px;
}
@media (min-width: 768px) {
  :root {
    --header-h: 88px;
  }
}
.site-header {
  position: sticky;
  top: 0;
  height: var(--header-h);
}
html {
  scroll-padding-top: var(--header-h);
}

/* Bad: 見出しにだけ付ける（id 付きの他要素やフォーカス移動では隠れる） */
h2 {
  scroll-margin-top: 64px;
}
```

```ts
// 内容で高さが変わるヘッダー: 実測値を変数に反映する
const header = document.querySelector<HTMLElement>('.site-header')
if (header) {
  new ResizeObserver(([entry]) => {
    const h = entry.borderBoxSize[0].blockSize
    document.documentElement.style.setProperty('--header-h', `${h}px`)
  }).observe(header)
}
```

**アンチパターン**:
- ヘッダーの高さと `scroll-padding-top` を別々の固定値で管理する
- 負のマージンのダミー要素や `scrollTo()` の補正を残したまま `scroll-padding-top` を足す（二重の余白）
- 見出しへのジャンプだけ確認して、キーボードのフォーカス移動を確認しない

**出典引用**:
> "This allows the author to exclude regions of the scrollport that are obscured by other content (such as fixed-positioned toolbars or sidebars)"
> ([scroll-padding-top - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-padding-top), セクション "scroll-padding-top CSS property"（冒頭の定義）) ※2026-11-24に実際にfetch成功

> "フォーカスまで考えると、scroll-padding-topを基本にする理由がひとつ増えます。"
> ([ページ内リンクの見出しが固定ヘッダーに隠れるので、scroll-padding-topとヘッダー高さの変数で直す](https://zenn.dev/nadarakainc/articles/55671503799398), セクション "キーボードで移動したときも、ヘッダーの裏に残る") ※2026-11-24に実際にfetch成功

**出典**:
- [scroll-padding-top - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-padding-top) (MDN、スクロールポートの最適な表示領域のオフセット・固定配置の要素で隠れる領域の除外) ※2026-11-24 fetch
- [scroll-margin-top - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-margin-top) (MDN、スナップ対象の要素側の余白) ※2026-11-24 fetch
- [ページ内リンクの見出しが固定ヘッダーに隠れるので、scroll-padding-topとヘッダー高さの変数で直す](https://zenn.dev/nadarakainc/articles/55671503799398) (Zenn、Playwright 1.63 / Chromium 158 でのフラグメント移動・フォーカス移動の実測) ※2026-11-24 fetch

**バージョン**: 全モダンブラウザー（`scroll-padding` は Baseline Widely available。フォーカス移動の挙動は Chromium 158 でのみ実測）
**確信度**: 高（プロパティの役割は MDN。フォーカス移動の挙動は単一記事の Chromium 実測）
**最終更新**: 2026-11-24

---

### 21. `<dialog>` / popover の開閉アニメーションは JavaScript で `display` を待たず、`transition-behavior: allow-discrete` と `@starting-style`（モーダルは `overlay` も）で書く

閉じた `<dialog>` は `display: none` で、`display` は中間値を持たない離散プロパティなので、`opacity` だけに transition を付けても開閉の瞬間に切り替わってしまう。`transition` に `display ... allow-discrete` を加えて離散プロパティを遷移に参加させ、表示直後の 1 フレーム目の値は `@starting-style` で与える。トップレイヤーに出るモーダル `<dialog>` / popover は `overlay ... allow-discrete` も並べ、閉じるアニメーションが終わるまでトップレイヤーからの削除を遅らせる。

**根拠**:
- 初回のスタイル更新と、`display` が `none` から別の値に変わるときは既定で transition が発火しない。この「前の状態が無い」要素の開始値を与えるのが `@starting-style`（MDN）
- `allow-discrete` を付けた `display` は、`none` → 表示値では 0% の時点で、表示値 → `none` では 100% の時点で切り替わるため、開閉どちらでも遷移の全期間にわたって要素が表示される（MDN）。付けないと `display` が即座に切り替わり、`opacity` が動く前に要素が消える（記事）
- `@starting-style` は元のルール（`dialog[open]`）と詳細度が同じなので、元のルールより**後ろ**に書く。前に書くと元のスタイルが勝ち、遷移の開始値にならない（MDN）
- `overlay` は作者が値を設定できないプロパティだが、transition の対象に含めるとトップレイヤーからの削除が遅延され、閉じるアニメーション中に背景（`::backdrop`）が先に消えたり、ページ上の要素に上から描画されたりするのを防げる（MDN）
- 対応状況: `@starting-style` と `transition-behavior` は Baseline 2024 だが、`display: none` へ戻る側の遷移は Firefox が未対応で閉じるときは即座に消え、transition での `overlay` は現状 Chromium のみと報告されている（記事）。MDN でも `overlay` は Baseline ではない。いずれも未対応時は即時切り替えに落ちるだけで、開閉自体は壊れない

**コード例**:
```css
/* Good: display と overlay を allow-discrete で遷移に参加させ、@starting-style は元のルールの後ろに書く */
dialog {
  opacity: 0;
  transform: translateY(10px) scale(0.97);
  transition:
    opacity 0.35s ease,
    transform 0.35s ease,
    overlay 0.35s allow-discrete,
    display 0.35s allow-discrete;
}
dialog[open] {
  opacity: 1;
  transform: translateY(0) scale(1);
}
@starting-style {
  dialog[open] {
    opacity: 0;
    transform: translateY(10px) scale(0.97);
  }
}

/* 背景も同じ形にする */
dialog::backdrop {
  background-color: rgb(0 0 0 / 0);
  transition:
    background-color 0.35s ease,
    overlay 0.35s allow-discrete,
    display 0.35s allow-discrete;
}
dialog[open]::backdrop {
  background-color: rgb(0 0 0 / 45%);
}
@starting-style {
  dialog[open]::backdrop {
    background-color: rgb(0 0 0 / 0);
  }
}

/* Bad: opacity だけを遷移させる（display が即座に切り替わり、開閉ともアニメーションしない） */
dialog {
  opacity: 0;
  transition: opacity 0.35s ease;
}
dialog[open] {
  opacity: 1;
}

/* Bad: @starting-style を元のルールより前に書く（詳細度が同じなので後ろの dialog[open] が勝ち、開始値にならない） */
@starting-style {
  dialog[open] { opacity: 0; }
}
dialog[open] { opacity: 1; }
```

**アンチパターン**:
- 要素を挿入 → 強制リフロー → クラス付与 → `transitionend` を待って削除、という JavaScript の手順で開閉アニメーションを組む
- モーダル `<dialog>` の transition に `overlay` を含めず、閉じるアニメーション中に `::backdrop` だけ先に消える状態を放置する

**出典引用**:
> "The @starting-style at-rule and the "original rule" have the same specificity. To ensure that starting styles get applied, include the @starting-style at-rule after the "original rule"."
> ([@starting-style - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/@starting-style), セクション "Description") ※2026-11-28に実際にfetch成功

> "Without allow-discrete, display flips instantly, the element leaves the screen before opacity moves, and the exit animation exists only on paper."
> ([Animating a dialog in and out with transition-behavior and @starting-style](https://dev.to/nayemalam/animating-a-dialog-in-and-out-with-transition-behavior-and-starting-style-4go7), セクション "three states, not two") ※2026-11-28に実際にfetch成功

**出典**:
- [@starting-style - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/@starting-style) (MDN、初回スタイル更新で transition が発火しない理由・詳細度と記述順) ※2026-11-28 fetch
- [transition-behavior - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/transition-behavior) (MDN、`display` が 0% / 100% で切り替わる例外) ※2026-11-28 fetch
- [overlay - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/overlay) (MDN、トップレイヤーからの削除の遅延・Baseline ではない) ※2026-11-28 fetch
- [Animating a dialog in and out with transition-behavior and @starting-style](https://dev.to/nayemalam/animating-a-dialog-in-and-out-with-transition-behavior-and-starting-style-4go7) (dev.to、`<dialog>` と `::backdrop` の完全な例・ブラウザごとの対応差) ※2026-11-28 fetch

**バージョン**: `@starting-style` / `transition-behavior` は Baseline 2024（記事: Chrome 117、Firefox 129、Safari 17.5）。`display: none` へ戻る遷移と `overlay` の遷移はブラウザにより未対応
**確信度**: 高（挙動・記述順は MDN。ブラウザごとの対応差は単一記事の報告）
**最終更新**: 2026-11-28

---

### 22. 入力に合わせて伸びる `<textarea>` / `<input>` は JavaScript で高さを測らず `field-sizing: content` で書き、`min-*` / `max-*` で上下限を付ける

`input` イベントで `scrollHeight` を測って `style.height` を書き換える自動伸長は、`field-sizing: content` に置き換える。サイズの上下限は `rows` / `size` 属性や固定の `height` ではなく、`min-block-size` / `max-block-size`（`min-height` / `max-height`）などで指定し、上限に達したらスクロールさせる。

**根拠**:
- `field-sizing: content` はフォーム部品の既定の推奨サイズを上書きし、入力に合わせて縮み・伸びる。`<textarea>` は幅が制約されると高さ方向に伸び、高さの制約に達するとスクロールバーを出す（MDN）
- `field-sizing: content` を指定した `<textarea>` では `rows` / `cols`、テキスト系 `<input>` では `size` 属性が効かない。初期の高さを `rows` で決めていた既存コードは、`min-block-size` などの CSS に移す（MDN）
- 固定の `width` / `height` を指定すると固定サイズに戻ってしまう。`min-width` / `max-width` などの上下限と組み合わせるのが有効（MDN）
- MDN では Baseline 2026（2026 年 6 月から主要ブラウザの最新版で利用可能）。Qiita の記事は 2026-12-03 時点の対応を Chrome / Edge 123 以降・Firefox 152 以降・Safari / iOS Safari 26.2 以降としている。古いブラウザでは通常の固定サイズの入力欄として表示されるだけなので、上限の `max-block-size` + `overflow: auto` があれば入力は続けられる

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

**出典引用**:
> "rows and cols attributes modify the default preferred size of a <textarea>. As a result, rows/cols have no effect on <textarea> elements with field-sizing: content set."
> ([field-sizing - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/field-sizing), セクション "Elements affected by field-sizing: content") ※2026-12-05に実際にfetch成功

> "field-sizing: content を指定すると、入力した内容に合わせて欄の高さが変わります！"
> ([2026年の CSS の進化はすごい！textarea 勝手に伸びるようになったんやで！](https://qiita.com/tanimoto-hikari/items/92eb671c776f51e1bf6a), セクション "入力した分だけ textarea が伸びる field-sizing") ※2026-12-05に実際にfetch成功

**出典**:
- [field-sizing - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/field-sizing) (MDN、Baseline 2026・対象要素・`rows` / `cols` / `size` が無効になる・固定サイズとの干渉) ※2026-12-05 fetch
- [2026年の CSS の進化はすごい！textarea 勝手に伸びるようになったんやで！](https://qiita.com/tanimoto-hikari/items/92eb671c776f51e1bf6a) (Qiita、`scrollHeight` で高さを測る従来実装からの置き換え例とブラウザ対応状況) ※2026-12-05に実際にfetch成功

**バージョン**: CSS Form Control Styling Level 1 / MDN で Baseline 2026
**確信度**: 高（プロパティの挙動は MDN。ブラウザのバージョン番号は単一記事の報告）
**最終更新**: 2026-12-05

---

### 23. 画面の高さに合わせる要素は `100vh` ではなく `svh` / `lvh` / `dvh` を用途で選び、ファーストビューは `min-height: 100svh` で書く

モバイルブラウザの `vh` はアドレスバーが引っ込んだ「最大の」ビューポート（`lvh`）と同じなので、ページを開いた直後は `100vh` の要素の下端がツールバーに隠れる。ページと一緒にスクロールするファーストビューは、値が固定で揺れない `svh`（ツールバー表示時の最小ビューポート）で `min-height` を指定する。常に画面にぴったり合わせる必要がある全画面メニュー・モーダルだけ `dvh` を使い、スクロールする要素には `dvh` を使わない。

**根拠**:
- MDN は、現状すべての既定のビューポート単位（`vh`・`vw` など）が large viewport の単位（`lvh`・`lvw` など）と同じだとしている。ツールバーが表示されている間は、`100vh` の要素の一部が隠れる
- `sv*` / `lv*` はビューポート自体がリサイズされない限り固定で安定する一方、`dv*` はスクロール中にツールバーが出入りするたびに値が変わり、コンテンツのリサイズによる UI の劣化と性能低下を招きうる（MDN）
- 中身が 1 画面より高くなる（小さい端末・横向き）ことはよくあるため、`height` で固定すると中身がはみ出す・切れる。`min-height` なら最低 1 画面ぶんを確保しつつ下へ伸びる（Qiita 記事）
- 幅にも `svw` / `lvw` / `dvw`、`vmin` / `vmax` にも `svmin` / `dvmax` などの対応単位がある（MDN）

**コード例**:
```css
/* Good: ページと一緒にスクロールするファーストビュー — 開いた直後に下端が隠れず、スクロールで揺れない */
.firstview {
  min-height: 100vh;   /* 小さなビューポート単位に未対応の古いブラウザ向けフォールバック */
  min-height: 100svh;
}

/* Good: 画面に固定する全画面メニュー — ツールバーの出入りに追従させる */
.drawer {
  position: fixed;
  inset: 0 auto 0 0;
  height: 100dvh;
}

/* Bad: 開いた直後はツールバーぶん下端が隠れる（vh は lvh と同じ） */
.firstview {
  height: 100vh;
}

/* Bad: スクロールのたびに高さが変わり、下のコンテンツが押し上げ・押し下げされる */
.firstview {
  min-height: 100dvh;
}
```

**アンチパターン**:
- ページ内でスクロールしていくセクションに `dvh` を使い、スクロール中のレイアウト揺れを生む
- `height: 100svh` で固定し、横向きや小さい端末で中身を切ってしまう

**出典引用**:
> "Currently, all default viewport units (vh, vw, etc.) are equivalent to their large viewport counterparts (lvh, lvw, etc.)."
> ([<length> - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/length), セクション "Relative length units based on viewport") ※2026-12-11に実際にfetch成功

> "using viewport-percentage units based on the dynamic viewport size can cause the content to resize while a user is scrolling a page."
> ([<length> - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/length), セクション "Relative length units based on viewport") ※2026-12-11に実際にfetch成功

> "ファーストビューのようにページの中でスクロールしていく要素には、svh がいちばん無難です。"
> ([スマホで 100vh がはみ出す問題と、svh・lvh・dvh の違い](https://qiita.com/hey_miii/items/4ea71ab1604a59383eb4), セクション "どれを使えばいい？") ※2026-12-11に実際にfetch成功

**バージョン**: CSS Values and Units Level 4（`svh` / `lvh` / `dvh`）
**確信度**: 高（単位の定義と挙動は MDN）
**最終更新**: 2026-12-11

---

### 24. 背景色に追従する文字色は JavaScript で輝度を計算せず `contrast-color()` で決め、中間の明るさの背景には使わない

ユーザーが選ぶ色・テーマ切り替え・スクロールで変わる背景など、背景色が実行時に決まる要素の文字色は、JavaScript で相対輝度を計算して切り替えず、CSS の `contrast-color()` に背景色を渡して決める。返るのは `white` か `black` のどちらかだけなので、`contrast-color()` を使う背景はデザイントークンの段階で「十分に明るい色」か「十分に暗い色」に寄せておき、中間の明るさの背景（青・赤などの中間トーン）には使わない。未対応ブラウザ向けに、先に固定の文字色を宣言しておく。

**根拠**:
- MDN によると `contrast-color()` は引数の色に対して `white` と `black` のうちコントラストが大きい方を返し、同点なら `white` を返す。コントラストの算出方法はブラウザに任されている
- MDN は、WCAG AA（4.5:1）を満たしても読みやすいとは限らず、中間トーンの背景では白黒どちらでも十分なコントラストにならないと警告している（例: `#2277d3` では黒が返るが小さい文字では読みにくい）
- 記事の検証でも `#317CFF` では黒 5.45:1 / 白 3.84:1 で黒が返るが、白の方が読みやすく感じると報告されている。`contrast-color()` は「どちらがより大きいか」を選ぶだけで、可読性を保証しない（コントラスト比の基準そのものは `web-standards/accessibility.md` #3）
- MDN で Baseline 2026（Newly available）。古いブラウザは宣言ごと無視するため、直前に固定色を書いておけば代替になる

**コード例**:
```css
/* Good: 背景色のトークンを 1 つ持ち、文字色は contrast-color() に任せる */
:root {
  --button-color: lightblue;
}

button {
  background-color: var(--button-color);
  color: #000; /* contrast-color() 未対応ブラウザ向け */
  color: contrast-color(var(--button-color));
}

/* Good: 未対応時に代替の配色ペアへ切り替えたい場合は @supports で分岐する */
@supports not (color: contrast-color(red)) {
  button {
    color: var(--button-text-fallback);
  }
}
```

```css
/* Bad: 中間トーンの背景に contrast-color() を当てる（#2277d3 では黒が返り、小さい文字が読みにくい） */
.badge {
  background-color: #2277d3;
  color: contrast-color(#2277d3);
}
```

```ts
// Bad: 背景色ごとに JavaScript で輝度を計算して文字色を切り替える
el.style.color = luminance(bg) > 0.5 ? '#000' : '#fff';
```

**アンチパターン**:
- `contrast-color()` が返した色を「WCAG を満たした」とみなし、コントラスト比の検査を省く
- フォールバックの固定色を書かず、未対応ブラウザで文字色が継承色のまま背景に埋もれる

**出典引用**:
> "The contrast-color() function returns a value of white or black, depending on which value has the greatest contrast with the input color. If both white and black have the same contrast with the input color, white is returned."
> ([contrast-color() - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/contrast-color), セクション "Description") ※2026-12-13に実際にfetch成功

> "Mid-tone background colors generally don't provide enough contrast with either black or white foreground."
> ([contrast-color() - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/contrast-color), セクション "Description") ※2026-12-13に実際にfetch成功

> "`contrast-color()` は白と黒のうち、コントラストが大きいほうを選ぶだけです。"
> ([【contrast-color()】背景色によって文字色を自動で切り替える](https://qiita.com/katoriko/items/ece2c273987bc3cc52a7), セクション "中間の明るさの色で、読みにくいほうを選ぶことがある") ※2026-12-13に実際にfetch成功

**バージョン**: CSS Color Module Level 5（`contrast-color()`、Baseline 2026 Newly available）
**確信度**: 高（関数の仕様と注意点は MDN）
**最終更新**: 2026-12-13

---

### 25. 日本語の見出しや固有名詞が語の途中で折れないよう、`lang="ja"` を付けて `word-break: auto-phrase` を指定し、未対応ブラウザ向けに `<wbr>` + `keep-all` の代替を残す

ブラウザは日本語を文字単位で折り返せるため、狭い画面では見出しが「リフォ／ーム」のように語の途中で折れる。見出しなど短いテキストには `word-break: auto-phrase` を指定し、言語の解析で文節の途中では折らないようにする。言語ごとの解析なので、`<html lang="ja">`（または要素の `lang`）を必ず付ける。`auto-phrase` は MDN で experimental 扱いで、未対応ブラウザでは宣言が無視されて通常の折り返しになる。折る位置を自分で決めたい箇所は `<wbr>` で区切り、`word-break: keep-all` と `overflow-wrap: anywhere` を組み合わせて代替にする。施設名などインラインの語句だけをまとめて次の行へ送りたい場合は、`wrap-inside: avoid` を `@supports` で囲んで段階的に使う。

**根拠**:
- MDN によると `auto-phrase` は `word-break: normal` と同じ動作に加えて、言語ごとの解析で自然な句の途中に改行を置かない。`keep-all` は CJK テキストで語の途中の改行を使わない
- Qiita の記事は、AI に作らせた日本語ページで見出しが語の途中で折れる問題に、見出しへの `word-break: auto-phrase` と `<html lang="ja">` を指定する対処を示し、Safari・Firefox などの未対応ブラウザでは `auto-phrase` が無視されると報告している
- 別の Qiita 記事は、`wrap-inside: avoid` で施設名を囲む `span` をまとめて次の行へ送る方法を検証している。`white-space: nowrap` は語句が 1 行に収まらない幅でも改行せずはみ出し、`display: inline-block` は語句の後ろの文が 1 行増えることがあった。対応ブラウザは Safari 27.3 からで、Chrome 159 では `CSS.supports('wrap-inside', 'avoid')` が `false` だったと報告されている
- 改行の位置はフォントと幅で変わるので、スマホ幅（375px 前後）の実機、とくに Safari で確かめる
- `keep-all` と組み合わせる最後の手段は `overflow-wrap: break-word` ではなく `anywhere` にする。`break-word` で入る折り返し位置は min-content の計算に使われないため、flex のカードの中では文章の枠が縮まらず、英字と日本語がつながった見出しが 320px 前後の幅ではみ出したと報告されている（文章の枠に `min-width: 0` を付けても直る）。MDN も `anywhere` だけが min-content の計算で折り返し位置を考慮すると説明している。別の記事も見出しに `word-break: auto-phrase` と `overflow-wrap: anywhere` を組み合わせている
- `<wbr>` を BudouX で自動挿入する場合は、分割の誤りを直す後処理も用意する。機械学習で分けるため「しょうが｜ないね」のように語の途中に切れ目が入ることがあり、記事では語の辞書でその切れ目を消している。Chrome 159 の `auto-phrase` も同じ所で折れたと報告されており、`auto-phrase` へ移っても目視の確認は残る
- `white-space: nowrap` の中でも `<wbr>` の位置では折れる（Chromium 159 で確認）。折りたくない語句の中に `<wbr>` が入りうるなら `wbr { display: none }` を足す。ボタンとリンクの文字には `<wbr>` を入れない: Chromium 159 ではアクセシブルネームに空白が入り、「似た表現」が「似た 表現」になった

**コード例**:
```css
/* Good: lang="ja" のページで、見出しを文節単位で折る */
h1, h2, h3 {
  word-break: auto-phrase;
}

/* Good: インラインの固有名詞は、対応ブラウザでだけ行の外の改行位置を優先させる */
@supports (wrap-inside: avoid) {
  .phrase {
    wrap-inside: avoid;
  }
}
```

```html
<!-- Good: auto-phrase に頼れない箇所は、折ってよい位置に <wbr> を入れる -->
<html lang="ja">
  <h1 style="word-break: keep-all; overflow-wrap: anywhere">暮らしを<wbr>支える<wbr>リフォーム</h1>
</html>
```

```css
/* Bad: lang を付けずに auto-phrase だけ書く／固有名詞を nowrap で固定して狭い幅ではみ出させる */
h1 { word-break: auto-phrase; } /* <html> に lang="ja" が無い */
.phrase { white-space: nowrap; }
```

**アンチパターン**:
- `auto-phrase` を書いたので全ブラウザで直ったと考え、Safari で確認しない
- 語句を守るために `white-space: nowrap` を使い、行より長い語句で横にはみ出させる

**出典引用**:
> "Has the same effect as word-break: normal except that language-specific analysis is performed to improve word breaks by not placing them in the middle of natural phrases."
> ([word-break - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/word-break), セクション "Values") ※2026-12-17に実際にfetch成功

> "word-break: auto-phrase は対応していないブラウザ（Safari、Firefox など）では無視されます。"
> ([AI に作らせた日本語ページの見出しが「リフォ／ーム」と折れるのを直す CSS](https://qiita.com/nihongo-ui/items/ade2f19af19b5c7911a5), セクション "直し方") ※2026-12-17に実際にfetch成功

> "対応しているかどうかは、@supports (wrap-inside: avoid) や CSS.supports('wrap-inside', 'avoid') で判定できます。"
> ([CSSのwrap-inside: avoidで、施設名の途中の改行を避ける](https://qiita.com/hiro_ghap1/items/1acb209e6617604bebcd), セクション "未対応ブラウザーでの表示") ※2026-12-17に実際にfetch成功

**出典**:
- [overflow-wrap - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow-wrap) (MDN、`anywhere` は min-content の計算で折り返し位置を考慮し、`break-word` は考慮しない) ※2026-12-20に実際にfetch成功
  > "Soft wrap opportunities introduced by the word break are considered when calculating min-content intrinsic sizes."
- [keep-allの日本語見出しが、スマホのカードからはみ出す。break-wordでは直らず、anywhereで直る](https://zenn.dev/yskms/articles/33105f8abb8689) (Zenn yskms、`keep-all` + `break-word` だけが flex のカードからはみ出す 5 通りの比較) ※2026-12-20に実際にfetch成功
  > "overflow-wrap: break-word では、直りませんでした。break-word は、最小の幅(min-content)の計算に、効かないからです"
  > (セクション "先に結論")
- [日本語の文字組みを整える CSS 3 つを、自分のサイトに入れて確かめた](https://zenn.dev/annrie/articles/d60c7284769d43) (Zenn annrie、見出しに `word-break: auto-phrase` と `overflow-wrap: anywhere` を組み合わせる設定例) ※2026-12-20に実際にfetch成功
- [BudouX を入れても「しょうが｜ない」と折れた。iPhone の Safari で和文を文節で折るまで](https://zenn.dev/phrasebite/articles/99253fc67a1f3c) (Zenn Phrasebite、BudouX の誤った切れ目・`nowrap` の中の `<wbr>`・アクセシブルネームへの影響を約 1,800 ページで検査) ※2026-12-23に実際にfetch成功
  > "この中に <wbr> が入ると、Chrome 159 は nowrap でもそこで折りました。"
  > (セクション "nowrap の中の <wbr>")

**バージョン**: CSS Text Module（`word-break: auto-phrase` は MDN で experimental）、`wrap-inside` は Safari 27.3+（記事の報告）
**確信度**: 高（`auto-phrase` / `keep-all` の意味は MDN。対応ブラウザと `wrap-inside` の挙動は記事の報告）
**最終更新**: 2026-12-23

---

### 26. 和文と英数字の間の空きは本文に半角スペースを打って作らず、`text-autospace: normal` を明示して CSS に任せる

日本語と英単語・数字の境目の空きは、原稿や JSX に半角スペースを入れて作らず、`text-autospace: normal` でレイアウト時に入れる。文字列そのものは変わらないので、ユーザーが入力した名前やタイトルにも同じ空きが付く。継承するプロパティなので、サイト全体に効かせるなら `body` に 1 回書く。初期値に頼らず、必ず明示する。

**根拠**:
- MDN によると `text-autospace` は CJK と非 CJK の文字の間の空きをレイアウトエンジンで加え、テキストに余分な文字を足さない。Baseline 2025（Newly available、2025 年 11 月〜）
- `normal` は `ideograph-alpha`（和文と欧字の間）と `ideograph-numeric`（和文と数字の間）を両方指定したのと同じ。個別の値（片方だけの空き）は Chromium が未対応で、書いても無視される（MDN の互換性データ。Chromium 159 でも確認）。個別の値を使うなら、先に `normal` か `no-autospace` を書いて Chrome / Edge での表示を決めておく
- MDN は初期値を `normal` としているが、Chromium 158 で確かめると未指定の要素の計算値は `no-autospace` で、空きは入らなかった
- `insert` / `replace` を書かないときは `insert` と同じ扱いで、すでに半角スペースがある箇所には空きを足さない（MDN）。原稿に手打ちのスペースが混ざっていると、その箇所だけ広く見える。既存のスペースを置き換える `replace` は、2026-12-21 時点でどのブラウザも未実装と報告されている
- ライブ配信サービスの PC サイトへ適用した企業ブログは、ユーザー名や配信タイトルのように入力を制御できない文字列でも読みやすくなる点を利点に挙げている
- `ideograph-alpha ideograph-numeric` を並べて書かず `normal` を使う。検証記事では、Firefox 155 は並べた指定を値として受け付けるのに空きが入らなかった。`CSS.supports()` の結果だけでは判断できない

**コード例**:
```css
/* Good: 継承するので body に 1 回書く */
body {
  text-autospace: normal;
}

/* 英字との境目だけに空ける場合: Chrome / Edge は 2 行目を無視し、1 行目の指定で表示する */
.alpha-only {
  text-autospace: no-autospace;
  text-autospace: ideograph-alpha;
}
```

```html
<!-- Good: 原稿にはスペースを入れない -->
<p>CSSプロパティのススメ</p>

<!-- Bad: 見た目のために半角スペースを打つ（文字列が変わり、手打ちの有無で空きが揃わない） -->
<p>CSS プロパティのススメ</p>
```

**出典引用**:
> "text-autospace adds this spacing at the layout engine level, without requiring extra characters in the textual content."
> ([text-autospace - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-autospace), セクション 冒頭) ※2026-12-21に実際にfetch成功

> "とても便利そうですが、記事執筆時点（2026/12/21）ではどのブラウザでも実装されていないようです"
> ([CSSプロパティ text-autospace のススメ](https://zenn.dev/jigjp_engineer/articles/1a9bf1b3fbee0d), セクション "半角スペースも1/8スペースにしてくれるreplace") ※2026-12-21に実際にfetch成功

> "Firefox 155では、値としては受け付けるものの、余白は入りませんでした。"
> ([CSSのtext-autospaceで、日本語と英数字の境目に余白を加える](https://qiita.com/hiro_ghap1/items/0b7e7dd322b670f9a05e), セクション "値の一覧") ※2026-12-28に実際にfetch成功

**出典**:
- [CSSのtext-autospaceで、日本語と英数字の境目に余白を加える](https://qiita.com/hiro_ghap1/items/0b7e7dd322b670f9a05e) (Qiita hiro_ghap1、値ごとの対応状況を 4 ブラウザで実測) ※2026-12-28 fetch
- [mdn/browser-compat-data: text-autospace](https://github.com/mdn/browser-compat-data/blob/main/css/properties/text-autospace.json) (MDN の互換性データ、値ごとの対応) ※2026-12-28 fetch

**バージョン**: CSS Text Module Level 4（`text-autospace`、Baseline 2025 Newly available）
**確信度**: 高（値の意味は MDN。`replace` の実装状況は記事の報告）
**最終更新**: 2026-12-28

---

### 27. チェックボックスなどの標準フォーム部品の色は `accent-color` で変え、自作部品と色を揃えるときは `AccentColor` ではなく共通のカスタムプロパティを参照する

チェックボックス・ラジオボタン・レンジ・`<progress>` の色をブランドカラーに合わせるだけなら、`appearance: none` で作り直さず `accent-color` を指定する。同じ色をボタンやタグにも使う場合は、色を 1 つのカスタムプロパティに置き、`accent-color` と自作部品の `background` の両方から参照する。システムカラーの `AccentColor` / `AccentColorText` が `accent-color` に追従するのは一部のブラウザだけなので、揃える手段として当てにしない。

**根拠**:
- MDN によると `accent-color` が効くのは現在 `<input type="checkbox">`・`<input type="radio">`・`<input type="range">`・`<progress>` で、継承する。Baseline ではない（Limited availability）ため、色が付かなくても意味が伝わるようにしておく
- Chrome 159 で `AccentColor` / `AccentColorText` が要素の `accent-color` に追従するようになった一方、Firefox 162 と Safari 27.3 では固定の青のままだったと検証記事が報告している。フォーム部品とボタンの色が食い違う
- `CSS.supports('color', 'AccentColor')` は追従しないブラウザでも `true` を返すため、`@supports` では見分けられない（同記事）
- 自作部品の文字色は `contrast-color()` に任せられる。中間の明るさの色には使わない（Rule #24）

**コード例**:
```css
/* Good: 色を 1 か所に置き、標準部品と自作部品の両方から参照する */
.card {
  --accent: #1e3a8a;
  accent-color: var(--accent);
}
.card .button {
  background: var(--accent);
  color: #fff; /* contrast-color() 未対応ブラウザ向け */
  color: contrast-color(var(--accent));
}

/* Bad: AccentColor が accent-color に追従しないブラウザでは、ボタンだけ固定の青になる */
.card .button {
  background: AccentColor;
  color: AccentColorText;
}
```

**アンチパターン**:
- `@property` で `<color>` として登録した変数に `AccentColor` を入れ、文字色は `AccentColorText` にする（背景は変数を書いた要素、文字色は使う要素で決まり、入れ子で `accent-color` を上書きすると 2.03:1 までコントラストが落ちたと報告されている）

**出典引用**:
> "Browsers that support accent-color currently apply it to the following HTML elements:"
> ([accent-color - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/accent-color), セクション "Description") ※2026-12-21に実際にfetch成功

> "CSS.supports('color', 'AccentColor') は、どのブラウザでも true を返します。"
> ([AccentColor が accent-color に追従した（Chrome 159）: フォーム部品と自作の部品の色をそろえる](https://zenn.dev/annrie/articles/0f44615cb4cb4e), セクション "Firefox と Safari での結果") ※2026-12-21に実際にfetch成功

**バージョン**: CSS Basic User Interface Module Level 4（`accent-color`）。`AccentColor` の追従は Chrome 159+（記事の報告）
**確信度**: 中（`accent-color` の対象と継承は MDN。ブラウザごとの `AccentColor` の差は 1 記事の検証）
**最終更新**: 2026-12-21

---

### 28. CSS の `@function` と `var()` を含む `if()` は `@supports` の内側で使い、外側に基本の値を書く — 無効になっても前の宣言へは戻らないので、`if()` には必ず `else` を付ける

同じ計算を何か所でも使うなら `@function`、カスタムプロパティの値に応じて 1 つの値を選ぶなら `if()` で書ける。ただしどちらも対応ブラウザが限られる。計算の時点で無効になった宣言は、直前に書いた同じプロパティの値には戻らず、継承値か初期値になる。`var()` を含まない `if()` なら、未対応ブラウザは宣言ごと無視するので固定値を先に書くだけで足りるが（MDN の例）、値に `var()` を含む場合はこの方法が効かない。迷わないよう `@supports` で分け、外側だけで表示が成り立つようにする。

**根拠**:
- MDN では `@function` も `if()` も Limited availability（Baseline ではない）。検証記事は、2026-12-21 時点で Chrome / Edge は `if()` が 137・`@function` が 139 から、Safari は 27.3 から対応し、Firefox は未対応と整理している
- `if()` はどの条件も真にならないと guaranteed-invalid を返す（MDN）。Chromium 158 で確かめると、`padding: 24px` の直後に `else` の無い `padding: if(style(--x: 1): 40px)` を書いた要素は、`24px` ではなく `0px` になった
- `@function` は、型に合わない引数を渡すと計算値の時点で無効になる（MDN）。引数に既定値があれば、不正な値は無視されて既定値が使われる
- 引数に `var()` を含む呼び出し（`padding: --space(var(--density))`）は、`@function` 未対応のブラウザでも読み込み時には有効とみなされ、前に書いた `padding: 24px` を上書きしてから無効になると報告されている（カスタム関数を無効にした Chrome 158 では余白が `0px`）
- 条件は書いた順に評価され、`else` より後ろの組は評価されない（MDN）。`else` は最後に置く
- `@function` の中の `result` は JavaScript の `return` と違い、後に書いたものが優先される。`@media` で値を変えるときは、既定の `result` を先に書く（同記事の検証）

**コード例**:
```css
@function --space(--n <number>) returns <length> {
  result: calc(var(--n) * 8px);
}

/* Good: 外側だけで成り立たせ、対応ブラウザでだけ置き換える */
.card {
  --density: 3;
  padding: 24px;
  border: 1px solid #5658bd;
}
.card.is-complete {
  --status: complete;
  border-color: #087c66;
}

@supports (color: if(else: red)) {
  .card,
  .card.is-complete {
    border-color: if(style(--status: complete): #087c66; else: #5658bd);
  }
}
@supports at-rule(@function) {
  .card {
    padding: --space(var(--density));
  }
}

/* Bad: 未対応ブラウザでは 24px に戻らず 0 になる */
.card {
  padding: 24px;
  padding: --space(var(--density));
}

/* Bad: else が無く、条件に当てはまらないと 24px ではなく初期値の 0 になる */
.card {
  padding: 24px;
  padding: if(style(--status: complete): 40px);
}
```

**アンチパターン**:
- 1 回きりの掛け算や値の共有に `@function` を使う（`calc()` とカスタムプロパティで足りる）
- 状態の文言の表示・非表示を `if()` だけで切り替え、未対応ブラウザに違う状態を伝える

**出典引用**:
> "If no <if-condition> evaluates to true, the function returns a <guaranteed-invalid>"
> ([if() - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/if), セクション "Description") ※2026-12-21に実際にfetch成功

> "then the value will become invalid at computed-value time"
> ([@function - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@function), セクション "Specifying data types") ※2026-12-21に実際にfetch成功

> "if() は前の宣言へ戻らないので、当てはまらないときの値は else に書いておきます。"
> ([CSSの@functionとif()で、余白を計算し、状態に合わせて色を選ぶ](https://zenn.dev/hiro_ghap1/articles/css-function-if-guide), セクション "どの条件にも当てはまらないとき") ※2026-12-21に実際にfetch成功

**バージョン**: CSS Functions and Mixins Module Level 1 / CSS Values and Units Module Level 5。`if()` は Chrome / Edge 137+、`@function` は Chrome / Edge 139+、どちらも Safari 27.3+（記事の報告）。`@supports at-rule()` は Chrome / Edge 148+（同）
**確信度**: 高（無効時の扱い・評価順は MDN。対応ブラウザと未対応時の挙動は記事の報告）
**最終更新**: 2026-12-21

---

### 29. Grid / Flex の項目の間の区切り線は、項目の `border` と `:nth-child()` で描かず `row-rule` / `column-rule` で書く — 未対応ブラウザでは線が消える前提で装飾に限る

カード一覧やリストの区切り線を項目側の `border` で描くと、列数が変わるたびに「行末だけ線を消す」指定が要る。gap decorations の `row-rule`（行の間）と `column-rule`（列の間）をコンテナーに書くと、線は gap の中に描かれ、列数や折り返しに合わせて本数と位置が変わる。
MDN では実験的機能・Limited availability で、記事の確認では対応は Chrome / Edge 149+ のみ。線が無くても区切りが伝わるよう、見出しやリストの構造でまとまりを示す。

**根拠**:
- 線は配置に影響しない。Chromium 159 で、線の有無によってコンテナーの高さが変わらないことを確認した。gap より太い線は項目と重なる（記事の検証）
- 値は `border` と同じ太さ・スタイル・色で、スタイルを省くと `none` になり線は描かれない（MDN）
- 対応の判定には `row-rule` を使う。`column-rule` は段組み用として以前からあるため、`@supports (column-rule: ...)` では Grid / Flex に線を描けるか判定できない
- 複数の列にまたがる項目があるときの `rule-break: normal`（初期値）は、情報源で説明が食い違う。MDN は Grid でも `none` と同じ（線が途切れない）とするが、記事は仕様では T 字の交点で線を分けるとしており、Chromium 159 でもまたがる項目の後ろに線は描かれなかった。見た目を固定したいなら `none` か `intersection` を明示する
- 仕様は Working Draft で、`rule-outset` が `rule-inset` に変わるなど、プロパティ名の変更が既にあった（記事）

**コード例**:
```css
/* Good: コンテナーに書く。列数が変わっても線が追従する */
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 220px), 1fr));
  gap: 28px;
  column-rule: 1px solid #c9d2c4;
  row-rule: 1px solid #c9d2c4;
}

/* 線が必要な場合だけ、未対応ブラウザ向けの代替を足す */
@supports not (row-rule: 1px solid) {
  .cards > * {
    padding-block-end: 12px;
    border-block-end: 1px solid #c9d2c4;
  }
}

/* Bad: 3 列のときしか正しくない。列数が変わると行末の線が残る・消える */
.cards > * {
  border-inline-end: 1px solid #c9d2c4;
}
.cards > :nth-child(3n) {
  border-inline-end: none;
}
```

**アンチパターン**:
- `@supports (column-rule: 1px solid)` で gap decorations の対応を判定する
- 区切り線だけでグループの違いを伝える（未対応ブラウザでは線が表示されない）

**出典引用**:
> "The row-rule property defines the line style of any rule lines drawn in the gaps between rows in multi-column, flex, and grid containers with more than one row."
> ([row-rule - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule), セクション "Description") ※2026-12-22に実際にfetch成功

> "条件には column-rule を使わないでください。"
> ([CSSのrow-rule・column-ruleで、GridとFlexのgapに区切り線を描く](https://zenn.dev/hiro_ghap1/articles/css-gap-decorations-guide), セクション "未対応のブラウザーでの表示と、対応しているかの判定") ※2026-12-22に実際にfetch成功

**出典**:
- [row-rule - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/row-rule) (MDN、値の書き方と `repeat()`) ※2026-12-22に実際にfetch成功
- [rule-break - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/rule-break) (MDN、交点での線の分け方) ※2026-12-22に実際にfetch成功
- [CSSのrow-rule・column-ruleで、GridとFlexのgapに区切り線を描く](https://zenn.dev/hiro_ghap1/articles/css-gap-decorations-guide) (Zenn HASEGAWA Yoshihiro、対応状況と Chrome 158 での検証、仕様と MDN の差) ※2026-12-22に実際にfetch成功

**バージョン**: CSS Gaps Module Level 1（Working Draft）。Chrome / Edge 149+（2026-12-22 時点、記事の確認）。Firefox・Safari は未対応
**確信度**: 高（プロパティの定義は MDN。対応状況と交点の扱いは記事の報告と Chromium 159 での確認）
**最終更新**: 2026-12-22

---

### 30. 幅に連動して色・角度・大きさを滑らかに変えるときは、JavaScript で比率を計算せず `calc()` で同じ型の値どうしを割り、`@supports` で固定値の代替を残す

CSS の型付き演算（typed arithmetic）では、`calc(100cqw / 480px)` のように長さを長さで割ると単位のない数値になる。この数値に `deg` や `%` を掛ければ、1 つの幅から角度・割合・拡大率をまとめて計算できる。`ResizeObserver` で幅を測って style に書き戻す処理は要らない。
0〜1 に収める `clamp()` と、未対応ブラウザ向けの固定値をセットで書く。決まった幅で段階的にレイアウトを切り替えるだけなら、従来どおりコンテナクエリを使う。

**根拠**:
- MDN: 同じ型の値どうしを割ると単位が打ち消し合い、単位のない値になる。その値は `<number>` を受け取る場所で使えるほか、`1deg` や `1rem` を掛けて別の型に変えられる
- 対応の判定は、数値を受け取る実在のプロパティで行う。カスタムプロパティは中身を検査しないので、Chrome for Testing 139（未対応）でも `CSS.supports('--x', 'calc(1px / 1px)')` は `true` だったと報告されている。`opacity` なら正しく `false` になる
- カスタムプロパティでは「固定値の宣言の後に計算式を書く」だけの代替は効かない。未対応ブラウザでも後の式が採用され、`var()` で使った側のプロパティが無効になる。`@supports` で囲んで分ける（記事の検証）
- 登録していないカスタムプロパティの式は、`var()` で使った要素で計算される。途中に別のコンテナがあると `100cqw` の基準が変わるため、値を固定したいときは `@property` で `<number>` として登録する（記事の検証）

**コード例**:
```css
.card-container { container-type: inline-size; }

/* 未対応ブラウザでは中間の値で固定する */
.card-scene { --progress: 0.5; }

/* Good: 幅 320px で 0、800px で 1 になる数値を作る。判定は opacity で行う */
@supports (opacity: calc(1px / 1px)) {
  .card-scene {
    --progress: clamp(0, (100cqw - 320px) / (800px - 320px), 1);
  }
}

.card {
  rotate: calc(-12deg + var(--progress) * 24deg);
  scale: calc(0.78 + var(--progress) * 0.22);
}

/* Bad: カスタムプロパティでの判定は、未対応ブラウザでも真になる */
@supports (--x: calc(1px / 1px)) {
  .card-scene { --progress: calc(100cqw / 800px); }
}
```

**アンチパターン**:
- 割り算の結果をそのまま `width` などの長さに渡す（`width: calc(240px / 80px)` は数値なので無効）
- 分母になる 2 つの幅を同じ値にする（0 除算でも宣言は無効にならず、無限大や NaN として計算が続く）

**出典引用**:
> "When a value of any numeric data type is divided by a value of the same type, the units cancel each other out, and you are left with a unitless value."
> ([Using CSS typed arithmetic - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Values_and_units/Using_typed_arithmetic), セクション "Division") ※2026-12-23に実際にfetch成功

> "カスタムプロパティは中身を検査しないので、判定に使えません。"
> ([calc()の型付き演算で、長さどうしを割った数値を色・傾き・大きさに使う](https://zenn.dev/hiro_ghap1/articles/css-typed-arithmetic-guide), セクション "@supportsで分ける") ※2026-12-23に実際にfetch成功

**出典**:
- [Using CSS typed arithmetic - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Values_and_units/Using_typed_arithmetic) (MDN、割り算の規則と型の変換) ※2026-12-23に実際にfetch成功
- [mdn/browser-compat-data `css/types/calc.json`](https://github.com/mdn/browser-compat-data/blob/main/css/types/calc.json) (MDN BCD、`typed_division_produces_unitless_number` の対応バージョン) ※2026-12-23に実際にfetch成功
- [calc()の型付き演算で、長さどうしを割った数値を色・傾き・大きさに使う](https://zenn.dev/hiro_ghap1/articles/css-typed-arithmetic-guide) (Zenn HASEGAWA Yoshihiro、Chrome 158 / 139 での計算結果・`@supports` の判定・カスタムプロパティの計算位置) ※2026-12-23に実際にfetch成功

**バージョン**: Chrome / Edge 140+、Firefox 158+、Safari 26+（MDN BCD）
**確信度**: 高（割り算の規則と対応バージョンは MDN。未対応ブラウザでの挙動は記事の検証。上のコード例は Chromium 159 で計算値を確認）
**最終更新**: 2026-12-23

---

### 31. 通常のブロックを左右の余白を保ったまま中央に寄せたいときも、Firefox が対応するまでは `justify-self` だけに頼らず、親の `padding-inline` + `margin-inline: auto` を基準にする

`justify-self` は Grid だけでなく通常のブロックでも効くようになった。`margin-inline: auto` は両側のマージンを使い切るため、狭い画面で余白が 0 になる。`justify-self: center` なら `margin-inline: 24px` を残したまま中央に寄せられる。
ただし Firefox は未対応で、`CSS.supports()` でも見分けられない。全ブラウザで同じ配置が必要な箇所では、余白を親の `padding-inline` で取り、子を `margin-inline: auto` で寄せる。`justify-self` は、効かずに開始側へ寄っても困らない箇所に限る。

**根拠**:
- MDN: ブロックレイアウトの `justify-self` は、包含ブロックの中で項目をインライン方向に揃える。フレックスアイテムでは無視される
- MDN browser-compat-data（`context_block`）: Chrome / Edge 130、Safari 27.3 で対応。Firefox は未対応
- `justify-self` は Grid 用として以前からあるため、ブロックで効かない Firefox 162 でも `CSS.supports('justify-self', 'center')` は `true` だったと報告されている。`@supports` で代替を出し分けることはできない
- `justify-self` に `center` などを指定すると、幅が `auto` のブロックは親の幅いっぱいに広がらず、内容に合わせた幅になる。同じ方向に `auto` マージンがあると、そちらが優先される（Chromium 159 でも確認）

**コード例**:
```css
/* Good: どのブラウザでも同じ配置。余白は親が持つ */
.notice-area { padding-inline: 24px; }
.notice {
  inline-size: fit-content;
  max-inline-size: 320px;
  margin-inline: auto;
}

/* 条件付きで可: Firefox では開始側に寄ることを許容できる箇所だけ */
.badge {
  justify-self: center;
  margin-inline: 24px;
}

/* Bad: Firefox でも条件が真になるので、代替として働かない */
@supports not (justify-self: center) {
  .badge { margin-inline: auto; }
}

/* Bad: auto マージンが優先され、justify-self が効かない */
.badge { margin-inline: auto; justify-self: end; }
```

**出典引用**:
> "In block-level layouts, it aligns an item inside its containing block on the inline axis."
> ([justify-self - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/justify-self), セクション 冒頭) ※2026-12-23に実際にfetch成功

> "中央揃えのために両側を auto にすると、そのマージンに24pxなどの固定値を同時には指定できません。"
> ([CSSのjustify-selfで、通常のブロックの位置揃えと余白を別々に指定する](https://qiita.com/hiro_ghap1/items/ee8baf675b5a97a39000), セクション "margin-inline: auto との違い") ※2026-12-23に実際にfetch成功

**出典**:
- [justify-self - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/justify-self) (MDN、レイアウトごとの効果) ※2026-12-23に実際にfetch成功
- [mdn/browser-compat-data `css/properties/justify-self.json`](https://github.com/mdn/browser-compat-data/blob/main/css/properties/justify-self.json) (MDN BCD、`context_block` の対応バージョン) ※2026-12-23に実際にfetch成功
- [CSSのjustify-selfで、通常のブロックの位置揃えと余白を別々に指定する](https://qiita.com/hiro_ghap1/items/ee8baf675b5a97a39000) (Qiita hiro_ghap1、Chrome 159 / Safari TP / Firefox 162 での配置の実測と、全ブラウザで揃う代替) ※2026-12-23に実際にfetch成功

**バージョン**: Chrome / Edge 130+、Safari 27.3+（ブロックでの `justify-self`、MDN BCD）。Firefox は未対応（2026-12-23 時点）
**確信度**: 高（効果と対応状況は MDN。Firefox での `CSS.supports()` の結果は記事の検証）
**最終更新**: 2026-12-23

---

### 32. カードや CMS 本文の先頭・末尾の余白は `:first-child` / `:last-child` で消さず、コンテナの `margin-trim: block` で消す — Flex / Grid では効かないので `gap` を使う

`margin-trim: block` をコンテナに付けると、子要素のマージンのうちコンテナの上下の端に接するものだけが 0 になる。子要素どうしの間隔とコンテナの padding は残る。
`:first-child` / `:last-child` は HTML 上の最初と最後の要素を選ぶため、先頭に `hidden` の要素、末尾に `<script>` があると見出しや本文の余白が残る。中身が決まっていない領域ほど `margin-trim` が向く。

**根拠**:
- MDN: コンテナの端に接する子要素のブロック方向のマージンを取り除く。適用対象はブロックコンテナと段組みコンテナ
- MDN browser-compat-data: Chrome / Edge 155、Safari 16.4 で対応。Firefox はプレビュー版のみ。未対応のブラウザでは宣言が無視され、余白が残るだけで崩れない
- `inline` / `inline-start` / `inline-end` は Safari だけが対応していたが、27.3 で削除された。使わない
- Chromium 159 で確認: 先頭に `hidden` の段落、末尾に `<script>` があっても上下の余白は消えた。`display: flex` のコンテナでは値を受け付けるが、余白は変わらない

**コード例**:
```css
/* Good: 端の余白は padding だけで決まる */
.card {
  padding: 24px;
  margin-trim: block;
}
.card > * { margin-block: 24px; }

/* 未対応ブラウザ向けの近似。先頭・末尾が表示される要素に決まっているマークアップでだけ同じ結果になる */
@supports not (margin-trim: block) {
  .card > :first-child { margin-block-start: 0; }
  .card > :last-child { margin-block-end: 0; }
}

/* Good: Flex / Grid の項目の間隔は gap で付ける（子にマージンを付けない） */
.stack {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

/* Bad: Flex コンテナでは効かない。@supports も真になるので代替に切り替わらない */
.stack-bad {
  display: flex;
  flex-direction: column;
  margin-trim: block;
}
```

**アンチパターン**:
- 端の余白が消えたかを `getComputedStyle()` の `margin` で判定する（取り除いた後も指定値のまま返ると報告されている。位置は `getBoundingClientRect()` で測る）

**出典引用**:
> "The margin-trim CSS property allows a container to trim the block-axis margins of its children where they adjoin the container's edges."
> ([margin-trim - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/margin-trim), セクション 冒頭) ※2026-12-24に実際にfetch成功

> "margin-trim が先頭・末尾として扱うのは、HTMLの最初と最後の子要素ではありません。"
> ([CSSのmargin-trimで、コンテナの先頭と末尾に接する子要素のマージンを取り除く](https://zenn.dev/hiro_ghap1/articles/css-margin-trim-guide), セクション "先頭と末尾として扱われる要素") ※2026-12-24に実際にfetch成功

**出典**:
- [margin-trim - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/margin-trim) (MDN、値の意味と適用対象) ※2026-12-24に実際にfetch成功
- [mdn/browser-compat-data `css/properties/margin-trim.json`](https://github.com/mdn/browser-compat-data/blob/main/css/properties/margin-trim.json) (MDN BCD、対応バージョンとインライン方向の値の削除) ※2026-12-24に実際にfetch成功
- [CSSのmargin-trimで、コンテナの先頭と末尾に接する子要素のマージンを取り除く](https://zenn.dev/hiro_ghap1/articles/css-margin-trim-guide) (Zenn HASEGAWA Yoshihiro、`:first-child` / `:last-child` との差の実測と代替の限界) ※2026-12-24に実際にfetch成功

**バージョン**: Chrome / Edge 155+、Safari 16.4+（MDN BCD）。Firefox は安定版で未対応（2026-12-24 時点）
**確信度**: 高（効果と対応状況は MDN。上のコード例は Chromium 159 で高さを確認）
**最終更新**: 2026-12-24

---

### 33. 1 つのルールの宣言だけを取り消して下のルールに任せるときは、値を書き写さず `revert-rule` を使う — `if()` の `else` に書くなら `@supports (color: revert-rule)` で囲む

条件に合わないときに「通常ルールと同じ値」を書き写すと、片方だけ変えて食い違う。`revert-rule` は、今のスタイルルールが無かった場合の値にするので、値を 1 か所に保てる。
取り消す範囲は `revert-rule`（ルール）< `revert-layer`（レイヤー）< `revert`（オリジン）の順に広い。同じレイヤーの通常ルールを残したいなら `revert-rule` を選ぶ。

**根拠**:
- MDN: `revert-rule` は現在のスタイルルールの宣言だけを取り除き、同じカスケードレイヤーの他のルールはそのまま効く。結果は、残った宣言によって別のルール・別のレイヤー・ブラウザの標準スタイル・継承値や初期値のどれにもなる
- 1 つ前の宣言に戻す機能ではない。同じルールに `background: yellow; background-color: revert-rule;` と書いても黄色にはならない（Chromium 159 で確認）
- `if()` の宣言は条件に合わなくても無視されないため、合わないときの値が要る（#28）。`else: revert-rule` なら通常ルールの値がそのまま使われる
- `if()` に対応し `revert-rule` に未対応のブラウザ（Chrome / Edge 137〜147）では、`else` の値を解釈できず計算値の時点で無効になり、背景は `transparent` になると記事は説明している。Chromium 159 で `revert-rule` を存在しないキーワードに置き換えると、同じく `transparent` になった
- 値が通常ルールに戻るのは指定したプロパティだけ。ルール全体を取り消すなら `all: revert-rule` を最後に書く（`all` はカスタムプロパティと `direction` / `unicode-bidi` を含まない）

**コード例**:
```css
@layer components {
  .button { background-color: #ddd0f0; }
  .button.is-special { border-radius: 24px; }

  /* Good: 条件に合わなければ .button の背景色に任せる。両方に対応するブラウザだけに適用する */
  @supports (color: revert-rule) {
    .button.is-special {
      background-color: if(style(--emphasis: on): #ffe2ad; else: revert-rule);
    }
  }
}

/* Bad: 通常ルールの色を書き写しているので、.button を変えると食い違う */
.button.is-special {
  background-color: if(style(--emphasis: on): #ffe2ad; else: #ddd0f0);
}
```

**アンチパターン**:
- 同じレイヤーの通常ルールを残したいのに `revert-layer` を使う（レイヤー全体の指定が外れる）
- `if()` の `else` を省く（条件に合わないと継承値か初期値になる。#28）
- `style` 属性に書いた `revert-rule` に依存する。MDN は属性全体が無かったものとして扱うと説明しているが、記事は CSSWG で議論が続いていると報告している

**出典引用**:
> "revert-rule removes only the declarations from the current style rule. Other rules in the same cascade layer still apply."
> ([revert-rule - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/revert-rule), セクション "Revert-rule vs. revert-layer vs. revert") ※2026-12-25に実際にfetch成功

> "else に #ddd0f0 と書いても同じ見た目になりますが、通常ルールの色を変えたときに2か所を直す必要があります。"
> ([CSSのrevert-ruleで、今のスタイルルールがなかったものとして値を決める](https://zenn.dev/hiro_ghap1/articles/css-revert-rule-guide), セクション "elseに書く値による違い") ※2026-12-25に実際にfetch成功

**出典**:
- [revert-rule - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/revert-rule) (MDN、取り除く範囲と `style` 属性での扱い) ※2026-12-25に実際にfetch成功
- [browser-compat-data: global_keywords.json](https://github.com/mdn/browser-compat-data/blob/main/css/types/global_keywords.json) (MDN BCD、対応ブラウザ) ※2026-12-25に実際にfetch成功
- [CSSのrevert-ruleで、今のスタイルルールがなかったものとして値を決める](https://zenn.dev/hiro_ghap1/articles/css-revert-rule-guide) (Zenn HASEGAWA Yoshihiro、5 つのキーワードの比較・`if()` との組み合わせ・未対応時の表示) ※2026-12-25に実際にfetch成功

**バージョン**: `revert-rule` は Chrome / Edge 148+、Firefox 150+、Safari 27+（Baseline 2026）。`if()` は Firefox 未対応（#28）
**確信度**: 高（意味と対応状況は MDN / BCD。コード例は Chromium 159 で確認）
**最終更新**: 2026-12-25

---

### 34. 連続する括弧や行頭の括弧の余白は、`palt` や負の `letter-spacing` ではなく `text-spacing-trim` で詰める — コードや入力欄は `space-all` で全角幅に戻す

`」「` のように全角の約物が続くと、字形に含まれる余白が重なって間が空く。`text-spacing-trim` は、並び方と行内の位置に応じて約物の余白だけを詰め、文中に 1 つだけある括弧や読点の幅は変えない。
初期値の `normal` で連続する約物は詰まる。指定するのは、折り返した行の先頭も詰めたいとき（`space-first`）、段落の先頭まで詰めたいとき（`trim-start`）、全角幅に戻したいとき（`space-all`）。

**根拠**:
- MDN: `normal` は約物どうしの間を詰め、行頭の始め括弧は全角幅のまま残す。`trim-start` は各行の先頭の始め括弧を半角幅にする
- `space-first` は、段落の先頭と `<br>` の直後だけ全角幅を保ち、自動で折り返した行の先頭は詰める（記事の Chrome / Edge 159 での計測。MDN の `space-first` の説明も段落の先頭と改行の直後を全角幅としている）
- フォントが OpenType の `halt` か `chws` を持たなければ何も起きない（MDN）。記事が macOS の Chrome / Edge 159 で調べた範囲では、ヒラギノ・游ゴシック体・Noto Sans JP は詰まり、メイリオ・BIZ UDGothic・Zen Kaku Gothic New・LINE Seed JP は詰まらなかった
- 継承されるので `body` に書くとコードにも効く。等幅で桁をそろえた `pre` では、`normal` のままでも括弧が続く行の桁がずれる
- 対応は Chrome / Edge 123+ のみで、Safari と Firefox は未対応（MDN BCD）。未対応でも全角幅で表示されるだけなので、そのまま足せる。`@supports` で分かるのは値を受け付けるかどうかだけで、フォントが対応しているかは分からない

**コード例**:
```css
/* Good: 折り返した行の先頭も詰め、桁をそろえたい要素は全角幅に戻す */
body {
  text-spacing-trim: space-first;
}
pre, code, kbd, samp, textarea {
  text-spacing-trim: space-all;
}

/* Bad: 括弧を詰めるために、かなや句読点まで含めた字幅を変える */
body {
  font-feature-settings: "palt";
}
```

**アンチパターン**:
- `palt` と併用する（記事の計測では、`palt` を指定した要素は `text-spacing-trim` の値を変えても幅が変わらなかった）
- 対応ブラウザだけで行数を確かめる。行末の括弧が詰まるかどうかで折り返し位置が変わるので、狭いボタンやカードは Safari / Firefox でも確認する

**出典引用**:
> "If the font doesn't have either feature, text-spacing-trim is disabled."
> ([text-spacing-trim - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-spacing-trim), セクション "Description") ※2026-12-29に実際にfetch成功

> "値を指定するのは、行頭の括弧も詰めたいときと、space-all で全角幅に戻したいときです。"
> ([CSSのtext-spacing-trimで、連続する括弧の間隔を詰める](https://qiita.com/hiro_ghap1/items/de8e52f579c322d91bbc), セクション "連続する括弧の間隔を詰める") ※2026-12-29に実際にfetch成功

**出典**:
- [text-spacing-trim - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-spacing-trim) (MDN、値の意味とフォントの条件) ※2026-12-29に実際にfetch成功
- [browser-compat-data: text-spacing-trim.json](https://github.com/mdn/browser-compat-data/blob/main/css/properties/text-spacing-trim.json) (MDN BCD、対応ブラウザ) ※2026-12-29に実際にfetch成功
- [CSSのtext-spacing-trimで、連続する括弧の間隔を詰める](https://qiita.com/hiro_ghap1/items/de8e52f579c322d91bbc) (Qiita hiro_ghap1、位置と値ごとの字幅・フォントごとの結果・`palt` との関係) ※2026-12-29に実際にfetch成功

**バージョン**: Chrome / Edge 123+。Safari / Firefox は未対応（2026-12-29 時点、MDN では experimental）
**確信度**: 中（値の意味と対応状況は MDN / BCD。字幅・フォントごとの結果は 1 記事の計測）
**最終更新**: 2026-12-29

---

### 35. 装飾のばらつきは描画中の `Math.random()` ではなく CSS の `random()` で付け、縦横など値をそろえる箇所には `--name element-scoped` を書く

星や紙吹雪の位置をコンポーネントの描画中に `Math.random()` で決めると、再描画のたびに位置が変わる。CSS の `random()` は要素ごとに値を決め、別のスタイルやクラスが変わっても同じ値を保つ。
`random()` は書いた箇所ごとに別の値になる。1 つの要素の中でそろえたい値には、最初の引数に同じ `--name element-scoped` を書く。

**根拠**:
- MDN: 最初の引数を省くと、プロパティごと・要素ごとに独立した値になる。`--name` だけなら文書全体で同じ値、`--name element-scoped` なら要素の中では同じで要素どうしでは別の値になる
- `--name` だけの意味は変わっている。WebKit の 2025 年 8 月の解説にある「名前だけで要素の中をそろえる」コードは、今は全要素が同じ値になると記事は報告している（Chromium 159 でも全要素が同じ値になった）
- 未登録のカスタムプロパティに入れた `random()` は、値ではなく式として展開される。`var(--size)` を幅と高さに使うと別々の値になる。`@property` で登録すると、決まった値が入る（MDN）
- ページを読み込み直すと値は変わる。次に開いたときも同じ見た目にしたい箇所には使わない

**コード例**:
```css
/* Good: 未対応ブラウザ向けの値を外に置き、対応ブラウザでだけばらつかせる */
.star {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 2px;
  height: 2px;
}
@supports (width: random(property-scoped, 0px, 1px)) {
  .star {
    left: random(0%, 100%);
    top: random(0%, 100%);
    /* 要素の中では同じ値、星どうしは別の大きさ */
    width: random(--size element-scoped, 1px, 4px);
    height: random(--size element-scoped, 1px, 4px);
  }
}

/* Bad: 幅と高さが別々の値になり、正方形にならない */
.star {
  width: random(1px, 4px);
  height: random(1px, 4px);
}

/* Bad: 未登録の変数に入れても、使う箇所ごとに値が選ばれる */
.star {
  --size: random(1px, 4px);
  width: var(--size);
  height: var(--size);
}
```

**アンチパターン**:
- 文字色など読みやすさに関わる値に使う（MDN は、背景との対比が足りない値になりうると注意している）
- `width: 150px; width: var(--size);` と並べて代替にする。`var()` を含む宣言は計算時に無効になっても前の宣言へ戻らない（#28）ので、`@supports` で分ける
- 抽選やトークンの生成に使う（記事によると、仕様は暗号の強さが要る用途での使用を禁じている）

**出典引用**:
> "When combined with a *-scoped keyword, the sharing behavior is determined by the keyword."
> ([random() - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random), セクション "Random base value") ※2026-12-29に実際にfetch成功

> "random() は書いた場所ごとに別の値になります。"
> ([CSS の random() で星空を描く: 値がそろう書き方と、ばらける書き方](https://zenn.dev/annrie/articles/css-random-stars), セクション "値をそろえる書き方とばらす書き方") ※2026-12-29に実際にfetch成功

**出典**:
- [random() - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/random) (MDN、最初の引数ごとの共有範囲とカスタムプロパティでの扱い) ※2026-12-29に実際にfetch成功
- [browser-compat-data: random.json](https://github.com/mdn/browser-compat-data/blob/main/css/types/random.json) (MDN BCD、対応ブラウザ) ※2026-12-29に実際にfetch成功
- [CSS の random() で星空を描く: 値がそろう書き方と、ばらける書き方](https://zenn.dev/annrie/articles/css-random-stars) (Zenn annrie、3 ブラウザでの共有範囲の比較・値が変わる操作・未対応時の代替) ※2026-12-29に実際にfetch成功

**バージョン**: Chrome / Edge 156+、Firefox 161+、Safari 26.2+（`property-scoped` は Safari 27.3+）。上の `@supports` は Safari 27.3+ を対象にする
**確信度**: 高（共有範囲と対応状況は MDN / BCD。値のそろい方は Chromium 159 で確認）
**最終更新**: 2026-12-29

---

### 36. 見出しやボタンの文字の上下の余りを `text-box` で落とすときは、足し直す余白を同じ `@supports` に書く — 端末の書体ごとの手調整を余白に入れない

行の中で文字が来る高さは書体の寸法で決まるため、書体を配信せず端末の書体に任せると、`padding: 11px 5px 6px` のような手調整は 1 つの書体にしか合わない。
`text-box: trim-both cap alphabetic` は、最初の行の上を大文字の上端まで、最後の行の下をベースラインまで落とす。落とした分 `(1lh - 1cap) / 2` を上下に足し直せば、枠の高さを変えずに文字の位置の基準だけをそろえられる。

**根拠**:
- MDN: 書体ごとに行の高さが違うため、同じ `font-size` でも行の箱の高さと見た目の間隔が変わる
- 落ちるのは上下を合わせて「1 行の高さ − 大文字の高さ」なので、半分ずつ足せば枠の高さは元と同じになる（Chromium 159 と 5 書体で、前後とも 62px のままと確認）
- 4 つの書体（ヒラギノ・Noto Sans JP・游ゴシック・Android 想定）で、上下の空きの差のばらつきが Chrome で 8.5px → 2px に縮んだと報告されている（32px・2 行の題）
- 効果は書体と文字で変わる。手元の別の 5 書体（Noto Sans CJK JP・IPA ゴシック・WenQuanYi Zen Hei・Inter・DejaVu Sans）では元のばらつきが 2.5px と小さく、適用後は 4px になった。漢字やかなは欧文の線からはみ出すので、差は 0 にならない

**コード例**:
```css
/* Good: 余りを落とす指定と、足し直す余白を必ず一緒に切り替える */
.heading {
  line-height: 1.4;
  padding-block: 8.5px;
}
@supports (text-box: trim-both cap alphabetic) {
  .heading {
    text-box: trim-both cap alphabetic;
    padding-block: calc(8.5px + (1lh - 1cap) / 2);
  }
}

/* Bad: 足し直す余白を @supports の外に書く。未対応ブラウザで枠が高くなる */
.heading {
  text-box: trim-both cap alphabetic;
  padding-block: calc(8.5px + (1lh - 1cap) / 2);
}
```

**アンチパターン**:
- 自分の端末の書体だけで見て決める。訪問者の端末にある書体へ差し替え、上下の空きを測ってから採用する
- `padding` をほかの CSS や `style` 属性が上書きする見出しに当てる（`text-box` だけが効いて枠が低くなる）

**出典引用**:
> "Different fonts have different base line-heights, meaning that lines of text with the same font-size will produce line boxes of differing heights"
> ([text-box - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-box), セクション "Description") ※2026-12-30に実際にfetch成功

> "text-box と余白は必ず同じ @supports の中に書きます。"
> ([端末の書体が違っても、見出しの文字を真ん中に: CSS の text-box](https://zenn.dev/annrie/articles/css-text-box-heading), セクション "対応していないブラウザ") ※2026-12-30に実際にfetch成功

**出典**:
- [text-box - CSS | MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-box) (MDN、値の意味) ※2026-12-30に実際にfetch成功
- [browser-compat-data: text-box.json](https://github.com/mdn/browser-compat-data/blob/main/css/properties/text-box.json) (MDN BCD、対応ブラウザ) ※2026-12-30に実際にfetch成功
- [端末の書体が違っても、見出しの文字を真ん中に: CSS の text-box](https://zenn.dev/annrie/articles/css-text-box-heading) (Zenn annrie、書体・エンジン別の計測と余白の計算) ※2026-12-30に実際にfetch成功

**バージョン**: Chrome / Edge 133+, Safari 18.2+, Firefox 154+
**確信度**: 中（値の意味と対応状況は MDN / BCD。ばらつきが縮む効果は 1 記事の計測で、手元の書体では縮まなかった）
**最終更新**: 2026-12-30

---
