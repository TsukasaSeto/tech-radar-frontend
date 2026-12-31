# Next.js ルーティングのベストプラクティス

> layout に認可を置かない理由と各層の分担は [`architecture/data-access-layer.md`](../architecture/data-access-layer.md) #2、Route Groups は [`architecture/directory-structure.md`](../architecture/directory-structure.md) #2 を参照。

## ルール

### 1. ページの props は `PageProps` で型を付け、`params` と `searchParams` は `await` して読む

`params` と `searchParams` は Promise。自作の型で `{ params: { slug: string } }` と書くと、`await` を忘れても型チェックもビルドも通り、値が `undefined` のページが出る。Next.js が生成する `PageProps<'/blog/[slug]'>` を使う。

**根拠**:
- `PageProps` はグローバルな型なので、import は要らない。`next dev`・`next build`・`next typegen` が生成する。CI で型チェックだけを行うなら、先に `next typegen` を実行する
- 生成していないパスは、リクエスト時に描画される。存在しないデータは `notFound()` で止める
- 生成したパス以外を 404 にする `dynamicParams = false` は、Cache Components が無効のときだけ使える

**コード例**:
```tsx
// app/blog/[slug]/page.tsx（Cache Components が無効のとき。有効なら await を <Suspense> の内側に置く）
import { notFound } from 'next/navigation';

// Good
export default async function BlogPost({ params }: PageProps<'/blog/[slug]'>) {
  const { slug } = await params;
  const post = await getPublicPost(slug);
  if (!post) notFound();
  return <article>{post.title}</article>;
}

// Bad: await を忘れても、型エラーにならない
// export default function BlogPost({ params }: { params: { slug: string } }) {
//   return <h1>{params.slug}</h1>;
// }
```

ビルド時に生成する件数の決め方は `caching.md` #7 を参照。

**出典**:
- [page.js](https://nextjs.org/docs/app/api-reference/file-conventions/page) (Next.js公式、`PageProps` と Promise の props) ※2026-12-29 確認
- [Migrating to Cache Components](https://nextjs.org/docs/app/guides/migrating-to-cache-components) (Next.js公式、`dynamicParams` は使えない) ※2026-12-29 確認
- [Next.js 16 で params を await し忘れると、警告もエラーも出ず空で表示される](https://qiita.com/kai_kou/items/e3a6091f09dccddb0527) (Qiita kai_kou、16.3.1 で自作型は HTTP 200 の空ページ、`PageProps` は TS2339 でビルド失敗の実測) ※2026-11-17に実際にfetch成功

**バージョン**: Next.js 15.5+（`PageProps`。Promise の props は 15+）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. URL を持つモーダルは Parallel Routes と Intercepting Routes で作り、開く・直接開く・閉じるの 3 通りを確かめる

一覧から開いたときはモーダル、URL を直接開いたときは詳細ページを表示できる。共有や再読み込みが要らないモーダルなら、普通の state で足りる。

| 記法 | 一致する位置 |
|---|---|
| `(.)` | 同じ階層のセグメント |
| `(..)` | 1 つ上の階層のセグメント |
| `(...)` | `app` の直下 |

**根拠**:
- 階層はフォルダの深さではなく、URL のセグメントで数える。`@modal` のようなスロットは数えない
- 再読み込みすると、URL に一致しないスロットは `default.tsx` を表示する。一致しないことがありうる名前付きスロットに無いと、ビルドが失敗する
- `children` に `default.tsx` が無い場合は、ビルドは通り、復元できないときに 404 になる
- リンクで別の画面へ移っても、一致しなくなったスロットの中身は残る。`default.tsx` では閉じない。`router.back()` で閉じるか、`null` を返すページをスロットに置く

**コード例**:
```
app/
├── layout.tsx                  # children と modal を並べて表示する
├── default.tsx
├── page.tsx
├── @modal/
│   ├── default.tsx             # 再読み込みのとき: null を返す
│   ├── page.tsx                # / へ移ったとき: null を返す
│   ├── [...catchAll]/page.tsx  # ほかの画面へ移ったとき: null を返す
│   └── (.)photos/[id]/page.tsx # 一覧から開いたとき: モーダル
└── photos/[id]/page.tsx        # 直接開いたとき: 詳細ページ
```

```tsx
// app/layout.tsx
export default function RootLayout({ children, modal }: LayoutProps<'/'>) {
  return (
    <html lang="ja">
      <body>
        {children}
        {modal}
      </body>
    </html>
  );
}
```

**出典**:
- [Parallel Routes](https://nextjs.org/docs/app/api-reference/file-conventions/parallel-routes) (Next.js公式、`default.js` が要る条件と、モーダルの閉じ方) ※2026-12-29 確認
- [Intercepting Routes](https://nextjs.org/docs/app/api-reference/file-conventions/intercepting-routes) (Next.js公式、階層の数え方) ※2026-12-29 確認

**バージョン**: Next.js 16+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. メタデータは Server Component の `page.tsx` で返し、`sitemap.ts` には検索に載せたい正規の URL と実際の更新日だけを書く

値が決まっているなら `metadata`、データから作るなら `generateMetadata` を export する。どちらも `'use client'` のファイルには書けないので、操作が必要な部分は別のファイルに分ける。

**根拠**:
- `lastModified: new Date()` と書くと、内容が変わっていないのに更新日が毎回変わる。検索エンジンが当てにできない値になる
- `generateSitemaps` で分割したとき、受け取る `id` は `Promise<string>`。`await` して数値に変換しないと、範囲の計算が `NaN` になる
- 分割した sitemap の一覧は自動では作られない。`robots.ts` の `sitemap` に並べる
- `charset` と、標準の `viewport` は自動で出力される。`viewport` を変えるときは、`metadata` ではなく `viewport` を export する
- `openGraph` は、ページで返すとレイアウトの値が丸ごと置き換わる。共通の画像などは変数にして、両方で展開する
- ページと `generateMetadata` で同じデータを取るなら、取得関数を `cache()` で包むと 1 回で済む
- OGP 画像を `opengraph-image.tsx` で作ると、リクエスト時の API やキャッシュしないデータを使わない限り、ビルド時に作られる。種類が決まっている画像を、リクエストのたびに作らない。小さなサーバーではメモリも足りなくなる

**コード例**:
```tsx
// app/blog/[slug]/page.tsx
export async function generateMetadata({ params }: PageProps<'/blog/[slug]'>): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPublicPost(slug);
  if (!post) return {};
  return {
    title: post.title,
    alternates: { canonical: `https://example.com/blog/${slug}` },
    openGraph: { ...sharedOpenGraph, title: post.title }, // Bad: { title: post.title } だけだと、共通の画像が消える
  };
}
```

```ts
// app/blog/sitemap.ts
import type { MetadataRoute } from 'next';

const SIZE = 50_000;

export async function generateSitemaps() {
  const count = await countPublicPosts();
  return Array.from({ length: Math.ceil(count / SIZE) }, (_, id) => ({ id }));
}

export default async function sitemap(props: { id: Promise<string> }): Promise<MetadataRoute.Sitemap> {
  const id = Number(await props.id);
  const posts = await listPublicPosts({ offset: id * SIZE, limit: SIZE });
  return posts.map((post) => ({
    url: `https://example.com/blog/${post.slug}`,
    lastModified: post.updatedAt, // Bad: new Date()
  }));
}
```

**出典**:
- [generateMetadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata) (Next.js公式、Server Component だけで使えること、`openGraph` の置き換え、自動で出力されるタグ) ※2026-12-29 確認
- [generateSitemaps](https://nextjs.org/docs/app/api-reference/functions/generate-sitemaps) (Next.js公式、`id` は `Promise<string>`) ※2026-12-29 確認
- [Next.js 16 sitemap.ts and robots.ts: NaN URLs, a lastmod that changes every request](https://dev.to/nandot12/nextjs-16-sitemapts-and-robotsts-nan-urls-a-lastmod-that-changes-every-request-and-4-more-5c2j) (dev.to nandot12、Next.js 16.4.6 での `id` の NaN・`lastModified: new Date()`・index 非生成の実測) ※2026-12-01 fetch
- [opengraph-image and twitter-image](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/opengraph-image) (Next.js 公式、生成される時期) ※2026-12-31 確認

**バージョン**: Next.js 16+（`id` が Promise になったのは 16.0）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 4. ストリーミングを始めるとステータスは 200 で決まる。404 や 307 が必要な判定は、その前に済ませる

画面に「見つかりません」と出ていても、HTTP では 200 のことがある。監視、外部のクライアント、テストがステータスを見ているなら、判定する場所に気をつける。

| 構成 | ページの中の `notFound()` |
|---|---|
| Cache Components が無効で、フォールバックを出す前に判定 | 404 |
| Cache Components が無効で、`loading.tsx` か `<Suspense>` の中で判定 | 200 |
| Cache Components が有効で、プリレンダリング中に判定 | 404 |
| Cache Components が有効で、リクエスト時に判定 | 200（`instant = false` でも同じ） |

**根拠**:
- 最初の表示を送った時点で、ステータスとヘッダーも送られる。後から変えられない
- `redirect()` も同じで、307 ではなく、200 の HTML に入った `<meta>` タグで移動する。`forbidden()` と `unauthorized()` も同じ制約を受ける
- 親のディレクトリの `loading.tsx` も効く。下の階層の `layout.tsx` も包まれる。一覧にだけ読み込み中を出すなら、一覧と `loading.tsx` を route group に入れる（Cache Components が無効のとき）
- 途中で 404 になったページには `noindex` が付くので、検索結果には載らない

**コード例**:
```tsx
// Cache Components が無効のとき
export default async function BlogPost({ params }: PageProps<'/blog/[slug]'>) {
  const { slug } = await params;
  const post = await getPublicPost(slug);
  if (!post) notFound(); // Good: 何も送る前なので 404。同じ階層と親に loading.tsx を置かない

  return (
    <article>
      <h1>{post.title}</h1>
      <Suspense fallback={<CommentsSkeleton />}>
        <Comments postId={post.id} />
      </Suspense>
    </article>
  );
}

// Bad: <Suspense> の中のコンポーネントで判定する（200 で始まった後）
```

Cache Components が有効で 404 を返す必要があるなら、Proxy で slug の有無だけを軽く確かめるか、Route Handler で返す。

```text
Good: 一覧だけを包む。URL は /items のまま
app/items/(list)/loading.tsx
app/items/(list)/page.tsx
app/items/[id]/page.tsx     ← notFound() が 404 になる

Bad: 詳細も包まれる
app/items/loading.tsx
app/items/page.tsx
app/items/[id]/page.tsx     ← notFound() を呼んでも 200
```

**アンチパターン**:
- 認可のテストで、ステータスが 307 かどうかだけを見る。200 のときも、保護する内容が HTML に含まれないことを確かめる

**出典**:
- [loading.js — Status codes](https://nextjs.org/docs/app/api-reference/file-conventions/loading) (Next.js公式、構成ごとのステータス) ※2026-12-29 確認
- [redirect](https://nextjs.org/docs/app/api-reference/functions/redirect) (Next.js公式、ストリーミング中は meta タグで移動する) ※2026-12-29 確認
- [loading.tsx を足したら権限チェックのテストが落ちた — Next.js App Router のストリーミングと redirect の落とし穴](https://qiita.com/freefreefree1222/items/6d92e08c4ff979b06a22) (Qiita、`loading.tsx` 追加で認可テストが 307 → 200 + meta refresh に変わった事例と、307 / 200 + meta の両対応テスト。1 記事の報告) ※2026-11-09 fetch
- [loading.js](https://nextjs.org/docs/app/api-reference/file-conventions/loading) (Next.js 公式、包まれる範囲とステータス) ※2026-12-31 確認

**バージョン**: Next.js 16+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 5. Cache Components はルートごとに段階的に有効にし、すぐ見えるべき部分を `instant()` のテストで固定する

`cacheComponents` と `partialPrefetching` を有効にすると、クリックした直後に共通のシェルを表示できる。対応が終わっていないルートは `instant = false` で検証から外し、1 つずつ直していく。

**根拠**:
- 有効にすると、`dynamic`・`revalidate`・`fetchCache` の export と、`<Suspense>` の外の実行時データがエラーになる
- `instant = false` は検証を外すだけで、ルートを動的にはしない。layout に付けても、配下のページどうしの遷移は検証される
- `new Date()` や `Math.random()` によるビルドエラーは、`instant = false` では消えない。先に直す
- `instant()` は、サーバーから後で届く内容を止めた状態で画面を確かめる、実験的なヘルパー。遷移先の URL を待ってから調べないと、遷移前の画面の要素で通ってしまう
- 共通のシェルには、URL によって変わる内容は入らない。商品名などは、先読みの設定（#7）によって見えないことがある

**コード例**:
```ts
// next.config.ts
const nextConfig: NextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
  experimental: {
    // 本番ビルドで instant() を使うテスト用サーバーだけで有効にする
    exposeTestingApiInProductionBuild: process.env.EXPOSE_TESTING_API === '1',
  },
};
```

```bash
# 全ルートに instant = false を付けてから、1 つずつ外す
npx @next/codemod@canary cache-components-instant-false ./app
```

```ts
// e2e/navigation.spec.ts
import { instant } from '@next/playwright';
import { expect, test } from '@playwright/test';

test('チャット画面の枠がすぐに見える', async ({ page }) => {
  await page.goto('/');
  await instant(page, async () => {
    await page.getByRole('link', { name: 'チャット' }).click();
    await page.waitForURL((url) => url.pathname === '/chats'); // Good: 遷移してから調べる
    await expect(page.getByRole('heading', { name: 'チャット' })).toBeVisible();
  });
  await expect(page.getByRole('list', { name: '会話' })).toBeVisible(); // 後から届く内容
});
```

**出典**:
- [Migrating to Cache Components](https://nextjs.org/docs/app/guides/migrating-to-cache-components) (Next.js公式、段階的な移行と codemod) ※2026-12-29 確認
- [instant](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/instant) (Next.js公式、`false` の効く範囲) ※2026-12-29 確認
- [Playwright](https://nextjs.org/docs/app/guides/testing/playwright) (Next.js公式、`instant()` の使い方と注意) ※2026-12-29 確認
- [Next.js 16.4](https://nextjs.org/blog/next-16-4) (Next.js 公式ブログ、新規アプリは Cache Components が既定で有効。Cache Components を使うときは `partialPrefetching` も併せて有効にする) ※2026-10-25 確認

**バージョン**: Next.js 16.4+、@next/playwright（実験的）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 6. `scroll-behavior: smooth` を使うなら、`<html>` に `data-scroll-behavior="smooth"` も付ける

Next.js 16 は、画面遷移のときにスムーススクロールを自動では止めない。この属性を付けると、遷移の間だけ止める。

**根拠**:
- 付けないと、遷移のたびにページの先頭まで滑らかに動き、遅く感じる。開発時には警告が出る
- 属性はスムーススクロールを有効にするものではない。有効にするのは CSS の `scroll-behavior`
- `<Link scroll={false}>` はリンクごとに先頭への移動をやめる指定で、代わりにはならない
- 動きを減らす設定（`prefers-reduced-motion`）への対応は、CSS 側で行う

**コード例**:
```tsx
// app/layout.tsx
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ja" data-scroll-behavior="smooth">
      <body>{children}</body>
    </html>
  );
}
```

```css
@media (prefers-reduced-motion: no-preference) {
  html {
    scroll-behavior: smooth;
  }
}
```

**出典**:
- [Missing data-scroll-behavior Attribute for Smooth Scroll](https://nextjs.org/docs/messages/missing-data-scroll-behavior) (Next.js公式) ※2026-12-29 確認
- [Next.js 16のscroll-behavior警告をdata-scroll-behaviorで整理する](https://zenn.dev/nadarakainc/articles/0b3681191ac051) ※2026-08-28に実際にfetch成功

**バージョン**: Next.js 16+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 7. リンクの先読みは既定の `'auto'` から始め、開かれそうなリンクだけ段階を上げる

`partialPrefetching` を有効にすると、既定のリンクは、ルートごとに共通のシェルだけを先読みする。全リンクを `prefetch={true}` にすると、開かれないページの分までサーバーが処理する。

| やりたいこと | 書き方 |
|---|---|
| 通常のリンク | 指定しない（`'auto'`） |
| そのリンクの内容まで先に取る | `<Link prefetch={true}>` |
| 押される見込みが高い 1 本だけ、全部を先に取る | `<Link prefetch="navigation">`（16.5+） |
| 重い処理をシェルから外す | `await prefetch()` |
| 重い処理を、クリックするまで動かさない | `await navigation()` |

**根拠**:
- `prefetch={true}` にしたリンクは、画面に入るたびに 1 本ずつサーバーの処理を起こしうる。大きな一覧では、ポインターを乗せるかフォーカスしたときに切り替える
- `await navigation()` より下の処理は、実行時の先読みに含まれない。`<Suspense>` で囲み、待つ間の表示を用意する
- 効果は、先読みのリクエスト数、サーバーの処理時間、遷移の速さを並べて見る

**コード例**:
```tsx
'use client';
import Link from 'next/link';
import { useState } from 'react';

// Good: 開く気配があったカードだけ、内容まで先読みする
export function TemplateCard({ href, title }: { href: string; title: string }) {
  const [intent, setIntent] = useState(false);
  const onIntent = () => setIntent(true);
  return (
    <Link href={href} prefetch={intent ? true : 'auto'} onMouseEnter={onIntent} onFocus={onIntent} onTouchStart={onIntent}>
      {title}
    </Link>
  );
}

// Bad: 一覧の全カードに prefetch={true} を付ける
```

```tsx
import { navigation } from 'next/cache';

// Good: 返信の一覧は、開いてから取得する（親で <Suspense> に入れる）
async function Replies({ id }: { id: string }) {
  await navigation();
  const replies = await getReplies(id);
  return <ReplyList replies={replies} />;
}
```

**出典**:
- [Optimizing prefetching](https://nextjs.org/docs/app/guides/optimizing-prefetching) (Next.js公式、段階と使い分け) ※2026-12-29 確認
- [navigation](https://nextjs.org/docs/app/api-reference/functions/navigation) (Next.js公式、先読みから外れる範囲) ※2026-12-29 確認
- [Next.js 16.5](https://nextjs.org/blog/next-16-5) (Next.js 公式ブログ、リンク単位の `prefetch="navigation"`) ※2026-12-02 fetch
- [Improving navigation experience in v0 with Next.js 16.4](https://nextjs.org/blog/improving-navigation-experience-in-v0-with-nextjs-16-4) ※2026-10-16に実際にfetch成功

**バージョン**: Next.js 16.4+（`cacheComponents: true`、`partialPrefetching: true`）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 8. `htmlLimitedBots` は既定のまま使い、JavaScript を実行しないボットへの対応が要るときだけ変える

`generateMetadata` がデータを待つページでは、画面を先に送り、`<title>` などを後から `<body>` に足すことがある。プレビュー用のボットなど、最初の HTML しか読まない相手には、Next.js が既定の一覧で見分けて `<head>` に入れてから返す。

**根拠**:
- 指定すると、既定の一覧に追加されるのではなく、置き換わる。Twitterbot や Slackbot への対応が消える
- Googlebot は足さない。後から届くメタデータも読めることを Next.js が確認しており、足すと応答が遅くなるだけになる
- 一致したリクエストは、メタデータがそろうまで何も返さない。`/.*/` にすると、全員の表示が遅くなる

**コード例**:
```bash
# Good: 対応させたいボットの User-Agent で取り、<title> が </head> より前にあるかを見る
curl -s -A 'Twitterbot/1.0' https://example.com/posts/1 | grep -obE '</head>|<title>'
```

```ts
// Bad: 既定の一覧が消え、Googlebot だけになる
const nextConfig: NextConfig = { htmlLimitedBots: /Googlebot/i };
```

足す必要があるときは、使っている版の既定の一覧を写し、その後ろに加える。更新のたびに、写しがずれていないかを確かめる。

**出典**:
- [htmlLimitedBots](https://nextjs.org/docs/app/api-reference/config/next-config-js/htmlLimitedBots) (Next.js公式、既定の一覧を置き換えること、Googlebot を足さないこと) ※2026-12-29 確認
- [generateMetadata — Streaming metadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata) (Next.js公式、後から送る仕組み) ※2026-12-29 確認

**バージョン**: Next.js 15.2+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 9. ストリームを返す GET には `HEAD` も書き、本文は読まれた分だけ `pull()` で作る

`HEAD` を書かないと、GET の処理が使われる。`start()` の中で全件を流し込む実装だと、誰も読まない本文のために、データを作り続けてメモリを使う。

**根拠**:
- 2026 年 12 月に、この組み合わせでメモリを使い切らせる不具合が修正された（GHSA-88fg-wmqf-r2vf）。更新した後も、読まれない本文を作らない実装にしておく
- `pull()` は、内部のキューに空きがあるときだけ呼ばれる。読み手が遅ければ、生成も止まる
- 途中で切断されたら、`cancel()` で DB のカーソルや外部 API の通信を閉じる
- `HEAD` にも GET と同じ認可が要る。省くと、データの有無やヘッダーの内容が漏れる

**コード例**:
```ts
// app/api/export/route.ts
const headers = { 'Content-Type': 'application/x-ndjson', 'Cache-Control': 'private, no-store' };

export async function GET() {
  const session = await verifySession();
  if (!session) return new Response('Unauthorized', { status: 401 });

  const rows = exportRows(session.userId); // async function* で 1 行ずつ返す
  const encoder = new TextEncoder();
  const body = new ReadableStream<Uint8Array>({
    async pull(controller) {
      const { value, done } = await rows.next();
      if (done) controller.close();
      else controller.enqueue(encoder.encode(`${JSON.stringify(value)}\n`));
    },
    async cancel() {
      await rows.return(undefined);
    },
  });
  return new Response(body, { headers });
}

// Good: 認可は同じ。本文は作らない
export async function HEAD() {
  if (!(await verifySession())) return new Response(null, { status: 401 });
  return new Response(null, { headers });
}

// Bad: 読み手に関係なく、start() の中で全件を enqueue する
```

**出典**:
- [December 2026 Security Release](https://nextjs.org/blog/december-2026-security-release) (Next.js 公式ブログ、2026-12-15 公開。GHSA-88fg-wmqf-r2vf の影響条件と修正版 v16.5.2 / v15.5.31) ※2026-12-16に実際にfetch成功
- [route.js](https://nextjs.org/docs/app/api-reference/file-conventions/route) (Next.js公式、`HEAD` を定義できること) ※2026-12-29 確認
- [ReadableStream() constructor](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream/ReadableStream) (MDN、`pull` は内部キューが満杯でない間だけ呼ばれる) ※2026-12-16に実際にfetch成功

**バージョン**: Next.js 15+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 10. Webhook は、届いた本文のまま署名を検証し、配信 ID と本文を 1 回の書き込みで保存してから 2xx を返す

`request.json()` で読んで文字列に戻すと、空白や数値の表記が変わり、署名が一致しない。検証の後は、処理を始める前に、内容を失わない場所へ保存する。

**根拠**:
- 同じ配信が 2 回届くことがある。配信 ID を一意制約付きで保存し、重複なら何もせず 2xx を返す
- 「配信 ID を記録してからキューに入れる」と 2 段に分けると、間で失敗したときに、再送されても処理済みとみなされる。ID と本文を同じ行に保存し、処理は別のワーカーが行う
- 失敗したときに再送されるかは、送信元で違う。GitHub は自動では再送しないので、失敗した配信を調べて再送を要求する
- 署名の比較には、`===` ではなく `timingSafeEqual` を使う。公式の SDK に検証関数があれば、そちらを使う

**コード例**:
```ts
// app/api/webhooks/github/route.ts
import { createHmac, timingSafeEqual } from 'node:crypto';
import { saveDelivery } from '@/lib/webhooks'; // INSERT ... ON CONFLICT (delivery_id) DO NOTHING

function isValid(body: string, signature: string, secret: string) {
  const expected = Buffer.from(`sha256=${createHmac('sha256', secret).update(body).digest('hex')}`);
  const actual = Buffer.from(signature);
  return expected.length === actual.length && timingSafeEqual(expected, actual);
}

export async function POST(request: Request) {
  const secret = process.env.GITHUB_WEBHOOK_SECRET;
  if (!secret) return new Response('Not configured', { status: 500 });

  const body = await request.text(); // Good: 加工せずに検証する
  const signature = request.headers.get('x-hub-signature-256');
  if (!signature || !isValid(body, signature, secret)) {
    return new Response('Invalid signature', { status: 401 });
  }
  const deliveryId = request.headers.get('x-github-delivery');
  if (!deliveryId) return new Response('Missing delivery id', { status: 400 });

  await saveDelivery({ deliveryId, body }); // 失敗すれば 500 になり、記録も残らない
  return new Response(null, { status: 202 });
}

// Bad: 読み直した文字列は、署名された本文と一致しない
// isValid(JSON.stringify(await request.json()), signature, secret);
```

**アンチパターン**:
- 不一致を調べるために、シークレットや署名をログに出す
- 「SELECT で無ければ INSERT」で重複を調べる（同時に届くと両方通る）

**出典**:
- [Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries) (GitHub 公式 docs、`X-Hub-Signature-256` の検証・定数時間の比較・検証前に本文を変えない) ※2026-12-23に実際にfetch成功
- [Best practices for using webhooks](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks) (GitHub 公式 docs、`X-GitHub-Delivery` によるリプレイ対策と再配信時の値) ※2026-12-25に実際にfetch成功
- [Handling failed webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries) (GitHub公式、自動では再送しない) ※2026-12-29 確認

**バージョン**: Next.js 15+（Route Handlers。署名の形式は送信元ごとに違う）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 11. シークレットで守る Route Handler は、環境変数が無ければ拒否する

`Bearer ${process.env.CRON_SECRET}` と比べるだけだと、環境変数が無い環境では `Bearer undefined` を送れば通る。先に、シークレットがあることを確かめる。

**根拠**:
- 環境変数の設定漏れは、新しいプレビュー環境などで起きやすい。ヘッダーなしで試すと 401 になるので、気づけない
- 「`VERCEL` のときだけ検証する」のように環境で分けると、ほかの環境では誰でも呼べる
- 比較の前に両辺をハッシュ化すると、長さがそろい、`timingSafeEqual` で比べられる

**コード例**:
```ts
// app/api/cron/route.ts
import { createHash, timingSafeEqual } from 'node:crypto';

const digest = (value: string) => createHash('sha256').update(value).digest();

export async function GET(request: Request) {
  const secret = process.env.CRON_SECRET;
  const header = request.headers.get('authorization');
  // Good: どちらかが無ければ、比べる前に拒否する
  if (!secret || !header || !timingSafeEqual(digest(header), digest(`Bearer ${secret}`))) {
    return new Response('Unauthorized', { status: 401 });
  }
  await runJob();
  return Response.json({ ok: true });
}

// Bad: 未設定なら "Bearer undefined" で通る
// if (header !== `Bearer ${process.env.CRON_SECRET}`) { ... }
```

```ts
// app/api/cron/route.test.ts（Vitest）
import { afterEach, expect, test, vi } from 'vitest';
import { GET } from './route';

const call = (authorization?: string) =>
  GET(new Request('http://localhost/api/cron', { headers: authorization ? { authorization } : {} }));

afterEach(() => vi.unstubAllEnvs());

test.each([undefined, 'Bearer undefined'])('未設定なら拒否する: %s', async (header) => {
  vi.stubEnv('CRON_SECRET', undefined);
  expect((await call(header)).status).toBe(401);
});

test('一致したときだけ通す', async () => {
  vi.stubEnv('CRON_SECRET', 's3cret');
  expect((await call('Bearer wrong')).status).toBe(401);
  expect((await call('Bearer s3cret')).status).toBe(200);
});
```

**出典**:
- [Managing Cron Jobs](https://vercel.com/docs/cron-jobs/manage-cron-jobs) (Vercel 公式、`CRON_SECRET` の検証例) ※2026-12-24に実際にfetch成功
- [認証チェックは書いてある。それでも全員が通れる: API ルートがフェイルオープンする 6 つの形](https://qiita.com/manhnv/items/a02000618cda063b847e) (Qiita manhnv、認証なしで通る 6 つの形と未設定時のテスト。静的解析ツール AuthWarden の開発者による記事) ※2026-12-24に実際にfetch成功

**バージョン**: Next.js 15+（Route Handlers）
**確信度**: 高
**最終更新**: 2026-12-29

---
