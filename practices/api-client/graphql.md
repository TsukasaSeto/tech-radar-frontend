# GraphQL クライアントのベストプラクティス

## ルール

### 1. コンポーネントが使う項目は、そのファイルのフラグメントで宣言する

表示する項目を、使うコンポーネントの隣に書く。親のクエリはフラグメントを展開するだけにし、自分が使う項目（`key` にする `id` など）は自分で選ぶ。

**根拠**:
- 子の項目が変わっても、親のクエリを直さなくてよい
- マスキングを有効にすると、宣言していない項目に依存したまま動いてしまうコードを、見つけられる
- マスキングには 2 種類ある。Codegen の `client-preset` は型だけを隠し、実行時の値は残る。Apollo Client の `dataMasking` は、実行時の値も取り除く
- 2 つは同時に使えない。Apollo は、`client-preset` そのものを勧めていない（#2）

**コード例**:
```tsx
// Good: user-card.tsx（urql など、client-preset を使う場合）
import { graphql } from '@/gql';
import { type FragmentType, useFragment as readFragment } from '@/gql/fragment-masking';

export const UserCardFragment = graphql(`
  fragment UserCard_User on User {
    name
    avatarUrl
  }
`);

export function UserCard(props: { user: FragmentType<typeof UserCardFragment> }) {
  const user = readFragment(UserCardFragment, props.user); // React の Hook ではない
  return <img src={user.avatarUrl} alt={user.name} />;
}
```

```tsx
// Good: team-page.tsx
export const TeamPageQuery = graphql(`
  query TeamPage {
    members {
      id
      ...UserCard_User
    }
  }
`);

export function TeamPage() {
  const [{ data }] = useQuery({ query: TeamPageQuery });
  return data?.members.map((member) => <UserCard key={member.id} user={member} />);
}
```

```graphql
# Bad: 子が使う項目を、親がすべて並べる
query TeamPage {
  members { id name avatarUrl role }
}
```

Apollo Client では `new ApolloClient({ dataMasking: true })` とし、子は `@apollo/client/react` の `useFragment({ fragment, from })` で読む。

**出典**:
- [GraphQL Code Generator: Fragment Masking](https://the-guild.dev/graphql/codegen/plugins/presets/preset-client#fragment-masking) (The Guild公式、`FragmentType` と `useFragment()`) ※2026-12-31 確認
- [Apollo Client: Fragments](https://www.apollographql.com/docs/react/data/fragments#data-masking) (Apollo公式、`dataMasking`。client-preset のマスキングとは同時に使えない) ※2026-12-31 確認

**バージョン**: @graphql-codegen/client-preset 7+、Apollo Client 4+（`dataMasking` は 3.12+）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. 型は操作ごとにスキーマから生成し、構成は使うクライアントに合わせる

手書きの型は使わず、クエリに書いた項目だけの型を生成する。urql などでは `client-preset`、Apollo Client では `typescript-operations` を使う。

**根拠**:
- Apollo は、`client-preset` は実行時のコードが増え、両立しない機能を含むとして勧めていない
- 独自のスカラーの型は、既定では `unknown` になる。`scalars` で、実際に JSON で届く型を指定する。この設定は型だけのもので、値は変換しない
- GraphQL の `Int` は符号付き 32bit。合計金額のように約 21 億を超えうる値には使わない。大きな整数は文字列で受け取る。JSON の数値で届くと、読み込んだ時点で桁が失われる
- TypeScript 7.1 の Content Mappers を使うと、`.graphql` を生成なしで import できる（`@gql.tada/content-mapper`）。まだ実験的な機能で、`tsc` に `--runExternalCode` が要り、バンドラーにも `.graphql` を読む設定が要る

**コード例**:
```ts
// Good: codegen.ts（urql など）
import type { CodegenConfig } from '@graphql-codegen/cli';

const config: CodegenConfig = {
  schema: './schema.graphql',
  documents: ['src/**/*.{ts,tsx}', '!src/gql/**/*'],
  generates: {
    './src/gql/': {
      preset: 'client',
      config: { scalars: { DateTime: 'string', BigInt: 'string' } },
    },
  },
};
export default config;
```

```ts
// Good: codegen.ts（Apollo Client）
import type { CodegenConfig } from '@graphql-codegen/cli';

const config: CodegenConfig = {
  schema: './schema.graphql',
  documents: ['src/**/*.{ts,tsx}'],
  generates: {
    './src/types/__generated__/graphql.ts': {
      plugins: ['typescript-operations'],
      config: {
        nonOptionalTypename: true,
        skipTypeNameForRoot: true,
        scalars: { DateTime: 'string', BigInt: 'string' },
      },
    },
  },
};
export default config;
```

```ts
// Bad: 選んでいない項目まで、あるように見える
const { data } = useQuery<{ user: User }>(gql`query { user(id: "1") { id } }`);
```

生成したファイルの管理と CI での確認は [`type-safety.md`](./type-safety.md) #3 を参照。

**出典**:
- [GraphQL Code Generator: Client preset](https://the-guild.dev/graphql/codegen/plugins/presets/preset-client) (The Guild公式) ※2026-12-31 確認
- [Apollo Client: GraphQL Codegen](https://www.apollographql.com/docs/react/development-testing/graphql-codegen) (Apollo公式、推奨の構成と、client-preset を勧めない理由) ※2026-12-31 確認
- [GraphQL Specification: Int](https://spec.graphql.org/September2025/#sec-Int) (GraphQL仕様、符号付き 32bit) ※2026-12-31 確認
- [gql.tada: GraphQL Files](https://gql-tada.0no.co/guides/graphql-files) (gql.tada公式、Content Mappers での import) ※2026-12-31 確認

**バージョン**: @graphql-codegen/cli 8+（Node.js 22.18+、GraphQL.js 16+）、@graphql-codegen/typescript-operations 6+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. 更新の後のキャッシュは、クライアントが自動で直せる範囲を知ったうえで補う

Mutation の後に自動で直る範囲は、キャッシュの方式で違う。直らない部分だけ、取り直すか、キャッシュを書き換える。

| 方式 | 自動で直るもの | 補うもの |
|---|---|---|
| urql の標準（クエリ単位） | 応答と同じ `__typename` を含むクエリを取り直す | 結果が空だった一覧 |
| Apollo Client、urql の Graphcache（正規化） | 同じ `id` を持つ項目の値 | 一覧への追加と削除 |

**根拠**:
- urql の標準のキャッシュは、空の一覧に入る型を知らない。最初の 1 件を追加しても、一覧が変わらない。クエリに `additionalTypenames` を付ける
- 一覧の条件、並び順、ページ分けがあるときは、書き換えずに取り直すほうが間違えにくい
- 正規化したキャッシュが項目を見分けるには、`id` が要る。更新の応答でも `id` と変わった項目を選ぶ
- クライアントは、データの共有のしかたで選ぶ。画面ごとに取得するだけなら標準のキャッシュで足り、同じ項目を多くの画面で更新するなら正規化が役立つ
- urql 5 は、短いクエリを既定で GET で送る。サーバーが GET を受け付けないなら `preferGetMethod: false` にする。利用者ごとの応答は、共有のキャッシュに載せない（#4）

**コード例**:
```tsx
// Good: urql — 空の一覧でも、Post の更新で取り直す
const context = { additionalTypenames: ['Post'] };

export function PostList() {
  const [{ data }] = useQuery({ query: PostsQuery, context });
  return data?.posts.map((post) => <p key={post.id}>{post.title}</p>);
}
```

```ts
// Good: Apollo Client — 一覧は取り直す
import { useMutation } from '@apollo/client/react';

export const useCreatePost = () =>
  useMutation(CreatePostMutation, {
    refetchQueries: [PostsQuery],
    awaitRefetchQueries: true, // 取り直しが終わるまで、loading を続ける
  });
```

```ts
// Bad: 条件の違う一覧にも、すべて追加される
update(cache, { data }) {
  cache.modify({ fields: { posts: (refs = []) => [...refs, cache.writeFragment({ fragment, data: data.createPost })] } });
},
```

**出典**:
- [urql: Document Caching](https://github.com/urql-graphql/urql/blob/main/docs/basics/document-caching.md) (urql公式、空の一覧と `additionalTypenames`) ※2026-12-31 確認
- [@urql/core CHANGELOG 6.0.0](https://github.com/urql-graphql/urql/blob/main/packages/core/CHANGELOG.md#600) (urql公式、GET が既定になった) ※2026-12-31 確認
- [Apollo Client: Mutations](https://www.apollographql.com/docs/react/data/mutations) (Apollo公式、`refetchQueries` と、一覧の更新) ※2026-12-31 確認

**バージョン**: urql 5+（@urql/core 6+）、Apollo Client 4+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 4. 公開クエリを CDN に載せるなら、ハッシュを GET で送り、利用者ごとの項目は別のクエリに分ける

CDN の多くは GET だけをキャッシュする。クエリの本文の代わりにハッシュを送る persisted query を使い、GET で送る。全員に同じ応答を返すクエリだけを対象にする。

**根拠**:
- Apollo Server は、応答の `maxAge` を、含まれる項目の最小値にする。1 つでも `PRIVATE` があれば、応答全体が共有のキャッシュに載らない
- 文字列や数値の項目は、親の `maxAge` を引き継ぐ。`isFavorite` のような値に指定を付け忘れると、公開データとして共有される
- ハッシュが表すのは、クエリの本文だけ。CDN のキーには `variables` も含める。URL の引数を無視する設定にすると、別の商品の応答が返る
- 自動の persisted query（APQ）は、知らないクエリも登録する。許可したクエリだけを受け付ける仕組みではない
- 2 人の利用者で同じクエリを実行し、片方の値がもう片方に出ないことを確かめる

**コード例**:
```ts
// Good: ハッシュにしたクエリだけを GET で送る（Mutation は POST のまま）
import { ApolloClient, ApolloLink, HttpLink, InMemoryCache } from '@apollo/client';
import { PersistedQueryLink } from '@apollo/client/link/persisted-queries';
import { sha256 } from 'crypto-hash';

export const client = new ApolloClient({
  cache: new InMemoryCache(),
  link: ApolloLink.from([
    new PersistedQueryLink({ sha256, useGETForHashedQueries: true }),
    new HttpLink({ uri: '/graphql' }),
  ]),
});
```

```graphql
# Good: 利用者ごとの項目に PRIVATE を付ける
type Product @cacheControl(maxAge: 300, scope: PUBLIC) {
  id: ID!
  name: String!
  isFavorite: Boolean! @cacheControl(maxAge: 0, scope: PRIVATE)
}
```

```graphql
# Bad: 指定がないので、親の maxAge: 300 と PUBLIC のまま共有される
type Product @cacheControl(maxAge: 300, scope: PUBLIC) {
  id: ID!
  isFavorite: Boolean!
}
```

**出典**:
- [Apollo Server: Automatic Persisted Queries](https://www.apollographql.com/docs/apollo-server/performance/apq) (Apollo公式、GET での送信と CDN) ※2026-12-31 確認
- [Apollo Server: Server-Side Caching](https://www.apollographql.com/docs/apollo-server/performance/caching) (Apollo公式、`maxAge` と `scope` の決まり方) ※2026-12-31 確認
- [Caching GraphQL when every request is a POST](https://dev.to/ayushwing/caching-graphql-when-every-request-is-a-post-98g) (dev.to、共有キャッシュでの漏えい) ※2026-12-27に実際にfetch成功

**バージョン**: Apollo Server 6+（5 は非推奨、4 はサポート終了）、Apollo Client 4+
**確信度**: 高
**最終更新**: 2026-12-31

---
