# バンドルサイズ最適化のベストプラクティス

## ルール

### 1. `next/dynamic` で非クリティカルなコンポーネントを遅延読み込みする

ファーストビューに不要なコンポーネント（モーダル・リッチテキストエディタ・チャートなど）は
`dynamic()` で遅延読み込みする。対象はユーザーの操作がなければ表示されない UI に限り、初期表示で必ず描画されるコンポーネントは分割しない（下の追加根拠を参照）。

**根拠**:
- 初期バンドルサイズが減少し、TTI（Time to Interactive）が改善する
- SSRが不要なコンポーネントは `{ ssr: false }` でサーバーサイド実行を省略できる。ただし `ssr: false` は Client Component の中でしか指定できず、Server Component で使うとエラーになる
- モーダルなど条件付き表示要素は表示時に読み込めば十分
- 遅延読み込みしたライブラリから定数を 1 つ静的に import するだけで、本体が初期バンドルに戻ることがある。1 ファイルにまとまった react-joyride 3.2.0 を使った検証（Next.js 16.5.3）では、文字列定数 1 つの import で最初のページの JS が gzip 後 25.0KB 増え、`"sideEffects": false` があっても防げなかったと報告されている。ライブラリの設定で値を自分で決められるならそうし、できなければ値をコピーしたうえで `import type` と `satisfies` で元の型と照合する（下のコード例）

**コード例**:
```tsx
// app/blog/_components/BlogEditor.tsx
'use client';
import { useState } from 'react';
import dynamic from 'next/dynamic';
import { EditorSkeleton } from '@/components/EditorSkeleton';

// 「編集する」を押すまで表示されない重いエディタを遅延読み込み
const RichTextEditor = dynamic(
  () => import('@/components/RichTextEditor'),
  {
    loading: () => <EditorSkeleton />,  // 読み込み中の表示
    ssr: false,  // ブラウザ API に依存するためプリレンダリングしない（Client Component 内でのみ指定可）
  }
);

// モーダルは開いた時に読み込む
const ConfirmDialog = dynamic(() => import('@/components/ConfirmDialog'));

export default function BlogEditor() {
  const [isEditing, setIsEditing] = useState(false);
  const [isDialogOpen, setIsDialogOpen] = useState(false);

  return (
    <div>
      {/* isEditing が true になって初めてエディタのチャンクを読み込む */}
      {isEditing ? (
        <RichTextEditor />
      ) : (
        <button onClick={() => setIsEditing(true)}>編集する</button>
      )}

      <button onClick={() => setIsDialogOpen(true)}>削除</button>
      {isDialogOpen && <ConfirmDialog onClose={() => setIsDialogOpen(false)} />}
    </div>
  );
}

// チャートライブラリなど大きな依存を持つコンポーネント（同じ 'use client' ファイル内で定義する）
const DataChart = dynamic(
  () => import('@/components/DataChart'),  // chart.js などを含む
  { ssr: false }
);
```

```ts
// Bad: 遅延読み込みしたライブラリ本体が初期バンドルに入りうる
// import { PORTAL_ELEMENT_ID } from 'react-joyride';

// Good: 値はコピーし、型だけを参照する。元の値が変わる・消える・string に広がると型エラーになる
import type { PORTAL_ELEMENT_ID } from 'react-joyride';

type RejectString<T extends string> = string extends T ? never : T;

export const TOUR_PORTAL_ID =
  'react-joyride-portal' satisfies RejectString<typeof PORTAL_ELEMENT_ID>;
// 検知できるのは tsc を実行したときだけ。CI で tsc --noEmit を回す
```

**出典**:
- [Next.js Docs: Lazy Loading](https://nextjs.org/docs/app/guides/lazy-loading) (Next.js公式、"`ssr: false` option is not supported in Server Components.") ※2026-10-25 確認
- [定数1つでJSが25KB増えたので、型だけimportした](https://zenn.dev/onthebakery/articles/d41c7be0952fa3) (Zenn on the bakery、定数の import によるバンドル増の計測と `satisfies` でのずれ検知) ※2026-12-22に実際にfetch成功
  > "ライブラリの定数を1つimportしただけで、遅延読み込みにしていたライブラリ本体まで、最初のページに入ってしまうことがあります。"
  > (セクション "はじめに")

**バージョン**: Next.js 13+
**確信度**: 高
**最終更新**: 2026-12-22

---

### 2. バンドルアナライザーで依存関係のサイズを可視化する

バンドルの中身を可視化し、肥大化した依存ライブラリを特定・置き換えする。
Next.js 16 の既定である Turbopack のビルドでは `next analyze`（16.1+）を使う。Next.js 16.4+ では、Turbopack のモジュールグラフを使う agent skill `next-bundle-optimizer` で AI エージェントにインポート関係を調査・修正させることもできる（既定は報告のみ、`fix` で適用）。`@next/bundle-analyzer` は Webpack プラグインなので、`next build --webpack` でビルドする場合（と v15 以前の Webpack ビルド）に限って使う。Next.js 17（2027 年初め予定）で webpack のサポートが削除されるため、`@next/bundle-analyzer` を使う経路は Next.js 16 LTS までと考え、分析は `next analyze` に移しておく（#10）。

**根拠**:
- バンドルサイズの問題は可視化しなければ発見が困難
- 特定のライブラリ（moment.js、lodash など）が不必要に大きいことがある
- tree-shaking が効かない形でインポートしているケースを発見できる
- `next analyze` は実行した分析のスナップショットを自動保存し、差分で最適化の効果や機能追加・依存更新後のバンドル増加を測れる。`lazy(() => import(...))` で遅延化したつもりでも、同じバンドル内の別モジュールが静的 import していれば初期ロードに残る（Next.js 16.4 公式ブログ）
- Turbopack は Webpack プラグインに対応しないため、Turbopack のビルドに `@next/bundle-analyzer` を組み込んでもレポートは出ない
- 公式ブログは、Next.js 17 で Turbopack を唯一のバンドラにして webpack のサポートを削除すると告知している（Next.js 16 LTS は 2028 年後半まで重大なバグ修正とセキュリティ更新が続く）

**コード例**:
```bash
# Turbopack（Next.js 16 の既定）: 対話的なビューをブラウザで開く
npx next analyze

# 結果を .next/diagnostics/analyze に書き出す（Before / After の比較や共有用）
npx next analyze --output
cp -r .next/diagnostics/analyze ./analyze-before-refactor
```

```ts
// Webpack でビルドする場合のみ: @next/bundle-analyzer
// next.config.ts
import type { NextConfig } from 'next';
import withBundleAnalyzer from '@next/bundle-analyzer';

const analyzerConfig = withBundleAnalyzer({
  enabled: process.env.ANALYZE === 'true',
});

const nextConfig: NextConfig = {
  // 設定...
};

export default analyzerConfig(nextConfig);

// package.json（Next.js 16 では --webpack を付けないと Turbopack でビルドされる）
// "analyze": "ANALYZE=true next build --webpack"
```

```tsx
// Bad: lodash 全体をインポート（tree-shaking が効きにくい）
import _ from 'lodash';
const sorted = _.sortBy(items, 'name');

// Good: 必要な関数のみインポート
import sortBy from 'lodash/sortBy';
const sorted = sortBy(items, 'name');

// Better: ネイティブ実装で置き換え（依存なし）
const sorted = [...items].sort((a, b) => a.name.localeCompare(b.name));

// moment.js → day.js または date-fns に移行
// moment.js: ~300KB → day.js: ~2KB
import dayjs from 'dayjs';
const formatted = dayjs(date).format('YYYY-MM-DD');
```

**出典**:
- [Next.js Docs: Optimizing package bundling](https://nextjs.org/docs/app/guides/package-bundling) (Next.js公式、Turbopack 用の `next analyze` と Webpack 用の `@next/bundle-analyzer`) ※2026-10-25 確認
- [Next.js Docs: Turbopack](https://nextjs.org/docs/app/api-reference/turbopack) (Next.js公式、"Turbopack does not support webpack plugins."、`--webpack` フラグ) ※2026-10-25 確認

- [Ship less JavaScript in Next.js with your AI agent](https://nextjs.org/blog/ship-less-javascript-with-ai) (Next.js 公式ブログ、16.4 の `next-bundle-optimizer` skill・スナップショット比較・遅延化が静的 import で無効になる例)
  > "However, if any other module in the same bundle statically imports ./HeavyComponent, its code still loads upfront." (セクション "Bundle analysis, now for agents") ※2026-10-28 fetch
- [Deprecating webpack support as Next.js moves to Turbopack](https://nextjs.org/blog/deprecating-webpack-support-as-nextjs-moves-to-turbopack) (Next.js 公式ブログ、Next.js 17 での webpack サポート削除と 16 LTS の延長) ※2026-12-17 fetch
  > "In early 2027, Next.js 17 will make Turbopack the only bundler in Next.js and remove support for webpack." (冒頭)

**バージョン**: Next.js 16.1+（`next analyze`）、16.4+（`next-bundle-optimizer` skill・スナップショット比較）。Webpack ビルドの `@next/bundle-analyzer` は 13+（`next.config.ts` は 15+）〜 16 LTS（Next.js 17 で webpack サポート削除予定）
**確信度**: 高
**最終更新**: 2026-12-17

---

### 3. Server Components でクライアントバンドルを削減する

重い処理やデータ変換ロジックは Server Components に移動し、
クライアントに送るJavaScriptを最小化する。

**根拠**:
- Server Components はクライアントバンドルに含まれない（JS ゼロ）
- マークダウンパーサー・日付ライブラリなどの重いライブラリをサーバーのみで使える
- `react-server-components` の思想に沿った設計でパフォーマンスが向上する
- ライブラリだけでなくデータも対象になる。Client Component が巨大なマスターデータのモジュールを import すると、使う項目が少なくても全体がクライアントに入りうる。1 記事は、フィルター UI からの import で約 609KB の文章データがバンドルに入っていたと報告している。Server Component で必要な項目だけの型に詰め直して props で渡し、クライアント側はその型だけを `import type` する
- サーバーに移しても XSS 対策は別途必要。marked は出力 HTML をサニタイズしないため、ユーザー由来の Markdown を `dangerouslySetInnerHTML` に渡すなら、変換後の HTML を DOMPurify（サーバー側では isomorphic-dompurify）に通す（`practices/security/xss.md` #1）
- データの取得はコンポーネントから DB を直接呼ばず DAL 関数を経由する（`practices/architecture/data-access-layer.md` #1）

**コード例**:
```tsx
// Bad: クライアントコンポーネントで重いライブラリを使う
// → marked と DOMPurify がクライアントバンドルに含まれる
'use client';
import { marked } from 'marked';
import DOMPurify from 'dompurify';

export function MarkdownRenderer({ content }: { content: string }) {
  const html = DOMPurify.sanitize(marked.parse(content, { async: false }));
  return <div dangerouslySetInnerHTML={{ __html: html }} />;
}

// Good: Server Component に移動
// → marked と DOMPurify がクライアントバンドルに含まれない
import { marked } from 'marked';
import DOMPurify from 'isomorphic-dompurify';

export async function MarkdownRenderer({ content }: { content: string }) {
  // marked は出力をサニタイズしないので、変換後の HTML を必ず DOMPurify に通す
  const html = DOMPurify.sanitize(await marked.parse(content));
  return <div dangerouslySetInnerHTML={{ __html: html }} />;
}

// 日付フォーマット、通貨変換などの変換処理も同様
// Server Component で処理してからクライアントに文字列として渡す
import { getProduct } from '@/app/_lib/dal/product';

async function PriceDisplay({ productId }: { productId: string }) {
  // DAL 経由で取得する（見つからなければ DAL 内で notFound() する）
  const product = await getProduct(productId);
  const formattedPrice = new Intl.NumberFormat('ja-JP', {
    style: 'currency',
    currency: 'JPY',
  }).format(product.price);

  // クライアントには処理済みの文字列だけ渡す
  return <span>{formattedPrice}</span>;
}
```

```tsx
// characters-data.ts は長文の説明を含む大きなマスターデータ
// lib/client-projections.ts
import 'server-only'; // 値として Client Component から import するとビルドエラーになる
import { characters } from './characters-data';

export type SlimCharacter = { slug: string; name: string; role: string };
export const getSlimCharacters = (): SlimCharacter[] =>
  characters.map(({ slug, name, role }) => ({ slug, name, role }));

// app/page.tsx（Server Component）
import { getSlimCharacters } from '@/lib/client-projections';
import { TeamBuilder } from './team-builder';

export default function Page() {
  return <TeamBuilder characters={getSlimCharacters()} />;
}

// app/team-builder.tsx
'use client';
import type { SlimCharacter } from '@/lib/client-projections'; // 型だけ。実行時の import は残らない

export function TeamBuilder({ characters }: { characters: SlimCharacter[] }) {
  return <ul>{characters.map((c) => <li key={c.slug}>{c.name}</li>)}</ul>;
}

// Bad: Client Component から import { characters } from '@/lib/characters-data' する
```

**出典**:
- [Next.js Docs: Server and Client Composition Patterns](https://nextjs.org/docs/app/building-your-application/rendering/composition-patterns) (Next.js公式)
- [Marked Documentation](https://marked.js.org/) (marked 公式、"Marked does not sanitize the output HTML." として DOMPurify を推奨) ※2026-10-25 確認
- [Keeping a 609 KB Game Database Out of Next.js 16 Client Bundles](https://dev.to/jasonguo/keeping-a-609-kb-game-database-out-of-nextjs-16-client-bundles-rsc-projections-edge-hygiene-na) (dev.to Jason Guo、マスターデータの混入と、項目を絞って渡す構成) ※2026-12-27に実際にfetch成功
  > "we banned client components from importing data files directly."
  > (セクション "1. Server-Computed Slim Projections Across the RSC Boundary")

**バージョン**: Next.js 13+
**確信度**: 高
**最終更新**: 2026-12-27

---

### 4. `import()` による動的インポートとRoute-based Code Splitting を実装する

ページ単位（Route-based）でコードを分割し、現在のルートに必要なJavaScriptのみを
読み込む。Vite・Webpack どちらでも `import()` で実現できる。

**根拠**:
- ユーザーが訪問しないページのJSは初期ロード時に不要
- Route-based splitting は最もコスト対効果が高いコード分割戦略
- Next.js App Router はページコンポーネントを自動的にルートごとに分割するが、
  ページ内の重い機能モジュールは追加で動的インポートが必要
- 動的インポートは、同じモジュールへ静的に届く経路が 1 本でも残っていると効かない。1 記事では、検索データ（約 2MB の JSON）を `import()` にした後も、検索欄が静的に読む小さな表示部品がヘルパー経由で同じデータを読んでいた。
  さらに root の `not-found.tsx` に検索欄を置いていたため、そのビルドでは検索欄の無いページにも同じデータが載っていた。Network タブで大きい JS を開き、データ中の文字列で検索して確かめる
- `requestIdleCallback` などで先読みすると、使わない人にもダウンロードと解析の負担がかかる。重いデータは、検索欄に触れたときなど使う操作を合図に読み込み、失敗したら保持した Promise を捨てて次の操作でやり直せるようにする

**コード例**:
```tsx
// Vite + React Router でのRoute-based Code Splitting
import { lazy, Suspense } from 'react';
import { Routes, Route } from 'react-router-dom';

// lazy() で各ページコンポーネントを動的インポート
const HomePage = lazy(() => import('@/pages/HomePage'));
const DashboardPage = lazy(() => import('@/pages/DashboardPage'));
const SettingsPage = lazy(() => import('@/pages/SettingsPage'));
// → それぞれ別のチャンクに分割される

export function AppRouter() {
  return (
    <Suspense fallback={<PageSkeleton />}>
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/dashboard" element={<DashboardPage />} />
        <Route path="/settings" element={<SettingsPage />} />
      </Routes>
    </Suspense>
  );
}

// ページ内の機能モジュールも動的インポートで遅延読み込み
// （PDFエクスポートなど、特定アクション時のみ必要な機能）
async function handleExportPDF() {
  // クリック時に初めて読み込む（初期バンドルに含めない）
  const { generatePDF } = await import('@/lib/pdf-generator');
  await generatePDF(currentData);
}
```

```tsx
// Next.js App Router: ページは自動分割されるが、ページ内コンポーネントは手動
// ssr: false を使うので Client Component に置く（Server Component ではエラー。#1 参照）
'use client';
import dynamic from 'next/dynamic';
import { MapSkeleton } from '@/components/MapSkeleton';

// 重い機能は明示的に動的インポート
export const MapComponent = dynamic(() => import('@/components/MapComponent'), {
  loading: () => <MapSkeleton />,
  ssr: false,
});
```

```ts
// Good: データも、それに依存する部品も、使う操作のときにまとめて読み込む
let modules: Promise<[typeof import('@/lib/emoji-data'), typeof import('./StickerArt')]> | null = null;

export function loadSearch() {
  modules ??= Promise.all([import('@/lib/emoji-data'), import('./StickerArt')]).catch((error) => {
    modules = null; // 失敗した Promise を残さず、次の操作で再試行する
    throw error;
  });
  return modules;
}

// Bad: emoji-data だけを import() にしても、StickerArt が内部で静的に読むので効かない
// import { StickerArt } from './StickerArt';
```

**出典**:
- [MDN: import() (Dynamic import)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import) (MDN Web Docs)
- [Vite Docs: Code Splitting](https://vite.dev/guide/features#dynamic-import) (Vite公式)
- [My 404 page was shipping 2 MB of JSON to every visitor](https://dev.to/hyperscale_54/my-404-page-was-shipping-2-mb-of-json-to-every-visitor-5goa) (dev.to Hyperscale、Next.js 16 の静的書き出しで、残った静的 import と `not-found.tsx` がデータを全ページに載せていた事例) ※2026-12-29に実際にfetch成功
  > "a dynamic import only helps if nothing else in the file reaches the same module by another path." (セクション "2. The 404 page put it straight back")

**バージョン**: React 18+, Vite 5+, Next.js 13+
**確信度**: 高
**最終更新**: 2026-12-29

---

#### 追加根拠 (2026-05-16) — ルール4「`import()` による動的インポートとRoute-based Code Splitting を実装する」

新たに以下の記事でコード分割の**過剰適用アンチパターン**が実例付きで示された:
- [[Frontend Performance - Part 16] 配信最適化の総仕上げ：Code Splitting・Cache・CDN戦略まとめ](https://qiita.com/tuanphan/items/e332db235525cfb9d10b) (Qiita tuanphan / 2026-05-15) ※2026-05-16に実際にfetch成功

**出典引用**:
> 「チャンクを細かくしすぎるとリクエスト数が増え、モバイルネットワークではオーバーヘッドが顕著になります」
> (セクション "Code Splitting の警告")

**追加の知見（反例・例外条件）**:

コード分割の粒度が細かすぎる場合（例: 5KB チャンクが 100 個）、並列リクエスト数の増加がモバイルネットワークではむしろ遅延を招く。分割の粒度は「ルート単位 > 機能モジュール単位 > コンポーネント単位」の優先順位で粗くすることが望ましい。

また同記事では HTTP キャッシュ戦略についても言及しており、リソース種別ごとの推奨設定は以下の通り:
```text
静的アセット（JS/CSS + ハッシュ付き）: Cache-Control: max-age=31536000, immutable
HTML:                                  Cache-Control: no-cache（+ ETag / Last-Modified）
古いデータを許容できる API:             Cache-Control: stale-while-revalidate=60
```

**確信度**: 既存（高）→ 高（過剰分割のアンチパターンと粒度設計の原則を追加）

---

### 5. Bundle Analyzer によるサイズ検証を CI に組み込む

バンドルサイズの増大をプルリクエスト段階で検知するため、CI に自動チェックを組み込む。
人手によるローカル確認では見落としが発生しやすい。

**根拠**:
- 依存ライブラリの追加・アップデートでバンドルサイズが無自覚に増大するリスクがある
- CI で size budget を設定することで、レグレッションを自動検出できる
- PRごとにサイズ差分をコメントで可視化することでレビュー品質が向上する
- Next.js 16.5+ では `next build --analyze` で本番ビルドと同時にバンドルレポート（`.next/diagnostics/analyze`）を出せる。`next analyze --output` を別に回す 2 回目のコンパイルが要らず、レポートの JS / CSS / ソースマップがデプロイする本番ビルドと一致する（公式）

**コード例**:
```yaml
# .github/workflows/bundle-size.yml
name: Bundle Size Check

on:
  pull_request:
    branches: [main]

jobs:
  bundle-size:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Setup Node.js
        uses: actions/setup-node@v7
        with:
          node-version: '24'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build
        # Next.js 16.5+ なら同じビルドでレポートも出す: npx next build --analyze

      # bundlesize パッケージでサイズ上限を検証
      - name: Check bundle size limits
        run: npx bundlesize
```

package.json に置く bundlesize の設定。App Router のクライアント JS は Turbopack / Webpack のどちらでも `.next/static/chunks/` 以下（Webpack ではルートごとに `app/` などのサブディレクトリ）に出力されるので、`**` で全チャンクを対象にする（`chunks/pages/*.js` だけでは App Router のチャンクが検査されない）。

```json
{
  "bundlesize": [
    {
      "path": ".next/static/chunks/**/*.js",
      "maxSize": "100 kB"
    },
    {
      "path": ".next/static/**/*.css",
      "maxSize": "50 kB"
    }
  ]
}
```

**出典**:
- [bundlesize GitHub](https://github.com/siddharthkp/bundlesize) (siddharthkp / OSS)
- [Next.js Docs: Optimizing package bundling](https://nextjs.org/docs/app/guides/package-bundling) (Next.js公式)
- [Next.js 16.5](https://nextjs.org/blog/next-16-5) (Next.js 公式ブログ、`next build --analyze` で本番ビルド中にレポートを生成) ※2026-12-02 fetch
  > "This lets you avoid running a second compilation of your app, and also guarantees that the JavaScript, CSS, and source maps you see in the bundle report match your production deployment exactly."
  > (セクション "Bundle reports can now be generated during builds")

**バージョン**: Next.js 13+, GitHub Actions（`next build --analyze` は Next.js 16.5+）
**確信度**: 中
**最終更新**: 2026-12-02

---

### 6. 共有チャンクを肥大化させている内部バレルexportは削除し、直接パスでインポートする

`atoms/molecules/organisms` などの内部UIコンポーネントディレクトリに置いた `index.ts` バレルファイルが共有チャンクを肥大化させていると計測（`next analyze` 等）で確認できたら、そのバレルを削除し、インポートパスを直接指定する。すべての内部バレルが tree-shaking を妨げるわけではないので、削除の対象は計測で問題が出たバレルに限る。

**根拠**:
- 副作用を含むモジュールや再エクスポートが多いバレルはモジュールグラフを複雑にし、ビルドツールが未使用コードを除去しきれないことがある
- 内部バレル削除は全ページ共有チャンクを半分まで削減した実測事例がある（下記出典の 1 事例）
- バレルexportはHMR（Hot Module Replacement）速度も低下させ、開発体験を悪化させる
- 外部ライブラリには `optimizePackageImports` で対応し、内部コードは直接パスインポートに統一する

**コード例**:
```ts
// Bad: 内部バレルexport（src/components/atoms/index.ts）
export { Button } from './Button';
export { Input } from './Input';
export { Avatar } from './Avatar';
// → バンドラーが使われていないコンポーネントを除去できないリスクがある

// Good: 直接パスインポート
import { Button } from '@/components/atoms/Button';
import { Input } from '@/components/atoms/Input';

// ESLint で削除したバレルのパスそのものへのインポートを禁止し、CI で回帰を防ぐ
// paths は完全一致で判定するので '@/components/atoms/Button' は禁止されない
// （patterns.group は gitignore 形式なので、'@/components/atoms' を書くと配下の直接パスまで禁止される）
// .eslintrc
{
  "rules": {
    "no-restricted-imports": ["error", {
      "paths": [
        { "name": "@/components/atoms", "message": "Use direct path imports: e.g. '@/components/atoms/Button'" },
        { "name": "@/components/molecules", "message": "Use direct path imports" },
        { "name": "@/components/organisms", "message": "Use direct path imports" }
      ]
    }]
  }
}

// next.config.ts: 外部ライブラリのバレルインポートは optimizePackageImports で対応
const nextConfig = {
  experimental: {
    optimizePackageImports: ['@mui/material', 'lucide-react', 'date-fns'],
  },
};

// バンドルサイズ削減の計測: next analyze（Next.js 16.1+）で Before/After を比較
// npx next analyze --output   # .next/diagnostics/analyze に書き出す
```

**出典**:
- [Next.js (Turbopack) のバンドルサイズを元の半分まで削減した話](https://zenn.dev/aldagram_tech/articles/nextjs-bundle-size-reduction) (Zenn aldagram_tech / 2026-05) ※2026-05-06に実際にfetch成功
- [Next.js Docs: Optimizing package bundling](https://nextjs.org/docs/app/guides/package-bundling) (Next.js公式、`next analyze --output`) ※2026-10-25 確認

**バージョン**: Next.js 13+, ESLint 8+（`next analyze` は Next.js 16.1+）
**確信度**: 中（バレル削除の効果は 1 事例の実測のみ）
**最終更新**: 2026-10-25

---

#### 追加根拠 (2026-05-06) — ルール1「`next/dynamic` で非クリティカルなコンポーネントを遅延読み込みする」

新たに以下の記事で逆用例（アンチパターン）が実測データで示された:
- [Lighthouse のスコアを上げようとして、逆に下げてしまった 2 つの失敗](https://zenn.dev/kimsuho/articles/b678c3b084c6d1) (Zenn kimsuho / 2026) ※2026-05-06に実際にfetch成功

初期表示される Widgets コンポーネント（62KB gzip）を `React.lazy()` で分割したところ、TBT が 20ms → 170ms（8倍増）、Lighthouse スコアが 95 → 92 に悪化。FCP は 1.1s → 0.9s に改善したが、TBT はスコアへの加重が高い（30%）ため逆効果になった。原因: コード分割はJavaScript総量を削減せず「実行タイミング」を変えるだけ。初期レンダリングで必要なコンポーネントを分割すると、FCP以降のメインスレッドブロック（= TBT）が増大する。修正: バレルのモーダル（WidgetPicker）のみに lazy-loading を限定した。適用範囲の原則: 「ユーザーのクリック・ナビゲーションがなければ表示されないUI（モーダル・アコーディオン・遷移先ページ）」にのみ使用する。

**確信度**: 既存（高）→ 高（実測データで適用条件を明確化）

---

### 7. Turbopack のチャンク結合はナビゲーションパターンに合わせてチューニングする（Next.js 16.3+）

Turbopack はビルド時に複数の小さいチャンクを「チャンクグループ」単位で結合し、リクエスト数とダウンロード量のトレードオフを最適化する。デフォルトの結合戦略は「初回訪問が2/3、複数ページ遷移が1/3」という仮定に基づく統計的な重み付けであり、実際のサイトの回遊パターンと異なる場合は `experimental.turbopackChunking` で明示的にチューニングできる。加えて、ソフトナビゲーション時の再ダウンロードを避けるため `generateComponentChunks` で結合チャンクと未結合チャンクを両方生成し、ブラウザのキャッシュ状況に応じてランタイムが有利な方を選択できるようにする。

**根拠**:
- チャンク結合はビルド時に決定されるため、訪問者が既に何をキャッシュ済みかを考慮できない。`generateComponentChunks` はこの制約を実行時の選択に置き換える
- サイトの実際の回遊率（単一ページ訪問 vs 複数ページ遷移）はデフォルトの 2/3 という仮定と乖離しうるため、`firstPageLoadPriority` / `priorityRoutes` / `clusters` で自サイトの計測値に合わせて調整できる
- CJS モジュールの tree-shaking（`turbopackCjsTreeShaking`）と共有ランタイム（`turbopackSharedRuntime`）は、チャンク結合とは独立に「そもそもの出力量」を削減する

**コード例**:
```ts
// next.config.js
const nextConfig = {
  experimental: {
    // ソフトナビゲーション時に結合/未結合チャンクを両方生成し、ランタイムが選択
    turbopackChunking: {
      generateComponentChunks: true,
      firstPageLoadPriority: 0.67, // 0-1: 初回ロード優先度（デフォルト0.67 = 直帰率相当）
      priorityRoutes: ['/'],       // 表示速度を最優先したいルート
      clusters: [[/^\/blog/, /^\/blog\/.*/]], // 一緒に回遊されやすいルート群
    },
    // CJS モジュールの tree-shaking を有効化（将来デフォルト化予定）
    turbopackCjsTreeShaking: true,
    // ページ単位ランタイムを1つの共有ランタイムに統合（初回以降のナビゲーションで約10KB削減）
    turbopackSharedRuntime: true,
  },
};
```

**出典引用**:
> "In Next.js 16.3 or later, enabling `experimental.turbopackChunking.generateComponentChunks` in your `next.config.js` makes Turbopack emit un-merged versions of chunks alongside the merged ones... at request time we can pick whichever is cheaper: the merged chunk, or just the pieces that are missing."
> ([How Turbopack chunks your JavaScript](https://nextjs.org/blog/turbopack-chunking), セクション "Smarter chunk fetching") ※2026-09-03に実際にfetch成功

**バージョン**: Next.js 16.3+
**確信度**: 高（Next.js 公式ブログ、実測ベンチマーク付き）
**最終更新**: 2026-09-03

---

### 8. 大容量静的アセットは Vercel の `rewrites` で外部ストレージへ逃がし、コード参照を書き換えない

デプロイ容量が上限に近づいた場合、画像・音声等の大容量静的アセットをコード内の参照パスは変えずに `vercel.json` の `rewrites` で外部ストレージ（Supabase Storage 等）へ透過的にプロキシし、`.vercelignore` でデプロイ対象から除外する。HTML/コード側は相対パスのままで、Vercel がリクエスト時にリライト先へ転送する。

**根拠**:
- `rewrites` はURLパスのマッチングのみで動作するため、既存コードの参照（`src="sprites/foo.png"` 等）を1つも書き換える必要がない。大量の参照を一括置換するリスクを避けられる
- `.vercelignore` でアセットをデプロイパッケージから除外することで、デプロイ容量そのものを削減できる（実例: 72MB → 7.9MB、-89%）
- ブラウザ・クローラー等クライアントから見えるURLは変わらないため、SEOやキャッシュ済みリンクへの影響がない

**コード例**:
```json
// vercel.json
{ "rewrites": [
  { "source": "/sprites/:path*",
    "destination": "https://xxxx.supabase.co/storage/v1/object/public/kanji/sprites/:path*" },
  { "source": "/audio/:path*",
    "destination": "https://xxxx.supabase.co/storage/v1/object/public/kanji/audio/:path*" }
]}
```
```
# .vercelignore
# 除外するのは rewrites の対象と同じ範囲だけ（`*.mp3` のように拡張子で広く除外すると、リライト対象外のパスにある音声が 404 になる）
sprites/
audio/
```

**出典引用**:
> "HTMLから見える世界は何も変わらない"
> ([デプロイ容量が100%になった。圧縮では解けず、参照を1つも書き換えずに89%減らした](https://zenn.dev/horibe/articles/assets-off-vercel-rewrites), セクション "正しい対処は「外に出す」") ※2026-09-22に実際にfetch成功

**出典**:
- [デプロイ容量が100%になった。圧縮では解けず、参照を1つも書き換えずに89%減らした](https://zenn.dev/horibe/articles/assets-off-vercel-rewrites) (Zenn horibe、Vercel公式機能である`rewrites`/`.vercelignore`の設定ファイル形式を直接示す検証記事) ※2026-09-22に実際にfetch成功

**バージョン**: Vercel（`rewrites` / `.vercelignore`、全プラン共通）
**確信度**: 中（パターン1c: 公式機能の設定ファイル形式を直接検証した単独記事）
**最終更新**: 2026-10-25

---

### 9. `vite build` は `NODE_ENV=production` を明示して実行し、成果物に開発用コード（`jsxDEV`）が混ざっていないかを確認する

Vite のモード（`--mode`）と `NODE_ENV` は別物で、`vite build` はモードが `production` でも、シェルに `NODE_ENV=development` が残っていればそれを使う。Dev Container の `remoteEnv` / `containerEnv` や `.envrc` で `NODE_ENV=development` を入れている環境では、`npm run build` が React の開発用 JSX 変換や開発用チェックを含んだバンドルを出力し、エラーも出ない。ビルドスクリプトで `NODE_ENV=production` を固定し、成果物を検査する。

**根拠**:
- Vite 公式 docs の表では、`vite build` は NODE_ENV / モードとも `production`、`NODE_ENV=development vite build` は NODE_ENV が `development`・モードが `production` になる。`import.meta.env.PROD` / `DEV` も NODE_ENV の値に従う
- Vite 8.3.5 / React 19.3.1 で NODE_ENV だけを変えてビルドした記事では、JS の合計が 255,286 バイトから 475,549 バイト（約 1.86 倍）になり、7 ファイル中 5 ファイルに `jsxDEV` が含まれたと報告されている。ページは普通に表示されるため気づきにくい
- CI やホスティングのビルド環境は NODE_ENV が手元と違うことがあり、手元のビルドでだけ起きる。スクリプト側で固定すれば Dev Container・CI のどちらでも同じ結果になる

**コード例**:
```jsonc
// package.json
{
  "scripts": {
    // Good: NODE_ENV を固定する（Windows で直接実行する場合は cross-env を使う）
    "build": "NODE_ENV=production vite build",
    // SSR / プリレンダリング用の別ビルドにも付ける
    "build:server": "NODE_ENV=production vite build --ssr src/entry-server.tsx --outDir dist/server"

    // Bad: シェルの NODE_ENV=development をそのまま引き継ぐ
    // "build": "vite build"
  }
}
```

```bash
# ビルド後の確認: 何も出力されなければ開発用 JSX 変換は含まれていない
grep -rl "jsxDEV" dist/
```

**アンチパターン**:
- 「`vite build` は常に本番向け」と考え、`--mode production` を付けるだけで NODE_ENV を確認しない（モードと NODE_ENV は独立）
- Dev Container 側の `NODE_ENV` を消して対処する（開発モードを前提にする他のツールに影響する。ビルドコマンドで指定するほうが影響範囲が小さい）
- `jsxDEV` が無いことだけで判定を終える（依存ライブラリの開発用コードは検出できない。production ビルドとサイズを比べる）

**出典引用**:
> "It's important to note that `NODE_ENV` (`process.env.NODE_ENV`) and modes are two different concepts."
> ([Env Variables and Modes](https://vite.dev/guide/env-and-mode), セクション "NODE_ENV and Modes") ※2026-11-23に実際にfetch成功（GitHub の docs ソース経由）

> "JS の合計は約1.9倍(1.86倍)になりました。"
> ([Dev Container の NODE_ENV=development のまま vite build すると、JS が約1.9倍になる](https://zenn.dev/carecraft/articles/devcontainer-node-env-vite-build), セクション "実測") ※2026-11-23に実際にfetch成功

**出典**:
- [Env Variables and Modes — NODE_ENV and Modes](https://vite.dev/guide/env-and-mode#node-env-and-modes) (Vite 公式 docs、コマンドごとの NODE_ENV とモードの対応表。[GitHub の docs ソース](https://github.com/vitejs/vite/blob/main/docs/guide/env-and-mode.md)で確認) ※2026-11-23 fetch
- [Dev Container の NODE_ENV=development のまま vite build すると、JS が約1.9倍になる](https://zenn.dev/carecraft/articles/devcontainer-node-env-vite-build) (Zenn、Dev Container での発生条件・サイズの実測・`jsxDEV` での確認方法) ※2026-11-23 fetch

**バージョン**: Vite 8（対応表は Vite 公式 docs の現行版で確認）
**確信度**: 高（NODE_ENV とモードの関係は公式 docs。サイズの倍率は単一記事の実測）
**最終更新**: 2026-11-23

---

### 10. `next build --webpack` / `next dev --webpack` で動かしているプロジェクトは Next.js 17 より前に Turbopack へ移す — 移せない場合は Next.js 16 LTS に留まる期限を決める

Next.js 17（2027 年初め予定）で webpack のサポートが削除され、Turbopack だけになる。`package.json` の scripts に `--webpack` が残っているプロジェクトは、Next.js 16.5 に上げて `--webpack` を外し、ビルドと開発サーバーが Turbopack で通るかを先に確かめる。カスタムの `webpack()` 設定（loader / plugin / alias）がある場合は、公式の Turbopack 移行ガイドで同等の設定に置き換える。置き換えられない依存が残る場合は、Next.js 16 LTS（Next.js 17 リリース後 18 か月以上、2028 年後半まで重大なバグ修正とセキュリティ更新）に留まり、その期限までの移行計画を立てる。

**根拠**:
- 公式ブログによると、直近 1 か月の Next.js 16 の本番ビルドの 90.4%、開発セッションの 91.0% がすでに Turbopack で、webpack で開発しているセッションの半分以上（全体の 4.6%）はカスタムの webpack 設定を持っていない。`--webpack` が惰性で残っているだけのプロジェクトは、フラグを外すだけで移れる
- 公式ブログでは、同じ CPU 数で両方を走らせたプロジェクトの `next build` の中央値が、Turbopack で 4 コアのマシンで 70%、30 コアのマシンで最大 85% 短くなった。tree shaking・チャンク分割・export mangling の改善で、本番バンドルのサイズも webpack と同等になったとしている
- 公式ブログは、デプロイをまたぐ `'use cache: remote'` のキャッシュ（`nextjs/caching.md` #13）・immutable な静的アセット・実験的な Rust 版 React Compiler などの新機能が Turbopack との深い統合に依存しているとしている。webpack に留まるほど、新機能の恩恵から外れていく
- webpack プラグインに頼る道具（`@next/bundle-analyzer` など。#2）は Next.js 17 では使えなくなる。分析は `next analyze` 側に寄せておく
- Next.js 16.5 では、16 LTS に留まるチームのために、Next.js と組み合わせる webpack のバージョンを自分で選べるようになった

**コード例**:
```jsonc
// Good: Next.js 16.5 で --webpack を外し、ビルドも開発サーバーも Turbopack で動かす
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "analyze": "next analyze"
  }
}
```

```jsonc
// Bad: カスタムの webpack 設定が無いのに --webpack が残ったまま（Next.js 17 に上げるとこの経路が無くなる）
{
  "scripts": {
    "dev": "next dev --webpack",
    "build": "next build --webpack",
    "analyze": "ANALYZE=true next build --webpack"
  }
}
```

**アンチパターン**:
- `next.config.*` の `webpack()` 関数を確認しないまま Next.js 17 に上げ、ビルドが通らなくなってから移行を始める
- Next.js 16 LTS に留まる判断をしたのに、サポート終了（2028 年後半）までの移行期限を決めない

**出典引用**:
> "In early 2027, Next.js 17 will make Turbopack the only bundler in Next.js and remove support for webpack."
> ([Deprecating webpack support as Next.js moves to Turbopack](https://nextjs.org/blog/deprecating-webpack-support-as-nextjs-moves-to-turbopack), 冒頭) ※2026-12-17に実際にfetch成功

> "If your project doesn't have a custom webpack configuration, upgrading to Next.js 16.5 and removing --webpack from your scripts is usually all it takes to switch over."
> ([Deprecating webpack support as Next.js moves to Turbopack](https://nextjs.org/blog/deprecating-webpack-support-as-nextjs-moves-to-turbopack), セクション "Migrating from webpack") ※2026-12-17に実際にfetch成功

> "Next.js 16 LTS will receive critical bug fixes and security updates for at least 18 months after Next.js 17 releases in early 2027, extending support through late 2028."
> ([Deprecating webpack support as Next.js moves to Turbopack](https://nextjs.org/blog/deprecating-webpack-support-as-nextjs-moves-to-turbopack), セクション "Extended support for Next.js 16 LTS") ※2026-12-17に実際にfetch成功

**バージョン**: Next.js 16.5（移行の起点）、Next.js 17（webpack サポート削除、2027 年初め予定）
**確信度**: 高
**最終更新**: 2026-12-17

---
