# Strict モードのベストプラクティス

## ルール

### 1. `strict: true` を明示し、既存のコードはフラグごとに有効にする

`tsconfig.json` に `"strict": true` を書く。
既存のコードでエラーが多い場合は、いったん `"strict": false` にして、含まれるフラグを 1 つずつ有効にする。すべて直したら `"strict": true` に置き換える。

**根拠**:
- TypeScript 6.0 から `strict` の既定値は `true`。古いプロジェクトは、版を上げるだけでエラーが増える。明示しておくと、意図が分かり、版にも左右されない
- 有効にする順番は、フラグごとのエラー数を数えて決める。少ないものから PR を分けると、レビューしやすい
- `strictPropertyInitialization` は、`strictNullChecks` と一緒でないと指定できない（TS5052）
- `include` は検査の起点を決めるだけ。特定のフォルダーだけ先に厳しくしようとしても、そこから import したファイルも検査される
- `alwaysStrict: false` は 6.0 で非推奨になり、7.0 で削除された。段階的な導入の対象にしない

**コード例**:
```json
{
  "compilerOptions": {
    "strict": true
  }
}
```

```jsonc
// 移行中だけの設定。エラーの少ないフラグから足す
{
  "compilerOptions": {
    "strict": false,
    "noImplicitThis": true,
    "useUnknownInCatchVariables": true,
    "strictBindCallApply": true
  }
}
```

```bash
# フラグごとのエラー数を数える
for flag in noImplicitAny noImplicitThis strictNullChecks strictFunctionTypes \
  strictBindCallApply strictBuiltinIteratorReturn useUnknownInCatchVariables; do
  echo "$flag: $(npx tsc --noEmit --strict false --"$flag" --pretty false | grep -c 'error TS')"
done
```

**出典**:
- [TSConfig: strict](https://www.typescriptlang.org/tsconfig/strict.html) (TypeScript公式) ※2026-12-30 確認
- [TypeScript 6.0 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html) (TypeScript公式、既定値の変更と `alwaysStrict: false` の非推奨化) ※2026-12-30 確認

**バージョン**: TypeScript 5.6+（`strictBuiltinIteratorReturn`。`strict` の既定値が `true` なのは 6.0+）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 2. `noUncheckedIndexedAccess` で、要素がない場合を型に含める

配列や辞書から取り出した値を `T | undefined` として扱う。`strict` には含まれないので、別に有効にする。
辞書のキーと決まったプロパティを書き方でも区別したい場合は、`noPropertyAccessFromIndexSignature` を足す。

**根拠**:
- この設定がないと、空の配列の `items[0]` も型の上では必ず値がある
- 決まったプロパティ、タプルの範囲内の位置、キーが Union 型の `Record` には、`undefined` は付かない
- `noPropertyAccessFromIndexSignature` は、辞書のキーに `obj['key']` の書き方を求めるだけ。`undefined` の可能性は示さないので、代わりにはならない
- `tsc --init` が作る設定では、`noUncheckedIndexedAccess` が有効になっている（7.1.2 で確認）

**コード例**:
```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true
  }
}
```

```ts
const items: string[] = [];

// Good: 要素がない場合を処理する
const first = items[0]; // string | undefined
console.log(first?.toUpperCase() ?? '（なし）');
```

```ts
const items: string[] = [];

// Bad: 設定がないと型検査を通り、実行時に例外になる
// @ts-expect-error noUncheckedIndexedAccess を有効にするとエラーになる
items[0].toUpperCase();
```

**出典**:
- [TSConfig: noUncheckedIndexedAccess](https://www.typescriptlang.org/tsconfig/noUncheckedIndexedAccess.html) (TypeScript公式) ※2026-12-30 確認
- [TSConfig: noPropertyAccessFromIndexSignature](https://www.typescriptlang.org/tsconfig/noPropertyAccessFromIndexSignature.html) (TypeScript公式) ※2026-12-30 確認

**バージョン**: TypeScript 4.2+（`noUncheckedIndexedAccess` は 4.1+）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 3. `exactOptionalPropertyTypes` で、省略と `undefined` を区別する

更新 API や設定のマージのように、省略と `undefined` の意味が違うコードでは有効にする。
既存のコードで書き換えが多すぎる場合は無理に入れず、マージする関数の側で `undefined` を除く。

**根拠**:
- この設定がないと、`Partial<Config>` に `undefined` を渡せる。`{ ...defaults, ...overrides }` で既定値が消え、型は通るのに実行時に壊れる
- 有効にすると、`undefined` も渡したい項目には `T | undefined` と書く必要がある。外部のライブラリの型と合わず、条件付きの展開が増えることがあるので、先にエラー数を測る
- `strictNullChecks` が必要（TS5052）
- 更新できる項目は、`Partial<User>` ではなく `Partial<Pick<User, ...>>` で絞る

**コード例**:
```json
{
  "compilerOptions": {
    "strict": true,
    "exactOptionalPropertyTypes": true
  }
}
```

```ts
type Config = { apiUrl: string; timeout: number };
const defaults: Config = { apiUrl: 'https://api.example.com', timeout: 5000 };

function mergeConfig(overrides: Partial<Config>): Config {
  return { ...defaults, ...overrides };
}

// Good: 変えない項目は省略する
mergeConfig({ timeout: 1000 });

// Bad: 設定がないと型検査を通り、apiUrl が undefined になる
// @ts-expect-error exactOptionalPropertyTypes を有効にするとエラーになる
mergeConfig({ apiUrl: undefined });
```

**出典**:
- [TSConfig: exactOptionalPropertyTypes](https://www.typescriptlang.org/tsconfig/exactOptionalPropertyTypes.html) (TypeScript公式) ※2026-12-30 確認
- [noUncheckedIndexedAccess など tsconfig フラグを 4 つ足して AI に書かせた。効いたのは 1 つだった](https://zenn.dev/kana001_bit/articles/loomit-strict-tsconfig) (Zenn、書き換えが多く不採用とした例) ※2026-10-20 fetch

**バージョン**: TypeScript 4.4+
**確信度**: 中
**最終更新**: 2026-12-30

---

### 4. `paths` は `baseUrl` なしで書き、実行する側の対応を確かめる

深い相対パスを避けるため、`paths` で `@/*` のような別名を付ける。値は `tsconfig.json` からの相対パスで書き、`baseUrl` は使わない。
`paths` は型検査用の設定なので、ビルドや実行をするツールが読むかどうかも確かめる。

**根拠**:
- `baseUrl` は TypeScript 6.0 で非推奨になり、7.0 で削除された
- `tsc` は、出力するコードの import を書き換えない
- Next.js は `paths` を読む。Vite は 8 以降、`resolve.tsconfigPaths: true` で読む
- Node.js で TypeScript を直接実行する場合は `tsconfig.json` が読まれない。`package.json` の `imports`（`#` で始まる名前）を使う

**コード例**:
```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

```ts
// Good: Vite 8 以降。別名を二重に書かなくてよい
import { defineConfig } from 'vite';

export default defineConfig({
  resolve: { tsconfigPaths: true },
});
```

```jsonc
// Bad: TypeScript 7 では TS5102 になる
{
  "compilerOptions": {
    "baseUrl": "./src",
    "paths": { "@/*": ["*"] }
  }
}
```

**出典**:
- [TSConfig: paths](https://www.typescriptlang.org/tsconfig/paths.html) (TypeScript公式) ※2026-12-30 確認
- [TypeScript 6.0 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html) (TypeScript公式、`baseUrl` の非推奨化) ※2026-12-30 確認
- [Vite: resolve.tsconfigPaths](https://vite.dev/config/shared-options.html#resolve-tsconfigpaths) (Vite公式) ※2026-12-30 確認
- [Node.js: TypeScript](https://nodejs.org/api/typescript.html) (Node.js公式、`tsconfig.json` を読まないこと) ※2026-12-30 確認

**バージョン**: TypeScript 6.0+ / Vite 8+（`resolve.tsconfigPaths`）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 5. `skipLibCheck` はアプリの型検査で使い、型定義を確かめる検査では外す

アプリの型検査では `skipLibCheck: true` にして、時間を短くする。
自分で `.d.ts` を書く場合や、ライブラリの型を公開する場合は、`false` にした検査を CI で別に実行する。

**根拠**:
- `.d.ts` ファイル全体の検査を省く。アプリのコードから使う型は、これまでどおり検査される
- 省く代わりに、依存ライブラリどうしの型の食い違いと、自分で書いた `.d.ts` の間違いを見逃す
- 同じライブラリの型が 2 つ入ってエラーになる場合は、この設定で隠さず、依存を 1 つにそろえる
- 対象ブラウザで使えない API を見つける検査でも `false` にする（[`web-standards/browser-apis.md`](../web-standards/browser-apis.md) #5）

**コード例**:
```json
{
  "compilerOptions": {
    "strict": true,
    "skipLibCheck": true
  }
}
```

```bash
# Good: 型定義も含めた検査を、CI で別に実行する
npx tsc --noEmit --skipLibCheck false
```

**出典**:
- [TSConfig: skipLibCheck](https://www.typescriptlang.org/tsconfig/skipLibCheck.html) (TypeScript公式、型の正確さとの引き換えと、型が重複したときの対処) ※2026-12-30 確認

**バージョン**: TypeScript 2.0+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 6. TypeScript 7 には、6.0 で設定を直してから上げる

先に 6.0 へ上げて、非推奨の設定を直す。その後 7 へ上げる。
ESLint など、これまでの Compiler API を使うツールがある場合は、`typescript` を 6 のまま残し、7 を別名で入れる。

**根拠**:
- 6.0 の非推奨は警告ではなくエラーになる。`"ignoreDeprecations": "6.0"` で一時的に止められるが、7 では効かない
- 7 で使えない設定: `target: "es5"`、`moduleResolution: "node"` / `"classic"`、`baseUrl`、`downlevelIteration`、`module` の `amd` / `umd` / `system` / `none`、`esModuleInterop: false`、`allowSyntheticDefaultImports: false`、`alwaysStrict: false`
- `moduleResolution` は、バンドラーを使うなら `bundler`、Node.js で直接実行するなら `module: "nodenext"` に変える
- 6.0 で既定値も変わった。`types` は `[]` になり、`@types/node` などのグローバルの型が自動では入らない。使うものだけを書く。`rootDir` の既定は `tsconfig.json` のあるフォルダーになり、出力先の構造が変わることがある
- 7.1 の新しい API（`typescript/sync` など）は、これまでの `import ts from 'typescript'` と互換ではない。typescript-eslint と `eslint-config-next` は TypeScript 6 が必要。`next build` の型検査は 7 でも動く
- 速さはプロジェクトによって違うので、自分のコードで測る。`--checkers`（既定は 4）を増やすとメモリも増える。CI では `--extendedDiagnostics` でメモリも確かめる
- `--builders` は `tsc --build` のときだけ使える

**コード例**:
```jsonc
// Good: バンドラーを使うプロジェクトの例
{
  "compilerOptions": {
    "target": "es2022",
    "module": "preserve",
    "moduleResolution": "bundler",
    "types": ["node"], // 使うものだけを書く
    "strict": true,
    "noEmit": true
  }
}
```

```json
{
  "devDependencies": {
    "@typescript/native": "npm:typescript@^7.1.2",
    "typescript": "npm:@typescript/typescript6@^6.0.2"
  }
}
```

この構成では、`tsc` が 7、`tsc6` が 6 になり、`typescript` を import するツールは 6 を使う。

```bash
# 切り替える前に、わざと型エラーを入れたファイルも含めて、両方の結果を比べる
npx tsc6 --noEmit --pretty false | sort > ts6.txt
npx tsc --noEmit --pretty false | sort > ts7.txt
diff ts6.txt ts7.txt

# プロジェクト参照を使う場合だけ、--builders も指定できる
npx tsc --build --builders 2 --checkers 4
```

**出典**:
- [TypeScript 6.0 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html) (TypeScript公式、非推奨の設定と既定値の変更) ※2026-12-30 確認
- [Announcing TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/) (TypeScript公式、6 と 7 の併用と並列実行) ※2026-12-30 確認
- [Announcing TypeScript 7.1](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1/) (TypeScript公式、新しい API) ※2026-12-30 確認
- [typescript-eslint: Dependency Versions](https://typescript-eslint.io/users/dependency-versions/) (typescript-eslint 公式、TypeScript 6 が必要なこと) ※2026-12-30 確認
- [Next.js: TypeScript](https://nextjs.org/docs/app/api-reference/config/typescript) (Next.js公式、`next build` での TypeScript 7) ※2026-12-30 確認
- [Next.js: ESLint](https://nextjs.org/docs/app/api-reference/config/eslint) (Next.js公式、`eslint-config-next` には TypeScript 6 が必要) ※2026-12-30 確認
- [Hono RPCの型チェックがメモリ不足？〜TypeScript 7 × モノレポ環境でメモリ使用量を抑える方法〜](https://tech.findy.co.jp/entry/2026/12/22/070000) (Findy Tech Blog、並列実行での CI のメモリ不足) ※2026-12-22 fetch
- [型チェック・Lint・整形をRust製に替えたら、検査時間が6分から1分半になった話（tsrs・Oxlint・Oxfmt）](https://zenn.dev/zozotech/articles/015c191f0ae8b8) (Zenn ZOZO、わざとエラーを出して新旧の結果を比べる方法) ※2026-12-22 fetch

**バージョン**: TypeScript 6.0+ / 7.1.2 で確認
**確信度**: 高
**最終更新**: 2026-12-30

---

### 7. JSON の import には `with { type: "json" }` を付ける

Node.js の ES モジュールとして動くコードでは、JSON を `with { type: 'json' }` 付きで import する。古い `assert` は使わない。

**根拠**:
- Node.js は、ES モジュールからの JSON の import に `type: 'json'` を求める。`assert` は Node.js 22 で使えなくなった
- `module: "nodenext"` では、書き忘れ（TS1543）と古い `assert`（TS2880）を型検査で見つけられる
- 使えるのは default import だけ。`import { version } from './package.json'` はエラーになる（TS1544）
- バンドラーを使うコードでは、属性なしでも読み込めることが多い。バンドラーの説明に従う

**コード例**:
```ts
// Good
import pkg from './package.json' with { type: 'json' };

const { default: data } = await import('./data.json', { with: { type: 'json' } });
console.log(pkg.version, data);
```

```ts
// Bad: Node.js 22 以降では構文エラーになる
// import pkg from './package.json' assert { type: 'json' };
```

**出典**:
- [Node.js: Import attributes](https://nodejs.org/api/esm.html#import-attributes) (Node.js公式) ※2026-12-30 確認
- [TypeScript 5.8 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-8.html) (TypeScript公式、`nodenext` での `assert` のエラー化と Node.js 22 の非対応) ※2026-12-30 確認

**バージョン**: TypeScript 5.8+ / Node.js 22+
**確信度**: 高
**最終更新**: 2026-12-30

---
