# API 型安全性のベストプラクティス

## ルール

### 1. API の契約は 1 か所を正とし、共有する相手に合わせて形式を選ぶ

型を両側で手書きせず、契約から型を得る。形式は、使う言語と、デプロイの単位で選ぶ。

| 状況 | 契約の形式 |
|---|---|
| 言語が違う、または外部に公開する | OpenAPI（[`rest.md`](./rest.md) #3） |
| 画面ごとに必要な項目が大きく違う | GraphQL（[`graphql.md`](./graphql.md) #2） |
| 既に gRPC / Protocol Buffers を使っている | Protobuf（[`grpc.md`](./grpc.md) #1） |
| 両側が TypeScript で、同じリポジトリ | サーバーの型を直接使う（tRPC、Hono RPC） |
| 両側が TypeScript で、リポジトリか担当が違う | 契約だけのパッケージを共有する（oRPC の contract-first） |

**根拠**:
- 手書きの型は、API が変わっても型エラーにならない
- 型を直接共有する方式は、コードの生成が要らない。ただし、クライアントとサーバーを別々にデプロイすると、古い画面が新しい API を呼ぶ。項目の削除や必須化は、2 回に分けて出す
- サーバーの型を直接使うと、クライアントの型検査がサーバーの実装に依存する。契約を分ければ、依存はスキーマだけになる
- どの方式でも、型が守るのはコンパイル時だけ。応答を検証するかは別に決める（#2）

**コード例**:
```ts
// Good: packages/contract/src/index.ts — 両側が、この契約だけに依存する（oRPC）
import { oc } from '@orpc/contract';
import { z } from 'zod';

const userSchema = z.object({ id: z.string(), name: z.string() });

export const contract = {
  user: {
    find: oc.input(userSchema.pick({ id: true })).output(userSchema),
  },
};
// サーバーは implement(contract)、クライアントは ContractRouterClient<typeof contract> で使う
```

```ts
// Bad: API の型を、フロントエンドで書き写す
export interface User {
  id: string;
  name: string;
}
```

**出典**:
- [tRPC: FAQ](https://trpc.io/docs/faq) (tRPC公式、モノレポは必須ではない) ※2026-12-31 確認
- [oRPC: Define Contract](https://v1.orpc.dev/docs/contract-first/define-contract) (oRPC公式、実装から独立した契約) ※2026-12-31 確認
- [Hono: RPC](https://hono.dev/docs/guides/rpc) (Hono公式) ※2026-12-31 確認

**バージョン**: oRPC 1.x、Zod 4+
**確信度**: 中
**最終更新**: 2026-12-31

---

### 2. 外部から届くデータは、受け取る場所で 1 回検証し、検証した結果を使う

`as User` は何も確かめない。API の応答は、共通のクライアントでスキーマに通し、以降は `z.infer` の型で扱う。

**根拠**:
- 使うのは、`parse` の戻り値。元の値を使い続けると、変換、既定値、余分な項目の除去が反映されない
- `z.infer` は、変換後の型（`z.output` と同じ）。`.default()` や変換があるスキーマを入力フォームに使うときは、入力側に `z.input` を使う
- `.transform()` を付けたスキーマには、`.pick()` や `.omit()` がない。部分的なスキーマは、変換する前のものから作る
- `Number.MAX_SAFE_INTEGER`（9007199254740991）を超える整数は、`JSON.parse` の時点で別の値に丸められることがある。検証しても元の値には戻らないので、大きな ID は API から文字列で返す
- API を変えられないなら、`res.json()` ではなく `res.text()` で受け取り、`JSON.parse` の reviver で `context.source` を読む。元の表記がそのまま取れる
- 検証の失敗を記録するときは、項目の場所と種類だけを送る。受け取った値には、個人情報やトークンが含まれうる（[`observability/error-tracking.md`](../observability/error-tracking.md) #3）
- ブラウザに送る量を減らしたい場合は、Zod Mini か Valibot を使う。Valibot の issue には、受け取った値（`input`）が入るので、そのまま記録しない

**コード例**:
```ts
// Good: lib/schemas/post.ts
import { z } from 'zod';

const postBase = z.object({
  id: z.uuid(),
  title: z.string().min(1).max(200),
  tags: z.array(z.string()).default([]),
  author_id: z.uuid(),
});

export const postSchema = postBase.transform(({ author_id, ...rest }) => ({
  ...rest,
  authorId: author_id,
}));
export type Post = z.infer<typeof postSchema>;

// 部分的なスキーマは、変換する前のものから作る
export const createPostSchema = postBase.pick({ title: true, tags: true });
export type CreatePostInput = z.input<typeof createPostSchema>; // tags は省略できる
export type CreatePostData = z.output<typeof createPostSchema>; // tags は必ずある
```

```ts
// Good: 失敗したら、場所と種類だけを記録する
export function parseResponse<T extends z.ZodType>(schema: T, body: unknown): z.output<T> {
  const result = schema.safeParse(body);
  if (result.success) return result.data;
  const issues = result.error.issues.map(({ path, code }) => ({ path: path.join('.'), code }));
  reportSchemaMismatch(issues); // 監視サービスに送る関数
  throw new Error('API の応答が想定と違います');
}
```

```ts
// Bad: 型だけを付けて、確かめずに使う
const post = (await res.json()) as Post;
```

**出典**:
- [Zod: Basic usage](https://zod.dev/basics) (Zod公式、`safeParse`、`z.input` と `z.output`) ※2026-12-31 確認
- [Zod 4: Migration guide](https://zod.dev/v4/changelog) (Zod公式、`z.uuid()` などの形式と、`.transform()` が返す型) ※2026-12-31 確認
- [Valibot: BaseIssue](https://valibot.dev/api/BaseIssue/) (Valibot公式、issue に `input` が入る) ※2026-12-31 確認
- [JSON.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse) (MDN、大きな数の精度と `context.source`) ※2027-01-02 確認

**バージョン**: Zod 4+（`context.source` は Chrome 114+、Firefox 135+、Safari 18.4+、Node.js 21+）
**確信度**: 高
**最終更新**: 2027-01-02

---

### 3. 生成したコードが契約と一致し、契約の変更が互換性を壊していないことを CI で確かめる

生成したファイルは手で直さない。コミットするなら、CI で作り直して差がないことを確かめる。コミットしないなら、型検査の前に必ず生成する。

| ツール | 差の確認 | 互換性の確認 |
|---|---|---|
| Orval | `orval --outdated` | OpenAPI の差分ツール |
| GraphQL Code Generator | `graphql-codegen --check` | スキーマの差分ツール |
| Buf | `buf generate` の後に `git status --porcelain` | `buf breaking` |

**根拠**:
- `git diff --exit-code` は、新しくできた未追跡のファイルを見つけられない。`git status --porcelain` の出力が空であることを確かめる
- 契約のファイルはリポジトリに置くか、版を固定して取得する。動いている API から毎回取得すると、関係のない PR が急に失敗する
- `buf breaking` は、比べる元のブランチが手元に要る。CI の checkout は、既定では最新のコミットしか取得しない
- 差がないことは、動いている API が契約を守っていることの証明ではない。応答の検証（#2）と合わせる

**コード例**:
```yaml
# Good: .github/workflows/contract.yml のジョブ
steps:
  - uses: actions/checkout@v7 # 実際には SHA で固定する（ci-cd/github-actions.md #7）
    with:
      persist-credentials: false
      fetch-depth: 0 # buf breaking の比較元に必要
  - uses: actions/setup-node@v7
    with:
      node-version-file: .node-version
  - run: npm ci
  - run: npx orval --outdated
  - run: npx graphql-codegen --check
  - run: npx buf lint
  - run: npx buf breaking --against '.git#branch=origin/main'
  - run: npx buf generate
  - run: test -z "$(git status --porcelain)" || { git status --short; exit 1; }
  - run: npx tsc --noEmit
```

```yaml
# Bad: 新しいファイルの生成漏れを見逃す
- run: npx buf generate && git diff --exit-code
```

**出典**:
- [Orval: CLI](https://orval.dev/docs/reference/cli) (Orval公式、`--outdated`) ※2026-12-31 確認
- [GraphQL Code Generator: Dry-run mode](https://the-guild.dev/graphql/codegen/docs/config-reference/codegen-config#dry-run-mode) (The Guild公式、`--check`) ※2026-12-31 確認
- [Buf: Detecting breaking changes](https://buf.build/docs/breaking/usage/) (Buf公式、比較元の指定) ※2026-12-31 確認
- [git status](https://git-scm.com/docs/git-status) (Git公式、`--porcelain`) ※2026-12-31 確認

**バージョン**: Orval 8.57、@graphql-codegen/cli 8+、Buf CLI 1.40+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 4. Hono RPC の型は、API 側で 1 回だけ計算して配る

クライアントの型は、すべてのルートから推論される。ルートが増えたら、API のパッケージで `tsc` を実行し、計算済みの `.d.ts` を各アプリから読む。

**根拠**:
- アプリが API のソースから型を import すると、アプリの数だけ API 全体の型を推論し直す
- 先に `tsc --extendedDiagnostics` で測る。ルートが少ないうちは不要
- 型だけを配るなら `.d.ts` で足り、利用側は `import type` で読む。`hcWithType` のような関数も配るなら、JavaScript も出力する。`emitDeclarationOnly` では、型検査は通るのに、実行時の import に失敗する
- サーバーの `app` は `import type` で参照する。通常の import では、サーバーのコードがブラウザに届くことがある
- 生成は、参照するアプリの型検査より先に実行する。アプリの `package.json` に API のパッケージを依存として書き、Turborepo の `^` で順番を決める

**コード例**:
```ts
// Good: apps/api/src/client.ts — tsc で JavaScript と .d.ts の両方を出力する
import { hc } from 'hono/client';
import type { app } from './app.js';

const client = hc<typeof app>('');
export type Client = typeof client;

export const hcWithType = (...args: Parameters<typeof hc>): Client => hc<typeof app>(...args);
```

```jsonc
// Good: apps/api/package.json
{
  "name": "@acme/api",
  "type": "module",
  "exports": {
    "./client": { "types": "./dist/client.d.ts", "default": "./dist/client.js" }
  },
  "scripts": { "build:client": "tsc -p tsconfig.client.json" }
}
```

```jsonc
// Good: turbo.json
{
  "tasks": {
    "build:client": { "outputs": ["dist/**"] },
    "typecheck": { "dependsOn": ["^build:client"] }
  }
}
```

```ts
// Bad: アプリごとに、API 全体の型を推論し直す
import type { app } from '../../api/src/app';
const client = hc<typeof app>('/api');
```

**出典**:
- [Hono: RPC - Compile your code before using it](https://hono.dev/docs/guides/rpc#compile-your-code-before-using-it-recommended) (Hono公式、事前のコンパイルの推奨) ※2026-12-31 確認
- [TSConfig: emitDeclarationOnly](https://www.typescriptlang.org/tsconfig/emitDeclarationOnly.html) (TypeScript公式、JavaScript を出力しない) ※2026-12-31 確認
- [Hono RPCの型チェックがメモリ不足？〜TypeScript 7 × モノレポ環境でメモリ使用量を抑える方法〜](https://tech.findy.co.jp/entry/2026/12/22/070000) (Findy Tech Blog、`.d.ts` を先に生成する構成と計測) ※2026-12-22に実際にfetch成功

**バージョン**: Hono 4+（コード例は 5 で確認）
**確信度**: 高
**最終更新**: 2026-12-31

---
