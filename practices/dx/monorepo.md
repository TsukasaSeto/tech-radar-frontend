# モノレポ運用のベストプラクティス

複数のアプリとパッケージを 1 つのリポジトリで管理するときの、構成・共通設定・公開範囲を扱う。

## ルール

### 1. モノレポは pnpm workspace で始め、タスクが遅くなったら Turborepo を足す

パッケージのつながりは pnpm workspace で管理し、`workspace:*` で参照する。変更のないパッケージまで毎回ビルドやテストをするのが負担になったら、Turborepo を加える。

**根拠**:
- 2 つの役割は違う。pnpm は依存を解決してパッケージをつなぎ、Turborepo は依存の順にタスクを動かして結果を再利用する。小さいうちは `pnpm -r run build` で足りる
- `workspace:*` は必ずリポジトリ内のパッケージを指す。公開するときは、実際の版に置き換わる
- `turbo.json` はコマンドを作らない。各パッケージの `package.json` に、同じ名前の script が必要になる
- 起動し続ける `dev` には `persistent: true` と `cache: false` を付ける。`--parallel` は非推奨になった
- キャッシュに含める環境変数と出力の決め方は [`ci-cd/build-cache.md`](../ci-cd/build-cache.md) #1、パッケージの依存の向きは [`architecture/module-boundary.md`](../architecture/module-boundary.md) #1

**コード例**:
```yaml
# Good: pnpm-workspace.yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

`apps/web/package.json`

```json
{
  "name": "@acme/web",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@acme/ui": "workspace:*"
  }
}
```

`turbo.json`

```json
{
  "$schema": "https://turborepo.dev/schema.json",
  "tasks": {
    "build": { "dependsOn": ["^build"], "outputs": [".next/**", "!.next/cache/**", "dist/**"] },
    "typecheck": { "dependsOn": ["^build"] },
    "dev": { "cache": false, "persistent": true }
  }
}
```

```bash
# Bad: 依存の順序を無視して動かす。将来の版で削除される
turbo run dev --parallel
```

**出典**:
- [Workspace](https://pnpm.io/workspaces) (pnpm、workspace: の扱い) ※2026-12-31 確認
- [Configuring tasks](https://turborepo.dev/docs/crafting-your-repository/configuring-tasks) (Turborepo) ※2026-12-31 確認
- [run --parallel](https://turborepo.dev/docs/reference/run) (Turborepo、非推奨のオプション) ※2026-12-31 確認

**バージョン**: pnpm 11+ / Turborepo 2+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. TypeScript と ESLint の共通設定は、パッケージにして継承する

共通の設定は `packages/tsconfig` や `packages/eslint-config` に置き、各パッケージは違う部分だけを書く。

**根拠**:
- 設定をコピーすると、規則を変えたときに直し漏れが出て、パッケージごとに違う基準で検査される
- 共通設定に入れるのは、どのパッケージでも同じ意味になるものだけ。`paths` や `include` はパッケージごとに書く。相対パスは、書いたファイルを基準に解決される
- 型の情報を使う ESLint の規則は、TypeScript のファイルに限って適用する。全体に付けると、`eslint.config.js` など tsconfig の外のファイルで失敗する
- typescript-eslint 8 の通常の対応範囲は TypeScript 6.0 まで。TypeScript 7 で型検査をするなら、lint 用に 6.0 を残すか、実験的な対応を使うかを決める
- Tailwind CSS 4 の共通のテーマは CSS に書き、`@import` で読み込む。共有の部品を置いたパッケージは `@source` で走査の対象に加える

**コード例**:
`packages/tsconfig/nextjs.json`

```json
{
  "extends": "./base.json",
  "compilerOptions": {
    "lib": ["dom", "dom.iterable", "esnext"],
    "jsx": "react-jsx",
    "noEmit": true,
    "incremental": true,
    "plugins": [{ "name": "next" }]
  }
}
```

`apps/web/tsconfig.json`

```json
{
  "extends": "@acme/tsconfig/nextjs.json",
  "compilerOptions": { "paths": { "@/*": ["./src/*"] } },
  "include": ["next-env.d.ts", "src/**/*.ts", "src/**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

```js
// Good: packages/eslint-config/index.js
import js from '@eslint/js';
import { defineConfig } from 'eslint/config';
import tseslint from 'typescript-eslint';

export const base = defineConfig(js.configs.recommended, {
  files: ['**/*.{ts,tsx}'],
  extends: [tseslint.configs.recommendedTypeChecked],
  languageOptions: { parserOptions: { projectService: true } },
});
```

```js
// Good: apps/web/eslint.config.js
import { base } from '@acme/eslint-config';
import { defineConfig, globalIgnores } from 'eslint/config';

export default defineConfig(globalIgnores(['.next/**']), base);
```

```js
// Bad: .eslintrc.js は ESLint 10 で読み込まれない
module.exports = { extends: ['../../.eslintrc.js'] };
```

**出典**:
- [TypeScript](https://turborepo.dev/docs/guides/tools/typescript) (Turborepo、設定パッケージの作り方) ※2026-12-31 確認
- [Combine configs](https://eslint.org/docs/latest/use/configure/combine-configs) (ESLint、extends と files) ※2026-12-31 確認
- [Linting with type information](https://typescript-eslint.io/getting-started/typed-linting/) (typescript-eslint) ※2026-12-31 確認
- [Dependency versions](https://typescript-eslint.io/users/dependency-versions/) (typescript-eslint、対応する TypeScript の版) ※2026-12-31 確認
- [Functions and directives](https://tailwindcss.com/docs/functions-and-directives) (Tailwind CSS、@source) ※2026-12-31 確認

**バージョン**: ESLint 9.22+（10 対応）/ typescript-eslint 8+ / Tailwind CSS 4+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. パッケージの公開範囲は `exports` で決め、配布物を検査する

外から import してよい入口だけを `exports` に書く。npm に公開するなら、作った tarball を検査してから出す。

**根拠**:
- `exports` がないと、内部のファイルもパスで import できる。使われた後では、名前の変更も破壊的変更になる
- ESM と CommonJS の両方を配るなら、型宣言もそれぞれ `.d.mts` と `.d.cts` に分ける。共通の `.d.ts` では、実行時に選ばれる形式と型が食い違うことがある
- 新しいライブラリなら、ESM だけにするのが簡単。Node.js 22.12 以降は `require()` でも ESM を読み込める
- CSS は別の入口にし、使う側が import する。`sideEffects: false` にすると CSS まで消えることがあるので、CSS だけは残すと指定する
- TypeScript 6 以降は、CSS の import にも型の宣言が必要。Next.js や Vite の型があれば足りる
- リポジトリの中だけで使うパッケージは、`exports` に TypeScript のファイルを直接指定できる。変換は使う側のバンドラーが行うので、Next.js では必要に応じて `transpilePackages` に加える

**コード例**:
npm に公開する場合の `packages/ui/package.json`

```json
{
  "name": "@acme/ui",
  "version": "1.0.0",
  "type": "module",
  "files": ["dist"],
  "sideEffects": ["*.css"],
  "exports": {
    ".": {
      "import": { "types": "./dist/index.d.mts", "default": "./dist/index.mjs" },
      "require": { "types": "./dist/index.d.cts", "default": "./dist/index.cjs" }
    },
    "./styles.css": "./dist/styles.css"
  }
}
```

リポジトリの中だけで使う場合

```json
{
  "name": "@acme/date",
  "private": true,
  "type": "module",
  "exports": { ".": "./src/index.ts" }
}
```

```bash
# Good: 実際に公開される tarball を検査する（どちらも devDependencies に入れておく）
pnpm --filter @acme/ui pack --out ui.tgz
pnpm exec publint ui.tgz
pnpm exec attw ui.tgz --profile node16 --exclude-entrypoints styles.css
```

```ts
// Bad: 公開していないファイルに依存する。exports があれば解決に失敗する
import { mergeRefs } from '@acme/ui/dist/internal/merge-refs.mjs';
```

**出典**:
- [Packages: Package entry points](https://nodejs.org/api/packages.html#package-entry-points) (Node.js) ※2026-12-31 確認
- [Modules reference](https://www.typescriptlang.org/docs/handbook/modules/reference.html) (TypeScript、形式ごとの型宣言) ※2026-12-31 確認
- [publint](https://publint.dev/docs/cli) (publint) ※2026-12-31 確認
- [Are the types wrong?](https://github.com/arethetypeswrong/arethetypeswrong.github.io/tree/main/packages/cli) (arethetypeswrong) ※2026-12-31 確認
- [Internal packages](https://turborepo.dev/docs/core-concepts/internal-packages) (Turborepo、ビルドしないパッケージ) ※2026-12-31 確認

**バージョン**: Node.js 22.12+ / TypeScript 5.0+（`moduleResolution` は `bundler` か `nodenext`）
**確信度**: 高
**最終更新**: 2026-12-31

---
