# モジュール境界のベストプラクティス

> 環境変数を読むモジュールの分け方は [`security/secret-management.md`](../security/secret-management.md) #1、パッケージの公開 API は [`dx/monorepo.md`](../dx/monorepo.md) を参照。

## ルール

### 1. 依存は `app → features → shared` の一方向にし、機能同士は `app` で組み合わせる

`features/` の中で別の機能を読み込まない。2 つの機能を使う画面は、両方を `app/` から読み込んで組み立てる。DAL などの `app/_lib/` は、サーバー側の基盤として `features/` から使ってよい。

**根拠**:
- 機能同士が直接つながると、片方の変更や削除がもう片方に響き、循環する依存も起きる
- 2 つの機能で使う部品は、特定の業務に依存しないものだけを `shared/` に移す
- モノレポでも同じで、`apps → packages` の一方向にする。アプリ同士と、パッケージ同士の循環は禁止する。アプリは、使うパッケージを自分の `package.json` に書く

**コード例**:
```tsx
// Good: app/dashboard/page.tsx で組み合わせる
import { AccountMenu } from '@/features/auth';
import { PostList } from '@/features/posts';

export default function DashboardPage() {
  return <PostList header={<AccountMenu />} />;
}
```

```tsx
// Bad: features/posts/components/PostList.tsx が別の機能に依存する
import { AccountMenu } from '@/features/auth';

export function PostList() {
  return <AccountMenu />;
}
```

**出典**:
- [Layers](https://feature-sliced.design/docs/reference/layers) (Feature-Sliced Design公式、下の層にだけ依存する規則) ※2026-12-31 確認
- [Bulletproof React: Project Structure](https://github.com/alan2207/bulletproof-react/blob/master/docs/project-structure.md) (alan2207、`shared → features → app` の流れと、機能をアプリの層で組み合わせる方針) ※2026-12-31 確認

**バージョン**: 全バージョン
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. 依存の方向・公開 API・循環は、CI で検査する

dependency-cruiser で依存関係を解析し、違反があれば CI を失敗させる。設定を変えたら、わざと違反を入れて、失敗することを確かめる。

**根拠**:
- レビューで見つけ続けるのは難しい
- ESLint の `no-restricted-imports` は、書かれた文字列を調べる。相対パスで読んだ場合を見逃しやすい。dependency-cruiser は、解決した後のファイルで調べる
- 検査の対象が 0 件でも成功になる。パスの指定がずれると、何も調べずに通るので、出力のモジュール数も見る
- モノレポで `packages/web/src/...` を調べるなら、`^src/` で始まる規則は一致しない。パッケージのディレクトリで実行するか、規則のパスを直す
- `--validate` は `--config` の別名で、直後のパスを設定ファイルとして読む。設定と対象の間は `--` で区切る
- ESLint で循環を調べるなら `eslint-plugin-import-x` を使う。`eslint-plugin-import` 2.32 の対応は ESLint 9 まで。`no-cycle` に `maxDepth` を付けると、それより長い循環を見逃す

**コード例**:
```js
// Good: .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    { name: 'no-circular', severity: 'error', from: {}, to: { circular: true } },
    { name: 'not-resolvable', severity: 'error', from: {}, to: { couldNotResolve: true } },
    {
      name: 'shared-is-lowest',
      severity: 'error',
      from: { path: '^src/shared/' },
      to: { path: '^src/(app|features)/' },
    },
    {
      name: 'features-not-to-app',
      severity: 'error',
      from: { path: '^src/features/' },
      to: { path: '^src/app/', pathNot: '^src/app/_lib/' },
    },
    {
      name: 'no-cross-feature',
      severity: 'error',
      from: { path: '^src/features/([^/]+)/' },
      to: { path: '^src/features/', pathNot: '^src/features/$1/' }, // $1 は自分の機能名
    },
    {
      name: 'feature-public-api',
      severity: 'error',
      from: { path: '^src/app/' },
      to: { path: '^src/features/', pathNot: '^src/features/[^/]+/index(\\.server)?\\.ts$' },
    },
  ],
  options: {
    doNotFollow: { path: 'node_modules' },
    tsConfig: { fileName: 'tsconfig.json' }, // paths の別名を解決する
    tsPreCompilationDeps: true, // 型だけの import も調べる
  },
};
```

```bash
# Good
pnpm exec depcruise --config .dependency-cruiser.cjs -- src

# Bad: 先頭のパッケージが設定ファイルとして読まれ、検査から外れる
pnpm exec depcruise --config .dependency-cruiser.cjs --validate packages/*/src
```

**出典**:
- [dependency-cruiser: Rules reference](https://github.com/sverweij/dependency-cruiser/blob/main/doc/rules-reference.md) (公式、`$1` の参照と `couldNotResolve`) ※2026-12-31 確認
- [dependency-cruiser: CLI](https://github.com/sverweij/dependency-cruiser/blob/main/doc/cli.md) (公式、`--config` と `--validate`) ※2026-12-31 確認
- [eslint-plugin-import-x](https://github.com/un-ts/eslint-plugin-import-x) (公式、ESLint 10 に対応) ※2026-12-31 確認
- [依存チェックは通っていた。でも、1パッケージが検査対象から抜けていた](https://zenn.dev/yusuke_shiki/articles/depcruise-missing-package) (Zenn、`--validate` で先頭のパッケージが抜けた事例) ※2026-12-04に実際にfetch成功

**バージョン**: dependency-cruiser 18+、eslint-plugin-import-x 4+（ESLint 10）
**確信度**: 高
**最終更新**: 2026-12-31

---
