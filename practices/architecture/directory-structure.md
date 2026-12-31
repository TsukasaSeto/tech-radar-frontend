# ディレクトリ構造のベストプラクティス

## ルール

### 1. `app/` にはルーティングとルート専用の部品を置き、機能のコードは `features/` にまとめる

複数のルートで使う機能は `features/<機能名>/`、機能に関係なく使う部品は `shared/` に置く。1 つのルートでしか使わない部品は、そのルートの `_components/` に置いてよい。

**根拠**:
- 機能ごとにまとまっていると、変更や削除の範囲が分かりやすい
- `_` で始まるフォルダはルーティングの対象外になる。`page` や `route` 以外のファイルは、`_` が無くても URL にならない
- 最初から細かく分けない。2 つ目のルートで使うときに、`_components/` から `features/` へ移す
- Feature-Sliced Design（FSD）を採用するなら、`app/` と `pages/` の名前が Next.js とぶつかるので、FSD 側を `_app/`、`_pages/` にする。すべての層を使う必要はない
- 依存してよい方向は [`module-boundary.md`](./module-boundary.md) #1、`'use client'` を付ける場所は [`nextjs/server-components.md`](../nextjs/server-components.md) #1 に従う

**コード例**:
```text
Good:
src/
├── app/
│   ├── _lib/dal/            # DB と API へのアクセス
│   └── dashboard/
│       ├── page.tsx         # 取得と組み立て
│       └── _components/     # この画面だけで使う部品
├── features/
│   └── posts/
│       ├── components/
│       ├── hooks/
│       └── index.ts         # 外に公開するものだけ
└── shared/
    ├── ui/                  # Button、Modal など
    └── lib/

Bad: 種類で分けると、1 つの機能の変更が全体に散らばる
src/
├── components/              # 全機能の部品
├── hooks/
└── utils/
```

**出典**:
- [Project Structure](https://nextjs.org/docs/app/getting-started/project-structure) (Next.js公式、private folder と colocation) ※2026-12-31 確認
- [Bulletproof React: Project Structure](https://github.com/alan2207/bulletproof-react/blob/master/docs/project-structure.md) (alan2207、機能ごとの構成) ※2026-12-31 確認
- [Usage with Next.js](https://feature-sliced.design/docs/guides/tech/with-nextjs) (Feature-Sliced Design公式、`_app` と `_pages`) ※2026-12-31 確認

**バージョン**: Next.js 13+（App Router）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. テスト・スタイル・型は、それを使うコードの近くに置く

部品のテスト、Storybook、CSS は、部品と同じディレクトリに置く。型も、使う機能の中に置く。複数の機能で本当に共有する型だけを `shared/types/` に置く。

**根拠**:
- 一緒に変わるファイルが近くにあると、更新と削除の漏れが減る
- 全機能の型を 1 つの `types/` に集めると、どの機能のものか分からなくなり、無関係な機能同士が結び付く
- Route Group は、URL を変えずに layout を分けたいときに使う。それぞれに `<html>` を返すルートの layout を置くと、グループをまたぐ移動はページ全体の再読み込みになる

**コード例**:
```text
Good:
features/auth/
├── components/LoginForm/
│   ├── LoginForm.tsx
│   ├── LoginForm.test.tsx
│   ├── LoginForm.stories.tsx
│   └── LoginForm.module.css
├── types.ts                       # この機能の型
└── index.ts

Bad:
src/
├── components/LoginForm.tsx
├── __tests__/LoginForm.test.tsx
├── styles/LoginForm.module.css
└── types/index.ts                 # 全機能の型
```

**出典**:
- [Colocation](https://kentcdodds.com/blog/colocation) (Kent C. Dodds、使う場所の近くに置く原則) ※2026-12-31 確認
- [Route Groups](https://nextjs.org/docs/app/api-reference/file-conventions/route-groups) (Next.js公式、複数のルート layout をまたぐ移動) ※2026-12-31 確認

**バージョン**: 全バージョン（Route Group は Next.js 13+）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. `index.ts` は機能の入口だけに置き、公開するものを名前で選んで書く

機能の外からは `features/<機能名>/index.ts` を通し、機能の中ではファイルを直接読む。部品や `components/` のような途中の階層には置かない。

**根拠**:
- 入口で公開するものを選んでおくと、内部の構成を変えても外に影響しない
- すべての階層に置くと、使わないモジュールまで読み込まれ、循環する依存も起きやすくなる。影響の大きさは構成で変わるので、分析ツールで前後を比べる（[`performance/bundle-size.md`](../performance/bundle-size.md) #2）
- `index.ts` を置くだけでは、内部のファイルを直接読む書き方を止められない。検査で止める（[`module-boundary.md`](./module-boundary.md) #2）
- サーバー専用の関数を公開するなら `index.server.ts` に分け、実装に `server-only` を付ける。ファイル名だけでは、ブラウザ側への混入を防げない
- 入口を置かず、ファイルを直接読む方針もある。1 つのプロジェクトで混ぜない

**コード例**:
```ts
// Good: features/auth/index.ts
export { LoginForm } from './components/LoginForm/LoginForm';
export { useAuth } from './hooks/useAuth';
export type { AuthUser } from './types';
```

```ts
// Bad: 内部用の部品まで、すべて公開される
export * from './components';
export * from './hooks';
export * from './utils';
```

**出典**:
- [Public API](https://feature-sliced.design/docs/reference/public-api) (Feature-Sliced Design公式、公開するものを選ぶ入口と注意点) ※2026-12-31 確認
- [How we optimized package imports in Next.js](https://vercel.com/blog/how-we-optimized-package-imports-in-next-js) (Vercel公式、バレルが読み込むモジュールの数) ※2026-12-31 確認
- [Bulletproof React: Project Structure](https://github.com/alan2207/bulletproof-react/blob/master/docs/project-structure.md) (alan2207、直接読む方針を勧める立場) ※2026-12-31 確認

**バージョン**: 全バージョン
**確信度**: 高
**最終更新**: 2026-12-31

---
