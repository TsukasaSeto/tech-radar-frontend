# 型設計のベストプラクティス

## ルール

### 1. `interface` より `type` を基本とし、拡張が必要な場合に `interface` を選ぶ

これはこのリポジトリのチーム規約で、公式の推奨ではない。公式 Handbook は「ほとんどの場合は好みで選んでよく、迷ったら `type` の機能が必要になるまで `interface` を使う」としている。
規約としては、オブジェクト型の定義には `type` を基本として使用する。
ただし、外部ライブラリの型をマージ（Declaration Merging）する必要がある場合や、
クラスが実装する契約を表す場合は `interface` を使用する。
どちらを基本にするにせよ、プロジェクト内で一方に統一し、混在させない。

**根拠**:
- `type` は Union 型・交差型・条件型など表現力が高く、Union を多用するコードでは書き方を 1 つに揃えやすい（このリポジトリが `type` を基本にする理由）
- `interface` の Declaration Merging はサードパーティ型の拡張に有効
- 統一することで読み手の認知負荷を下げる

**コード例**:
```tsx
// Good: type で統一（コンポーネントのpropsなど）
type ButtonProps = {
  label: string;
  onClick: () => void;
  disabled?: boolean;
};

// Good: Declaration Merging が必要なケースは interface
interface Window {
  myCustomProperty: string;
}

// Bad: 同じプロジェクト内で混在
interface UserProfile {
  name: string;
}
type UserProfile = { name: string }; // 重複・混在
```

**出典**:
- [TypeScript Handbook: Differences Between Type Aliases and Interfaces](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#differences-between-type-aliases-and-interfaces) (TypeScript公式、「好みで選んでよく、迷ったら interface から」) ※2026-10-25 確認

**バージョン**: TypeScript 4.0+
**確信度**: 中（チーム規約。公式は好みでよいとしている）
**最終更新**: 2026-10-25

---

### 2. Union 型で網羅的な分岐を強制する（Discriminated Union）

状態を複数の `state` で管理するのではなく、判別子（discriminant）を持つ Union 型で表現する。
`switch` 文や `if/else` でのハンドリング漏れをコンパイル時に検出できる。

**根拠**:
- 不正な状態（`loading: true` かつ `data: User`）をモデリングレベルで排除できる
- `never` チェックで網羅性を担保できる
- リファクタリング時の変更漏れをコンパイルエラーで検出

**コード例**:
```tsx
// Bad: 独立した state フラグで管理
type State = {
  isLoading: boolean;
  error: Error | null;
  data: User | null;
};
// isLoading=true かつ data=User という不正状態が型上は可能

// Good: Discriminated Union
type AsyncState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };

// 網羅性チェック
function render(state: AsyncState<User>) {
  switch (state.status) {
    case 'idle':    return <Idle />;
    case 'loading': return <Spinner />;
    case 'success': return <Profile user={state.data} />;
    case 'error':   return <ErrorView error={state.error} />;
    default:
      const _exhaustive: never = state;
      throw new Error(`Unhandled: ${_exhaustive}`);
  }
}
```

**コンポーネントの props に使う場合**:

`isLoading?` / `error?` / `data?` を並べず、同じように判別子で分ける。変数を経由した代入では余分なプロパティがチェックされないので、排他性まで保証したい props には `?: never` を付ける。

```tsx
// value（制御）と defaultValue（非制御）を同時に渡せないようにする
type InputProps =
  | { value: string; onChange: (value: string) => void; defaultValue?: never }
  | { defaultValue?: string; onChange?: (value: string) => void; value?: never };
```

**出典**:
- [TypeScript Handbook: Narrowing - Discriminated Unions](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions) (TypeScript公式)

**バージョン**: TypeScript 4.0+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. `any` を禁止し、型が不明な場合は `unknown` を使う

`any` は TypeScript の型安全保証を完全に無効化する。
型が不明な外部入力（APIレスポンス、ユーザー入力など）には `unknown` を使い、
型ガードで絞り込んでから使用する。

**根拠**:
- `any` を使った変数は型エラーを伝播させず、バグを埋め込みやすい
- `unknown` は使う前に型チェックを強制するため安全
- `noImplicitAny: true` で暗黙の `any` をコンパイルエラーにできる

**コード例**:
```tsx
// Bad
function processResponse(data: any) {
  return data.user.name.toUpperCase(); // ランタイムエラーの可能性あり
}

// Good
function processResponse(data: unknown) {
  if (
    typeof data === 'object' &&
    data !== null &&
    'user' in data &&
    typeof (data as { user: unknown }).user === 'object'
  ) {
    // 型が絞り込まれた後に使用
  }
}

// zodなどのバリデーションライブラリを使う方法も推奨
import { z } from 'zod';
const UserSchema = z.object({ name: z.string() });
const user = UserSchema.parse(unknownData); // 型安全
```

**出典**:
- [TypeScript Handbook: The unknown type](https://www.typescriptlang.org/docs/handbook/2/functions.html#unknown) (TypeScript公式)

**バージョン**: TypeScript 3.0+
**確信度**: 高
**最終更新**: 2026-05-05

---

### 4. 型に `null` / `undefined` を明示的に含めて安全に扱う

`strictNullChecks: true` を有効にし、`null` / `undefined` の可能性がある値を
必ず型に含める。オプショナルチェーン `?.` や Nullish Coalescing `??` を活用する。

**根拠**:
- `strictNullChecks` なしでは null 参照エラーが型チェックで防げない
- `?.` と `??` により冗長な null チェックを簡潔に書ける
- Non-null assertion `!` の乱用は避ける（実質 `any` と同等のリスク）
- `null` を単一の失敗値として返すと全ての失敗モードが1つの型に潰れ、呼び出し側は原因を推測するかログを一般化するしかなくなる。値がなぜ欠けているのかを型で表現できていないと、`strictNullChecks` を有効にしても実行時エラーは防げない

**コード例**:
```tsx
// Bad: Non-null assertion の乱用
function getUsername(user: User | null) {
  return user!.name; // ランタイムエラーの危険
}

// Good: オプショナルチェーンと Nullish Coalescing
function getUsername(user: User | null) {
  return user?.name ?? 'Anonymous';
}

// Good: 早期リターンで絞り込み
function processUser(user: User | null) {
  if (!user) return;
  // この下では user は User 型
  console.log(user.name);
}
```

**コード例（欠落理由を Discriminated Union で表現する）**:
```typescript
// Good: なぜ値が無いのかを型で区別する
type FetchUserResult =
  | { kind: 'success'; user: User }
  | { kind: 'networkError'; message: string }
  | { kind: 'notFound' };

async function fetchUser(id: string): Promise<FetchUserResult> {
  // 呼び出し側は kind で分岐でき、原因ごとに正しいハンドリングを強制される
}
```

**出典**:
- [TypeScript Handbook: Strictness](https://www.typescriptlang.org/docs/handbook/2/basic-types.html#strictness) (TypeScript公式)
- [TypeScript Strict Null Checks in 2026: Real-World Patterns for Handling `undefined` Without the Noise](https://dev.to/jsmanifest/typescript-strict-null-checks-in-2026-real-world-patterns-for-handling-undefined-without-the-eoh) (dev.to、単純な null 返却の限界と Discriminated Union による欠落理由の型表現) ※2026-08-05に実際にfetch成功

> "A null return collapses all failure modes into one type, forcing the caller to guess what went wrong or log generic errors."
> ([TypeScript Strict Null Checks in 2026](https://dev.to/jsmanifest/typescript-strict-null-checks-in-2026-real-world-patterns-for-handling-undefined-without-the-eoh), セクション "Discriminated Unions") ※2026-08-05に実際にfetch成功

**バージョン**: TypeScript 2.0+（`?.` / `??` は 3.7+）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 5. 型の幅を最小化する（最小権限の型）

変数・パラメータの型は、実際に必要な形状だけを受け付けるように絞る。
巨大なオブジェクト型全体を渡すのではなく、必要なプロパティだけ受け取る型を定義する。

**根拠**:
- テスタビリティの向上（モックの作成が容易になる）
- 関数の依存範囲が明確になり、再利用性が上がる
- 型変更の影響範囲を局所化できる

**コード例**:
```tsx
// Bad: 巨大な型全体を要求
function displayUserBadge(user: User) {
  return <Badge name={user.name} avatar={user.avatarUrl} />;
}

// Good: 必要なプロパティだけを持つ型
type UserBadgeProps = Pick<User, 'name' | 'avatarUrl'>;
function displayUserBadge(user: UserBadgeProps) {
  return <Badge name={user.name} avatar={user.avatarUrl} />;
}

// または型をインラインで定義
function displayUserBadge(user: { name: string; avatarUrl: string }) {
  return <Badge name={user.name} avatar={user.avatarUrl} />;
}
```

**出典**:
- [TypeScript Handbook: Structural Type System](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html#structural-type-system) (TypeScript公式)

**バージョン**: TypeScript 4.0+
**確信度**: 高
**最終更新**: 2026-05-05

---

### 6. `as const` でリテラル型の配列・オブジェクトを定義する

定数として扱いたい配列やオブジェクトには `as const` を付与し、
型を widening させないようにする。

**根拠**:
- `as const` なしでは `string[]` に widening され、リテラル型の情報が失われる
- `typeof ARRAY[number]` で Union 型を自動生成できる
- enum の代替として、より TypeScript らしい定数定義が可能

**コード例**:
```tsx
// Bad: 型が string[] に widening される
const ROLES = ['admin', 'editor', 'viewer'];
type Role = typeof ROLES[number]; // string（意図と違う）

// Good: as const でリテラル型を保持
const ROLES = ['admin', 'editor', 'viewer'] as const;
type Role = typeof ROLES[number]; // 'admin' | 'editor' | 'viewer'

// オブジェクトでも同様
const ROUTES = {
  home: '/',
  users: '/users',
} as const;
type Route = typeof ROUTES[keyof typeof ROUTES]; // '/' | '/users'
```

**出典**:
- [TypeScript Handbook: Const Assertion](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html#the-keyof-type-operator) (TypeScript公式)

**バージョン**: TypeScript 3.4+
**確信度**: 高
**最終更新**: 2026-05-05

---

### 7. Template Literal Types でイベント名・CSSプロパティ名などの文字列型を精密に定義する

テンプレートリテラル型（`` `prefix_${Union}` ``）を使い、文字列のパターンを型として表現する。
イベント名・メソッド名・CSSプロパティのような「規則性のある文字列」を Union 型として自動生成できる。
手書きの Union 型と異なり、ベースとなる型が変われば自動追従する。

**根拠**:
- 文字列の命名規則をコンパイル時に強制できる
- Union 型のベース（例：イベント名）と派生型（例：`on${EventName}`）を DRY に保てる
- `Capitalize` / `Uppercase` などの組み込み文字列操作型と組み合わせて表現力が増す

**コード例**:
```tsx
// Good: イベントハンドラー名を自動生成
type EventName = 'click' | 'focus' | 'blur' | 'change';
type HandlerName = `on${Capitalize<EventName>}`;
// 'onClick' | 'onFocus' | 'onBlur' | 'onChange'

// Good: APIエンドポイントの命名をパターン化
type HttpMethod = 'get' | 'post' | 'put' | 'delete';
type ApiAction = `${HttpMethod}${Capitalize<string>}`; // 例: 'getUser', 'postUser'

// Good: CSS変数名の型安全なアクセス
type ColorScale = 100 | 200 | 300 | 400 | 500;
type ColorName = 'blue' | 'red' | 'green';
type CSSColorVar = `--color-${ColorName}-${ColorScale}`;
// '--color-blue-100' | '--color-blue-200' | ... など全組み合わせ

// Bad: 手書きで Union 型を列挙（ベース型の変更に追従しない）
type HandlerName = 'onClick' | 'onFocus' | 'onBlur' | 'onChange';
```

**出典**:
- [TypeScript Handbook: Template Literal Types](https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html) (TypeScript公式 / 2021-11)

**バージョン**: TypeScript 4.1+
**確信度**: 高
**最終更新**: 2026-05-06

---

### 8. `satisfies` 演算子で型チェックと型推論を両立する

`satisfies` 演算子は、値が特定の型を満たすことを検証しつつ、
推論される型を変数の宣言型に「昇格」させずに保持する。
型注釈（`: Type`）では推論型が広くなりすぎる問題と、型アサーション（`as Type`）で型チェックが無効化される問題を同時に解決する。

**根拠**:
- 型注釈だと具体的なリテラル型が失われ、メソッドの補完精度が下がる
- 型アサーション（`as`）はコンパイラのチェックを回避してしまう
- `satisfies` は「型チェックはするが型推論は維持する」というバランスを実現する
- ドメイン定数のシングルソース管理と組み合わせることで、複数ファイルでの定義二重管理を防げる
- `Record<Union, Type>` と組み合わせると、Union のメンバーに対応するキーの過不足（書き忘れ・タイポ）をコンパイル時に検出できる。設定オブジェクトの網羅性チェックとして機能する
- `satisfies` はあくまでコンパイル時の型チェックであり、「型が付いている」ことは「実行時にその値が実際に来る」ことを保証しない。API レスポンスなど外部データの検証には Zod 等のランタイムバリデーションを別途併用する
- コードレビューでは `as unknown as T` のような二重アサーションを「型安全性を放棄したサイン」として指摘する

**コード例**:
```tsx
type Palette = Record<string, string | [number, number, number]>;

// Bad: 型注釈だと 'red' の値が string | [number, number, number] に広がり、
// .toUpperCase() などメソッドが補完されない
const palette: Palette = {
  red: '#ff0000',
  green: [0, 128, 0],
};
palette.red.toUpperCase(); // エラー: string | [number, number, number] にはない

// Good: satisfies で型チェックしつつリテラル型を保持
const palette = {
  red: '#ff0000',
  green: [0, 128, 0],
} satisfies Palette;
palette.red.toUpperCase(); // OK: 推論型は string のまま
palette.green.map(v => v * 2); // OK: 推論型は [number, number, number] のまま

// 型制約違反はコンパイルエラーになる
const bad = {
  red: 123, // エラー: number は string | [number, number, number] に代入不可
} satisfies Palette;
```

```typescript
// Good: ドメイン定数のメンバーシップ確認 — schemas.ts をシングルソースにして satisfies で検証
// schemas.ts
const INGREDIENT_CATEGORIES = ['食材', '調味料', '未分類'] as const;
export type IngredientCategory = typeof INGREDIENT_CATEGORIES[number];

// 別ファイルでリテラルを使う際も satisfies で型制約を検証（as と異なり「嘘をつけない」）
const defaultCategory = "未分類" satisfies IngredientCategory;  // ✅

// ❌ カテゴリに存在しない値はコンパイルエラー
const invalidCategory = "その他" satisfies IngredientCategory;
// Type '"その他"' is not assignable to type '"食材" | "調味料" | "未分類"'
```

**出典引用**:
> "The new `satisfies` operator lets us validate that the type of an expression matches some type, without changing the resulting type of that expression."
> ([TypeScript 4.9 Release Notes: The `satisfies` Operator](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html#the-satisfies-operator), TypeScript公式) ※2026-10-25 に原文を確認

> "`satisfies`は値の型を変えずに「この型を満たすか」をチェックする。`as`と違って嘘をつけない。"
> ([TypeScriptのsatisfiesでドメイン定数の二重管理を防ぐ](https://zenn.dev/saytooy_arch/articles/17-satisfies-domain-constants), セクション "asやキャストとの違い") ※2026-05-17に実際にfetch成功、2026-10-25 に原文を確認

> "「TypeScriptで型が付いている = APIから来る値も必ず正しい」という意味ではありません"
> ([TypeScriptのasを減らす：satisfiesとの使い分けを実例で整理する](https://zenn.dev/sponge841841/articles/2026-09-11-typescript-satisfies-vs-as), セクション "外部データの検証には satisfies だけでは足りない") ※2026-09-11に実際にfetch成功

**出典**:
- [TypeScript 4.9 Release Notes: The `satisfies` Operator](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html#the-satisfies-operator) (TypeScript公式 / 2022-11)
- [TypeScriptのsatisfiesでドメイン定数の二重管理を防ぐ](https://zenn.dev/saytooy_arch/articles/17-satisfies-domain-constants) (Zenn saytooy_arch, schemas.ts シングルソースへの satisfies 応用) ※2026-05-17 fetch
- [TypeScriptのasを減らす：satisfiesとの使い分けを実例で整理する](https://zenn.dev/sponge841841/articles/2026-09-11-typescript-satisfies-vs-as) (Zenn ちっち、`Record<Union, Type>` による設定の網羅性チェックと、外部データ検証にはランタイムバリデーションが別途必要な点) ※2026-09-11 fetch

**バージョン**: TypeScript 4.9+
**確信度**: 高
**最終更新**: 2026-10-25

---

#### 追加根拠 (2026-05-10) — ルール8「`satisfies` 演算子で型チェックと型推論を両立する」

新たに以下の記事で同じプラクティスが言及された:
- [TypeScriptのsatisfiesを業務コード全部に効かせたら、型エラーが1/3になった話](https://zenn.dev/karumaru/articles/27816ff08dfd2e) (Zenn karumaru / 2026-05-09) ※2026-05-10に実際にfetch成功

**出典引用**:
> "「型を狭めずに、制約だけ効かせる」── これが`satisfies`の本質だ。"
> ([TypeScriptのsatisfiesを業務コード全部に効かせたら、型エラーが1/3になった話](https://zenn.dev/karumaru/articles/27816ff08dfd2e), 記事冒頭の引用ブロック) ※2026-10-25 に原文を確認

業務コード全体に `satisfies` を適用した実例として、2つの新規パターンが紹介された:

1. **`as const satisfies` の組み合わせ**（設定オブジェクト）: `as const` で値のリテラル型を保持しつつ、`satisfies` で型制約を検証する。ルーティング定義や固定設定オブジェクトに有効。
2. **環境変数バリデーション**: `satisfies { apiBase: string; port: number }` 形式で、env オブジェクトが期待する型を満たすことをコンパイル時に検証。`env.t3.gg` などのパターンと組み合わせ可能。

実測値として「型エラーが約1/3に削減、コードレビューでの `any` 型指摘がほぼゼロ」という定量的な改善効果が示されている。

**追加コード例**:
```typescript
// as const satisfies の組み合わせ（設定オブジェクト）
const routes = {
  home: { method: "GET", auth: false },
  profile: { method: "GET", auth: true },
} as const satisfies Record<string, { method: "GET" | "POST"; auth: boolean }>;

// 環境変数バリデーション
function required(name: string): string {
  const v = process.env[name];
  if (!v) throw new Error(`Missing env: ${name}`);
  return v;
}

export const env = {
  apiBase: required("API_BASE"),
  port: Number(required("PORT")),
} satisfies { apiBase: string; port: number };
```

**確信度**: 既存（高）→ 高（業務適用実績の定量的エビデンス付き）

---

### 9. Branded Types でプリミティブ型の混同を防ぐ（phantom string literal パターン）

同じプリミティブ型（`string`、`number` など）を用途別に区別するため、
`Brand<T, K>` ヘルパーで Branded（Opaque）型を定義する。
`unique symbol` を使わない phantom string literal パターンは、
ランタイムコストゼロで型安全を強化する軽量な選択肢。

**根拠**:
- `UserId` と `OrgId` はどちらも `string` だが、引数を逆に渡してもコンパイラが検出できない
- `unique symbol` ベースの実装と異なり、交差型 (`T & { readonly __brand: K }`) は型定義が1行で済み、ランタイムには何も残らない
- `BrandOf<T>` ユーティリティでブランド文字列を抽出でき、条件型と組み合わせて活用できる

**コード例**:
```typescript
// ブランド型ヘルパー
type Brand<T, K extends string> = T & { readonly __brand: K };

// ドメイン固有の string 型
type UserId = Brand<string, "UserId">;
type OrgId  = Brand<string, "OrgId">;

// ファクトリ関数（形式を検証してからブランドを付ける。キャストはここだけに閉じ込める）
const asUserId = (s: string): UserId => {
  if (!s.startsWith("u-")) throw new Error(`Invalid UserId: ${s}`);
  return s as UserId;
};
const asOrgId = (s: string): OrgId => {
  if (!s.startsWith("o-")) throw new Error(`Invalid OrgId: ${s}`);
  return s as OrgId;
};

function createOrder(userId: UserId, orgId: OrgId) { /* ... */ }

// ✅ 正しい呼び出し
createOrder(asUserId("u-123"), asOrgId("o-456"));

// ❌ 引数の順番を逆にするとコンパイルエラー
createOrder(asOrgId("o-456"), asUserId("u-123"));
// Argument of type 'OrgId' is not assignable to parameter of type 'UserId'.

// ブランド文字列を取り出すユーティリティ型
type BrandOf<T> = T extends Brand<infer _, infer K> ? K : never;
type UserIdBrand = BrandOf<UserId>; // "UserId"
```

**出典**:
- [Opaque Types Without unique symbol: A Lighter Branded Types Pattern](https://dev.to/gabrielanhaia/opaque-types-without-unique-symbol-a-lighter-branded-types-pattern-2ohf) (dev.to gabrielanhaia / 2026-05) ※2026-05-07に実際にfetch成功

**バージョン**: TypeScript 4.0+（`Brand` 型ヘルパー） / TypeScript 5.0+（`BrandOf` の `infer _` 構文）
**確信度**: 中（出典は 1 記事）
**最終更新**: 2026-10-25

---

### 10. 関数オーバーロードの代わりに Discriminated Param パターンを使う

複数の呼び出しパターンを持つ関数を定義する際、
TypeScript の関数オーバーロード（複数の `function` シグネチャ）の代わりに、
`kind` 判別子を持つ Union 型の引数（Discriminated Param）を使う。
`Parameters<>` で型が正しく反映され、ランタイムの `switch` と型の絞り込みが一致する。
ただし実装側の型安全には限界がある。`switch` の各 case で `args` は絞り込まれるが、戻り値の型 `QueryResult<A>` は TypeScript が case ごとに解決できないので、`as QueryResult<A>` のキャストが必要になる。得られるのは「呼び出し側の正確な型推論」で、実装側はキャストを書く責任が残るというトレードオフになる。

**根拠**:
- 関数オーバーロードは実装シグネチャが Union になるため、実装内での型絞り込みが手動になる
- Discriminated Param は `switch (args.kind)` で TypeScript が引数の型を自動的に絞り込む（戻り値は上のとおりキャストが要る）
- `Parameters<typeof query>` が実際の引数型 Union を正確に反映するため、高階関数で扱いやすい
- オーバーロード数が増えるほど保守コストが上がるが、判別子 Union は case 追加が型安全に行える

**コード例**:
```typescript
// Discriminated Param パターン
type QueryArgs =
  | { kind: "byId";     id: string }
  | { kind: "byIds";    ids: string[] }
  | { kind: "byFilter"; filter: { role: string } };

type QueryResult<A extends QueryArgs> =
  A extends { kind: "byId" }     ? User :
  A extends { kind: "byIds" }    ? User[] :
  A extends { kind: "byFilter" } ? User[] :
  never;

function query<A extends QueryArgs>(args: A): QueryResult<A> {
  // 引数は case ごとに絞り込まれるが、戻り値の QueryResult<A> は解決されないためキャストが要る
  switch (args.kind) {
    case "byId":     return fetchById(args.id) as QueryResult<A>;
    case "byIds":    return fetchByIds(args.ids) as QueryResult<A>;
    case "byFilter": return fetchByFilter(args.filter) as QueryResult<A>;
  }
}

// ✅ 呼び出し側
const user  = query({ kind: "byId", id: "u-123" });                       // User
const users = query({ kind: "byFilter", filter: { role: "admin" } });     // User[]

// ❌ 存在しない kind はコンパイルエラー
query({ kind: "byName", name: "Alice" });

// Bad: 関数オーバーロード（実装シグネチャが Union になり型絞り込みが手動）
function query(id: string): User;
function query(ids: string[]): User[];
function query(filter: { role: string }): User[];
function query(arg: string | string[] | { role: string }): User | User[] {
  // arg の型が Union のままで、TypeScript が自動絞り込みしてくれない
}
```

**出典**:
- [Function Overloads in 2026: Use a Discriminated Param Instead](https://dev.to/gabrielanhaia/function-overloads-in-2026-use-a-discriminated-param-instead-56gb) (dev.to gabrielanhaia / 2026-05) ※2026-05-07に実際にfetch成功

**バージョン**: TypeScript 4.7+
**確信度**: 中（出典は 1 記事）
**最終更新**: 2026-10-25

---

#### 追加根拠 (2026-05-15) — ルール2「Union 型で網羅的な分岐を強制する（Discriminated Union）」

新たに以下の2記事で同じプラクティスが独立して言及された:
- [TypeScript Patterns Every Frontend Engineer Should Know](https://medium.com/codescoop-dev/typescript-patterns-every-frontend-engineer-should-know-5e85243ab421) (Medium / 2026-05-15) ※2026-05-15に実際にfetch成功
- [TypeScript Patterns That Eliminate Runtime Bugs](https://medium.com/@prathameshbelvalkars/typescript-patterns-that-eliminate-runtime-bugs-5828a6233fe8) (Medium / 2026-05-15) ※2026-05-15に実際にfetch成功

**出典引用**:
> "This pattern 'makes impossible states unrepresentable' by creating mutually exclusive state types. Instead of scattered boolean flags that allow contradictory combinations"
> ([TypeScript Patterns Every Frontend Engineer Should Know], セクション "Discriminated Unions")

> "The fix isn't discipline. It's making the wrong thing impossible to write."
> ([TypeScript Patterns That Eliminate Runtime Bugs], セクション "Discriminated Unions Over Boolean Flags")

複数 boolean フラグ（`isLoading: boolean; isError: boolean`）は「loading かつ error」という不正な状態組み合わせを型上で許容してしまう。Discriminated Union の `status: 'idle' | 'loading' | 'success' | 'error'` では不正な組み合わせがコンパイル時に排除される。2つの独立した記事が同じパターンを「フロントエンド必須の最重要 TypeScript パターン」として挙げており、状態管理における中核手法として改めて確認された。

**確信度**: 既存（高）→ 高（コミュニティ複数記事で再確認）

---

#### 追加根拠 (2026-05-06) — ルール2「Union 型で網羅的な分岐を強制する（Discriminated Union）」

新たに以下の記事/ドキュメントで同じプラクティスが推奨された:
- [TypeScript Handbook: Narrowing - Discriminated Unions](https://raw.githubusercontent.com/microsoft/TypeScript-Website/v2/packages/documentation/copy/en/handbook-v2/Narrowing.md) (microsoft/TypeScript-Website / v2ブランチ) ※2026-05-06に実際にfetch成功

Narrowing.md は Discriminated Union を「TypeScript でもっとも推奨される状態モデリングパターン」として取り上げている。判別子プロパティ（例: `kind: "circle"`）を持つインターフェースの Union として定義し、`switch (shape.kind)` で分岐することで TypeScript がそれぞれの case 内で型を自動的に絞り込む。さらに `default: const _exhaustiveCheck: never = shape` の never チェックで exhaustiveness を保証するパターンは、公式ドキュメントで「新しい Shape 型を追加した際にコンパイルエラーで変更漏れを検出できる」と明示されており、状態管理の安全性を高める中核的な手法として確認された。

**確信度**: 既存（高）→ 高（公式文書で実証済み）
