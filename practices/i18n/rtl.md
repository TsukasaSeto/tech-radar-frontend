# RTL（右から左）の言語への対応のベストプラクティス

アラビア語・ヘブライ語・ペルシア語・ウルドゥー語のように、右から左に書く言語への対応を扱う。

## ルール

### 1. 余白や位置は論理プロパティで書き、左右の入れ替えをブラウザに任せる

`margin-left` の代わりに `margin-inline-start` のように、文の始まりと終わりを基準に書く。`dir="rtl"` を付けると自動で左右が入れ替わる。

**根拠**:
- `left` と `right` は、文の方向が変わっても動かない。後からアラビア語などに対応するとき、すべての上書きが必要になる
- Flexbox と Grid の並びは、文の方向に従って自動で反転する。`rtl:` で列を入れ替えると、二重に反転して元に戻る
- `transform` の移動やスライドのアニメーションは反転しない。ここだけ、方向ごとの指定を書く
- 地図の東西や写真の切り抜きのように、文の方向と関係がない位置には `left`・`right` を使う
- Tailwind CSS には `ms-*`・`me-*`・`ps-*`・`pe-*`・`text-start` がある。位置の指定は `inset-s-*`・`inset-e-*` を使う。`start-*`・`end-*` は 4.2 で非推奨になった

**コード例**:
```css
/* Good */
.card {
  margin-inline-start: 16px;
  padding-inline-end: 24px;
  border-inline-start: 2px solid;
  text-align: start;
}
```

```html
<!-- Good: Tailwind CSS。反転しない transform だけ、rtl: で補う -->
<div class="relative ps-6 text-start">
  <span class="absolute inset-s-0 top-0">1</span>
  <div class="-translate-x-full rtl:translate-x-full">…</div>
</div>
```

```css
/* Bad: RTL でも左に余白と線が残る */
.card {
  margin-left: 16px;
  border-left: 2px solid;
  text-align: left;
}
```

**出典**:
- [CSS logical properties and values](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Logical_properties_and_values) (MDN) ※2026-12-31 確認
- [top / right / bottom / left](https://tailwindcss.com/docs/top-right-bottom-left) (Tailwind CSS、inset-s と inset-e) ※2026-12-31 確認
- [Tailwind CSS changelog](https://github.com/tailwindlabs/tailwindcss/blob/main/CHANGELOG.md) (start-* と end-* の非推奨) ※2026-12-31 確認

**バージョン**: 全モダンブラウザ / `inset-s-*` は Tailwind CSS 4.2+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. 文書の方向は `<html dir>` に指定し、混在する文字は `<bdi>` で分離する

対応する言語の設定に方向（`ltr` / `rtl`）を持たせ、`<html>` の `lang` と一緒に出力する。文の中に入れるユーザー名や電話番号は `<bdi>` で囲む。

**根拠**:
- `lang` を付けても、文の方向は変わらない。`dir` は別に指定する
- 方向は言語名だけでは決まらない。同じ言語でも文字体系で変わり、`ar-Latn` は左から右、`az-Arab` は右から左になる。対応する言語が決まっているなら、一覧に書くのが確実
- 方向の分からないユーザー入力は、前後の文と混ざると記号や数字の位置が入れ替わる。`<bdi>` は中身の方向を自動で判定し、周囲から切り離す。入力欄には `dir="auto"` を使う
- 電話番号のように方向が決まっているものは `<bdi dir="ltr">` にする。`<bdo>` は文字の並べ替えを強制的に上書きするもので、通常の表示には使わない
- `<code>` だけでは方向は変わらない。右から左の文では、`.env` が `env.`、`C++` が `++C` と表示される。`<code dir="ltr">` で囲む

**コード例**:
```ts
// Good: i18n/locales.ts
export const localeDirections = { ja: 'ltr', en: 'ltr', ar: 'rtl' } as const;
export type SupportedLocale = keyof typeof localeDirections;
```

```tsx
// Good: ロケールを検証した layout の中で使う
import type { ReactNode } from 'react';
import { localeDirections, type SupportedLocale } from '@/i18n/locales';

export function Document({ locale, children }: { locale: SupportedLocale; children: ReactNode }) {
  return (
    <html lang={locale} dir={localeDirections[locale]}>
      <body>{children}</body>
    </html>
  );
}
```

```html
<!-- Good -->
<p>投稿者: <bdi>إيان</bdi>（3 件）</p>
<p dir="rtl">الهاتف: <bdi dir="ltr">+1 (555) 123-4567</bdi></p>
<p dir="rtl">استخدم <code dir="ltr">.env</code> في المثال.</p>
```

```html
<!-- Bad: 右から左の文の中で、+ や括弧の位置が入れ替わる -->
<p dir="rtl">الهاتف: +1 (555) 123-4567</p>
```

**出典**:
- [Structural markup and right-to-left text in HTML](https://www.w3.org/International/questions/qa-html-dir) (W3C) ※2026-12-31 確認
- [Inline markup and bidirectional text in HTML](https://www.w3.org/International/articles/inline-bidi-markup/) (W3C、bdi と bdo) ※2026-12-31 確認
- [Intl.Locale.prototype.getTextInfo()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Locale/getTextInfo) (MDN、任意の言語タグから方向を調べる場合) ※2026-12-31 確認
- [Why .env turns into env. in an Arabic paragraph, and a small check for it](https://dev.to/akiohirayama/why-env-turns-into-env-in-an-arabic-paragraph-and-a-small-check-for-it-2dep) (dev.to akiohirayama、囲み忘れを探すスクリプト) ※2027-01-01 確認

**バージョン**: HTML Living Standard
**確信度**: 高
**最終更新**: 2027-01-01

---

### 3. アイコンは、意味が文の方向に従うものだけを反転する

「戻る」「進む」のように、読む方向に沿った意味を持つアイコンだけを RTL で左右反転する。形が矢印かどうかではなく、意味で決める。

**根拠**:
- 反転するもの: 前後のページへの移動、字下げ、手順の進行
- 反転しないもの: 動画の再生・早送り、地図の方角、検索、チェックマーク、時計。メディアの操作は、文ではなく時間の進む向きを表す
- `:dir(rtl)` は、要素の実際の方向で判定する。`[dir="rtl"] .icon` は、RTL の中に置いた LTR の領域にも効いてしまう
- 左右反転には `scale: -1 1` を使う。180 度の回転は上下も入れ替わり、上下対称でないアイコンでは形が変わる
- Next.js など、Lightning CSS で古いブラウザにも対応する設定では、`:dir(rtl)` が `:lang(ar)` などの一覧に置き換わる。ラテン文字で書いたアラビア語（`lang="ar-Latn" dir="ltr"`）を扱うなら、反転に使えない。Tailwind の `rtl:` も同じ

**コード例**:
```css
/* Good: 反転するアイコンにだけクラスを付ける */
.icon-directional:dir(rtl) {
  scale: -1 1;
}
```

```html
<!-- Good: 名前は意味で付け、向きを書かない -->
<button type="button" aria-label="前のページ">
  <svg class="icon-directional" aria-hidden="true">…</svg>
</button>
<button type="button" aria-label="再生">
  <svg aria-hidden="true">…</svg>
</button>
```

```css
/* Bad: 検索や再生のアイコンまで反転する */
[dir="rtl"] svg {
  transform: scaleX(-1);
}
```

```css
/* lang と dir が食い違う文章を扱う場合（Tailwind v4）: dir 属性だけで判定する */
@import "tailwindcss";
@custom-variant rtl (&:where([dir="rtl"], [dir="rtl"] *));
```

**出典**:
- [Bidirectionality](https://m2.material.io/design/usability/bidirectionality.html) (Material Design、反転するものとしないもの) ※2026-12-31 確認
- [Right to left](https://developer.apple.com/design/human-interface-guidelines/right-to-left) (Apple) ※2026-12-31 確認
- [:dir()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:dir) (MDN) ※2026-12-31 確認
- [tailwindcss: variants.ts](https://github.com/tailwindlabs/tailwindcss/blob/main/packages/tailwindcss/src/variants.ts) (Tailwind のソース、`rtl` の定義) ※2026-12-31 確認
- [Tailwind's rtl: flipped an arrow in left-to-right text](https://dev.to/sahilsblend90/tailwinds-rtl-flipped-an-arrow-in-left-to-right-text-the-css-compiler-had-swapped-direction-for-3ibc) (置き換えで誤って反転した事例) ※2026-12-31 確認

**バージョン**: `:dir()` は Chrome / Edge 120、Firefox 49、Safari 16.4 以降
**確信度**: 高
**最終更新**: 2026-12-31

---
