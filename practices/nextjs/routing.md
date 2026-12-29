# Next.js ルーティングのベストプラクティス

## ルール

### 1. App Router のファイルシステムルーティングを活用する

`app/` ディレクトリのファイル構造がそのままルーティングになる。特殊ファイルを適切に配置する。

**根拠**:
- `layout.tsx` でネストしたUIを共有でき、ページ遷移時に再レンダリングされない
- `loading.tsx` と `error.tsx` で自動的に Suspense / ErrorBoundary がラップされる

**コード例**:
```
app/
├── layout.tsx          # ルートレイアウト
├── page.tsx            # /
├── loading.tsx         # Suspense fallback
├── error.tsx           # ErrorBoundary
├── dashboard/
│   ├── layout.tsx      # /dashboard/* 共通
│   └── page.tsx        # /dashboard
└── blog/
    └── [slug]/
        └── page.tsx    # /blog/:slug
```

**出典**:
- [Next.js Docs: Routing Fundamentals](https://nextjs.org/docs/app/building-your-application/routing) (Next.js公式)

**バージョン**: Next.js 13+
**確信度**: 高
**最終更新**: 2026-05-05

---

### 2. 動的ルートと generateStaticParams でSSGを活用する

`generateStaticParams` でビルド時に静的生成するパスを指定する。

**根拠**:
- `generateStaticParams` が返したパラメータごとに、ビルド時にページが生成される。返さなかったパスはリクエスト時に生成される
- `params` は Promise で渡されるので `await` して読む（v16 で同期アクセスは削除された）
- props の型は自作の `{ params: { slug: string } }` ではなく、`next dev` / `next build` / `next typegen` が生成するグローバル型 `PageProps<'/blog/[slug]'>` で付ける。Next.js 16.3.1 の検証では、自作型で `await` を忘れると型チェックもビルドも通り、本番で HTTP 200 の空ページになって警告も出ないと報告されている。`PageProps` なら `params.slug` へのアクセスが `Promise` 型のエラー（TS2339）としてビルド時に止まる
- 生成対象外のパスを 404 にしたい場合、Cache Components 無効時は `export const dynamicParams = false` を使える。Cache Components 有効時は `dynamicParams` を export するとビルドが失敗するので、データが見つからないときにページ側で `notFound()` を呼ぶ

**コード例**:
```tsx
// app/blog/[slug]/page.tsx
import { notFound } from 'next/navigation';

export async function generateStaticParams() {
  const posts = await fetchAllPosts();
  return posts.map(post => ({ slug: post.slug }));
}

// Cache Components 無効時のみ: 生成対象外のパスを 404 にする（有効時はビルドエラーになるので書かない）
export const dynamicParams = false;

// Good: PageProps はグローバル型（import 不要）。await を忘れるとビルドの型チェックで落ちる
export default async function BlogPost({ params }: PageProps<'/blog/[slug]'>) {
  const { slug } = await params;
  const post = await fetchPost(slug);
  if (!post) notFound(); // Cache Components 有効時は、生成対象外のパスもここで 404 にする
  return <article>{post.content}</article>;
}

// Bad: v14 期の自作型。await しなくても型チェックが通り、params.slug は undefined のまま描画される
// export default function BlogPost({ params }: { params: { slug: string } }) {
//   return <h1>{params.slug}</h1>;
// }
```

**出典**:
- [Next.js Docs: generateStaticParams](https://nextjs.org/docs/app/api-reference/functions/generate-static-params) (Next.js公式)
- [Next.js Docs: Migrating to Cache Components — `dynamicParams` is not supported](https://nextjs.org/docs/app/guides/migrating-to-cache-components#dynamicparams-is-not-supported) (Next.js 公式、Cache Components 有効時に `dynamicParams` を export するとビルドが失敗し、代わりに `notFound()` を使う) ※2026-10-25 確認
- [Next.js Docs: page.js — Page Props Helper](https://nextjs.org/docs/app/api-reference/file-conventions/page) (Next.js 公式、`PageProps` はグローバル型で `next dev` / `next build` / `next typegen` で生成される) ※2026-11-17 fetch
  > "PageProps is a globally available helper."
- [Next.js 16 で params を await し忘れると、警告もエラーも出ず空で表示される](https://qiita.com/kai_kou/items/e3a6091f09dccddb0527) (Qiita kai_kou、16.3.1 で自作型は HTTP 200 の空ページ、`PageProps` は TS2339 でビルド失敗の実測) ※2026-11-17に実際にfetch成功
  > "HTTP 200 で中身が空。警告なし"（セクション "結論から"）

**バージョン**: Next.js 15+（`params` は Promise。v14 以前は同期オブジェクト、v16 で同期アクセスは削除）
**確信度**: 高
**最終更新**: 2026-11-17

---

### 3. Parallel Routes と Intercepting Routes でモーダルUIを実装する

`@folder` 構文と `(.)folder` 構文を組み合わせてディープリンク可能なモーダルを実現する。

**根拠**:
- URL を直接開くとフルページ表示、クライアントナビゲーション時はモーダルとして機能する

**コード例**:
```
app/
├── layout.tsx
├── @modal/
│   ├── default.tsx
│   └── (.)photos/[id]/page.tsx
├── page.tsx
└── photos/[id]/page.tsx
```

**出典**:
- [Next.js Docs: Parallel Routes](https://nextjs.org/docs/app/building-your-application/routing/parallel-routes) (Next.js公式)
- [Next.js Docs: Intercepting Routes](https://nextjs.org/docs/app/building-your-application/routing/intercepting-routes) (Next.js公式)

**バージョン**: Next.js 13+
**確信度**: 高
**最終更新**: 2026-05-05

---

### 4. `useRouter` より `<Link>` を優先し、プログラムナビゲーションは最小限に

通常のリンクは `<Link>` を使い、フォーム送信後など真にプログラム的な制御が必要な場合のみ `useRouter` を使う。

**根拠**:
- `<Link>` はビューポートに入ったリンク先を自動的にプリフェッチする
- `<Link>` はアクセシビリティ（`<a>` タグ）を自動的に保証する

**コード例**:
```tsx
import Link from 'next/link';

function NavMenu() {
  return (
    <nav>
      <Link href="/dashboard">Dashboard</Link>
    </nav>
  );
}
```

**出典**:
- [Next.js Docs: Link Component](https://nextjs.org/docs/app/api-reference/components/link) (Next.js公式)

**バージョン**: Next.js 13+
**確信度**: 高
**最終更新**: 2026-05-05

---

### 5. Route Groups でURLに影響しないディレクトリ整理を行う

`(folderName)` 構文のRoute GroupsはURLパスに含まれないため、コードの論理的なグルーピングとレイアウト分割に活用する。

**根拠**:
- 認証済み/未認証、公開/管理画面など、URLを変えずにレイアウトを分けられる
- チームやドメインごとにルートをグルーピングでき、大規模アプリの可読性が上がる
- 複数のルートレイアウト（root layout）を定義してセクションごとに `<html>` / `<body>` を使い分けられる

**コード例**:
```
app/
├── (marketing)/          # URL: /about, /blog（マーケティングページ群）
│   ├── layout.tsx        # マーケティング専用レイアウト
│   ├── about/page.tsx    # /about
│   └── blog/page.tsx     # /blog
├── (auth)/               # URL: /login, /register（未認証ページ群）
│   ├── layout.tsx        # 認証フロー専用レイアウト
│   ├── login/page.tsx    # /login
│   └── register/page.tsx # /register
└── (dashboard)/          # URL: /dashboard（認証済みページ群）
    ├── layout.tsx        # サイドバー付きダッシュボードレイアウト
    └── dashboard/page.tsx

// Bad: グループを使わず全レイアウトをルートlayout.tsxに押し込む
// app/layout.tsx で条件分岐によりレイアウトを切り替えようとする（複雑で保守困難）
```

**出典**:
- [Next.js Docs: Route Groups](https://nextjs.org/docs/app/building-your-application/routing/route-groups) (Next.js公式 / 2024)

**バージョン**: Next.js 15+
**確信度**: 高
**最終更新**: 2026-05-06

---

### 6. Intercepting Routes のマッチング規則（`(.)` / `(..)` / `(...)`）を正しく使う

Intercepting Routes は、ルートセグメントの相対的な位置に基づいたマッチング記法を持つ。基準はファイルシステムのフォルダの深さではなくルートセグメントで、Parallel Routes の `@slot` フォルダはセグメントに数えない。モーダルや先読みプレビューなどの高度なUIパターンを正確に実装するために記法を理解する。

**根拠**:
- 記法を誤るとルートがインターセプトされず、単純なページ遷移になってしまう
- クライアントナビゲーションとURLの直接アクセスで異なる表示を提供できる（URLシェア可能なモーダル等）
- ハードリフレッシュ（フルSSR）では、クライアントナビゲーション時のスロット状態を引き継げないため、各スロットについて現在のURLに一致するルートを個別に解決し直す。`default.tsx` はこの「一致なし」時に描画するフォールバックであり、`@modal` のようなオプショナルなスロットに限らず**全てのスロットに用意する**
- v16 では、`default.js` がないスロットがあるとビルドが失敗する。v15 以前はビルドは通り、一致するルートを持たないスロットがあるとハードリフレッシュ時だけ 404 になっていた

**コード例**:
```
# マッチング規則（基準はルートセグメント。@slot フォルダは数えない）
# (.)  — 同じ階層のセグメントと一致
# (..) — 一つ上の階層のセグメントと一致
# (...) — app ルートからと一致

app/
├── feed/
│   └── page.tsx                      # /feed
├── @modal/
│   └── (.)photos/[id]/page.tsx       # /feed などからの遷移で /photos/[id] をインターセプト
│                                     # （@modal はセグメントに数えないので、app 直下の photos と同じ階層として (.) を使う）
├── photos/
│   └── [id]/page.tsx                 # URL直接アクセス時はフルページ表示
└── layout.tsx                        # @modal スロットを受け取る
```

```tsx
// app/layout.tsx — @modal スロットを受け取る
export default function RootLayout({
  children,
  modal,
}: {
  children: React.ReactNode;
  modal: React.ReactNode;
}) {
  return (
    <html>
      <body>
        {children}
        {modal}  {/* モーダルはここに描画 */}
      </body>
    </html>
  );
}

// app/@modal/default.tsx — モーダルなし時のデフォルト
export default function Default() {
  return null;
}

// Bad: 一部のスロットにだけ default.tsx を用意する
// v16 では app/@analytics/ に default.tsx がないとビルドが失敗する
// （v15 以前は、/dashboard 以外の URL へのハードリフレッシュで @analytics スロットが解決できず、ページ全体が 404 になっていた）

// Good: 全スロットに default.tsx を用意する
// app/@analytics/default.tsx
export default function DefaultAnalytics() {
  return null; // または直近の妥当な状態を返す
}
```

**出典引用**:
> "Next.js hits a wall...Lacking a defined path for that specific URL within that specific slot, the framework defaults to the safest option: throwing a 404."
> ([Fix Next.js Parallel Routes 404 on Refresh | App Router Guide](https://dev.to/nainikmehta/fix-nextjs-parallel-routes-404-on-refresh-app-router-guide-11o2), セクション本文) ※2026-09-10に実際にfetch成功

**出典**:
- [Next.js Docs: Intercepting Routes](https://nextjs.org/docs/app/api-reference/file-conventions/intercepting-routes) (Next.js公式、`(..)` はルートセグメント基準で `@slot` フォルダを数えない) ※2026-10-25 確認
  > "The `(..)` convention is based on *route segments*, not the file-system. For example, it does not consider `@slot` folders in Parallel Routes."
- [Next.js Docs: Parallel Routes](https://nextjs.org/docs/app/api-reference/file-conventions/parallel-routes) (Next.js公式 / 2024)
- [Next.js Docs: How to upgrade to version 16 — Parallel Routes `default.js` requirement](https://nextjs.org/docs/app/guides/upgrading/version-16#parallel-routes-defaultjs-requirement) (Next.js 公式、全スロットに `default.js` が必須でないとビルドが失敗する) ※2026-10-25 確認
- [Fix Next.js Parallel Routes 404 on Refresh | App Router Guide](https://dev.to/nainikmehta/fix-nextjs-parallel-routes-404-on-refresh-app-router-guide-11o2) (dev.to、ハードリフレッシュで一部スロットのみ 404 になる具体的な再現条件と `default.js` による修正例) ※2026-09-10 fetch

**バージョン**: Next.js 15+（`default.js` が全スロットで必須になりビルドが失敗するのは 16+）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 7. `generateMetadata` + `sitemap.ts` + `robots.ts` の SEO 三点セットを配置する

App Router の SEO 対策は3つのファイルで構成する。
`generateMetadata` でページごとのメタデータ（title / description / OG / canonical）を動的に生成し、
`app/sitemap.ts` で全 URL を登録し、`app/robots.ts` でクローラーアクセスを制御する。
`metadata` / `generateMetadata` は Server Component でしか export できない。`'use client'` が必要な画面は、page.tsx を Server Component のまま保ち、クライアント部分を別ファイルの Client Component に切り出す。

**根拠**:
- App Router は静的 `<head>` タグよりも `generateMetadata` が推奨（ページごとに動的に設定できる）
- `sitemap.ts` / `robots.ts` はルートに置くだけで Next.js が自動的に `/sitemap.xml` / `/robots.txt` として配信
- `metadata` と `generateMetadata` は Server Component でのみサポートされる（公式）。公式は page.tsx を Server Component のまま保ち、Client Component を別ファイルに分ける方法を示している。親の layout.tsx に metadata を置く方法もあるが、その layout 配下のすべてのページに効く
- `params` は Promise で渡されるので `await` して読む（v16 で同期アクセスは削除された）
- `generateSitemaps` で分割した sitemap 関数の `id` も v16.0.0 から `Promise<string>` になった（公式の Version History）。`Number(await props.id)` で数値に直して使う。Next.js 15 の `{ id: number }` の書き方のままだと型チェックもビルドも通り、生成された全ファイルの URL が `NaN` になったと報告されている。分割した sitemap の index ファイルは Next.js が作らないため、`robots.ts` の `sitemap` に各ファイルの URL を並べる
- Cache Components 有効時に `lastModified: new Date()` と書くと、`/sitemap.xml` がリクエストごとに描画され（ビルド出力で `ƒ`）、`<lastmod>` がリクエストのたびに変わったと報告されている。ページごとに実際の更新日を保持して返す

**コード例**:
```tsx
// app/blog/[slug]/page.tsx — 動的メタデータ
import type { Metadata } from 'next';

export async function generateMetadata({
  params,
}: {
  params: Promise<{ slug: string }>;
}): Promise<Metadata> {
  const { slug } = await params;
  const post = await fetchPost(slug);
  return {
    title: post.title,
    description: post.excerpt,
    openGraph: {
      title: post.title,
      description: post.excerpt,
      url: `https://example.com/blog/${slug}`,
    },
    alternates: { canonical: `https://example.com/blog/${slug}` },
  };
}

// app/sitemap.ts — 全URL登録
import type { MetadataRoute } from 'next';
export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await fetchAllPosts();
  return [
    { url: 'https://example.com', priority: 1.0 },
    ...posts.map(p => ({
      url: `https://example.com/blog/${p.slug}`,
      lastModified: p.updatedAt,
      priority: 0.8,
    })),
  ];
}

// app/robots.ts — クローラー制御
import type { MetadataRoute } from 'next';
export default function robots(): MetadataRoute.Robots {
  return {
    rules: { userAgent: '*', allow: '/', disallow: '/api/' },
    sitemap: 'https://example.com/sitemap.xml',
  };
}

// 'use client' が必要な画面: page.tsx は Server Component のまま metadata を export し、
// クライアント部分を別ファイルに切り出す
// app/dashboard/page.tsx（Server Component）
import type { Metadata } from 'next';
import { DashboardClient } from './dashboard-client';

export const metadata: Metadata = { title: 'Dashboard', description: '...' };

export default function Page() {
  return <DashboardClient />;
}

// app/dashboard/dashboard-client.tsx
'use client'; // このファイルには metadata を書けない
export function DashboardClient() {
  // hooks やイベントハンドラーを使う部分
  return null;
}
```

**出典**:
- [Next.js App RouterでSSG+SEOページを100枚量産する設計パターン](https://zenn.dev/keisuke58/articles/nextjs-ssg-seo-100pages) (Zenn / 2026-05) ※2026-05-06に実際にfetch成功
- [Next.js Docs: generateMetadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata) (Next.js 公式、Server Component 限定である点と、page を Server Component のまま Client Component を分ける方法) ※2026-10-25 確認
  > "The `metadata` object and `generateMetadata` function exports are **only supported in Server Components**."
- [Next.js Docs: sitemap.xml](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap) (Next.js 公式、v16.0.0 で `generateSitemaps` の `id` が Promise に変更) ※2026-12-01 fetch
  > "id is now a promise that resolves to a string." (Version History, v16.0.0)
- [Next.js 16 sitemap.ts and robots.ts: NaN URLs, a lastmod that changes every request](https://dev.to/nandot12/nextjs-16-sitemapts-and-robotsts-nan-urls-a-lastmod-that-changes-every-request-and-4-more-5c2j) (dev.to nandot12、Next.js 16.4.6 での `id` の NaN・`lastModified: new Date()`・index 非生成の実測) ※2026-12-01 fetch
  > "The build passed with no warning, and all three generated files contained this:"
  > (セクション "3. generateSitemaps: id is now a Promise<string>")

**バージョン**: Next.js 15+（`params` は Promise。v14 以前は同期オブジェクト）
**確信度**: 高（Metadata API の仕様は公式ドキュメントで確認）
**最終更新**: 2026-12-01

---

#### 追加根拠 (2026-05-06) — ルール2「動的ルートと generateStaticParams でSSGを活用する」

新たに以下の記事/ドキュメントで同じプラクティスが推奨された:
- [Next.js App RouterでSSG+SEOページを100枚量産する設計パターン](https://zenn.dev/keisuke58/articles/nextjs-ssg-seo-100pages) (Zenn / 2026-05) ※2026-05-06に実際にfetch成功

実際に300ページ以上のサイトを `generateStaticParams` でビルドした事例報告。「generateStaticParams が返す配列の要素ごとにビルド時にページが生成され、DBアクセスが不要になる」という効果を実証。更新頻度が低くSEO重要なコンテンツはデータをTypeScript定数で管理しSSGと組み合わせるパターン（Gitでバージョン管理可能）が効果的と報告。`dynamicParams = false` でパラメーター外のパスを404にする方法も確認。

**確信度**: 既存（高）→ 高（実プロダクション事例で実証済み）

---

### 8. `layout.tsx` は共有 UI と Provider の配置に限定し、認証・認可のガードは置かない

`layout.tsx` の役割は、配下のルートで共有する UI（ヘッダー・サイドバーなど）と、配下で使う Context / Provider の配置に限る。
認証・認可のチェックは `page.tsx` の冒頭と DAL（最後の砦）で行い、Proxy は Cookie の有無を見る楽観的チェックにとどめる。
layout はクライアント遷移のたびに再レンダリングされないため、layout に書いたチェックはルートを移るたびには実行されない。layout は子のルートセグメントや parallel route のレンダリングを止めることもできないので、layout のガードでは子ページも Server Action も守れない。

**根拠**:
- 公式の Authentication ガイドは、layout は遷移時に再レンダリングされず、ルートが変わるたびにはセッションが確認されないため、layout でのチェックに注意するよう求めている。チェックはデータソースの近く（DAL）か、条件付きで描画するコンポーネントで行う
- layout が子を隠したり差し替えたりしても、子のルートセグメントと parallel route のスロットはルーターが描画するので、実行も RSC Payload への出力も止まらない
- Server Action は layout とは別の POST エンドポイントとして呼ばれるので、layout のガードを通らない。Action 内でも認証・認可が必要（`server-actions.md` #5）
- `layout.tsx` はファイル数を増やすためではなく、「共有 UI が変わる」または「Provider のスコープを分けたい」場合にだけ追加する
- 既存コードで layout に `redirect()` のゲートを置いている場合、redirect 先を同じ layout の配下に置くと、クライアント遷移で遷移先の `?_rsc=` リクエストが繰り返し発行され、画面が使えなくなる無限ループになったという報告がある（Qiita の記事と、Next.js 15.1.7・16.3.8・16.4.0-canary.57 で再現したとする GitHub issue #99568。遷移先の URL を直接開くと起きない。2026-10-25 時点で issue は open で、原因は Next.js チームによる確認前）。ページ単体のテストでは検出しづらい。ゲートは page と DAL に移す
- 優先順位 A（`README.md`）と `practices/architecture/data-access-layer.md` #4 の「layout では認可しない」に合わせる

**コード例**:
```
app/
├── layout.tsx              # ルートレイアウト + 全体の Provider
├── (auth)/
│   ├── layout.tsx          # 認証フロー用の共有 UI（ロゴだけのヘッダーなど）
│   └── login/page.tsx
└── (app)/
    ├── layout.tsx          # サイドバー付きの共有 UI（認証・認可は置かない）
    └── dashboard/page.tsx  # page 冒頭で verifySession()、個別データの認可は DAL
```

```tsx
// Good: app/(app)/layout.tsx — 共有 UI と Provider だけを置く
import { Sidebar } from '@/components/Sidebar';
import { ThemeProvider } from '@/components/ThemeProvider';

export default function AppLayout({ children }: { children: React.ReactNode }) {
  return (
    <ThemeProvider>
      <div className="flex">
        <Sidebar />
        <main>{children}</main>
      </div>
    </ThemeProvider>
  );
}
```

```tsx
// Good: app/(app)/dashboard/page.tsx — 認証は page 冒頭、個別データの認可は DAL
import { redirect } from 'next/navigation';
import { verifySession } from '@/app/_lib/dal/auth';
import { getMyDashboard } from '@/app/_lib/dal/dashboard';
import { Dashboard } from '@/components/Dashboard';

export default async function DashboardPage() {
  const session = await verifySession(); // page 冒頭の粗いガード
  if (!session) redirect('/login');

  const dashboard = await getMyDashboard(); // DAL の中でも verifySession() で認可する
  return <Dashboard data={dashboard} />;
}
```

```tsx
// Bad: layout で認証ガードする
// クライアント遷移では再実行されず、子ページのレンダリングや Server Action の呼び出しも止められない
import { redirect } from 'next/navigation';
import { getSession } from '@/lib/auth';

export default async function AppLayout({ children }: { children: React.ReactNode }) {
  const session = await getSession();
  if (!session) redirect('/login');
  return <main>{children}</main>;
}
```

**アンチパターン**:
- layout.tsx を「ファイル整理のため」だけに追加する（共有 UI と Provider に変化がなければ不要）
- layout で `return null` や redirect をして配下を守れたと考える（子のセグメント・スロット・Server Action は別に実行される）

**出典**:
- [Next.js Docs: Authentication — Layouts and auth checks](https://nextjs.org/docs/app/guides/authentication#layouts-and-auth-checks) (Next.js 公式、layout は遷移時に再レンダリングされず、子セグメントの描画も止めない) ※2026-10-25 確認
  > "Due to Partial Rendering, be cautious when doing checks in Layouts as these don't re-render on navigation, meaning the user session won't be checked on every route change."
- [Expo Router / Next.js App Router のレイアウト設計を責務で整理する](https://zenn.dev/kaji_kaji/articles/file-based-routing-layout-design) (Zenn kaji_kaji / 2026-05-07、layout を追加する条件の整理) ※2026-05-07に実際にfetch成功
- [Next.js App Router：layout で redirect する先をその layout の配下に置くと、クライアント遷移で無限ループする](https://qiita.com/20051215kaito/items/3ea9e7765fe60d98f244) (Qiita 20051215kaito、layout ゲートの redirect 先を route group で layout 外へ出す。単一記事) ※2026-10-15 fetch
  > "App Router は、共通の layout をクライアント遷移のたびに作り直しません。"
  > (セクション "原因")
- [vercel/next.js#99568: Layout redirect loops on Link navigation despite returned middleware response](https://github.com/vercel/next.js/issues/99568) (GitHub issue、open。layout の redirect 先が同じ layout の配下にあるとき、Link での遷移で `?_rsc=` リクエストが繰り返される。前身の #76308 はアプリ側の不備として close されたが、その修正後も再現するという報告) ※2026-10-25 確認
  > "Link navigation changes the URL to `/test/1/1`, but the page remains blank and repeatedly requests its RSC payload. Direct destination navigation succeeds."

**バージョン**: Next.js 14+, App Router
**確信度**: 高（layout でガードしない理由は公式ドキュメントで確認。`_rsc` の無限ループは記事 1 本と未解決の GitHub issue の報告で、Next.js 側の原因は未確認）
**最終更新**: 2026-10-25

---

### 9. `loading.tsx` があると `notFound()` の HTTP ステータスが 200 になるケースを把握する

`loading.tsx` がルートに存在すると Next.js はページを Suspense でラップし、レスポンスヘッダー（HTTP 200）をストリーミング開始時点で送信する。
その後のレンダリングフェーズで `notFound()` を呼んでも、**ヘッダーは既に送信済みのため HTTP 404 に変えられない**。
SEO クローラー・BFF・監視ツールが HTTP ステータスコードに依存している場合に影響が出る。
同じ理由で、`loading.tsx` 配下のページで認可失敗時に `redirect()` を呼んでも 307 + `Location` にはならず、ストリーム内の `<meta>` タグ経由のクライアント側リダイレクト（HTTP は 200）になる。ステータスコードで「弾けているか」を判定するテストは、境界の有無で結果が変わる。

**根拠**:
- 公式の `loading.js` リファレンスによると、ストリーミングするレスポンスは 200 で始まり、ストリームを開始した時点でレスポンスヘッダーが送られてステータスコードが確定する。`loading.tsx` のフォールバックが描画された時点、または `<Suspense>` 配下の Server Component が suspend した時点でストリームが始まる
- それより前に `notFound()` / `forbidden()` / `unauthorized()` を呼べば、404 / 403 / 401 のステータスが保たれる
- Next.js は `loading.tsx` の存在をもって Suspense 境界を自動挿入し、ローディング UI のチャンクを先行送信する
- 親ディレクトリの `loading.tsx` も子ルートを Suspense でラップするため、直接配置した覚えがなくても発生する。下の階層の `layout.tsx` も包まれるので、そこで `notFound()` / `redirect()` を呼ぶ場合も同じ（公式。`loading.tsx` と同じ階層の `layout.tsx` は境界の外）
- 一覧にだけ読み込み中を出したいなら、一覧の `page.tsx` と `loading.tsx` だけを route group（`(list)/`）へ移し、`[id]/` を境界の外に残す。URL は変わらない。1 記事が Next.js 16.5.3（Cache Components 無効）で測ると、無い ID が 200 → 404、転送が 200 → 307 に戻った。代わりに詳細では読み込み中の表示が出ない
- Cache Components が有効なら、この置き方でも直らない。公式によると外枠を先に送るため、ページ内のリクエスト時の判定は後から走り、ステータスは 200 のままになる
- `redirect()` も同じ制約を受ける。公式の `redirect` リファレンスは、ストリーミング文脈では「クライアント側でリダイレクトを出すための meta タグを挿入する」と述べている。1 記事（Next.js 14.2 / 15.x で確認と報告）は、`loading.tsx` を足すと認可テストが「307 + `Location`」から「200 + `http-equiv="refresh"`」に変わって落ちた事例を挙げ、画面で見ると遷移するため目視では気づけなかったと報告している。テストは 307 と「200 + meta refresh」の両方を許容し、200 のときは保護対象の内容が HTML に漏れていないことも検査する（Next.js 公式の実装ではなく同記事の対処）。`middleware`（Proxy）のリダイレクトは描画前に走るため 307 のまま
- ストリーム中に 404 ページを返した場合、Next.js は `<meta name="robots" content="noindex">` を付けるので検索結果には載らない。ただしステータスは 200 のままなので、ステータスコードで判定する監視・分析・BFF には 404 として伝わらない
- 権限の無い画面を「存在しない URL」と区別できない 404 にしたい場合（画面の存在自体を隠す）、`loading.tsx` 配下のページでの `notFound()` ではステータス・タブのタイトル・応答ヘッダーに差が残る。1 記事は、ロールの Cookie だけで「必ず開けない」と言える場合に `middleware`（Proxy）で GET / HEAD をアプリに存在しないパスへ rewrite して描画前に 404 を確定させ、レイアウトと各ページでもサーバー側で同じ判定を繰り返し、`generateMetadata` でも空のメタデータを返してタイトルから画面名が漏れないようにしたと報告している。rewrite 先に `/_not-found` を使うと事前生成の静的ページとして長い `s-maxage` が付くため避けた、とも述べている（Cookie は書き換えられるので「開ける」判断には使わない）。ただし rewrite すると Next.js が書き換え先を応答ヘッダー `x-middleware-rewrite`（画面内の移動の RSC 取得では `x-nextjs-rewritten-path` も）で返し、存在しない URL と見分けられてしまう。同記事は前段の nginx の `proxy_hide_header` でこれらを消し、ステータス・応答ヘッダー・本文が存在しない URL と一致することを確かめている（Next.js 15.5 での報告。アプリ側からは消せないとしている）

**コード例**:
```tsx
// Bad: loading.tsx が存在するセグメントで notFound() を呼ぶと 200 が返る
// app/blog/[slug]/loading.tsx が存在する状態で:
import { notFound } from 'next/navigation';

export default async function BlogPost({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await fetchPost(slug);
  if (!post) notFound(); // ← HTTP は 200 のまま（ヘッダー送信済み）
  return <article>{post.content}</article>;
}
```

```tsx
// Good: loading.tsx を置かず、存在確認（notFound）を Suspense 境界の外で先に済ませる
// app/blog/[slug]/page.tsx（このセグメントと親に loading.tsx がない状態）
import { Suspense } from 'react';
import { notFound } from 'next/navigation';

export default async function BlogPost({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await fetchPost(slug);
  if (!post) notFound(); // ストリーミング開始前なので 404 になる

  return (
    <article>
      <h1>{post.title}</h1>
      <Suspense fallback={<CommentsSkeleton />}>
        <Comments postId={post.id} /> {/* 遅い部分だけを Suspense でストリーミングする */}
      </Suspense>
    </article>
  );
}
```

```text
Bad: 一覧のための loading.tsx が、詳細ページも包む
app/items/loading.tsx
app/items/page.tsx
app/items/[id]/page.tsx        ← notFound() を呼んでも 200

Good: 一覧と loading.tsx だけを route group に入れる（URL は /items のまま）
app/items/(list)/loading.tsx
app/items/(list)/page.tsx
app/items/[id]/page.tsx        ← notFound() が 404 になる（Cache Components 無効時）
```

**アンチパターン**:
- `loading.tsx` を使いつつ同セグメントで `notFound()` によるエラーハンドリングをしている（HTTP ステータスが 200 になる）
- 親ディレクトリに `loading.tsx` があることに気づかず `notFound()` が効いていると思い込む
- 404 判定のために Proxy で毎リクエスト DB から本文を取得する（公式は Proxy で slug を確認して not-found へ rewrite する方法も挙げているが、Proxy は全リクエストで走るため、本文は取得せず軽量な確認に限る。`middleware.md` #1）

**出典引用**:
> "ストリーミング時は200が返る。`redirect` や `notFound` によるエラーはストリームのコンテンツ内で伝達される。レスポンスヘッダーはすでに送信されているため、ステータスコードを更新することはできない。"
> ([Next.js: loading.tsx があると notFound() が 200 を返すことがある（仕様です）](https://zenn.dev/av_shiritai/articles/66f9bcaa7df414), セクション "原因") ※2026-06-12に実際にfetch成功

> "Starting the stream sends the response headers and fixes the status code."
> ([Next.js Docs: loading.js](https://nextjs.org/docs/app/api-reference/file-conventions/loading#status-codes), セクション "Status codes") ※2026-10-25 確認

> "When used in a streaming context, this will insert a meta tag to emit the redirect on the client side."
> ([Next.js Docs: redirect](https://nextjs.org/docs/app/api-reference/functions/redirect), 冒頭の説明) ※2026-11-09に実際にfetch成功

**出典**:
- [Next.js: loading.tsx があると notFound() が 200 を返すことがある（仕様です）](https://zenn.dev/av_shiritai/articles/66f9bcaa7df414) (Zenn、streaming + notFound() の挙動解説と3つの対策) ※2026-06-12に実際にfetch成功
- [Next.js Docs: loading.js — Status codes](https://nextjs.org/docs/app/api-reference/file-conventions/loading#status-codes) (Next.js 公式、ストリーム開始でステータスが確定する点と、開始前に notFound() を呼べば 404 が保たれる点) ※2026-10-25 確認

- [Next.js Docs: redirect](https://nextjs.org/docs/app/api-reference/functions/redirect) (Next.js 公式、ストリーミング文脈では meta タグでクライアント側にリダイレクトを出す) ※2026-11-09 fetch
- [loading.tsx を足したら権限チェックのテストが落ちた — Next.js App Router のストリーミングと redirect の落とし穴](https://qiita.com/freefreefree1222/items/6d92e08c4ff979b06a22) (Qiita、`loading.tsx` 追加で認可テストが 307 → 200 + meta refresh に変わった事例と、307 / 200 + meta の両対応テスト。1 記事の報告) ※2026-11-09 fetch
- [権限のない画面を「存在しない URL」と見分けのつかない 404 にする(Next.js App Router + nginx)](https://qiita.com/hasegawa--2025/items/1e8a3dd6fad80c25243c) (Qiita、`loading.tsx` 配下の `notFound()` で残る差分と、middleware rewrite + レイアウト / ページ / `generateMetadata` の 3 段判定、rewrite で出る `x-middleware-rewrite` 等の応答ヘッダーを nginx で消す手順。1 記事の報告) ※2026-11-12 fetch（応答ヘッダーの項は 2026-11-22 確認）
  > "状態を 404 にするには、loading.tsx が送られる前に決める必要があります。"（セクション "middleware で「アプリに無いパス」へ書き換える"）

- [loading.tsx を足したら、無いページが 404 ではなく 200 を返す：Next.js で一覧にだけ読み込み中を出す](https://zenn.dev/sbgg_jp/articles/nextjs-loading-status-code-200) (Zenn SBGG、route group で一覧だけに `loading` を効かせる配置と、配置ごとのステータスの実測) ※2026-12-29に実際にfetch成功
  > "一覧と loading.jsx だけを、その中へ移します。"（セクション "一覧だけを route group に入れる"）
- [Next.js Docs: loading.js](https://nextjs.org/docs/app/api-reference/file-conventions/loading) (Next.js 公式、`loading.js` が包む範囲と Cache Components 有効時のステータス) ※2026-12-29に実際にfetch成功
  > "It does not wrap the layout.js, template.js, or error.js in the same segment."

**バージョン**: Next.js 15+ (App Router)（コード例の `params` は Promise。v14 以前は同期オブジェクト）
**確信度**: 高（公式ドキュメントで確認）
**最終更新**: 2026-12-29

---

### 10. `cacheComponents` + `partialPrefetching` でインスタントナビゲーション（SPA並み応答）を実現する

Next.js 16.3 Preview で導入された「Instant Navigations」を使うと、サーバー駆動モデルを維持しながら SPA と同等のクリック即応性を得られる。
ルートが `<Suspense>` でストリームするか `"use cache"` でキャッシュしていれば、クリック後にサーバーレスポンスを待たずにシェルが即座に表示される。
`partialPrefetching: true` を有効化すると、ビューポート内の全リンクに対して個別プリフェッチする代わりに、**ルートごとに再利用可能なシェルを 1 回だけプリフェッチ**するため、プリフェッチリクエスト数が大幅に削減される。
Next.js 16.4 以降は `create-next-app` が両フラグを既定で有効化する。大きなリスト・グリッドでの prefetch の昇格は Rule #13、低優先度コンテンツを遷移後に回す方法は Rule #12 を参照。

**根拠**:
- サーバー駆動アプリのナビゲーションが「遅く感じる」根本原因は、クリック後のネットワーク往復とサーバー処理の 2 つ。`<Suspense>`（ストリーム）か `"use cache"`（キャッシュ）でサーバー処理ブロックを排除し、シェルプリフェッチでネットワーク往復を隠蔽することで両方を解消する
- 旧来の per-link プリフェッチは同一ルートに 20 個のリンクがあれば 20 リクエストを発行していた。`partialPrefetching` は同じルートを 1 リクエスト（シェル）で済ませ、キャッシュされたシェルをすべてのリンクで再利用する
- `export const instant = false` は、そのセグメント（page / layout / parallel route のスロット）をインスタントナビゲーションの検証から外し、サーバーでのブロッキングを許可する設定。ルートを動的にするわけではなく（プリレンダーできるルートは静的シェルを出す）、既存の `<Suspense>` やローディング UI を消すわけでもない。Cache Components へ段階的に移行する間、まだ対応していないルートに付けておく使い方が公式の想定（codemod `cache-components-instant-false` で一括付与できる）。`new Date()` などの同期 IO によるビルドエラーは `instant = false` でも解消しない
- `instant()` Playwright テストヘルパーでナビゲーション後に「何が即座に表示されるか」を Assertion できる。CI でインスタントナビゲーションのリグレッションを防止できる

**コード例**:
```ts
// next.config.ts — 両フラグを有効化（Next.js 16.4 以降の create-next-app では既定で有効）
import type { NextConfig } from 'next';
const nextConfig: NextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
};
export default nextConfig;
```

```tsx
// Good: params の Promise を Suspense の内側に渡して await する（シェル表示 → データ流入）
// app/products/[slug]/page.tsx
import { Suspense } from 'react';

export default function ProductPage({ params }: { params: Promise<{ slug: string }> }) {
  return (
    <Suspense fallback={<ProductSkeleton />}>
      <ProductDetails params={params} />
    </Suspense>
  );
}

async function ProductDetails({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const product = await getProduct(slug);
  return <h1>{product.name}</h1>;
}
```

```tsx
// 移行中: まだ対応していないルートを検証から外し、サーバーでのブロッキングを許可する
// app/blog/[slug]/page.tsx
export const instant = false; // ルートを動的にはしない。Suspense やローディング UI もそのまま
```

```ts
// Playwright: instant() ヘルパーでナビゲーション直後の即時表示を Assertion
import { expect, test } from '@playwright/test';
import { instant } from '@next/playwright';

test('product title is immediately visible', async ({ page }) => {
  await page.goto('/products/shoes');
  await instant(page, async () => {
    await page.click('a[href="/products/hats"]');
    await expect(page.locator('h1')).toContainText('Baseball Cap');
    await expect(page.getByText('Checking inventory...')).toBeVisible(); // ローディング中
  });
  await expect(page.getByText('12 in stock')).toBeVisible(); // データ流入後
});
```

**アンチパターン**:
- `cacheComponents: true` だけ有効化して `partialPrefetching` を忘れる（プリフェッチの最適化が効かない）
- `export const instant = false` を「ローディング UI を消す設定」と誤解して付ける（検証から外れるだけで、Suspense のフォールバックは表示される）
- `instant = false` を付けたまま放置し、ルートごとの移行（`use cache` / `<Suspense>` での対応）を終えない
- `instant()` テストを書かずにインスタント性をリリース後に壊す

**出典引用**:
> "You get the full benefits of a server, but navigations are instant like in a single-page app."
> ([Next.js 16.3: Instant Navigations](https://nextjs.org/blog/next-16-3-instant-navigations), セクション "We're fixing this") ※2026-06-25に実際にfetch成功

> "Instead of prefetching a page *per link*, Next.js will now prefetch a reusable shell *per route*."
> ([Next.js 16.3: Instant Navigations](https://nextjs.org/blog/next-16-3-instant-navigations), セクション "Rethinking prefetching") ※2026-06-25に実際にfetch成功

**出典**:
- [Next.js 16.3: Instant Navigations](https://nextjs.org/blog/next-16-3-instant-navigations) (Next.js 公式ブログ)
- [Improving navigation experience in v0 with Next.js 16.4](https://nextjs.org/blog/improving-navigation-experience-in-v0-with-nextjs-16-4) (Next.js 公式ブログ、16.4 で両フラグが `create-next-app` の既定になった点) ※2026-10-17 fetch
- [Next.js 16.4](https://nextjs.org/blog/next-16-4) (Next.js 公式ブログ、新規アプリは Cache Components が既定で有効。Cache Components を使うときは `partialPrefetching` も併せて有効にする) ※2026-10-25 確認
  > "As of today, all new apps created with `create-next-app` will have Cache Components enabled by default."
- [vercel/next.js `packages/create-next-app/templates/index.ts`（v16.4.0）](https://github.com/vercel/next.js/blob/v16.4.0/packages/create-next-app/templates/index.ts) (Next.js 公式リポジトリ、Cache Components の質問の既定値は Yes で、有効時に `cacheComponents: true` と `partialPrefetching: true` の両方を next.config に書き込む。`--no-cache-components` で無効にできる) ※2026-10-25 確認
- [Next.js Docs: instant](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/instant) (Next.js 公式、`instant` は v16.3.0 で安定化した route segment config で、`true` / `false` / `{ level }` を受け付ける。Cache Components 有効時のみ) ※2026-10-25 確認
- [Next.js Docs: Migrating to Cache Components — Opting out of validation](https://nextjs.org/docs/app/guides/migrating-to-cache-components#opting-out-of-validation) (Next.js 公式、`instant = false` の意味と段階移行の手順) ※2026-10-25 確認
  > "`instant = false` marks a segment as *allowed to block*. It does not force the route to be dynamic, so a genuinely prerenderable route still ships a static shell."

**バージョン**: Next.js 16.3 Preview+（`cacheComponents: true` + `partialPrefetching: true` 必須。16.4+ は `create-next-app` の既定）
**確信度**: 高（Next.js 公式ブログ・公式ドキュメント）
**最終更新**: 2026-10-25

---

### 11. `scroll-behavior: smooth` を使うなら `<html>` に `data-scroll-behavior="smooth"` を明示する（Next.js 16 のルート遷移スクロール変更）

Next.js 16 は、`<html>` に `scroll-behavior: smooth` が当たっているのに `data-scroll-behavior` 属性が無い場合に開発時警告を出す。
Next.js 15 以前はルート遷移時にフレームワーク側がスムーススクロールを暗黙に打ち消していたが、16 ではその上書きをデフォルトで行わなくなった。
`data-scroll-behavior="smooth"` は「スムーススクロールを有効にする属性」ではなく、「ルート遷移中だけ Next.js に上書きを許可する opt-in マーカー」である点を取り違えないこと。
`<Link scroll={false}>` は個別ナビゲーションの制御であり、`data-scroll-behavior` のグローバルな役割とは別物なので置き換えにならない。

**根拠**:
- 警告文自体が対処法を指定している: `Detected \`scroll-behavior: smooth\` on the \`<html>\` element. To disable smooth scrolling during route transitions, add \`data-scroll-behavior="smooth"\` to your <html> element.`
- 属性を付けないまま放置すると、ルート遷移時にページ先頭までスムーススクロールが走り、遷移が体感的に遅くなる（Next.js 15 以前の暗黙の打ち消しが無くなったため）
- `prefers-reduced-motion: reduce` での `scroll-behavior: auto` へのフォールバックは CSS 側の責務であり、`data-scroll-behavior` では代替できない（アクセシビリティ要件は別途担保する）
- 検証環境は Next.js 16.3.1 / React 19.2.8 / App Router

**コード例**:
```tsx
// Good: app/layout.tsx — グローバルにスムーススクロールを使うなら opt-in を明示
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ja" data-scroll-behavior="smooth">
      <body>{children}</body>
    </html>
  );
}

// Bad: CSS だけ smooth にして属性を付けない（Next.js 16 で警告 + 遷移がスムーススクロールに巻き込まれる）
// <html lang="ja">
```
```css
/* globals.css — アクセシビリティのフォールバックは CSS 側で担保する */
html {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
}
```

**アンチパターン**:
- `data-scroll-behavior="smooth"` を「スムーススクロールを有効化する属性」と誤解し、CSS の `scroll-behavior` を削除してしまう
- 警告を消す目的で `<Link scroll={false}>` を全リンクに付けて回る（個別ナビゲーション制御であり、警告の原因は解消しない）

**出典引用**:
> "重要なのは、`data-scroll-behavior`がスムーズスクロールを有効にする属性ではないことです。"
> ([Next.js 16のscroll-behavior警告をdata-scroll-behaviorで整理する](https://zenn.dev/nadarakainc/articles/0b3681191ac051), セクション "警告が示していること") ※2026-08-28に実際にfetch成功

> "Next.js 15以前は...SPAのルート遷移で...処理を自動的に行っていました。Next.js 16では、この上書きをデフォルトで行わなくなりました。"
> ([Next.js 16のscroll-behavior警告をdata-scroll-behaviorで整理する](https://zenn.dev/nadarakainc/articles/0b3681191ac051), セクション "Next.js 16で何が変わったか") ※2026-08-28に実際にfetch成功

**バージョン**: Next.js 16+（16.3.1 で確認）
**確信度**: 中（Next.js 公式の警告文・属性仕様を実機で検証した単独記事、パターン1c採用）
**最終更新**: 2026-08-28

---

### 12. `<Link prefetch>` が重いルートは `await navigation()` / `await prefetch()` で後段に処理を遅延する

`<Link prefetch>` は読み込み状態を消せるが、可視リンクすべてがキャッシュ済みデータ全体を先読みするためサーバー負荷が過大になりうる。プリフェッチ自体を止めるのではなく、Next.js 16.4 の `navigation()`（実際のナビゲーションまで遅延）と `prefetch()`（明示プリフェッチまで遅延）を `await` し、重い部分だけをプリフェッチ対象から外す。

**根拠**:
- メール一覧のようにリンクが多数並ぶ画面で、全メッセージのスレッドを先読みするとコストが過大になる。最初のメッセージだけ先読みし、残りは遷移後に描画できる
- `navigation()` はプリフェッチ時に対象を除外しナビゲーション時に描画、`prefetch()` はルートのシェルに入るはずのキャッシュ内容を除外し明示プリフェッチまで遅延する
- 遅延する部分は `<Suspense>` で囲み、フォールバックを用意する
- 先読みの粒度を「全部」か「なし」の二択にせず、段階ごとに調整できる
- Next.js 16.5 では、次に押される可能性が高い 1 本のリンク（「次の未読」ボタン等）だけ `<Link prefetch="navigation">` にすると、`await navigation()` で遅延した内容も含めて対象ページのキャッシュ済みコンテンツを全部先読みする。一覧の多数のリンクは通常の `prefetch` のまま、確度の高いリンクだけ積極的にする

**コード例**:
```tsx
import { navigation } from 'next/cache';

async function Message({ id }: { id: string }) {
  const message = await getMessage(id);
  return (
    <>
      <p>{message.subject}</p>
      <Suspense fallback={<Spinner />}>
        <Thread id={id} />
      </Suspense>
    </>
  );
}

// Good: スレッドはプリフェッチから除外し、実ナビゲーションで取得する
async function Thread({ id }: { id: string }) {
  await navigation();
  const thread = await getThread(id);
  return thread.map((m) => <div key={m.id}>{m.body}</div>);
}

// Good (16.5+): 押される確度が高い 1 本だけ、遅延分も含めて全部先読みする
<Link href={`/message/${nextUnreadId}`} prefetch="navigation">次の未読</Link>
```

**アンチパターン**:
- 一覧の全リンクに `prefetch="navigation"` を付ける（`navigation()` で遅延した意味がなくなる）
- 重いデータを含むページへのリンクすべてに `prefetch` を付け、使われない先読みでサーバー負荷を増やす
- 負荷を理由に `prefetch` を外して読み込み状態を復活させる（段階的な遅延で両立できる）

**出典引用**:
> "The new `navigation` API lets you exclude loading cached content during a prefetch, effectively deferring it until an actual navigation takes place."
> ([Next.js 16.4](https://nextjs.org/blog/next-16-4), セクション "Excluding content from a prefetch") ※2026-10-06に実際にfetch成功

**出典**:
- [Next.js 16.4](https://nextjs.org/blog/next-16-4) (Next.js 公式ブログ、2026-10-06公開) ※2026-10-06に実際にfetch成功
- [Next.js 16.5](https://nextjs.org/blog/next-16-5) (Next.js 公式ブログ、リンク単位の `prefetch="navigation"`) ※2026-12-02 fetch
  > "In Next.js 16.5, you can use <Link prefetch='navigation'> to prefetch all cached content for a target page, even content that would otherwise be deferred by await navigation():"
  > (セクション "Per-link navigation prefetching")

**バージョン**: Next.js 16.4+（`cacheComponents: true` + `partialPrefetching: true`）、`prefetch="navigation"` は 16.5+
**確信度**: 高（Next.js 公式ブログ）
**最終更新**: 2026-12-02

---

### 13. 大きなリスト・グリッドは「ユーザー意図（hover / focus / touch）」を検知してから `prefetch={true}` に昇格させる

Partial Prefetching 環境では `prefetch={true}` が動的ルート（`/products/[id]` 等）の「キャッシュ済みコンテンツ」までプリフェッチ対象に含める。
ビューポートに入ったカード全件に `prefetch={true}` を付けると、開かれないページまで取得してリクエスト数が跳ね上がるため、大きなグリッドでは hover / focus / touch を検知してから昇格させる（デフォルトは `'auto'`）。
ルート内の「クリック時には不要だが戻り時には再利用したい」低優先度コンテンツを遷移後に回す方法は Rule #12（`await navigation()`）を参照。

**根拠**:
- v0 では全カードに richer prefetch を入れた結果、`/templates/[id]` へのプリフェッチリクエストが **2.9 倍** に増えた。意図ベースに切り替えて抑制した
- 件数が少なく固定のリンク群は、ビューポート進入時プリフェッチのままで問題ない（グリッド・長いリストだけが対象）
- v0 は、共有可能な公開データを `'use cache: remote'` + `cacheTag` + `cacheLife`、ユーザー固有データを `'use cache: private'`（ブラウザ内保持）に分けた。失効は、公開データは `revalidateTag()`、ユーザーが更新するデータの即時反映は `updateTag()` と使い分ける。ユーザー固有データの扱いは、まず検証済みの userId を引数に渡す `'use cache'` を検討し、`'use cache: private'` はそれが成り立たない場合に選ぶ（選び方は `caching.md` #8）
- 効果は Runtime Cache 費用・リクエスト数・Active CPU・プリフェッチのデータ転送量の 4 指標で PR ごとに検証する。v0 の事例では Runtime Cache 費用が 4.3 倍（約 $3.44/日増）、リクエスト処理コストが 14.4% 減だった。全体の日次コストは 2.9% 減だが、公式ブログは同期間にトラフィック等も変動したため「悪化しなかったことの確認」として扱うと明記しており、削減効果の根拠にはしない

**コード例**:
```tsx
'use client';
import Link from 'next/link';
import { useState } from 'react';

// Good: 意図を検知してから richer prefetch に昇格する（大きなグリッド向け）
export function TemplateCard({ href, children }: { href: string; children: React.ReactNode }) {
  const [intent, setIntent] = useState(false);
  return (
    <Link
      href={href}
      prefetch={intent ? true : 'auto'}
      onMouseEnter={() => setIntent(true)}
      onFocus={() => setIntent(true)}
      onTouchStart={() => setIntent(true)}
    >
      {children} {/* カードのタイトルなど、リンクのアクセシブルな名前になる内容 */}
    </Link>
  );
}

// Bad: 全カードを一律 prefetch={true} にする（開かれないページまで取得する）
// <Link href={`/templates/${t.id}`} prefetch={true} />
```

**アンチパターン**:
- 大きなグリッドの全リンクに `prefetch={true}` を付け、プリフェッチ量とキャッシュ費用の増加を計測しない
- ユーザー固有コンテンツを、ユーザーを区別しないキーで `'use cache'` / `'use cache: remote'` に載せる（検証済みの userId を引数に渡すか、`'use cache: private'` を使う。`caching.md` #8）

**出典引用**:
> "The agent changed the richer prefetch to wait for user intent, starting on hover, focus, or touch rather than when the card entered the viewport."
> ([Improving navigation experience in v0 with Next.js 16.4](https://nextjs.org/blog/improving-navigation-experience-in-v0-with-nextjs-16-4), セクション "Avoiding unnecessary prefetches in large grids") ※2026-10-16に実際にfetch成功

**バージョン**: Next.js 16.4+（`cacheComponents: true` + `partialPrefetching: true`）
**確信度**: 高（Next.js 公式ブログ）
**最終更新**: 2026-10-25

---

### 14. `generateMetadata` が待つ動的ページは Streaming metadata でメタデータが `<body>` 側に出ることを前提にし、`htmlLimitedBots` は既定一覧を残したまま追加する

App Router は `generateMetadata` の完了を待たずに初期 UI を送り、解決後のメタデータタグを `<body>` に追記する（Streaming metadata）。`<head>` 内で返すのは、User-Agent が既定の HTML-limited bot 一覧に一致したリクエストだけ。
DB や API を待つ `generateMetadata` を持つ動的ページでは、主要クローラーの User-Agent で `<title>` / `rel="canonical"` が `</head>` より前に出ているかを curl で確かめる。
`htmlLimitedBots` を指定すると既定一覧が**置き換わる**ので、ボットを足したい場合は既定一覧を残して追加し、追加したボットへの応答が遅くなる（TTFB）ことを受け入れたうえで設定する。

**根拠**:
- 公式は、Streaming metadata が初期 UI を `generateMetadata` の完了を待たずに送り、解決後のタグを `<body>` に追記すると説明している。JavaScript を実行して DOM 全体を見るボット（例: Googlebot）はメタデータを正しく解釈できることを検証済み、ともしている
- `htmlLimitedBots` の指定は既定一覧の上書きになる（公式）。`/MyBot/` だけを書くと、既定で `<head>` 内に出ていた Twitterbot などまで `<body>` 側に移る
- 1 記事は Next.js 16.4.6 / 16.5.0 の既定一覧に一致したのは Google-InspectionTool と Twitterbot だけで、Googlebot（スマホ・PC）と GoogleOther は一致せず `</head>` の後ろに出たと報告している。Search Console の URL 検査（Google-InspectionTool）では `<head>` 内に見えるため、ライブテストだけでは差に気づきにくいとも述べている（`userCanonical` が空だった原因かどうかは未確認）
- 公式は `htmlLimitedBots` の上書きで応答時間が長くなりうると注意している。`/.*/` は Streaming metadata を全リクエストで無効にする設定なので、通常のブラウザの表示開始も遅くなる
- 待たない（静的な）メタデータのページは、どの User-Agent でも `<head>` 内に出る。確認対象はデータを待つ `generateMetadata` を持つページに絞れる

**コード例**:
```bash
# Good: 動的ページを主要クローラーの User-Agent で取り、</head> と title / canonical のバイト位置を比べる
curl -s -A "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)" \
  https://example.com/posts/1 | grep -o -b -E '</head>|<title>|rel="canonical"'
# </head> の位置が <title> / canonical より前なら、メタデータは <body> 側に出ている
```

```ts
// next.config.ts
// Bad: 単独指定で既定一覧（Twitterbot 等）を置き換えてしまう
//   export default { htmlLimitedBots: /Googlebot/i };
// Bad: 全リクエストで Streaming metadata を無効化し、ブラウザの表示開始まで遅らせる
//   export default { htmlLimitedBots: /.*/ };

// Good: 既定一覧（プロジェクトで管理する写し）に追加したいボットを足す
// 既定一覧の正規表現は Next.js 内部ファイルにあり公開 API ではないため、
// 写しを持つ場合は Next.js 更新時に差分を確認する
const DEFAULT_HTML_LIMITED_BOTS = '...'; // 使用中の Next.js の既定一覧の写し
export default {
  htmlLimitedBots: new RegExp(`${DEFAULT_HTML_LIMITED_BOTS}|Googlebot|GoogleOther`, 'i'),
};
```

**アンチパターン**:
- Search Console の URL 検査（ライブテスト）で `<head>` 内に見えたことを根拠に、Googlebot でも同じだと判断する
- `htmlLimitedBots` に追加したいボットだけを書き、既定一覧を失う
- 内部パス（`next/dist/...`）から既定一覧を import して本番設定に使い、Next.js の更新で壊れる

**出典引用**:
> "Streaming metadata allows Next.js to render and send the initial UI to the browser, without waiting for generateMetadata to complete."
> ([Functions: generateMetadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata), セクション "Streaming metadata") ※2026-12-08に実際にfetch成功

> "Specifying a htmlLimitedBots config will override the Next.js' default list."
> ([next.config.js: htmlLimitedBots](https://nextjs.org/docs/app/api-reference/config/next-config-js/htmlLimitedBots), セクション "Default list") ※2026-12-08に実際にfetch成功

> "16.4.6 と 16.5.0 の既定一覧（html-bots.js）で一致したのは Google-InspectionTool と Twitterbot だけでした。"
> ([Next.js の動的ページで、Googlebot 向けの title と canonical が </head> の後ろに出ていた](https://zenn.dev/nishi0001/articles/nextjs-streaming-metadata-canonical-googlebot), セクション "Streaming metadata の既定一覧に Googlebot は入っていない") ※2026-12-08に実際にfetch成功

**出典**:
- [Functions: generateMetadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata) (Next.js 公式、Streaming metadata の仕組み・`<body>` への追記・`htmlLimitedBots` 上書きによる応答時間の注意) ※2026-12-08に実際にfetch成功
  > "Overriding htmlLimitedBots could lead to longer response times."
- [next.config.js: htmlLimitedBots](https://nextjs.org/docs/app/api-reference/config/next-config-js/htmlLimitedBots) (Next.js 公式、既定一覧の上書き・`/.*/` で完全無効化・v15.2.0 で導入) ※2026-12-08に実際にfetch成功
- [Next.js の動的ページで、Googlebot 向けの title と canonical が </head> の後ろに出ていた](https://zenn.dev/nishi0001/articles/nextjs-streaming-metadata-canonical-googlebot) (Zenn、16.4.6 / 16.5.0 で 6 種の User-Agent を検証、curl でのバイト位置確認、既定一覧 + 追加の設定と TTFB の増加。1 記事の検証) ※2026-12-08に実際にfetch成功

**バージョン**: Next.js 15.2+（`htmlLimitedBots` 導入）。既定一覧の一致結果は 16.4.6 / 16.5.0 での報告
**確信度**: 中（Streaming metadata の仕組み・上書き・応答時間の注意は公式。Googlebot が既定一覧に一致しない点は 1 記事の検証）
**最終更新**: 2026-12-08

---

### 15. ストリーミングを返す GET Route Handler には本文なしの `HEAD` を明示し、本文は `pull()` で消費に合わせて生成する（December 2026 Security Release の DoS 対策）

`ReadableStream` を返す GET Route Handler で `HEAD` を定義しないと、HEAD リクエストは Next.js の自動 HEAD 処理に回る。このとき `start()` の中で消費を待たずに `enqueue` し続ける実装だと、認証なしの HEAD リクエストで際限なくメモリを確保させられる（GHSA-88fg-wmqf-r2vf、High）。修正版（v16.5.2 / v15.5.31）へ上げたうえで、ストリーミングの Route Handler には本文なしの `HEAD` を書き、本文は `pull()` で読み手が要求した分だけ作る。

**根拠**:
- 公式アドバイザリの影響条件は「明示的な本文なしの HEAD ハンドラを持たないストリーミング GET Route Handler」かつ「消費されなくても処理を続ける生成側」の 2 つ。どちらかを崩せば同じ無制限確保にはならず、公式も厳密に要求駆動の生成側は同じ挙動にならないと書いている
- Route Handler は GET / POST / PUT / PATCH / DELETE / HEAD / OPTIONS を export でき、`HEAD` は自分で定義できる（Next.js 公式 route.js リファレンス）
- `ReadableStream` の `pull()` は内部キューが high water mark に達していない間だけ繰り返し呼ばれる（MDN）。キューが詰まれば生成が止まるので、読まれない応答のためにデータを作り続けない
- 読み手が切断したときは `cancel()` で上流（DB カーソル・外部 API のストリーム）も閉じる（上流 RPC を止める方針は `practices/api-client/grpc.md` #3）

**コード例**:
```ts
// app/api/export/route.ts
import { fetchRowsInPages } from '@/lib/export'; // async function* でページ単位に行を返す

const headers = { 'Content-Type': 'application/x-ndjson' };

// Good: 読み手が要求した分だけ pull() で作り、切断時は上流も閉じる
export async function GET() {
  const rows = fetchRowsInPages();
  const encoder = new TextEncoder();
  const stream = new ReadableStream<Uint8Array>({
    async pull(controller) {
      const { value, done } = await rows.next();
      if (done) {
        controller.close();
        return;
      }
      controller.enqueue(encoder.encode(`${JSON.stringify(value)}\n`));
    },
    async cancel() {
      await rows.return(undefined);
    },
  });
  return new Response(stream, { headers });
}

// Good: HEAD は本文を作らずヘッダーだけ返す
export function HEAD() {
  return new Response(null, { headers });
}

// Bad: start() で全件を読み手と無関係に enqueue し、HEAD も定義しない
// export async function GET() {
//   const stream = new ReadableStream({
//     async start(controller) {
//       for await (const row of fetchRowsInPages()) controller.enqueue(encode(row));
//       controller.close();
//     },
//   });
//   return new Response(stream);
// }
```

**アンチパターン**:
- パッチ適用だけで済ませ、`start()` で全件を先読みする実装を残す（読まれない応答でもメモリと上流の処理を使い続ける）
- `HEAD` を GET と同じ処理にして本文のストリームを作る

**出典引用**:
> "This issue requires a streaming GET Route Handler without an explicit bodyless HEAD handler and a producer that continues work without consumption. A strictly demand-driven producer does not have the same unbounded allocation behavior."
> ([December 2026 Security Release](https://nextjs.org/blog/december-2026-security-release), セクション "Unauthenticated denial of service in Next.js automatic HEAD handling of streaming Route Handlers (High Severity)") ※2026-12-16に実際にfetch成功

**出典**:
- [December 2026 Security Release](https://nextjs.org/blog/december-2026-security-release) (Next.js 公式ブログ、2026-12-15 公開。GHSA-88fg-wmqf-r2vf の影響条件と修正版 v16.5.2 / v15.5.31) ※2026-12-16に実際にfetch成功
- [route.js](https://nextjs.org/docs/app/api-reference/file-conventions/route) (Next.js 公式、Route Handler で export できる HTTP メソッドに `HEAD` を含む) ※2026-12-16に実際にfetch成功
  > "The following HTTP methods are supported: GET, POST, PUT, PATCH, DELETE, HEAD, and OPTIONS."
- [ReadableStream() constructor](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream/ReadableStream) (MDN、`pull` は内部キューが満杯でない間だけ呼ばれる) ※2026-12-16に実際にfetch成功
  > "This method, also defined by the developer, will be called repeatedly when the stream's internal queue of chunks is not full"

**バージョン**: Next.js App Router（修正版 v16.5.2 / v15.5.31。`HEAD` の明示と `pull()` での生成はバージョンを問わない）
**確信度**: 高（影響条件は Next.js 公式アドバイザリ、`HEAD` export と `pull()` の挙動は公式リファレンス / MDN）
**最終更新**: 2026-12-16

---

### 16. Webhook を受ける Route Handler では、`request.text()` で受けた本文のまま署名を検証し、検証が通ってから `JSON.parse` する

署名は送信側が送った本文から計算される。`request.json()` で受けて `JSON.stringify` し直すと、空白・数値の表記・エスケープが変わり、正しい Webhook でも署名が一致しない。本文は一度しか読めないので、最初に `request.text()` で受け、検証後に `JSON.parse` する。
検証が通るまで DB の更新や外部 API の呼び出しをしない。署名が正しくても同じ配信がもう一度届くことはあるので、課金やメール送信の前に配信 ID を一意制約付きで記録し、処理済みなら何もせず 2xx を返す。401 が続くときは鍵を作り直す前に、署名ヘッダーが届いているか、本文を加工していないかを順に確かめる。

**根拠**:
- Next.js 公式 docs の Webhook の例は `request.text()` で本文を受けている。Pages Router の API Routes と違い、`bodyParser` の設定は要らない
- GitHub 公式 docs: 署名は webhook の secret と本文から計算される。比較に `==` を使わず `crypto.timingSafeEqual` などの定数時間の比較を使う。プロキシやロードバランサーが本文とヘッダーを変えないことも確認する
- MDN: 本文が既に読まれていると `text()` は `TypeError` になる。`{"a": 1.0}` を `JSON.parse` → `JSON.stringify` した文字列では HMAC が一致しないことも Node.js 22 で確認した
- ローカルへの転送ツールがカスタムヘッダーを落とすと、鍵が正しくても必ず 401 になる。Waffo の記事は localtunnel をその例に挙げ、ngrok か cloudflared を勧めている
- 署名の検証だけでは再送（リプレイ）を防げない。GitHub 公式は `X-GitHub-Delivery` で配信の重複を見分けるよう案内しており、手動の再配信でも同じ値が届く。ただし GitHub の署名は本文だけから計算され、このヘッダーは署名の対象外なので、書き換えた再送までは防げない。署名対象に時刻を含む形式（Standard Webhooks など）では、古い時刻の配信も拒否する
- 処理の途中で失敗したときの応答は、費用が発生したかで分ける。発生前なら記録を消して 5xx を返し再送させ、発生後は失敗を記録して 2xx を返す（受信メールを LLM で処理する記事の実装例）

**コード例**:
```ts
// app/api/webhooks/github/route.ts
import { createHmac, timingSafeEqual } from 'node:crypto';

function isValidSignature(rawBody: string, signature: string | null, secret: string) {
  if (!signature) return false;
  const expected = Buffer.from(
    `sha256=${createHmac('sha256', secret).update(rawBody).digest('hex')}`,
  );
  const actual = Buffer.from(signature);
  return expected.length === actual.length && timingSafeEqual(expected, actual);
}

export async function POST(request: Request) {
  const secret = process.env.GITHUB_WEBHOOK_SECRET;
  if (!secret) return new Response('Webhook secret is not configured', { status: 500 });

  // Good: 受け取った本文のまま検証する
  const rawBody = await request.text();
  if (!isValidSignature(rawBody, request.headers.get('x-hub-signature-256'), secret)) {
    return new Response('Invalid signature', { status: 401 });
  }

  // 同じ配信を 2 回処理しない（delivery_id の一意制約に INSERT し、重複なら false を返す関数を用意する）
  const deliveryId = request.headers.get('x-github-delivery');
  if (!deliveryId) return new Response('Missing delivery id', { status: 400 });
  if (!(await claimDelivery(deliveryId))) return new Response('OK');

  const event = JSON.parse(rawBody);
  await enqueue(event); // 重い処理はキューに渡し、すぐに 2xx を返す
  return new Response('OK');
}

// Bad: パースし直した文字列は、送信側が署名した本文と一致しない
// const body = await request.json();
// isValidSignature(JSON.stringify(body), signature, secret);
```

`enqueue` と `claimDelivery` は利用するキューと DB に合わせて実装する。`enqueue` が失敗したら記録を消して 5xx を返し、再配信で処理できるようにする（消さないと、その配信は二度と処理されない）。Stripe など公式 SDK に検証関数があるサービスでは、自前の HMAC ではなく SDK に `rawBody` を渡す。

**アンチパターン**:
- 署名の不一致を調べるために、secret や署名の値をログに出す（ヘッダーの有無だけを出す）
- 検証の前に DB へ書き込む・外部 API を呼ぶ
- 「SELECT で無ければ INSERT」で重複を判定する（同時に届いた 2 件が両方通る。一意制約で判定する）

**出典引用**:
> "Make sure that the payload and headers are not modified before verification."
> ([Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries), セクション "Troubleshooting") ※2026-12-23に実際にfetch成功

> "JSON.parse したあと、またはフレームワークがパースしたオブジェクトを JSON.stringify し直して検証しない"
> ([Webhook の署名検証が 401 になるときに先に疑うところ（Next.js / Express）](https://zenn.dev/linqingwang/articles/f327efaec97b40), セクション "先に結論") ※2026-12-23に実際にfetch成功

**出典**:
- [route.js](https://nextjs.org/docs/app/api-reference/file-conventions/route) (Next.js 公式、Webhook を `request.text()` で受ける例) ※2026-12-23に実際にfetch成功
- [Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries) (GitHub 公式 docs、`X-Hub-Signature-256` の検証・定数時間の比較・検証前に本文を変えない) ※2026-12-23に実際にfetch成功
- [Request: text() method - MDN](https://developer.mozilla.org/en-US/docs/Web/API/Request/text) (MDN、本文が既に読まれている場合の `TypeError`) ※2026-12-23に実際にfetch成功
- [Webhook の署名検証が 401 になるときに先に疑うところ（Next.js / Express）](https://zenn.dev/linqingwang/articles/f327efaec97b40) (Zenn Waffo Pancake、401 のとき見る順と、ヘッダーを落とす転送ツール。決済サービス提供者による記事) ※2026-12-23に実際にfetch成功
- [Best practices for using webhooks](https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks) (GitHub 公式 docs、`X-GitHub-Delivery` によるリプレイ対策と再配信時の値) ※2026-12-25に実際にfetch成功
  > "To protect against replay attacks, you can use the X-GitHub-Delivery header to ensure that each delivery is unique per event."
  > (セクション "Use the X-GitHub-Delivery header")
- [Receiving email in a Next.js app: check the signature, survive retries, read the envelope](https://dev.to/faizydroid/receiving-email-in-a-nextjs-app-check-the-signature-survive-retries-read-the-envelope-f3o) (dev.to Faizan Ahmad、一意制約での重複防止と、費用の発生前後での応答の使い分け) ※2026-12-25に実際にfetch成功
  > "Once credits are spent, never ask for a retry."
  > (セクション "3. Delivery is at least once, so claim before you spend")

**バージョン**: Next.js App Router（Route Handlers）。署名の形式はサービスごとに異なる（コード例は GitHub）
**確信度**: 高（本文の受け方は Next.js 公式、検証の要件は GitHub 公式）
**最終更新**: 2026-12-25

---

### 17. シークレットで守る Route Handler（Cron など）は、環境変数が未設定なら先に拒否し、「未設定の環境でも 401 になる」ことをテストする

`` authorization !== `Bearer ${process.env.CRON_SECRET}` `` だけの比較は、`CRON_SECRET` が無い環境で期待値が文字列 `Bearer undefined` になり、それを送れば通る。シークレットの有無を条件の先頭で確かめ、無ければ拒否する。
ヘッダーなしのリクエストは 401 になるので、手元で軽く試しただけでは気づけない。設定が欠けた状態のテストを必ず入れる。

**根拠**:
- Vercel 公式 docs の Cron の例は `!cronSecret ||` を先に置き、`CRON_SECRET` が無い場合も拒否するよう求めている
- シークレットの未設定は、新しいプレビュー環境や、手順を飛ばしたセルフホスト環境で起こりうる
- `token !== process.env.API_KEY` の形も、未設定かつヘッダーなしなら `undefined !== undefined` が偽になり、認証なしで通る
- 比較は、両辺をハッシュ化して長さを揃えてから `timingSafeEqual` に渡すと定数時間になる

**コード例**:
```ts
// app/api/cron/route.ts
import { createHash, timingSafeEqual } from 'node:crypto';

const digest = (value: string) => createHash('sha256').update(value).digest();

// Good: ヘッダーかシークレットが無ければ、比較する前に拒否する
function isAuthorized(header: string | null, secret: string | undefined) {
  if (!header || !secret) return false;
  return timingSafeEqual(digest(header), digest(`Bearer ${secret}`));
}

export async function GET(request: Request) {
  if (!isAuthorized(request.headers.get('authorization'), process.env.CRON_SECRET)) {
    return new Response('Unauthorized', { status: 401 });
  }
  // ... ジョブ本体
  return Response.json({ ok: true });
}

// Bad: CRON_SECRET が無い環境では "Bearer undefined" で通る
// if (request.headers.get('authorization') !== `Bearer ${process.env.CRON_SECRET}`) {
//   return new Response('Unauthorized', { status: 401 });
// }
```

```ts
// app/api/cron/route.test.ts（Vitest）
import { afterEach, expect, test, vi } from 'vitest';
import { GET } from './route';

afterEach(() => vi.unstubAllEnvs());

test.each([undefined, 'Bearer undefined', 'Bearer wrong'])(
  'シークレット未設定なら %s を拒否する',
  async (authorization) => {
    vi.stubEnv('CRON_SECRET', undefined);
    const headers: HeadersInit = authorization ? { authorization } : {};
    const res = await GET(new Request('http://localhost/api/cron', { headers }));
    expect(res.status).toBe(401);
  },
);
```

**アンチパターン**:
- 非同期の認証関数を `await` せずに呼ぶ（例外は未処理の Promise になり、続く書き込みは止まらない。typescript-eslint の `no-floating-promises` で検出する）
- 認証を `try` の中に入れ、`catch` で下書き保存などの書き込みをする（認証エラーでも `catch` に来る）
- `if (process.env.VERCEL === '1')` のときだけ検証する（ほかのホストでは検証が無くなる）

**出典引用**:
> "In your handler, reject requests if CRON_SECRET is missing or the header doesn't match."
> ([Managing Cron Jobs](https://vercel.com/docs/cron-jobs/manage-cron-jobs), セクション "Securing cron jobs") ※2026-12-24に実際にfetch成功

> "変数がないとき、期待値は Bearer undefined という文字列そのものになります。"
> ([認証チェックは書いてある。それでも全員が通れる: API ルートがフェイルオープンする 6 つの形](https://qiita.com/manhnv/items/a02000618cda063b847e), セクション "1. シークレットが設定されていない") ※2026-12-24に実際にfetch成功

**出典**:
- [Managing Cron Jobs](https://vercel.com/docs/cron-jobs/manage-cron-jobs) (Vercel 公式、`CRON_SECRET` の検証例) ※2026-12-24に実際にfetch成功
- [no-floating-promises](https://typescript-eslint.io/rules/no-floating-promises/) (typescript-eslint 公式、`await` 忘れの検出。リポジトリの原稿で確認) ※2026-12-24に実際にfetch成功
- [認証チェックは書いてある。それでも全員が通れる: API ルートがフェイルオープンする 6 つの形](https://qiita.com/manhnv/items/a02000618cda063b847e) (Qiita manhnv、認証なしで通る 6 つの形と未設定時のテスト。静的解析ツール AuthWarden の開発者による記事) ※2026-12-24に実際にfetch成功

**バージョン**: Next.js App Router（Route Handlers）
**確信度**: 高（未設定時の拒否は Vercel 公式。ハンドラーの応答は Node.js 22 で確認）
**最終更新**: 2026-12-24

---
