# データフェッチのベストプラクティス

> `fetch` のキャッシュの指定は [`api-client/rest.md`](../api-client/rest.md) #5、キャッシュの方式は [`caching.md`](./caching.md) #4 を参照。

## ルール

### 1. 1 つのコンポーネントが使う、依存のない取得は `Promise.all` で同時に始める

`await` を並べると、前の取得が終わるまで次が始まらない。同じ場所で一緒に表示するデータは並列に取得し、別々に表示できるデータはコンポーネントを分ける（#2）。

**根拠**:
- 逐次に待つと所要時間は合計になる。並列なら、最も遅い取得の時間で済む
- 同じ URL とオプションの GET の `fetch` は、描画の中で 1 回にまとまる。使う場所で取得しても、リクエストは増えない
- オプションが少しでも違うとまとまらない。取得は DAL の関数にまとめる（[`architecture/data-access-layer.md`](../architecture/data-access-layer.md) #1）
- 子が使うデータの取得を親で先に始めたいときは、親で `void getUser(id)` を呼ぶ。`fetch` 以外の取得は React の `cache()` で包んでおく

**コード例**:
```tsx
// Good: 同時に始める
async function ProfileHeader({ userId }: { userId: string }) {
  const [user, stats] = await Promise.all([getUser(userId), getUserStats(userId)]);
  return <Header user={user} stats={stats} />;
}

// Bad: user を待ってから stats を取り始める
async function ProfileHeaderSlow({ userId }: { userId: string }) {
  const user = await getUser(userId);
  const stats = await getUserStats(userId);
  return <Header user={user} stats={stats} />;
}
```

**出典**:
- [Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data) (Next.js公式、並列の取得、重複排除、先読み) ※2026-12-29 確認
- [Next.jsの考え方 / 1.2 コロケーション・1.3 並行データフェッチ](https://zenn.dev/akfm/books/nextjs-basic-principle)

**バージョン**: Next.js 15+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. 遅い取得は独立したコンポーネントに分け、`<Suspense>` で囲んで残りを先に出す

ページの先頭でまとめて待つと、最も遅い取得が終わるまで何も表示されない。各コンポーネントが自分のデータを取得し、待たせてよい範囲だけを `<Suspense>` で囲む。

**根拠**:
- `loading.tsx` はページ全体を 1 つの `<Suspense>` で囲む。見出しなどを先に出したいときは、ページの中で囲む
- 最初に見せたい画像や見出し（LCP になる要素）は、`<Suspense>` の外に置く
- Cache Components が有効なときは、`params`・`cookies()`・キャッシュしていない取得を `<Suspense>` の外で待つとエラーになる
- 認証が要るページでは、フォールバックに非公開の情報を入れない。中身の先頭でセッションを検証し、DAL でも認可する
- 表示を始めると HTTP ステータスは変えられない（`routing.md` #4）

**コード例**:
```tsx
// Good: 見出しは先に出し、遅い部分だけを待つ
export default function DashboardPage() {
  return (
    <>
      <h1>ダッシュボード</h1>
      <Suspense fallback={<StatsSkeleton />}>
        <Stats />
      </Suspense>
      <Suspense fallback={<FeedSkeleton />}>
        <ActivityFeed />
      </Suspense>
    </>
  );
}

async function Stats() {
  const stats = await getMyStats(); // DAL の中でセッションを検証する
  return <StatsPanel stats={stats} />;
}

// Bad: 両方がそろうまで、見出しも出ない
// const [stats, feed] = await Promise.all([getMyStats(), getMyFeed()]);
```

**出典**:
- [Streaming](https://nextjs.org/docs/app/guides/streaming) (Next.js公式、境界の置き方と、動的な処理の下げ方) ※2026-12-29 確認
- [Authentication with Cache Components](https://nextjs.org/docs/app/guides/authentication-with-cache-components) (Next.js公式、セッションを読む部分を境界の中に置く) ※2026-12-29 確認
- [Streaming SSR Is Not a Free LCP Win](https://dev.to/nosyos/streaming-ssr-is-not-a-free-lcp-win-5b8l) (dev.to、LCP配置の実測データ) ※2026-05-26に実際にfetch成功

**バージョン**: Next.js 15+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. 一覧の各要素から取得するときは DataLoader でまとめ、インスタンスをリクエストごとに分ける

要素ごとに取得すると、件数だけ問い合わせが増える（N+1）。DataLoader で 1 回にまとめ、`React.cache()` で包んで、ユーザーの間でローダーを共有しないようにする。

**根拠**:
- DataLoader は結果を保存する。モジュールの直下で作ると、別のユーザーのリクエストに保存済みの値が返る
- `React.cache()` で包んだ関数は、同じ描画の中では同じインスタンスを、別のリクエストでは別のインスタンスを返す。Route Handler など描画の外では共有されない
- バッチ関数は、受け取ったキーと同じ件数、同じ順番で返す。DB の `IN` 検索は順番を保証しないので、並べ直さないと別人のデータが割り当たる
- 関連を最初から 1 回で取れるなら、JOIN や ORM の `include` のほうが単純

**コード例**:
```ts
// app/_lib/dal/user.ts
import 'server-only';
import DataLoader from 'dataloader';
import { cache } from 'react';

// Good: リクエストごとに作り、キーの順番に並べ直す
const getUserLoader = cache(
  () =>
    new DataLoader(async (ids: readonly string[]) => {
      const users = await db.user.findMany({ where: { id: { in: [...ids] } } });
      const byId = new Map(users.map((user) => [user.id, toUserDTO(user)]));
      return ids.map((id) => byId.get(id) ?? null);
    }),
);

export const getUser = (id: string) => getUserLoader().load(id);

// Bad: すべてのリクエストで共有される
// const userLoader = new DataLoader(batchGetUsers);
```

**出典**:
- [DataLoader](https://github.com/graphql/dataloader) (DataLoader公式、バッチ関数の契約とリクエストごとの作成) ※2026-12-29 確認
- [cache](https://react.dev/reference/react/cache) (React公式) ※2026-12-29 確認
- [Next.jsの考え方 / 1.4 N+1 と DataLoader](https://zenn.dev/akfm/books/nextjs-basic-principle)

**バージョン**: Next.js 15+、dataloader 2+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. 実行時に `fs` で読むファイルは、デプロイする成果物に入っていることを確かめる

Next.js は、`fs` で読むファイルをビルド時に解析して成果物に含める。パスを変数で組み立てると見つけられないことがある。漏れたファイルは `outputFileTracingIncludes` に書く。

**根拠**:
- ビルド環境にはファイルがあるので、ビルド時に生成したページは正しく表示される。デプロイ後の再生成で初めて失敗する
- 手元の `next start` でも、プロジェクトにファイルがあるため再現しない
- 解析で見つかるファイルまで書く必要はない。リポジトリ全体を指す広い指定は、成果物を大きくする
- 読めなかったときに空のデータを返すと、漏れに気づけない。エラーにする

**コード例**:
```ts
// next.config.ts
const nextConfig: NextConfig = {
  outputFileTracingIncludes: {
    '/resume': ['./data/*.json'], // Good: ルートとファイルを絞る
    // '/*': ['./**/*'],          // Bad: 全ファイルを全ルートに入れる
  },
};
```

```bash
# 含まれているかを確かめる
next build
grep -o 'data/[^"]*\.json' .next/server/app/resume/page.js.nft.json
```

**出典**:
- [output](https://nextjs.org/docs/app/api-reference/config/next-config-js/output) (Next.js公式、解析の仕組みと `outputFileTracingIncludes`) ※2026-12-29 確認
- [Next.js で fs を使ったら、Vercel 上だけデータが空になった ― Output File Tracing の落とし穴](https://zenn.dev/megrou/articles/5076edcd6e1251) (Zenn megrou、ISR 再生成後にだけ空になる事例と `.nft.json` での確認手順) ※2026-11-10に実際にfetch成功

**バージョン**: Next.js 15+
**確信度**: 高
**最終更新**: 2026-12-29

---
