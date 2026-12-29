# ディレクトリ構造のベストプラクティス

## ルール

### 1. 機能（feature）単位でコードをグループ化し、`app/` はルーティング専用に保つ

グローバルな `components/`・`hooks/`・`utils/` の代わりに、
機能ごとのディレクトリにコードをまとめる（Feature-Sliced Design）。
`app/` ディレクトリにはルーティング定義と、`_` 付きの private フォルダ（ルート専用の `_components/`、DAL を置く `_lib/dal/` など。ルーティング対象外）だけを置き、ビジネスロジック・UI コンポーネントは `features/` または `_components/` に置く。

**根拠**:
- 機能に関連するすべてのファイルが一箇所にあり、削除・変更が容易
- 機能をまたぐ依存関係が明確になり、意図しない結合を防ぐ
- 機能のオーナーシップが明確になりチームのスケーラビリティが向上する
- `app/page.tsx` に `'use client'` を置くと、そのモジュールと、そこから import するコンポーネントがすべてクライアントバンドルに入る（境界はモジュールの依存関係で決まり、`children` として渡した Server Component はサーバーのまま）。`'use client'` はステートを持つリーフコンポーネントまで押し下げる
- `app/_lib/dal/` 配下の DAL ファイル先頭に `import 'server-only'` を置くと、クライアント側への誤インポートをビルド時に検出できる（DAL の詳細は [`data-access-layer.md`](./data-access-layer.md) #1）
- `index.ts` パブリック API は「承認済みシンボルのみを export」とし、クライアントフックが Server Component のバレルに混入しないよう管理する

**コード例**:
```
src/
├── app/                    # ルーティング定義 + private フォルダのみ（ビジネスロジック禁止）
│   ├── _lib/
│   │   └── dal/            # DAL（先頭に import 'server-only'）。_ 付きなのでルーティング対象外
│   ├── (auth)/             # 認証ルートグループ
│   │   ├── login/
│   │   │   ├── page.tsx   # データ取得 + 組み立てのみ
│   │   │   └── _components/  # このルート専用コンポーネント
│   │   └── register/
│   ├── dashboard/
│   └── api/
├── features/               # 機能単位のコード（ドメインロジック）
│   ├── auth/               # 認証機能
│   │   ├── components/     # auth専用コンポーネント
│   │   │   ├── LoginForm.tsx
│   │   │   └── RegisterForm.tsx
│   │   ├── hooks/          # auth専用フック
│   │   │   └── useAuth.ts
│   │   ├── actions/        # auth専用 Server Actions
│   │   │   └── auth.ts
│   │   └── index.ts        # パブリックAPI（公開するものだけ export）
│   ├── users/              # ユーザー機能
│   │   ├── components/
│   │   ├── hooks/
│   │   └── index.ts
│   └── posts/              # 投稿機能
│       ├── components/
│       ├── hooks/
│       └── index.ts
├── shared/                 # 複数機能で共有
│   ├── components/         # Button, Modal, Input など汎用UI
│   ├── hooks/              # useDebounce, useLocalStorage など汎用フック
│   ├── lib/                # db, auth, email などのライブラリ設定
│   └── types/              # 共有型定義
└── test/                   # テスト設定
    ├── setup.ts
    └── mocks/
```

**出典**:
- [Feature-Sliced Design](https://feature-sliced.design/) (Feature-Sliced Design公式)
- [Next.js Docs: Project Structure](https://nextjs.org/docs/app/getting-started/project-structure) (Next.js公式)
- [Next.jsのディレクトリ構成：2026年版ベストプラクティス](https://zenn.dev/yutabeee/articles/nextjs-directory-structure-2026) (Zenn、`app/` routing-only・`use client` leaf push・`server-only` DAL 保護) ※2026-06-06 fetch

**バージョン**: Next.js 13+（`import 'server-only'` は Next.js 13.4+）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 2. `index.ts` バレルファイルで機能のパブリック API を定義する

各機能ディレクトリに `index.ts` を置き、外部に公開するものだけを再エクスポートする。
機能内部の実装詳細を外部から直接インポートさせない。`index.ts` を置くだけでは深いインポートは防げないので、lint で強制する（[`module-boundary.md`](./module-boundary.md) #4）。どの単位に `index.ts` を置くかは #5 に従う。

**根拠**:
- 機能の境界が明確になり、内部実装を変えても外部への影響が限定される
- インポートパスが短くなる（`features/auth` で済む）
- 「何が公開 API か」が `index.ts` を見るだけで分かる

**コード例**:
```ts
// features/auth/index.ts - パブリック API のみ公開
export { LoginForm } from './components/LoginForm';
export { RegisterForm } from './components/RegisterForm';
export { useAuth } from './hooks/useAuth';
export type { AuthUser, AuthError } from './types';
// 内部実装（AuthFormField, validatePassword など）は export しない

// features/posts/index.ts
export { PostList } from './components/PostList';
export { PostCard } from './components/PostCard';
export { usePost } from './hooks/usePost';
export type { Post, CreatePostInput } from './types';

// 利用側: 機能のパブリック API からインポート
import { LoginForm, useAuth } from '@/features/auth';
import { PostList } from '@/features/posts';

// Bad: 内部実装への直接インポート
import { AuthFormField } from '@/features/auth/components/AuthFormField';  // 内部詳細
```

**出典**:
- [Bulletproof React: Project Structure](https://github.com/alan2207/bulletproof-react) (Alan Alickovic)

**バージョン**: TypeScript 5+, Next.js 13+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 3. Feature-Sliced Design の7層レイヤーを意識して配置する

FSD（Feature-Sliced Design）では `app > pages > widgets > features > entities > shared` の階層を定義する。
Next.js App Router 環境では `app/` がルーティング層を担うため、残りの層を `src/` 以下に明示的に配置する。
各層は自分より下位の層にのみ依存でき、同一層・上位層への依存は禁止する。

**根拠**:
- 層の制約により依存の方向が一意に定まり、スパゲッティ依存が発生しない
- 新機能追加時にどの層に置くべきかの判断基準が明確になる
- チームが共通の語彙（"これは entity か feature か"）で議論できる

**コード例**:
```
src/
├── app/            # Next.js App Router のルーティング定義（FSD の層ではない）
├── _app/           # FSD App 層（プロバイダー・グローバル設定）。Next.js の app/ と衝突するためリネーム
├── _pages/         # FSD Pages 層（widget/feature を組み合わせる）。src/pages/ は Pages Router と解釈されるためリネーム
│   └── dashboard/
│       └── ui/DashboardPage.tsx
├── widgets/        # 独立した大きなUIブロック（ヘッダー・サイドバーなど）
│   └── sidebar/
├── features/       # ユーザーシナリオ単位（認証・投稿作成など）
│   └── auth/
├── entities/       # ビジネスエンティティ（User・Post・Order など）
│   └── user/
│       ├── model/  # 型・ストア・セレクター
│       └── ui/     # エンティティUI（UserAvatar など）
└── shared/         # 再利用可能なインフラ（UI kit・lib・api）
    ├── ui/
    ├── lib/
    └── api/

// Good: features は entities に依存できる
// features/auth/hooks/useAuth.ts
import { type User } from '@/entities/user';

// Bad: entities が features に依存
// entities/user/model/user.ts
import { useAuthStore } from '@/features/auth'; // 上位層への依存 NG
```

上の構成例で FSD 側のレイヤーを `_app/` / `_pages/` としているのは、`app/` と `pages/` という名称が Next.js 自身のルーティング機構と衝突するため（`src/pages/` に置いたファイルは Pages Router のルートとして扱われる）。パスエイリアスは `src/*` に向けて衝突を避ける。また Server/Client Component が混在する構成では、各スライスの公開 API を `index.ts`（クライアントから見える範囲）と `index.server.ts`（サーバー専用モジュールを含む範囲）の2つに分けることで、サーバー専用コードがクライアントバンドルへ混入してビルドエラーになる事故を防げる。

```
src/
├── _app/            # FSD App層（Next.js の app/ と名前が衝突するためリネーム）
├── _pages/           # FSD Pages層（同上）
│   └── product-details/
│       ├── index.ts         # クライアントから見える公開API
│       └── index.server.ts  # サーバー専用モジュールを含む公開API
```

**出典**:  
- [Feature-Sliced Design: Reference](https://feature-sliced.design/docs/reference/layers) (Feature-Sliced Design公式 / 2023)
- [FSD（Feature-Sliced Design）の基本とNext.jsでの使い方](https://qiita.com/uhooi/items/9d63a800a939de66dfbc) (Qiita、Next.js App Router との命名衝突回避と index.ts/index.server.ts によるサーバー/クライアント分離) ※2026-08-06に実際にfetch成功

**バージョン**: Next.js 13+, TypeScript 5+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 4. コロケーション原則：関連ファイルはコンポーネントと同じディレクトリに置く

コンポーネントのテスト・スタイル・型・Storybook ファイルは、
そのコンポーネントと同じディレクトリに置く（コロケーション）。
グローバルな `__tests__/` や `styles/` ディレクトリへの分散を避ける。

**根拠**:
- コンポーネントを削除するときに関連ファイルが見つけやすく、削除漏れが防げる
- ファイルの関連性がディレクトリ構造から一目で分かる
- Kent C. Dodds の「Place code as close to where it's relevant as possible」原則に基づく
- App Router では `_` プレフィックスの private フォルダ（例: `_components/`）を使うとルーティング対象から除外されつつルート専用コンポーネントをコロケーションできる。`(main)` のような route group と組み合わせることで、URL に影響を与えずルート単位のグルーピングと共有コンポーネントの分離を両立できる
- route group は、URL を変えずに layout を分けたいときに使う（公開ページと管理画面など）。それぞれにルートの layout（`<html>` を返すもの）を置くと、グループをまたぐ遷移はページ全体の再読み込みになる

**コード例**:
```
// Good: コロケーション
features/auth/components/LoginForm/
├── LoginForm.tsx          # コンポーネント本体
├── LoginForm.test.tsx     # ユニットテスト
├── LoginForm.stories.tsx  # Storybook
└── LoginForm.module.css   # スコープ付きCSS (CSS Modules使用時)
// index.ts は置かない（公開境界は features/auth/index.ts。#5 参照）

// Bad: グローバルに分散
src/
├── components/LoginForm.tsx
├── __tests__/LoginForm.test.tsx   # 離れた場所にテスト
├── stories/LoginForm.stories.tsx  # 離れた場所に Story
└── styles/LoginForm.module.css    # 離れた場所にスタイル
```

**出典**:
- [Colocation](https://kentcdodds.com/blog/colocation) (Kent C. Dodds / 2019)
- [Testing Library: Colocation](https://testing-library.com/docs/guiding-principles) (Testing Library公式)
- [大規模Next.js App Router、ゼロから始める「Colocation」フォルダ設計術](https://qiita.com/DaokFrontier/items/a6aaef79544131cb2707) (Qiita DaokFrontier、`_components` private フォルダ + route group の組み合わせパターン) ※2026-08-03に実際にfetch成功
  > "特定の機能やページに関連するすべてのファイルが近くにあるため、コードを追いかける手間が省けます"
  > (セクション "Colocationのメリット")
- [Route Groups](https://nextjs.org/docs/app/api-reference/file-conventions/route-groups) (Next.js公式、複数のルート layout をまたぐ遷移は再読み込みになる) ※2026-12-29 確認

**バージョン**: React 18+, TypeScript 5+, Next.js App Router
**確信度**: 高
**最終更新**: 2026-12-29

---

#### 追加根拠 (2026-05-16) — ルール4「コロケーション原則：関連ファイルはコンポーネントと同じディレクトリに置く」

新たに以下の記事でコロケーション + バレルインポートのより具体的な実装パターンが示された:
- [Next.js App Router × コロケーション × バレルインポートで実現する、AI時代の人間との協働開発](https://qiita.com/masakinihirota/items/ffce9f02e066f52d4d97) (Qiita masakinihirota / 2026-05-16) ※2026-05-16に実際にfetch成功

**出典引用**:
> 「巨大なモノリシックアプリを構築するのではなく、小さくて自己完結したミニアプリを組み合わせて全体を作ります。」
> (セクション "主要な設計思想")

App Router 環境でのコロケーションを強化する具体的な追加パターン:

**ファイル命名規則（サフィックスによる役割分離）**:
```
features/home/
├── home.view.tsx        # 純粋なUI表示（propsのみ受け取る）
├── home.container.tsx   # データ取得・状態管理
├── home.logic.ts        # ビジネスロジック
├── home.hook.ts         # カスタムReact Hook
├── home.types.ts        # 型定義
├── home.logic.test.ts   # ユニットテスト
└── index.ts             # 公開API（バレル）
```

**`@barrel-type` アノテーションで Server/Client 境界を明示**:
```typescript
// src/components/home/index.ts
// @barrel-type: server    ← Server Component のみ
// @barrel-type: client    ← Client Component のみ（"use client"付き）
// @barrel-type: mixed     ← 両方が混在（AIへの警告を含む）
export { HomeHeader } from './home-header';
export { HomeTabs } from './home-tabs';
```

機能の外からの深いインポートパス（`@/components/home/home-tabs/home-tabs-skeleton`）を禁止し、
外からは機能の `index.ts` 経由のみに限定することで内部リファクタリング時の影響を最小化する（機能の内部では直接参照する。`index.ts` を置く単位は #5、強制は lint で行う）。
AI協働開発時は「`src/components/home/` を修正して。公開APIは `home/index.ts`」という指示で
Claude の参照対象を絞り込め、関係ないファイルへの変更提案が減少する。

**確信度**: 既存（高）→ 高（App Router 固有のServer/Client境界管理パターンを追加）

---

### 5. バレルエクスポート（index.ts）の過剰使用を避ける

`index.ts` を機能の境界（features/・shared/）にのみ配置し、
すべてのサブディレクトリに再帰的に作成しない。
過剰なバレルエクスポートはビルドツールの Tree Shaking 効率を下げ、循環依存の温床になる。

`index.ts` を置く公開境界は次の単位に限る。境界の外からは `index.ts` 経由で参照し、境界の内側ではファイルを直接参照する。
- `features/<name>/` と `shared/` の各スライス（#2）
- ルートにコロケーションした Container 単位の `_containers/<name>/`（#6。Container だけを公開する）
- コンポーネント単位のディレクトリ（`LoginForm/index.ts` など）には置かない

**根拠**:
- すべてのディレクトリに `index.ts` を置くと、バンドラーが不要なモジュールをすべて解析する
- 内部のバレルを削除して、全ページ共有のチャンクが半分になった事例がある。削除の前後を `next analyze`（`performance/bundle-size.md` #2）で比べ、効果を確かめる
- 循環インポートが `index.ts` を経由して検出しにくくなる
- Vercel の調査では、過剰なバレルファイルが Next.js のコールドスタート時間を増加させると報告されている

**コード例**:
```ts
// Good: 機能境界のみに index.ts を置く
// features/auth/index.ts (OK - 外部公開APIの境界)
export { LoginForm } from './components/LoginForm/LoginForm';
export { useAuth } from './hooks/useAuth';

// features/auth/components/index.ts (不要)
// features/auth/components/LoginForm/index.ts (不要 - 直接参照で十分)

// Bad: すべての階層に index.ts を作る
// features/auth/components/index.ts
export { LoginForm } from './LoginForm';
export { RegisterForm } from './RegisterForm';
export { ForgotPasswordForm } from './ForgotPasswordForm';
// → 内部コンポーネントの変更がすべてここを通過し、循環依存の発見が遅れる

// tsconfig.json でパスエイリアスを使い直接参照する
// {
//   "paths": { "@/features/*": ["./src/features/*"] }
// }
import { LoginForm } from '@/features/auth'; // 境界のみ経由
```

```js
// eslint.config.js: 削除したバレルへの import を禁止し、元に戻るのを防ぐ
// paths は完全一致なので '@/components/atoms/Button' は使える（patterns に書くと配下まで禁止される）
export default [
  {
    rules: {
      'no-restricted-imports': ['error', {
        paths: [{ name: '@/components/atoms', message: "'@/components/atoms/Button' のように直接 import する" }],
      }],
    },
  },
];
```

**出典**:
- [Barrel files and why you should avoid them](https://marvinh.dev/blog/speeding-up-javascript-ecosystem-part-7/) (Marvin Hagemeister / 2023)
- [Vercel: How we optimized Next.js cold starts](https://vercel.com/blog/how-we-optimized-package-imports-in-next-js) (Vercel公式 / 2023)
- [Next.js (Turbopack) のバンドルサイズを元の半分まで削減した話](https://zenn.dev/aldagram_tech/articles/nextjs-bundle-size-reduction) (Zenn、内部バレルの削除と計測) ※2026-05-06 fetch

**バージョン**: Next.js 13+, TypeScript 5+
**確信度**: 高
**最終更新**: 2026-12-29

---

#### 追加根拠 (2026-05-06) — ルール5「バレルエクスポート（index.ts）の過剰使用を避ける」

新たに以下の記事/ドキュメントで同じプラクティスが推奨された:
- [なぜ大規模ではバレルエクスポートが使えないのか](https://zenn.dev/fujishu/articles/c7c7799140b488) (Zenn fujishu / 2026) ※2026-05-06に実際にfetch成功
- [Bulletproof React: Project Structure](https://raw.githubusercontent.com/alan2207/bulletproof-react/master/docs/project-structure.md) (alan2207 / masterブランチ) ※2026-05-06に実際にfetch成功

Zenn記事が数学的根拠と実測データを提示: 1ファイルが barrel から import するとき取り込まれる不要モジュールの割合は (N - k) / N（Nはモジュール総数、kは実際に必要なモジュール数）。プロジェクト規模が大きくなるほどNが増大し、オーバーヘッド率が1に収束する。実測でバレルexport 使用時のコンパイル 7.44s vs 直接インポート 5.98s（1.55秒 = 約21%改善）。Bulletproof React公式ドキュメントも「barrel filesを使わずにファイルを直接インポートすること」を明示推奨し、Viteのtree-shakingを有効に維持する目的で feature 内部は直接パス参照を原則にしている。

**確信度**: 既存（高）→ 高（数学的根拠 + 実測コンパイル時間 + 公式ガイド実証済み）

---

### 6. Server Component 配下では Container/Presentational パターンで「データ取得」と「表示」を分離する

async な Server Component は Vitest / Jest でのユニットテストに対応しておらず（Next.js 公式は E2E テストを勧めている）、Storybook も `experimentalRSC`（実験的）で描画はできるが、DAL やファイルシステムなどサーバー資源に触れる部分はモックが必要になる。そのため Server Component を直接ユニットテスト・ビジュアル確認するのは手間がかかる。
そこで **DAL 呼び出しなどサーバ処理を担う Container** と **props を受け取って表示するだけの Presentational** に明示的に分離し、Presentational 側をテスト・Storybook の対象にする。
Container 配下は `_containers/<name>/` でコロケーションし、`index.tsx` から Container のみを再エクスポートして外部公開窓口とする（#5 の公開境界の 1 つ）。

**根拠**:
- async Server Component は Vitest / Jest で直接テストできず、Storybook の RSC 対応も実験的でデータアクセス層のモックが前提になる。純粋表示部だけを Client Component（または props 受け取りの関数コンポーネント）として切り出すと、モックなしでテスト・カタログ化できる
- Container には DAL 呼び出し（§Data Access Layer）が集約され、Presentational は副作用フリーで「props → JSX」の純粋関数として扱える
- ディレクトリ名 `_containers/` のアンダースコア prefix によりルーティング対象から除外され、`page.tsx` / `layout.tsx` と並べて配置しても URL を汚染しない
- `index.tsx` 経由でのみ Container を公開し、lint（`eslint-plugin-import-access` や Biome の `noPrivateImports`）と組み合わせると、`presentational.tsx` への外部 import を機械的に禁止できる（`index.tsx` だけでは禁止できない）

**コード例**:
```
// Good: _containers/<name>/ にコロケーション
app/posts/[postId]/
├── page.tsx
├── layout.tsx
└── _containers/
    ├── post/
    │   ├── index.tsx          # Container を re-export（外部公開窓口）
    │   ├── container.tsx      # DAL 呼び出しなどサーバ処理
    │   └── presentational.tsx # props を受けて表示するだけ
    └── user-profile/
        ├── index.tsx
        ├── container.tsx
        └── presentational.tsx
```

```tsx
// Good: container.tsx — サーバ処理のみ
import { getPost } from '@/app/_lib/dal/post';
import { PostPresentational } from './presentational';

export async function PostContainer({ postId }: { postId: string }) {
  const post = await getPost(postId); // DAL 経由
  return <PostPresentational post={post} />;
}

// Good: presentational.tsx — props を受けて表示するだけ（テスト・Storybook 対象）
type Props = { post: { title: string; body: string } };
export function PostPresentational({ post }: Props) {
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
    </article>
  );
}

// Good: index.tsx — Container のみ公開
export { PostContainer } from './container';

// Bad: page.tsx で DAL 呼び出しと JSX を混在させ、Storybook も書けない
export default async function Page({ params }: { params: Promise<{ postId: string }> }) {
  const { postId } = await params;
  const post = await getPost(postId);
  return <article><h1>{post.title}</h1><p>{post.body}</p></article>;
}
```

**アンチパターン**:
- Presentational を外部から直接 import してしまい、Container 経由の責務分離が崩れる（`eslint-plugin-import-access` や Biome の `noPrivateImports` で防ぐ）
- Presentational 側に DAL 呼び出しや `cookies()` などのサーバ専用 API を持ち込み、テスト可能性が失われる
- `_containers/` を作らず、`page.tsx` 1 ファイル内でデータ取得と表示を混在させる（Server Component なのでテスト困難）

**出典**:
- [Next.jsの考え方 / Container/Presentational パターン](https://zenn.dev/akfm/books/nextjs-basic-principle) (akfm_sato)
- [Storybook Docs: Storybook for Next.js with Webpack — React Server Components (RSC)](https://storybook.js.org/docs/get-started/frameworks/nextjs#react-server-components-rsc) (Storybook 公式、10.6。`experimentalRSC` は実験的で、ストーリーを Suspense で包んでブラウザで描画する。サーバー資源に触れる場合はデータアクセス層のモックが必要。`@storybook/nextjs-vite` も同じ) ※2026-10-25 確認
  > "Note that wrapping your server components in Suspense does not help if your server components access server-side resources like the file system or Node-specific libraries. To work around this, you'll need to mock out your data access layer"
- [Next.js Docs: How to set up Vitest with Next.js](https://nextjs.org/docs/app/guides/testing/vitest) (Next.js 公式、async Server Component は Vitest が未対応で E2E テストを勧める。Jest のガイドも同じ) ※2026-10-25 確認
  > "Since `async` Server Components are new to the React ecosystem, Vitest currently does not support them."

**取り込み元**: 別プロジェクト sstf-5461-admin-app チームドキュメント (2026-05-16 手動取り込み、akfm_sato 氏の Zenn book を原典として参照)

**バージョン**: Next.js 16+
**確信度**: 中（非公式の書籍 1 冊が出典）
**最終更新**: 2026-10-25
