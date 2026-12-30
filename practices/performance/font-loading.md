# フォント読み込みのベストプラクティス

Web フォントは LCP・CLS の主要な悪化要因の 1 つ。フォーマット選定・配信戦略・フォールバック整形の 4 視点で最適化する。

## ルール

### 1. Web フォントは `font-display: swap` または `optional` で FOIT を回避する

`@font-face` には必ず `font-display` を設定する。
初期値は `auto`（表示戦略は UA 任せで、多くのブラウザでは `block` 相当）で、フォント読み込み中にテキストが表示されない（FOIT: Flash of Invisible Text）状態を引き起こす。

**根拠**:
- `block` はおよそ 3 秒間テキストを非表示にする。LCP が大きく悪化する
- `swap` はフォールバックフォントで即座にテキストを表示し、Web フォント読み込み後に差し替える（FOUT: Flash of Unstyled Text を許容）
- `optional` は 100ms のタイムアウトで諦め、フォールバックのまま継続する。ネットワークが遅いユーザーで CLS が発生しない
- ボディテキストには `swap`、装飾的フォントには `optional` が無難

**コード例**:
```css
/* Bad: font-display なし → 初期値 auto（多くのブラウザで block 相当）で FOIT */
@font-face {
  font-family: 'CustomFont';
  src: url('/fonts/custom.woff2') format('woff2');
}

/* Good: 本文用フォントは swap */
@font-face {
  font-family: 'CustomFont';
  src: url('/fonts/custom.woff2') format('woff2');
  font-display: swap;
  font-weight: 400;
  font-style: normal;
}

/* Good: 装飾フォント（見出し等）は optional */
@font-face {
  font-family: 'DisplayFont';
  src: url('/fonts/display.woff2') format('woff2');
  font-display: optional;
}
```

**Next.js Font Optimization（`next/font`）の場合**:
```tsx
// next/font は自動的にセルフホスト + font-display: swap を適用
import { Inter, Noto_Sans_JP } from 'next/font/google';

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',         // デフォルトだが明示
  preload: true,
  fallback: ['system-ui', 'arial'],
});

const notoSansJP = Noto_Sans_JP({
  subsets: ['latin'],      // 日本語は subset 指定が複雑なため preload を切る選択も
  display: 'swap',
  preload: false,          // 日本語フォントは巨大なので preload しない選択肢
});
```

**font-display の各値**:
| 値 | ブロック期間 | スワップ期間 | 用途 |
|----|--------|--------|------|
| `block` | 3s | 不定 | アイコンフォント等、置換すると壊れる用途のみ |
| `swap` | 0 | 不定 | 本文・見出し（推奨） |
| `fallback` | 100ms | 3s | 中間。フォールバック表示を尊重 |
| `optional` | 100ms | 0 | 装飾的フォント。CLS ゼロが最優先 |

**出典**:
- [MDN: font-display](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/font-display) (MDN Web Docs)
- [web.dev: Avoid invisible text during font loading](https://web.dev/articles/avoid-invisible-text) (web.dev)
- [web.dev: Controlling font performance with font-display](https://developer.chrome.com/blog/font-display) (Chrome for Developers)

**バージョン**: CSS Fonts Module Level 4 / すべてのモダンブラウザ
**確信度**: 高
**最終更新**: 2026-10-25

---

### 2. 重要フォントは `<link rel="preload" as="font" crossorigin>` でプリロードする

ファーストビュー内で使われる Web フォントは preload して FOUT 時間を短縮する。
ただし `crossorigin` 属性が必須で、誤った指定では二重ダウンロードが発生する。

**根拠**:
- ブラウザは CSS をパース・適用してから初めて `@font-face` を発見してフォントを取得する。これは LCP より遅いタイミング
- `preload` で HTML パース時にフォント取得を開始することで FOUT 時間を 100-300ms 短縮できる
- フォント取得は CORS 必須（`@font-face` は anonymous モード）なので preload も `crossorigin="anonymous"` が必須
- preload しすぎると優先度判定を壊すため、ファーストビューに必要な 1-2 ウェイトに限定する

**コード例**:
```tsx
// app/layout.tsx (Next.js)
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ja">
      <head>
        {/* Good: 必須ウェイトの woff2 を crossorigin 付きで preload */}
        <link
          rel="preload"
          as="font"
          type="font/woff2"
          href="/fonts/inter-regular.woff2"
          crossOrigin="anonymous"
        />
        <link
          rel="preload"
          as="font"
          type="font/woff2"
          href="/fonts/inter-bold.woff2"
          crossOrigin="anonymous"
        />
      </head>
      <body>{children}</body>
    </html>
  );
}

// Bad: crossorigin なし → 別リクエストとしてフォントが二重取得される
<link rel="preload" as="font" href="/fonts/main.woff2" />

// Bad: 全ウェイトを preload（多すぎて優先度を破壊）
<link rel="preload" as="font" href="/fonts/inter-100.woff2" crossOrigin="" />
<link rel="preload" as="font" href="/fonts/inter-200.woff2" crossOrigin="" />
{/* …500, 600, 700, 800, 900 も */}
```

**Next.js での自動化**:
```tsx
// next/font は preload を自動的に注入する
import { Inter } from 'next/font/google';

const inter = Inter({
  subsets: ['latin'],
  preload: true,          // デフォルト true。Next が自動で <link rel="preload"> を挿入
  weight: ['400', '700'], // 必要なウェイトに絞る
});
```

**preload の判断基準**:
- ファーストビューに含まれるテキストで使われるフォント・ウェイト
- 通常は 1-2 ウェイトに絞る（regular + bold 程度）
- アイコンフォントは preload せずに `font-display: block`（後述）

**出典**:
- [MDN: rel="preload"](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel/preload) (MDN Web Docs)
- [web.dev: Preload web fonts](https://web.dev/articles/preload-optional-fonts) (web.dev)
- [Next.js Docs: next/font](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) (Next.js 公式)

**バージョン**: HTML Living Standard / Next.js 13+
**確信度**: 高
**最終更新**: 2026-05-16

---

### 3. `size-adjust` / fallback metrics でフォント差し替え時のレイアウトシフトを抑える

Web フォントとフォールバックフォントは字幅・行高が異なるため、差し替え時に CLS が発生する。
`@font-face` の `size-adjust` `ascent-override` `descent-override` `line-gap-override` でフォールバックを Web フォントの寸法に合わせる。
`line-height: normal` のままなら 4 つとも、`line-height` を数値で指定しているなら `size-adjust` を先に合わせる。

**根拠**:
- フォント差し替え時の CLS が Core Web Vitals の主要悪化要因の 1 つ
- フォールバックフォントを「Web フォントの形に近づけて」表示することで差し替え時の位置ずれをゼロに近づけられる
- Next.js の `next/font` は `adjustFontFallback` で自動的にこの計算を行う
- 手動計算は [Fontaine](https://github.com/unjs/fontaine) や [Capsize](https://seek-oss.github.io/capsize/) で支援できる
- Safari は `size-adjust` に 17 から、`ascent-override` / `descent-override` / `line-gap-override` に 27.3 から対応した（MDN の互換性データ。`ascent-override` のページは Baseline 2026 Newly available の表示）。Safari 17〜27.2 では縦方向の補正が効かず、幅の調整だけになる
- ずれの原因は「文字幅の差による折り返しの変化」と「行の高さの差」の 2 つに分かれる。Arial → Manrope で、幅 280〜640px の 91 通りを Chrome 159 で測った報告では、`line-height: normal` のとき調整なしで最大 59px、`size-adjust` だけで最大 21px、4 つとも指定で 0px だった。`line-height: 1.5` のときは `size-adjust` だけで 0px になった
- 代替フォントの `src` には `url()` ではなく `local()` を使う。`url()` の代替フォントはそれ自体の読み込みが終わるまで使われず、応答を 5 秒遅らせた実測では補正が効かなかったと報告されている。`local()` は 1 つのフォントフェイスを指すので、太字は別の `@font-face` に分ける
- 幅を `ch` で決めた箱は、文章が変わらなくてもフォントの差し替えで幅が変わり、折り返しと下の要素の位置がずれる。`ch` は書体の `0`（U+0030）の送り幅だから。本文に合わせた `size-adjust` では `0` の幅が合わないことがあるので、`unicode-range: U+0030` に限った代替フォントの定義を、ほかの代替フォントの定義より**後ろ**に足す（前に置くと効かないことを Chromium 159 で確認）

**コード例**:
```css
/* フォールバックフォントを Web フォントの寸法に合わせる */
@font-face {
  font-family: 'CustomFont-Fallback';
  src: local('Arial');
  size-adjust: 105%;             /* フォントサイズを 5% 拡大して幅を合わせる */
  ascent-override: 90%;          /* アセンダー（上余白）の高さ */
  descent-override: 22%;         /* ディセンダー（下余白）の高さ */
  line-gap-override: 0%;
}

body {
  /* Web フォントを最初に、フォールバックを次に */
  font-family: 'CustomFont', 'CustomFont-Fallback', sans-serif;
}

/* Web フォント本体 */
@font-face {
  font-family: 'CustomFont';
  src: url('/fonts/custom.woff2') format('woff2');
  font-display: swap;
}
```

**`ch` で幅を決めた箱がある場合**:
```css
/* 代替フォントの定義をすべて書いた後に置く。0 だけ Web フォントの送り幅に合わせる */
@font-face {
  font-family: 'CustomFont-Fallback';
  src: local('Arial');
  unicode-range: U+0030;
  size-adjust: 123%; /* Web フォントの 0 の送り幅 ÷ 代替フォントの 0 の送り幅（例: 683 / 556） */
}
```

**Next.js での自動化**:
```tsx
import { Inter } from 'next/font/google';

const inter = Inter({
  subsets: ['latin'],
  adjustFontFallback: true,  // デフォルト true。自動で size-adjust 等を計算
});

// next/font は CSS を自動生成する。手動の @font-face 不要
```

**Capsize での計算**:
```ts
import { createFontStack } from '@capsizecss/core';
import inter from '@capsizecss/metrics/inter';
import arial from '@capsizecss/metrics/arial';

const { fontFamily, fontFaces } = createFontStack([inter, arial]);
// 自動的に size-adjust 等を含む CSS を生成
```

**判定基準**:
- 値は、折り返しが変わると影響の大きい見出しと、ファーストビューの本文で測る。`size-adjust` は書体全体に掛かる 1 つの倍率なので、大文字だけの文字列や数字、和文に欧文が混ざる文では合わせた値からずれる。ほかの文章と画面幅でも確認する
- 計算は 1 度だけ行えば良いため、ビルド時生成が望ましい
- 完璧な一致は困難でも、CLS を 0.05 → 0.001 等に劇的に改善できる

**出典**:
- [MDN: size-adjust](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/size-adjust) (MDN Web Docs)
- [MDN: ascent-override](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/ascent-override) (MDN Web Docs)
- [web.dev: Improved font fallbacks](https://developer.chrome.com/blog/font-fallbacks) (Chrome for Developers)
- [Capsize](https://seek-oss.github.io/capsize/) (SEEK OSS)
- [MDN browser-compat-data: css/at-rules/font-face.json](https://github.com/mdn/browser-compat-data/blob/main/css/at-rules/font-face.json) (MDN、`size-adjust` は Chrome 92 / Firefox 92 / Safari 17、override 系は Chrome 87 / Firefox 89 / Safari 27.3) ※2026-12-26に実際にfetch成功
- [Webフォントの切り替えで起きるレイアウトのずれを、代替フォントの寸法調整で減らす](https://zenn.dev/hiro_ghap1/articles/css-font-fallback-metrics-guide) (Zenn HASEGAWA Yoshihiro、4 つの値の測り方と調整前後の実測) ※2026-12-26に実際にfetch成功
  > "幅を合わせるだけでは足りず、行の寸法も合わせる必要があります。"
  > (セクション "ずれの原因は、折り返しの変化と行の高さの差")
- [How a single digit pushed our homepage CLS to 0.67](https://dev.to/vsynary/how-a-single-digit-pushed-our-homepage-cls-to-067-2i49) (dev.to Emmanuel Orta、`ch` 幅の箱が 616px → 762px に広がった事例。低速条件のテストで CLS 0.67 → 0.003 以下) ※2026-12-30に実際にfetch成功
  > "If a block moves when a font loads, measure its width before and after the swap." (セクション "The fix applied to one character")
- [MDN: length](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/length) (MDN、`ch` は `0` の送り幅) ※2026-12-30に実際にfetch成功

**バージョン**: `size-adjust` は Chrome 92+ / Firefox 92+ / Safari 17+、`ascent-override` / `descent-override` / `line-gap-override` は Chrome 87+ / Firefox 89+ / Safari 27.3+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 4. woff2 を採用し、必要に応じてサブセット化する

Web フォントの配信フォーマットは woff2 一択。レガシー対応は不要。
日本語等の大規模文字セットフォントは `unicode-range` でサブセット化するか、可変フォント（variable font）の活用を検討する。
ただし**日本語で `unicode-range` による細分割に頼るのは逆効果になりうる**。Google Fonts の Noto Sans JP は 124 区画に分割されており、本文の文字が区画をまたぐ数だけリクエストが飛ぶ。日本語では「区画分割で配信する」より「実際に表示する文字だけを抽出した 1〜2 ファイルを自前ホストする」ほうが総量・リクエスト数とも小さくなる（実測: 729KB / 37 リクエスト → 219KB / 2 リクエスト）。
自前サブセットを採る場合は、サブセットが**表示中の文字列に依存して壊れる**ことを前提に、ビルドにカバレッジ検査を組み込み、ファイル名固定のサブセットに `immutable` を付けない。

**根拠**:
- woff2 は全モダンブラウザ（IE 除く）でサポート済み。woff（v1）・ttf・otf より 30% 程度小さい
- ブラウザは `@font-face` 内の `src` リストを順に評価するため、woff2 を最初に書けば他フォーマットはダウンロードされない
- 日本語フォント（数 MB）はサブセット化で 30-100KB まで削減できる
- variable font は 1 ファイルで全ウェイト・斜体をカバーし、複数ウェイトをロードするより総容量が小さい
- （反例・例外条件）`unicode-range` は Inter で 7 区画に対し Noto Sans JP は 124 区画に分かれる。本文の文字が区画に散ると区画数ぶんのリクエストが発生し、Latin 向けの前提（1〜2 区画で足りる）が日本語では崩れる
- （実測）Google Fonts 配信からセルフホスト＋サブセットへ切り替えた事例で、フォント 729KB / 37 リクエスト → 219KB / 2 リクエスト、ページ総量 1,366KB / 47 リクエスト → 482KB / 9 リクエスト、FCP 548ms → 412ms
- （運用上の落とし穴）サブセットは「表示される文字」で決まるため、記事の並べ替え・出し分け・件数変更だけでも欠字する。実例ではトップページの記事順を変えただけで必要文字が 740 → 878 字（219KB → 229.6KB）に増えた。ビルドにカバレッジ検査スクリプトを挟んで検知する
- （キャッシュ）ファイル名を固定したサブセットに `Cache-Control: immutable` を付けると、サブセット再生成後も旧ファイルが使われ欠字が残る。ファイル名にハッシュを含めるか `immutable` を外す
- （アイコンフォント）アイコンを 1 つ使うだけでもフォントは丸ごとダウンロードされる。Bootstrap Icons を使う 204 種類に絞り、フォントが 134KB → 15KB になった報告がある。使う名前は `bi-` の検索だけでは拾い切れず（122 / 204 種類）、部品に渡す名前や `-fill` の後付けが漏れた。足りない字形はビルドエラーにならないので、余分に拾う側へ倒し、使う名前が CSS とフォントの両方にあることをテストで確かめる。名前を拾う処理が壊れて空になると「不足 0 件」で通るため、代表的な名前を拾えることもテストする
- 可変フォントは軸を絞ってからサブセット化すると更に小さくなる（`fontTools` の `instancer` でウェイト軸を 400-700 に限定する等）
- （計測上の落とし穴）`font-display: swap` では代替フォントで先に描画されて LCP が早く確定するため、巨大フォントは LCP に現れず Speed Index に出る。未サブセットの日本語フォント 4 ウェイト（12.1MB・総重量の 37%）で LCP 3.1 秒・Speed Index 44.7 秒となった実測があり、LCP だけでフォント重量を判断しない。サブセット化の効果は実使用文字（310 字）で Google Fonts を読ませて `fonts.gstatic.com` の転送量を合計すれば上限値を実測できる（4 ウェイト全文字でも 1.5MB、約 1/8）

**コード例**:
```css
/* Good: woff2 のみ */
@font-face {
  font-family: 'CustomFont';
  src: url('/fonts/custom.woff2') format('woff2');
  font-display: swap;
}

/* Bad: 不要な複数フォーマット（容量とリクエスト数の浪費） */
@font-face {
  font-family: 'CustomFont';
  src:
    url('/fonts/custom.eot'),
    url('/fonts/custom.eot?#iefix') format('embedded-opentype'),
    url('/fonts/custom.woff2') format('woff2'),
    url('/fonts/custom.woff') format('woff'),
    url('/fonts/custom.ttf') format('truetype');
}
```

**サブセット化（日本語等）**:
```css
/* Latin 文字 */
@font-face {
  font-family: 'NotoSansJP';
  src: url('/fonts/noto-jp-latin.woff2') format('woff2');
  unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+2000-206F;
  font-display: swap;
}

/* 日本語ひらがな・カタカナ */
@font-face {
  font-family: 'NotoSansJP';
  src: url('/fonts/noto-jp-kana.woff2') format('woff2');
  unicode-range: U+3000-30FF;
  font-display: swap;
}

/* 漢字（よく使う JIS 第一水準のみ等） */
@font-face {
  font-family: 'NotoSansJP';
  src: url('/fonts/noto-jp-kanji-common.woff2') format('woff2');
  unicode-range: U+4E00-9FFF;
  font-display: swap;
}
```

**Variable Font の活用**:
```css
/* Good: 1ファイルで全ウェイトをカバー */
@font-face {
  font-family: 'InterVariable';
  src: url('/fonts/inter-variable.woff2') format('woff2-variations');
  font-weight: 100 900;  /* 範囲指定 */
  font-style: normal;
  font-display: swap;
}

.thin   { font-weight: 100; }
.normal { font-weight: 400; }
.bold   { font-weight: 700; }
.black  { font-weight: 900; }

/* Bad: 各ウェイトを別ファイルでロード */
@font-face { font-family: 'Inter'; font-weight: 400; src: url('/fonts/inter-400.woff2'); }
@font-face { font-family: 'Inter'; font-weight: 500; src: url('/fonts/inter-500.woff2'); }
@font-face { font-family: 'Inter'; font-weight: 700; src: url('/fonts/inter-700.woff2'); }
{/* …全ウェイト分続く */}
```

**ツール**:
- [glyphhanger](https://github.com/zachleat/glyphhanger) — ページで実際に使われる文字を抽出してサブセット作成
- [pyftsubset](https://fonttools.readthedocs.io/en/latest/subset/) — Python の fontTools 経由でのサブセット化
- [Google Fonts](https://fonts.google.com/) — `&text=...` パラメータで動的サブセット URL を生成可能
- [Fontsource](https://fontsource.org/) — npm 経由で各ウェイト・サブセット済み woff2 を取得
- [fontTools `instancer`](https://fonttools.readthedocs.io/en/latest/varLib/instancer.html) — 可変フォントのウェイト軸を絞ってから配信する

**セルフホスト＋サブセットのビルド検査例**:
```python
# 可変フォントのウェイト軸を 400-700 に限定してからサブセット化する
from fontTools.varLib import instancer

WGHT = (400, 700)
instancer.instantiateVariableFont(font, {"wght": WGHT}, inplace=True, updateFontNames=False)
```
```json
// package.json — サブセットの文字カバレッジをビルドで検査し、欠字のまま公開されるのを防ぐ
"build": "node scripts/check-node-version.mjs && astro build && node scripts/check-font-coverage.mjs"
```

**アイコンフォントのサブセット化**:
```ts
import { readFileSync } from 'node:fs';
import subsetFont from 'subset-font';

// codepoints: パッケージ同梱の bootstrap-icons.json（アイコン名 → 文字コード）
async function buildIconFont(names: string[], codepoints: Record<string, number>) {
  return subsetFont(
    readFileSync('node_modules/bootstrap-icons/font/fonts/bootstrap-icons.woff2'),
    names.map((name) => String.fromCodePoint(codepoints[name])).join(''),
    { targetFormat: 'woff2' },
  );
}
```
```tsx
// Good: アイコン名は文字列で丸ごと書く（検索で拾える）
<i className={`bi bi-${isOpen ? 'chevron-up' : 'chevron-down'}`} />
// Bad: 名前を組み立てる（拾い漏れてもテストが通ることがある）
<i className={`bi bi-${name}-${direction}`} />
```

**出典**:
- [MDN: @font-face - src](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/src) (MDN Web Docs)
- [MDN: unicode-range](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/unicode-range) (MDN Web Docs)
- [web.dev: Reduce web font size](https://web.dev/articles/reduce-webfont-size) (web.dev)
- [web.dev: Variable fonts](https://web.dev/articles/variable-fonts) (web.dev)
- [日本語フォントは unicode-range が効かない — Google Fonts をやめて 729KB を 219KB にした](https://zenn.dev/ukintech/articles/japanese-font-selfhost-subset) (Zenn ukintech、日本語での `unicode-range` 分割の反例・セルフホストサブセットの実測値・カバレッジ検査とキャッシュ運用の追加観点) ※2026-08-28 fetch
- [LCP3.1秒なのに表示完了44.7秒、原因は日本語Webフォント12.1MBだった](https://qiita.com/kusarikakemron/items/fd26062951bf946ae5ec) (Qiita、swap 下で LCP に現れない巨大フォントと Speed Index、サブセット効果の実測手順) ※2026-10-23 fetch
- [アイコンフォントを134KBから15KBにした。難しいのは削ることより「足りない」に気付くこと](https://zenn.dev/testcode01/articles/4db22a9cd7d2d1) (Zenn tkg、アイコンフォントのサブセット化と、不足を検知するテスト) ※2026-12-27に実際にfetch成功

**出典引用**:
> "本文に使われている文字がこの 124 区画に散らばると、その数だけリクエストが飛びます"
> ([日本語フォントは unicode-range が効かない — Google Fonts をやめて 729KB を 219KB にした](https://zenn.dev/ukintech/articles/japanese-font-selfhost-subset), セクション "なぜ日本語で unicode-range が効かないのか") ※2026-08-28に実際にfetch成功

> "サブセットは表示される文字で決まる。並べ替え・出し分け・件数の変更でも壊れます"
> ([日本語フォントは unicode-range が効かない — Google Fonts をやめて 729KB を 219KB にした](https://zenn.dev/ukintech/articles/japanese-font-selfhost-subset), セクション "運用で壊れるポイント") ※2026-08-28に実際にfetch成功

> "LCPは3.1秒なのに、画面が落ち着くまで44.7秒"
> ([LCP3.1秒なのに表示完了44.7秒、原因は日本語Webフォント12.1MBだった](https://qiita.com/kusarikakemron/items/fd26062951bf946ae5ec), セクション "LCPが良いのに遅く感じる理由") ※2026-10-23に実際にfetch成功
> "余分に拾う：フォントが少しだけ大きくなる"
> ([アイコンフォントを134KBから15KBにした。難しいのは削ることより「足りない」に気付くこと](https://zenn.dev/testcode01/articles/4db22a9cd7d2d1), セクション "名前だけを渡す書き方") ※2026-12-27に実際にfetch成功

**バージョン**: woff2 は Chrome 36+, Firefox 39+, Safari 12+ / Variable Fonts は Chrome 62+, Firefox 62+, Safari 11+
**確信度**: 高
**最終更新**: 2026-12-27

---

### 5. `next/font/google` の日本語フォントは `subsets` に `"japanese"` を指定できない — `subsets: ["latin"]` を使う

`Noto_Sans_JP` 等の CJK フォントを `next/font/google` で読み込む際、`subsets` オプションの型定義には `'cyrillic' | 'latin' | 'latin-ext' | 'vietnamese'` のみが許可され、`"japanese"` は指定できない。`subsets` を省略すると `preload: true`（デフォルト）時にビルドエラーになるため、`subsets: ["latin"]` を指定するか `preload: false` にする。

**根拠**:
- `subsets` は「どの文字集合を `<link rel="preload">` で先読みするか」を制御するオプションであり、「フォントが対応する文字」を制限するものではない。日本語グリフは CSS `unicode-range` により 124 以上のファイルへ自動分割され、実際に使われた文字だけがオンデマンドで読み込まれる
- CJK フォントが `subsets` の選択肢から除外されているのは Next.js PR #44594 に由来する。全 unicode-range 分をプリロードするのは非効率なため意図的に外されている
- `subsets` を省略したまま `preload`（デフォルト `true`）を使うと `Preload is enabled but no subsets were specified for font Noto Sans JP` でビルドが失敗する
- ただし、ウェイトごとに別ファイルになる静的フォント（Zen Kaku Gothic New、M PLUS 1p、BIZ UDPGothic など）で `subsets: ["latin"]` のままウェイトを 2 つ以上指定すると、2 つ目以降のウェイトの日本語分割ファイルが `latin` として大量に preload される。`next/font` は Google Fonts の CSS を上から読み、直前のコメント（`/* latin */` 等）でサブセットを判定するが、日本語の分割ブロックにはコメントがなく、1 つ目のウェイトの末尾にある `/* latin */` を引き継ぐため。Noto Sans JP など可変フォントは全ウェイトが同じファイルを共有するので起きない。この判定ロジックは Next.js 16.4.3（2026-10 時点の latest）と canary でも変わっておらず、修正された版はない
- 1 人の著者の報告（Next.js 16.3.0、Zen Kaku Gothic New の 400 / 700、Lighthouse 13.4.1 のモバイル simulate）では、フォントの preload が 121 本になり、LCP 9.6 秒が `preload: false` で 1.7 秒になった。デスクトップでは 1.7 秒 → 0.5 秒。静的フォントで複数ウェイトを使うなら `preload: false` にする。`preload: false` は「読まない」ではなく「全ファイルを先読みしない」指定で、ブラウザが `unicode-range` で必要な分だけ取得する

**コード例**:
```tsx
// Bad: subsets を省略 → preload: true のデフォルトでビルドエラー
import { Noto_Sans_JP } from 'next/font/google';
const notoSansJP = Noto_Sans_JP({ weight: '400' });

// Good: subsets: ["latin"] を明示（日本語グリフは on-demand で読み込まれる）
import { Noto_Sans_JP } from 'next/font/google';
const notoSansJP = Noto_Sans_JP({ weight: '400', subsets: ['latin'] });

// Good: プリロード自体が不要な場合は preload: false でも可
const notoSansJP2 = Noto_Sans_JP({ weight: '400', preload: false });

// Good: 静的フォントで複数ウェイトを使うなら preload: false（2 つ目以降のウェイトの日本語ファイルが latin 扱いで大量 preload されるのを防ぐ）
import { Zen_Kaku_Gothic_New } from 'next/font/google';
const zenKakuGothicNew = Zen_Kaku_Gothic_New({ weight: ['400', '700'], subsets: ['latin'], preload: false });
```

**出典**:
- [vercel/next.js PR #44594: Update subset validation in @next/font/google and fix CJK bug](https://github.com/vercel/next.js/pull/44594) (Next.js 公式リポジトリ、CJK を preload 候補から外し `preload: false` を案内) ※2026-10-25 確認
- [vercel/next.js: packages/font/src/google/find-font-files-in-css.ts](https://github.com/vercel/next.js/blob/canary/packages/font/src/google/find-font-files-in-css.ts) (Next.js 公式リポジトリ、直前のコメントでサブセットを判定する実装。Turbopack 側の `crates/next-core/src/next_font/google/mod.rs` も同じ。16.4.3 の配布物に同梱の実装を Google Fonts の現行 CSS に適用し、Zen Kaku Gothic New・M PLUS 1p・BIZ UDPGothic の 400 / 700 で 120 本以上、Noto Sans JP・Noto Serif JP は 1 本だけ preload 対象になることを確認) ※2026-10-25 確認
- [vercel/next.js: validate-google-font-function-call.ts](https://github.com/vercel/next.js/blob/canary/packages/font/src/google/validate-google-font-function-call.ts) (Next.js 公式リポジトリ、`subsets` 省略時のエラー) ※2026-10-25 確認

**出典引用**:
> "It doesn't make sense to preload all of them"
> ([next/fontで日本語フォントを使うとき、subsetsに"japanese"は書けない](https://zenn.dev/matsutake_prgrm/articles/japanese-webfont-subsets-latin), セクション "4. なぜCJKはsubsetsから除外されているか（Next.js PR #44594）") ※2026-08-31に実際にfetch成功

> "700 の日本語118ファイルは、直前の `/* latin */` を引き継いで、latin として preload されていました。"
> ([next/fontで日本語フォントを使ったら、preloadが121本出てLCPが9.6秒になった](https://zenn.dev/matsutake_prgrm/articles/nextjs-font-japanese-preload-explosion), セクション "preload されたのは、2つ目のウェイトの日本語だけだった") ※2026-10-19に実際にfetch成功

**バージョン**: Next.js 13+ (`next/font`)
**確信度**: 高（公式 PR とソースで確認。LCP の数値は 1 人の著者の実測）
**最終更新**: 2026-10-25

---

## 関連プラクティス

- [`performance/core-web-vitals.md`](./core-web-vitals.md) - LCP・CLS の改善（フォント関連はここからリンク）
- [`web-standards/html.md`](../web-standards/html.md) - リソースヒント（`preload` 等）の使い分け
