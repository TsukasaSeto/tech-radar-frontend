# バンドルサイズ最適化のベストプラクティス

> Client Component に入るコードを減らす設計は [`nextjs/server-components.md`](../nextjs/server-components.md) #2、バレルファイルの扱いは [`architecture/directory-structure.md`](../architecture/directory-structure.md) #3 を参照。

## ルール

### 1. 最初の表示に要らないコードは、ルート単位、機能単位の順に分割して遅延読み込みする

モーダル・エディタ・チャートなど、ユーザーの操作があるまで表示されない UI を分割の対象にする。Next.js App Router と React Router の Framework Mode はルートを自動で分割するので、手で書くのはルート内の重い機能だけでよい。

**根拠**:
- 分割しても JavaScript の総量は減らず、読み込む時期が変わるだけ。初期表示で必ず描画されるコンポーネントを分割すると、かえって遅くなることがある。分割する前後で LCP と TBT を比べる
- 細かく分けすぎると、リクエストが増えて遅い回線で不利になる
- 遅延読み込みしたモジュールを、同じバンドルの別のファイルが静的に import していると、初期バンドルに残る。定数を 1 つ import しただけでも起きるので、`next analyze`（#2）で確かめる
- `ssr: false` は Client Component の中でしか使えない
- Server Component から Client Component を `dynamic()` で読み込んでも、自動のコード分割は効かない。分割したい `dynamic()` は Client Component に置く

**コード例**:
```tsx
// app/blog/_components/BlogEditor.tsx（Next.js）
'use client';
import { useState } from 'react';
import dynamic from 'next/dynamic';

// Good: 「編集する」を押すまで読み込まない
const RichTextEditor = dynamic(() => import('@/components/RichTextEditor'), {
  loading: () => <EditorSkeleton />,
  ssr: false, // ブラウザ API に依存する場合だけ
});

export function BlogEditor() {
  const [isEditing, setIsEditing] = useState(false);
  return isEditing
    ? <RichTextEditor />
    : <button onClick={() => setIsEditing(true)}>編集する</button>;
}
```

```tsx
// Good: 操作時にだけ必要な処理は、ハンドラーの中で読み込む
async function handleExportPDF() {
  const { generatePDF } = await import('@/lib/pdf-generator');
  await generatePDF(currentData);
}

// Vite + React Router（自動分割がない構成）: ルートごとに lazy() で分ける
const DashboardPage = lazy(() => import('@/pages/DashboardPage'));
```

**出典**:
- [Lazy Loading](https://nextjs.org/docs/app/guides/lazy-loading) (Next.js公式、`ssr: false` の制約、Server Component からの動的 import) ※2026-12-29 確認
- [Automatic Code Splitting](https://reactrouter.com/explanation/code-splitting) (React Router公式)
- [Lighthouse のスコアを上げようとして、逆に下げてしまった 2 つの失敗](https://zenn.dev/kimsuho/articles/b678c3b084c6d1) (Zenn、初期表示のコンポーネントを分割して TBT が悪化した事例) ※2026-05-06 fetch
- [定数1つでJSが25KB増えたので、型だけimportした](https://zenn.dev/onthebakery/articles/d41c7be0952fa3) (Zenn、静的 import で遅延読み込みが無効になる事例) ※2026-12-22 fetch

**バージョン**: React 18+, Next.js 13+, Vite 5+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. バンドルの肥大化は、使っているバンドラー用の分析ツールで原因を特定してから直す

依存ライブラリの置き換えや import の変更は、分析結果を見てから行い、変更前後を比べて効果を確かめる。

| ビルド | 分析方法 |
|---|---|
| Turbopack、Next.js 16.4 以降 | `next analyze`（`--output` でファイルに書き出す） |
| Turbopack、Next.js 16.1〜16.3 | `next experimental-analyze` |
| 本番ビルドと同時に出したい、Next.js 16.5 以降 | `next build --analyze` |
| webpack（Next.js 16 では `--webpack` を付けた場合だけ） | `@next/bundle-analyzer` |

**根拠**:
- Turbopack は webpack プラグインに対応しないので、`@next/bundle-analyzer` を組み込んでもレポートは出ない
- Next.js 17 で webpack のサポートがなくなる予定なので、分析も Turbopack 側に寄せる（#5）
- Turbopack の分析では import の連鎖をたどれるので、遅延読み込みが静的 import で無効になっている箇所も見つけられる

**コード例**:
```bash
# 変更前の結果を残しておき、変更後と比べる
npx next analyze --output
cp -r .next/diagnostics/analyze ./analyze-before
```

**出典**:
- [Optimizing package bundling](https://nextjs.org/docs/app/guides/package-bundling) (Next.js公式) ※2026-12-29 確認
- [Next.js 16.3 の CLI](https://github.com/vercel/next.js/blob/v16.3.0/packages/next/src/bin/next.ts) / [16.4 の CLI](https://github.com/vercel/next.js/blob/v16.4.0/packages/next/src/bin/next.ts) (Next.js公式リポジトリ、コマンド名の違い) ※2026-12-29 確認
- [Next.js 16.5](https://nextjs.org/blog/next-16-5) (Next.js公式ブログ、`next build --analyze`) ※2026-12-02 fetch

**バージョン**: Next.js 16.1+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. バンドルサイズの上限を CI で検査する

依存の追加や更新によるサイズの増加を、PR の段階で検出する。上限は現在の値に少し余裕を足した値から始める。

**根拠**:
- 手元での確認だけでは、少しずつ増えるサイズを見落とす
- 何を検査しているかを意識して設定する。チャンクごとの上限だけでは、上限以下のチャンクが増えても検出できない。`@size-limit/file` は、`path` に一致したファイルの合計を検査する
- 全チャンクの合計はサイト全体の JavaScript の量で、1 ページの初期転送量ではない。ページごとの量は `next analyze`（#2）か実測で見る

**コード例**:
```json
{
  "scripts": {
    "build": "next build",
    "size": "size-limit"
  },
  "size-limit": [
    { "name": "client JS (total)", "path": ".next/static/chunks/**/*.js", "limit": "600 kB" },
    { "name": "CSS (total)", "path": ".next/static/**/*.css", "limit": "50 kB" }
  ]
}
```

```yaml
# .github/workflows/ci.yml のステップ（size-limit と @size-limit/file を devDependencies に入れておく）
- run: npm ci
- run: npm run build
- run: npm run size
```

**出典**:
- [size-limit](https://github.com/ai/size-limit) (公式リポジトリ、`path` / `limit` と、合計で検査する既定の動作) ※2026-12-29 確認

**バージョン**: size-limit 14
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. `vite build` は `NODE_ENV=production` を固定して実行する

Vite のモード（`--mode`）と `NODE_ENV` は別物で、シェルに `NODE_ENV=development` が残っていると、`vite build` はそれを使う。Dev Container の設定や `.envrc` で `NODE_ENV=development` を入れている環境では、開発用のコードを含んだバンドルがエラーなしで出力される。

**根拠**:
- Vite 公式の表では、`NODE_ENV=development vite build` は、モードが `production` のまま `NODE_ENV` だけ `development` になる
- 画面は普通に表示されるので気づきにくい。スクリプトで固定すれば、どの環境でも同じ結果になる

**コード例**:
```jsonc
// package.json
{
  "scripts": {
    // Good（Windows で直接実行する場合は cross-env を使う）
    "build": "NODE_ENV=production vite build"
    // Bad: "build": "vite build --mode production"（NODE_ENV は変わらない）
  }
}
```

```bash
# 補助的な検査: 一致したら開発用の JSX 変換が混ざっている（一致しなくても、混入がないことの証明にはならない）
grep -rl --include='*.js' "jsxDEV" dist/
```

**出典**:
- [NODE_ENV and Modes](https://vite.dev/guide/env-and-mode#node-env-and-modes) (Vite公式) ※2026-11-23 fetch
- [Dev Container の NODE_ENV=development のまま vite build すると、JS が約1.9倍になる](https://zenn.dev/carecraft/articles/devcontainer-node-env-vite-build) (Zenn、発生条件と確認方法) ※2026-11-23 fetch

**バージョン**: Vite 8
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. `--webpack` で動かしている Next.js プロジェクトは、Next.js 17 より前に Turbopack へ移す

Next.js 17（2027 年初めの予定）で webpack のサポートがなくなる。scripts に `--webpack` が残っていたら、Next.js 16.5 に上げてフラグを外し、ビルドと開発サーバーが動くかを先に確かめる。

**手順**:
1. `next.config.*` の `webpack()` を確認する。カスタム設定がなければ、`--webpack` を外すだけで済むことが多い
2. loader / plugin / alias があれば、公式の移行ガイドで Turbopack の設定に置き換える
3. 置き換えられない依存が残るなら Next.js 16 LTS に留まり、サポートが終わる 2028 年後半より前に移行期限を決める

**根拠**:
- 公式ブログが、Next.js 17 では Turbopack が唯一のバンドラーになると告知している
- `@next/bundle-analyzer` などの webpack プラグインも使えなくなる

**コード例**:
```jsonc
{
  "scripts": {
    // Good
    "dev": "next dev",
    "build": "next build"
    // Bad: "build": "next build --webpack"
  }
}
```

**出典**:
- [Deprecating webpack support as Next.js moves to Turbopack](https://nextjs.org/blog/deprecating-webpack-support-as-nextjs-moves-to-turbopack) (Next.js公式ブログ、サポート終了の予定と 16 LTS の期間) ※2026-12-17 fetch

**バージョン**: Next.js 16.5（移行の起点）
**確信度**: 高
**最終更新**: 2026-12-29

---
