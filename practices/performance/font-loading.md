# フォント読み込みのベストプラクティス

> preload の使い方は [`web-standards/html.md`](../web-standards/html.md) #8 を参照。

## ルール

### 1. `font-display` は、読みやすさとずれのどちらを優先するかで `swap` と `optional` を使い分ける

`@font-face` には必ず `font-display` を書く。初期値の `auto` は多くのブラウザで `block` と同じ動きになり、読み込みが終わるまで文字が見えない。

| 値 | 動き | 使う場面 |
|---|---|---|
| `swap` | すぐ代替フォントで表示し、読み込めたら差し替える | 本文など、指定の書体で必ず見せたい文字 |
| `optional` | ごく短い時間で間に合わなければ、代替フォントのままにする | 差し替えによるずれを避けたい文字、なくても困らない書体 |
| `block` | 読み込みを待つ間、文字を隠す | アイコンフォントなど、代替フォントでは意味が通じないもの |

**根拠**:
- `swap` は差し替え時にレイアウトがずれるので、代替フォントの寸法調整（#2）と組み合わせる
- `next/font` の既定は `swap`

**コード例**:
```css
@font-face {
  font-family: 'BodyFont';
  src: url('/fonts/body.woff2') format('woff2');
  font-display: swap;
}
```

**出典**:
- [font-display](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/font-display) (MDN)
- [Font API Reference](https://nextjs.org/docs/app/api-reference/components/font) (Next.js公式) ※2026-12-29 確認

**バージョン**: 全モダンブラウザ
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. 代替フォントの寸法を Web フォントに合わせ、差し替え時のずれを抑える

`next/font` を使うなら、`adjustFontFallback`（既定で有効）に任せる。自分で `@font-face` を書く場合は、代替フォントに `size-adjust` などを指定する。値は [Capsize](https://github.com/seek-oss/capsize) や [Fontaine](https://github.com/unjs/fontaine) で計算し、手で決めない。

**根拠**:
- ずれの原因は、文字幅の差による折り返しの変化と、行の高さの差の 2 つ。`line-height` を数値で指定していれば `size-adjust` だけで足りることが多く、`normal` のままなら `ascent-override` / `descent-override` / `line-gap-override` も要る
- 代替フォントの `src` には `local()` を使う。`url()` だと、代替フォント自体の読み込みを待つことになる
- `size-adjust` は書体全体に 1 つの倍率をかけるだけなので、数字・大文字・和欧混在の文ではずれが残る。見出しと本文を、複数の画面幅で確かめる
- Safari は override 系に 27.3 から対応した。それより前は幅の調整だけが効く
- 幅を `ch` で決めた箱は、フォントが替わると幅も変わる。`ch` は `0` の幅だから。大きくずれるなら、`rem` で決める

**コード例**:
```css
/* 数値は例。実際のフォントから計算する */
@font-face {
  font-family: 'BodyFont-Fallback';
  src: local('Arial');
  size-adjust: 105%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}

body {
  font-family: 'BodyFont', 'BodyFont-Fallback', sans-serif;
}
```

**出典**:
- [Improved font fallbacks](https://developer.chrome.com/blog/font-fallbacks) (Chrome for Developers)
- [browser-compat-data: font-face](https://github.com/mdn/browser-compat-data/blob/main/css/at-rules/font-face.json) (MDN、対応状況) ※2026-12-26 fetch
- [Webフォントの切り替えで起きるレイアウトのずれを、代替フォントの寸法調整で減らす](https://zenn.dev/hiro_ghap1/articles/css-font-fallback-metrics-guide) (Zenn、2 つの原因と実測) ※2026-12-26 fetch
- [MDN: length](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/length) (`ch` の定義) ※2026-12-31 確認

**バージョン**: `size-adjust` は Chrome 92+ / Firefox 92+ / Safari 17+、override 系は Chrome 87+ / Firefox 89+ / Safari 27.3+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. フォントは woff2 で配信し、日本語フォントは転送量とリクエスト数を測って分割方法を選ぶ

配信形式は woff2 だけでよい。日本語フォントは文字数が多いので、次のどちらかを実測して選ぶ。

| 方法 | 向いている場合 | 注意 |
|---|---|---|
| Google Fonts のように `unicode-range` で細かく分割する | 表示する文字を事前に決められない（ユーザー投稿など） | 文字が多くの区画に散ると、その数だけリクエストが飛ぶ |
| 表示する文字だけを抜き出したサブセットを自前で配信する | 文字がビルド時に決まる（静的サイトなど） | 内容が変わると欠字する |

**根拠**:
- `unicode-range` は、どのファイルを取得するかを決めるだけで、フォント自体は小さくしない
- 静的サイトで自前のサブセットに切り替え、フォントが 729KB・37 リクエストから 219KB・2 リクエストになった事例がある
- 複数のウェイトを使うなら可変フォントも候補になる。ただし対応する軸は書体ごとに違い、必ず小さくなるわけではない
- `swap` では代替フォントで先に描画されるため、巨大なフォントが LCP に現れないことがある。転送量も合わせて見る

**自前のサブセットを使う場合の必須事項**:
- ビルドで、表示する文字がすべてフォントに含まれるかを検査する。記事の並べ替えや件数の変更でも欠字は起きる
- ファイル名に内容のハッシュを入れる。固定の名前に `immutable` を付けると、作り直しても古いファイルが使われる
- アイコンフォントを絞る場合、クラス名は文字列のまま全体を書く。組み立てた名前は検索で拾えず、欠けてもエラーにならない

**コード例**:
```tsx
// Good: クラス名の全体が検索で見つかる
<i className={isOpen ? 'bi bi-chevron-up' : 'bi bi-chevron-down'} />

// Bad: 名前を組み立てる
<i className={`bi bi-${name}-${direction}`} />
```

**出典**:
- [unicode-range](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/unicode-range) (MDN)
- [Best practices for fonts](https://web.dev/articles/font-best-practices) (web.dev)
- [日本語フォントは unicode-range が効かない](https://zenn.dev/ukintech/articles/japanese-font-selfhost-subset) (Zenn、自前サブセットの実測と欠字検査) ※2026-08-28 fetch
- [アイコンフォントを134KBから15KBにした](https://zenn.dev/testcode01/articles/4db22a9cd7d2d1) (Zenn、不足を検知するテスト) ※2026-12-27 fetch

**バージョン**: 全モダンブラウザ
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. `next/font/google` の日本語フォントは `preload: false` を基本にする

`subsets` は先読みする文字集合の指定で、`"japanese"` は選べない。日本語のファイルは `unicode-range` で分割され、`preload: false` でも必要な分だけ読み込まれる。

**根拠**:
- `preload` は既定で有効なので、`subsets` か `preload: false` のどちらかを指定しないと、ビルドで警告かエラーになる
- `subsets: ['latin']` で先読みされるのは英数字だけで、日本語の表示は速くならない
- ウェイトごとにファイルが分かれる書体（Zen Kaku Gothic New など）で複数のウェイトを指定すると、2 つ目以降のウェイトの日本語ファイルが `latin` と判定され、100 本以上 preload された報告がある。Noto Sans JP などの可変フォントでは起きない
- `subsets: ['latin']` を使う場合は、ビルド結果の HTML で `<link rel="preload" as="font">` の数を確かめる

**コード例**:
```tsx
import { Zen_Kaku_Gothic_New } from 'next/font/google';

// Good
const zenKaku = Zen_Kaku_Gothic_New({ weight: ['400', '700'], preload: false });

// Bad: 2 つ目以降のウェイトの日本語ファイルが大量に preload されうる
const zenKakuBad = Zen_Kaku_Gothic_New({ weight: ['400', '700'], subsets: ['latin'] });
```

**出典**:
- [Font API Reference](https://nextjs.org/docs/app/api-reference/components/font) (Next.js公式、`subsets` と `preload`) ※2026-12-29 確認
- [find-font-files-in-css.ts](https://github.com/vercel/next.js/blob/canary/packages/font/src/google/find-font-files-in-css.ts) (Next.js公式リポジトリ、サブセットの判定) ※2026-10-25 確認
- [next/fontで日本語フォントを使ったら、preloadが121本出てLCPが9.6秒になった](https://zenn.dev/matsutake_prgrm/articles/nextjs-font-japanese-preload-explosion) (Zenn) ※2026-10-19 fetch

**バージョン**: Next.js 13+（`next/font`）
**確信度**: 高
**最終更新**: 2026-12-29

---
