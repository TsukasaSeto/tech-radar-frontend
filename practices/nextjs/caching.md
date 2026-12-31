# Next.js キャッシュのベストプラクティス

> `'use cache'` を使うルールは `cacheComponents: true` が前提。クライアント側のキャッシュ（TanStack Query など）は [`api-client/caching.md`](../api-client/caching.md) を参照。

## ルール

### 1. 表示が古いときは、どのキャッシュが値を返しているかを切り分けてから無効化する

「描画し直した」「動的なルートにした」だけでは、データが新しくなったとは限らない。取得元に届いた回数を数え、古い値を返している層を特定する。

| 値が変わらない範囲 | 疑う層 | 対処 |
|---|---|---|
| 1 回の描画の中 | `fetch` の重複排除（Request Memoization） | 同じ描画の中で書き込まない |
| 別のリクエストの間 | `fetch` のキャッシュ、`'use cache'`、`unstable_cache` | タグかパスで無効化する（#2） |
| 全員に同じ HTML が出る | プリレンダリングされたページ | タグかパスで無効化する（#2） |
| 画面遷移や戻る操作のときだけ | ブラウザ内のルーターキャッシュ | `router.refresh()`、または Server Action の `updateTag` |

**根拠**:
- `cache: 'no-store'` は、リクエストをまたぐ保存をやめる指定。同じ描画の中の同じ GET は、これを付けても 1 回にまとまる
- `router.refresh()` は現在のルートを取り直すだけで、サーバー側のキャッシュは無効化しない
- 開発モードのハードリロードは `cache-control: no-cache` を送り、`fetch` のキャッシュ設定が無視される。手元で最新に見えても、本番の動きは分からない
- `x-nextjs-cache` や CDN のヘッダーが示すのはページの状態で、個々のデータの状態ではない（#11）

**コード例**:
```ts
// 取得元に届いた回数を数える。本番ビルド（next build && next start）で確かめる
export async function getPosts() {
  const res = await fetch(`${process.env.API_URL}/posts`, { next: { tags: ['posts'] } });
  console.log('getPosts', res.headers.get('x-request-id')); // 取得元が発行する ID が変わらなければ、キャッシュの値
  return res.json();
}
```

**アンチパターン**:
- 原因を確かめずに `revalidatePath` や `force-dynamic` を足していく
- 描画中に書き込み、同じ GET で読み直す（描画中のデータ変更は公式が禁じている。書き込みは Server Action に置く）

**出典**:
- [fetch](https://nextjs.org/docs/app/api-reference/functions/fetch) (Next.js公式、GET の重複排除と、開発モードでの扱い) ※2026-12-29 確認
- [useRouter](https://nextjs.org/docs/app/api-reference/functions/use-router) (Next.js公式、`router.refresh()` の範囲) ※2026-12-29 確認
- [Data Security](https://nextjs.org/docs/app/guides/data-security) (Next.js公式、描画中のデータ変更の禁止) ※2026-12-29 確認
- [Next.js 16のキャッシュを、レスポンスと取得回数で見分ける](https://zenn.dev/hirodeath/articles/nextjs-cache-response-experiment) (Zenn ヒロ、取得元の到達回数・`x-nextjs-cache`・build 分類で 4 層を切り分けた検証。Next.js 16.3.4 / Cache Components 無効) ※2026-12-05 fetch

**バージョン**: Next.js 15+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. 無効化は「古い値を見せてよいか」で API を選び、タグは更新した範囲に絞る

| 呼ぶもの | 古い値を返すか | 使う場面 |
|---|---|---|
| `updateTag(tag)` | 返さない | Server Action で、本人の更新をすぐ見せる |
| `revalidateTag(tag, 'max')` | 作り直す間は返す | 記事や商品一覧など、少し遅れてよいもの |
| `revalidateTag(tag, { expire: 0 })` | 返さない | Webhook など Route Handler から、すぐ消したい |
| `revalidatePath(path)` | 返さない | タグを付けていないデータのページ |

**根拠**:
- `updateTag` は Server Action でしか呼べない
- `revalidateTag(tag)` の 1 引数版は非推奨で、TypeScript のエラーになる
- 無効化したデータは、次にアクセスされたときに作り直される。ボットが巡回するサイトで全ページを無効化すると、ほぼ全件を作り直すことになる
- 動的なパスは `revalidatePath('/blog/[slug]', 'page')` のように種類も渡す。省くと何も起きない
- タグの文字列は 1 か所で定義して、付ける側と無効化する側で共有する。綴りがずれても、エラーにはならない
- slug やカテゴリを変えたときは、変更前と変更後の両方のタグを無効化する

**コード例**:
```ts
// lib/cache-tags.ts
export const tags = {
  posts: 'posts:list',
  post: (id: string) => `posts:${id}`,
};
```

```ts
// app/_actions/post.ts — Good: 本人の更新はすぐ見せ、一覧は少し遅れてよい
'use server';
import { revalidateTag, updateTag } from 'next/cache';
import { redirect } from 'next/navigation';
import { z } from 'zod';
import { verifySession } from '@/app/_lib/dal/auth';
import { publishPost } from '@/app/_lib/dal/post.mutations'; // 対象の記事への権限は DAL で確かめる
import { tags } from '@/lib/cache-tags';

export async function publishPostAction(rawId: unknown): Promise<void> {
  if (!(await verifySession())) redirect('/login');
  const id = z.uuid().parse(rawId);
  await publishPost(id);
  updateTag(tags.post(id));
  revalidateTag(tags.posts, 'max');
}

// Bad: 1 件の更新で全ページを無効化する
// revalidatePath('/', 'layout');
```

**アンチパターン**:
- タグを付けていないデータを `revalidateTag` で更新しようとする（`sitemap.ts` で起きやすい）
- 権限を失った人のデータや漏えいした値を `'max'` で無効化する（作り直すまで古い値が配られる）

**出典**:
- [revalidateTag](https://nextjs.org/docs/app/api-reference/functions/revalidateTag) (Next.js公式、第 2 引数ごとの挙動) ※2026-12-29 確認
- [updateTag](https://nextjs.org/docs/app/api-reference/functions/updateTag) (Next.js公式、Server Action 専用) ※2026-12-29 確認
- [revalidatePath](https://nextjs.org/docs/app/api-reference/functions/revalidatePath) (Next.js公式、動的なパスには type が必要) ※2026-12-29 確認
- [Next.js の ISR とオンデマンド再検証の落とし穴（Vercel の請求が膨らんで気づいたこと）](https://zenn.dev/fuelda/articles/nextjs-isr-revalidation-pitfalls) (Zenn Fuelda、全件無効化と期限延長の両立しなさ・タグ定義の一元化) ※2026-11-19 fetch

**バージョン**: Next.js 16+（`updateTag` と `revalidateTag` の第 2 引数）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. Cache Components が無効なら、静的か動的かを `dynamic` か `connection()` で明示し、ビルド結果で確かめる

Cache Components が有効なプロジェクトでは、`dynamic`・`revalidate`・`fetchCache`・`dynamicParams` を export するとエラーになる。代わりに、リクエスト時のデータは `<Suspense>` の内側に、再利用するデータは `'use cache'` に置く（#5）。

**根拠**:
- `cookies()` や `headers()` を呼ぶと動的になるが、条件分岐の後ろにあると、ビルド時に呼ばれず静的と判定されることがある
- 静的と判定されたページで、実行時にだけ `headers()` を呼ぶと `DYNAMIC_SERVER_USAGE` で 500 になる
- ビルド環境と本番で環境変数が違うと、手元では再現しない

**コード例**:
```tsx
// Cache Components が無効のとき
import { connection } from 'next/server';

// Good: 分岐の前で動的だと宣言する
export default async function Page() {
  await connection();
  const user = process.env.AUTH_URL ? await getUser() : null;
  return <Home user={user} />;
}

// Bad: AUTH_URL が無いビルド環境では getUser() が呼ばれず、静的なページになる
// const user = process.env.AUTH_URL ? await getUser() : null;
```

環境変数を本番のビルドと同じ状態にして `next build` を実行し、対象のルートが `ƒ (Dynamic)` になっていることを見る。

**出典**:
- [Route Segment Config](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config) (Next.js公式、Cache Components 有効時に使えない設定) ※2026-12-29 確認
- [Migrating to Cache Components](https://nextjs.org/docs/app/guides/migrating-to-cache-components) (Next.js公式、置き換え方) ※2026-12-29 確認
- [Next.js を Cloudflare Workers（OpenNext）に移したらトップページだけ 500（DYNAMIC_SERVER_USAGE）になった話](https://qiita.com/miii_/items/1f198651ef3943ead814) (Qiita、ビルド時と実行時の環境変数の差で静的/動的判定が食い違った事例。Next.js 16.4.6 / @opennextjs/cloudflare 1.20.17) ※2026-11-22 fetch

**バージョン**: Next.js 15+（Cache Components が無効のとき）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. キャッシュの方式は、共有する範囲と残したい期間で選ぶ

| 方式 | 効く範囲 | 使う場面 |
|---|---|---|
| React の `cache()` | 1 回の描画 | 同じ描画の中で、ORM などの取得を重複させない |
| `'use cache'` | リクエスト間 | 共有してよいデータ。Cache Components が有効なときの標準 |
| `'use cache: remote'` | 全インスタンス | 遅い処理や、回数に制限がある API（#11） |
| `fetch` の `next.revalidate` / `force-cache` | リクエスト間 | Cache Components が無効のときの、`fetch` の取得 |
| `unstable_cache` | リクエスト間 | Cache Components が無効のときの、`fetch` 以外の取得 |
| キャッシュしない | - | 常に最新が必要なデータ |

**根拠**:
- 同じ URL とオプションの GET の `fetch` は、描画の中で自動的に 1 回にまとまる。`cache()` が要るのは、ORM や SDK の呼び出しと、`signal` を渡した `fetch`
- `fetch` の応答は、指定しなければ保存されない。保存するなら `next.revalidate` か `cache: 'force-cache'` と、無効化に使う `next.tags` を書く
- `cache()` は React の描画の中でだけ働く。Route Handler では重複を防げない
- `unstable_cache` は Next.js 16 で `'use cache'` に置き換えられたが、今も動く。急いで移行しなくてよい
- `'use cache'` の値がデプロイの後も使えるのは、Turbopack の本番ビルドで、永続する保存先があるときだけ（#10）。webpack のビルドで残したいデータには `unstable_cache` を使う

**コード例**:
```ts
import { cache } from 'react';
import { cacheLife, cacheTag, unstable_cache } from 'next/cache';

// 1 回の描画の中で 1 度だけ問い合わせる
export const getCurrentTeam = cache(async (id: string) => db.team.findUnique({ where: { id } }));

// Cache Components が有効
export async function getCategories() {
  'use cache';
  cacheLife('hours');
  cacheTag('categories');
  return db.category.findMany();
}

// Cache Components が無効: fetch の場合
export async function getProducts() {
  const res = await fetch('https://api.example.com/products', {
    next: { revalidate: 60, tags: ['products'] },
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return productsSchema.parse(await res.json());
}

// Cache Components が無効: fetch 以外の場合
export const getCategoriesLegacy = unstable_cache(
  async () => db.category.findMany(),
  ['categories'],
  { tags: ['categories'], revalidate: 3600 },
);
```

**アンチパターン**:
- 認可の結果や個人のデータを、共有のキャッシュに入れる（#6）
- 同じ関数を `'use cache'` と `unstable_cache` の両方で包む（#9）

**出典**:
- [unstable_cache](https://nextjs.org/docs/app/api-reference/functions/unstable_cache) (Next.js公式、後継と、使い続ける条件) ※2026-12-29 確認
- [fetch](https://nextjs.org/docs/app/api-reference/functions/fetch) (Next.js公式、`next.revalidate` / `next.tags` と、重複をまとめる条件) ※2026-12-31 確認
- [use cache: remote](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote) (Next.js公式、デプロイをまたぐ条件) ※2026-12-29 確認
- [cache](https://react.dev/reference/react/cache) (React公式、描画の外では働かない) ※2026-12-29 確認

**バージョン**: Next.js 16+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 5. `'use cache'` はページ全体ではなく、データを取得する関数に付ける

寿命とタグは、データごとに違う。取得関数に `cacheLife` と `cacheTag` を添えて付けると、別々に無効化できる。`next.config.ts` の `cacheComponents: true` が前提。

**根拠**:
- layout に付けると、その中のナビゲーションとバナーが 1 つのエントリになり、別々に無効化できない。`children` はキャッシュされないので、配下のページにも効かない
- 引数と、関数の外から使っている変数がキーになる。ユーザー ID より、言語や通貨のように種類の少ない値を渡すほうが再利用される。ただし、権限で結果が変わるデータはまとめない
- 呼び出した先のヘルパーが `cookies()` や `headers()` を読んでもエラーになる。動的なルートでは `next build` を通り、実行時に失敗する
- `revalidate` が 0、`expire` が 5 分未満、`stale` が 30 秒未満のいずれかなら、プリレンダリングされない。`<Suspense>` で囲む
- ファイルの先頭に `'use cache'` を書くと、export した関数を Client Component から import して呼べる。DAL では関数の中に書き、`server-only` を付ける

**コード例**:
```ts
// app/_lib/dal/post.ts
import 'server-only';
import { cacheLife, cacheTag } from 'next/cache';
import { tags } from '@/lib/cache-tags';

// Good: 公開データの取得関数に、寿命とタグを付ける
export async function getPublicPost(id: string) {
  'use cache';
  cacheLife('hours');
  cacheTag(tags.posts, tags.post(id));
  const post = await db.post.findUnique({ where: { id, published: true } });
  return post && toPostDTO(post);
}
```

```tsx
// Bad: layout 全体に付け、中のデータを 1 つの寿命にまとめる
export default async function Layout({ children }: { children: React.ReactNode }) {
  'use cache';
  const [nav, banner] = await Promise.all([getNavigation(), getCampaignBanner()]);
  return <Shell nav={nav} banner={banner}>{children}</Shell>;
}
```

既存のアプリで有効にする手順は `routing.md` #5 を参照。

**出典**:
- [use cache](https://nextjs.org/docs/app/api-reference/directives/use-cache) (Next.js公式、キー、実行時 API の制限、ファイル先頭に書いたときの公開範囲) ※2026-12-29 確認
- [cacheLife](https://nextjs.org/docs/app/api-reference/functions/cacheLife) (Next.js公式、プリレンダリングから外れる条件) ※2026-12-29 確認
- [Next.jsの考え方 / 3.4 "use cache" ディレクティブ](https://zenn.dev/akfm/books/nextjs-basic-principle)

**バージョン**: Next.js 16+（`cacheComponents: true`）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 6. ユーザー固有のデータは、セッションを検証した関数から ID だけを渡してキャッシュする

まず、キャッシュせずに `<Suspense>` の中で取得することを考える。キャッシュするなら、`'use cache'` の外でセッションを検証し、検証済みの `userId` を引数で渡す。

**根拠**:
- キャッシュする関数を export すると、別の `userId` を渡して他人のデータを取れてしまう。export するのは、セッションを検証する入口の関数だけにする
- 引数とタグは、ハッシュ化されずに保存される。トークン、セッション Cookie、メールアドレスは渡さない
- Cache Components では、`<Suspense>` の外で `cookies()` を読むとビルドが失敗する
- `'use cache: private'` は、本番ではリクエストをまたいでサーバーに残らず、ブラウザのメモリに残る。サーバーに保存できない要件があるときや、Cookie の読み取りを関数の外に出せないときに使う
- ブラウザに残った値は、再読み込みで消える。共有端末を考えるなら、ログアウト後に `window.location.href` で移動する

**コード例**:
```ts
// app/_lib/dal/note.ts
import 'server-only';
import { cacheLife, cacheTag } from 'next/cache';
import { redirect } from 'next/navigation';
import { verifySession } from './auth';

// Good: 入口でセッションを検証する
export async function getMyNotes() {
  const session = await verifySession();
  if (!session) redirect('/login');
  return getNotesByUserId(session.userId);
}

// export しない
async function getNotesByUserId(userId: string) {
  'use cache';
  cacheLife('minutes');
  cacheTag(`notes:${userId}`);
  return (await db.note.findMany({ where: { userId } })).map(toNoteDTO);
}

// Bad: 誰の ID でも渡せるうえ、セッションの値がキーとして保存される
// export async function getNotes(userId: string, sessionToken: string) { 'use cache'; ... }
```

```tsx
// app/notes/page.tsx
export default function Page() {
  return (
    <Suspense fallback={<NotesSkeleton />}>
      <Notes />
    </Suspense>
  );
}

async function Notes() {
  const notes = await getMyNotes();
  return <NoteList notes={notes} />;
}
```

**出典**:
- [Authentication with Cache Components](https://nextjs.org/docs/app/guides/authentication-with-cache-components) (Next.js公式、入口の関数、平文で保存されるキーとタグ) ※2026-12-29 確認
- [use cache: private](https://nextjs.org/docs/app/api-reference/directives/use-cache-private) (Next.js公式、保存される場所) ※2026-12-29 確認
- [`use cache: private` のキャッシュはブラウザに残ることもある](https://zenn.dev/chot/articles/362b7a2420ef1a) (Zenn、stale 時間中のブラウザ保持とログアウト時のフルリロード) ※2026-10-02に実際にfetch成功

**バージョン**: Next.js 16+（`cacheComponents: true`）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 7. ページ数が多いサイトは、よく見られるページだけをビルド時に生成する

全件を生成すると、見られないページのためにビルド時間とメモリを使う。残りは最初のアクセスで生成して保存する。

| 構成 | `generateStaticParams` が返すもの | 残りのページ |
|---|---|---|
| Cache Components が有効 | 1 件以上 | リクエスト時に生成する |
| Cache Components が無効 | 空配列か、人気のページ | リクエスト時に生成し、`revalidate` の間使う |
| `output: 'export'` | 全件 | 生成できない |

**根拠**:
- Cache Components が有効なときに空配列を返すと、ビルドが失敗する
- Cache Components が無効なときに `generateStaticParams` を省くと、エラーも警告もないまま毎回の動的レンダリングになる。何も生成しないときも空配列を返す
- `searchParams` を読むだけでもページは動的になる。`cache-control` ヘッダーで、保存されていることを確かめる

**コード例**:
```tsx
// app/products/[slug]/page.tsx（Cache Components が有効）
export async function generateStaticParams() {
  const slugs = await getPopularSlugs(100); // Good: 上位だけを生成する
  return slugs.map((slug) => ({ slug }));
}

// Bad: 数十万件をすべてビルド時に生成する
// return (await getAllSlugs()).map((slug) => ({ slug }));
```

**出典**:
- [generateStaticParams](https://nextjs.org/docs/app/api-reference/functions/generate-static-params) (Next.js公式、空配列の扱い) ※2026-12-29 確認
- [24万ページのNext.jsを、RAM 4GBのVPS 1台で動かす](https://zenn.dev/shiorisuimoku/articles/nextjs-240k-pages-on-4gb-vps) (Zenn、`generateStaticParams`/`experimental.cpus`/`cacheMaxMemorySize` の実測検証) ※2026-08-02に実際にfetch成功
- [revalidate を書いてもISRされていなかった](https://zenn.dev/figurehub/articles/nextjs-isr-never-worked) (Zenn figurehub、`generateStaticParams` 省略時の黙った動的化フォールバックと `curl` でのキャッシュ検証手順) ※2026-08-23 fetch

**バージョン**: Next.js 15+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 8. 静的であるべきルートには `ensureStatic` を宣言し、動的な処理の混入をビルドで止める

`<Suspense>` で囲んだ動的な処理は、ビルドが通ったままサーバーの負荷を増やす。料金ページやブログなど、静的であることが前提のルートに宣言する。

| 値 | 静的であることを求める範囲 | 前提 |
|---|---|---|
| `'navigation'` | ページ全体 | Cache Components |
| `'prefetch'` | 共通のシェルと、リンクごとの先読み | Partial Prefetching も必要 |
| `'shell'` | 共通のシェル | Partial Prefetching も必要 |

**根拠**:
- `'navigation'` は、`cookies()` やキャッシュしていない取得が混ざると、開発時とビルド時にエラーになる。`'shell'` と `'prefetch'` は、ビルド時の検査を増やさない
- layout に宣言すると、配下のすべてのルートに効く。動的なページを含む layout には置かない
- `'navigation'` にした動的ルートでは、`generateStaticParams` が 1 件以上返す必要がある

**コード例**:
```tsx
// app/(marketing)/layout.tsx — Good: 静的であるべき範囲の layout に置く
export const ensureStatic = 'navigation';

export default function MarketingLayout({ children }: { children: React.ReactNode }) {
  return <main>{children}</main>;
}

// Bad: ルートの layout に置き、ダッシュボードのビルドまで失敗させる
```

**出典**:
- [ensureStatic](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/ensureStatic) (Next.js公式、値ごとの範囲と検査) ※2026-12-29 確認
- [Keeping pages static](https://nextjs.org/docs/app/guides/keeping-pages-static) (Next.js公式、使い分けの例) ※2026-12-29 確認

**バージョン**: Next.js 16.4+（`cacheComponents: true`）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 9. テナントやユーザーを分けるキャッシュでは、識別子を文字列の引数で渡し、方式を混ぜない

2026 年 11 月の修正では、キャッシュの境界を越えて他のテナントやユーザーのデータが返る不具合が 3 件直された。版の更新は `security/dependency-security.md` #7 に従い、設計では次の形を避ける。

**根拠**:
- 影響したのは、同じ `'use cache'` 関数を直接と `unstable_cache` の中の両方から呼ぶ、入れ子の `'use cache'` の内側だけがルートパラメーターを読む、バイナリの引数でユーザーを区別する、という構成
- 識別子が関数の引数に見えていれば、キーに入ることをレビューで確かめられる
- 更新しても、保存済みの誤ったエントリは消えない。`revalidateTag(tag, { expire: 0 })` か `updateTag(tag)` で失効させる。`'max'` は、作り直すまで誤った値を返す

**コード例**:
```ts
// Good: テナントを文字列の引数で渡す（export せず、所属を確かめた関数から呼ぶ）
async function getTenantPosts(tenantId: string) {
  'use cache';
  cacheTag(`tenant:${tenantId}:posts`);
  return db.post.findMany({ where: { tenantId } });
}

// Bad: 同じ関数を unstable_cache でも包む
// const legacy = unstable_cache(async () => getTenantPosts(await currentTenant()), ['posts']);
```

**出典**:
- [November 2026 Security Release](https://nextjs.org/blog/november-2026-security-release) (Next.js 公式ブログ、2026-11-03公開。修正版 v16.4.5 / v15.5.29) ※2026-11-03に実際にfetch成功
- [revalidateTag](https://nextjs.org/docs/app/api-reference/functions/revalidateTag) (Next.js公式、`{ expire: 0 }` は古い値を返さない) ※2026-12-29 確認

**バージョン**: Next.js 16+（`cacheComponents: true`）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 10. デプロイをまたいで使いたいキャッシュ関数では、環境変数を名前で直接読む

Next.js 16.5 の Turbopack の本番ビルドは、関数のコードと、読んでいる環境変数からキーを作る。どちらも変わらなければ、前のデプロイの値を使える。`process.env[name]` のような読み方をすると、解析できずにデプロイごとのキーに戻る。

**根拠**:
- 再利用には、キーが一致することと、値が残っていることの両方が要る。既定の保存先はメモリなので、デプロイで消える。永続する `cacheHandlers` を設定するか、ホスティング側が用意している必要がある
- import している先のモジュールで動的に読んでいても、解析できない扱いになる
- webpack のビルドと開発環境では、キーに常にビルド ID が入る

**コード例**:
```ts
// Good: 名前で読む
export async function getCatalog() {
  'use cache: remote';
  const res = await fetch(`${process.env.CATALOG_URL}/products`);
  return res.json();
}

// Bad: どの変数を読むか、ビルド時に決まらない
export async function getCatalogDynamic(key: string) {
  'use cache: remote';
  const res = await fetch(`${process.env[key]}/products`);
  return res.json();
}
```

**出典**:
- [Next.js 16.5](https://nextjs.org/blog/next-16-5) (Next.js 公式ブログ、`'use cache: remote'` のデプロイ間キャッシュ再利用とキーの作り方) ※2026-12-02 fetch
- [use cache: remote — Persistence across deploys](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote) (Next.js公式、再利用できる条件と、できない読み方) ※2026-12-29 確認

**バージョン**: Next.js 16.5+（Turbopack）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 11. キャッシュが効いているかは、CDN の HIT ではなく関数の実行回数で確かめる

`x-vercel-cache: HIT` は、ページのシェルが返ったことしか示さない。`<Suspense>` の中でリクエスト時に動く `'use cache'` は、毎回実行されていることがある。デプロイ先で実行回数を数え、必要な関数だけを `'use cache: remote'` にする。

**根拠**:
- 既定の保存先はプロセスのメモリ。サーバーレスではリクエストごとに別のインスタンスになりうるので、ほとんど再利用されない
- `'use cache: remote'` と書いても、`cacheHandlers` の設定もホスティング側の用意もなければ、メモリに保存される
- リモートの読み取りには通信の時間と費用がかかる。公式は、50ms 未満で終わる処理、キーがほぼ毎回変わる処理、すぐ古くなるデータには向かないとしている

**コード例**:
```ts
// Good: 遅く、通貨の種類だけキーが繰り返す処理を remote にする
async function getExchangeRates(currency: string) {
  'use cache: remote';
  cacheLife('hours');
  console.log('getExchangeRates', currency); // デプロイ後、同じ引数で何度出るかを数える
  return fetchRates(currency);
}

// Bad: キーがほぼ毎回変わる検索を remote にする（読み取りの往復だけが増える）
// async function search(query: string) { 'use cache: remote'; ... }
```

**アンチパターン**:
- 手元の `next start` で 2 回目が速いことを、サーバーレスでも効く根拠にする

**出典**:
- [use cache: remote](https://nextjs.org/docs/app/api-reference/directives/use-cache-remote) (Next.js公式、向く処理と向かない処理) ※2026-12-29 確認
- [cacheHandlers](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheHandlers) (Next.js公式、保存先の設定) ※2026-12-29 確認
- [Does your Next.js app really 'use cache'?](https://blog.sentry.io/nextjs-use-cache/) (Sentry Blog、Vercel 上の実測・ログ行 / `cache.get` スパンでの確認方法) ※2026-12-10 fetch

**バージョン**: Next.js 16+（`cacheComponents: true`）
**確信度**: 高
**最終更新**: 2026-12-29

---
