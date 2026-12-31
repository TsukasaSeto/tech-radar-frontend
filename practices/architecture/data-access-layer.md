# Data Access Layer（DAL）

データの読み書きを 1 か所に集め、認可と返す項目の選択を行う層。

> Server Action での入力検証は [`nextjs/server-actions.md`](../nextjs/server-actions.md) #4、キャッシュは [`nextjs/caching.md`](../nextjs/caching.md) を参照。

## ルール

### 1. データの読み書きは DAL の関数にまとめ、画面や Server Action から直接取得しない

DB と社内 API へのアクセスは `app/_lib/dal/` の関数だけが行う。読み取り（`post.ts`）と書き込み（`post.mutations.ts`）でファイルを分け、先頭に `import 'server-only'` を書く。

**根拠**:
- 取得の処理が画面に散らばると、認可と返す項目の絞り込みを忘れる場所が出る
- DB や API の形が変わっても、直す場所が DAL の中で済む
- `server-only` を付けると、Client Component から読み込んだときにビルドが失敗する
- キャッシュの方式は [`nextjs/caching.md`](../nextjs/caching.md) #4、付ける場所は #5 に従う。利用者ごとのデータは、セッションを確かめてからキャッシュする（同 #6）
- 既存の HTTP API に認可がそろっているなら、すべてを DAL に移す必要はない。新しく作る部分から適用する

**コード例**:
```ts
// Good: app/_lib/dal/post.ts
import 'server-only';
import { db } from '@/lib/db';

export type PostDTO = { id: string; title: string; body: string };

// 誰でも読める公開記事。認可を省いていることを、名前と検索条件で示す
export async function getPublicPost(slug: string): Promise<PostDTO | null> {
  return db.post.findFirst({
    where: { slug, published: true },
    select: { id: true, title: true, body: true },
  });
}
```

```tsx
// Bad: 非公開の記事も、内部用の項目も、そのまま画面に渡る
export default async function Page({ params }: PageProps<'/posts/[slug]'>) {
  const { slug } = await params;
  const post = await db.post.findFirst({ where: { slug } });
  return <PostView post={post} />;
}
```

**出典**:
- [Data Security](https://nextjs.org/docs/app/guides/data-security) (Next.js公式、新しいプロジェクトでは DAL を推奨) ※2026-12-31 確認
- [Creating a Data Access Layer](https://nextjs.org/docs/app/guides/authentication#creating-a-data-access-layer-dal) (Next.js公式) ※2026-12-31 確認
- [Next.jsの考え方 / Data Access Layer（DAL）— データの単一の出入り口](https://zenn.dev/akfm/books/nextjs-basic-principle) (akfm_sato)

**バージョン**: Next.js 15.5+（`PageProps`）
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. 保護するデータは DAL で必ず認可し、Proxy・ページ・Server Action の確認は補助にする

DAL の関数は、最初にセッションを確かめ、対象の持ち主やテナントの条件を検索条件に入れる。ほかの層で確かめていても省かない。

| 層 | 役割 |
|---|---|
| Proxy | Cookie の有無だけを見て、ログイン画面へ早めに送る（[`nextjs/middleware.md`](../nextjs/middleware.md) #1） |
| `layout.tsx` | 認可しない |
| `page.tsx` | セッションを確かめ、無ければログイン画面へ送る |
| Server Action、Route Handler | 認証と入力検証を行い、結果を画面や HTTP の応答に変える（[`nextjs/server-actions.md`](../nextjs/server-actions.md) #4） |
| DAL | 対象のデータを見てよいか、変えてよいかを決める |

**根拠**:
- ログインの確認だけでは、他人の ID を送られると他人のデータを返す。持ち主の条件を検索条件に入れると、確認を書き忘れにくい
- layout は画面遷移で再実行されない。子のページや並列ルートの描画も止められない
- DAL は独自の認可エラーを投げ、呼び出し側がリダイレクトや 401 に変える。`unauthorized()` と `forbidden()` は実験的な機能で、本番での利用は勧められていない
- 他人のデータへの応答は、「権限がない」ではなく「見つからない」にすると、存在を知られずに済む
- `verifySession()` を `cache()` で包むと、1 回の描画の中では 1 度だけ実行される。Server Action と Route Handler では、呼ぶたびに実行される
- 会員登録やパスワード再設定のように、ログイン前に使う処理では、連番の会員番号など推測できる値で個人データを引けるようにしない。回数の制限は時間を稼ぐだけで、認可の代わりにならない
- 別の利用者のセッションで取得を試すテストを書く（[`testing/unit-testing.md`](../testing/unit-testing.md) #4）

**コード例**:
```ts
// Good: app/_lib/dal/auth.ts
import 'server-only';
import { cache } from 'react';
import { cookies } from 'next/headers';
import { findSession } from '@/lib/session';

export const verifySession = cache(async () => {
  const token = (await cookies()).get('session')?.value;
  return token ? await findSession(token) : null; // 無効や期限切れなら null
});
```

```ts
// Good: app/_lib/dal/draft.ts
import 'server-only';
import { db } from '@/lib/db';
import { verifySession } from './auth';
import { AuthorizationError } from './errors';

export async function getMyDraft(id: string) {
  const session = await verifySession();
  if (!session) throw new AuthorizationError();
  return db.post.findUnique({
    where: { id, authorId: session.userId }, // 他人の下書きには一致しない
    select: { id: true, title: true, body: true },
  });
}
```

```tsx
// Good: ページは、結果を画面の動きに変える
export default async function Page({ params }: PageProps<'/drafts/[id]'>) {
  if (!(await verifySession())) redirect('/login');
  const draft = await getMyDraft((await params).id);
  if (!draft) notFound();
  return <DraftView draft={draft} />;
}
```

```ts
// Bad: ログインしていれば、誰の下書きでも読める
export async function getDraft(id: string) {
  if (!(await verifySession())) throw new AuthorizationError();
  return db.post.findUnique({ where: { id } });
}
```

**出典**:
- [How to implement authentication](https://nextjs.org/docs/app/guides/authentication#authorization) (Next.js公式、DAL での確認、layout での注意、`cache()` の範囲) ※2026-12-31 確認
- [unauthorized](https://nextjs.org/docs/app/api-reference/functions/unauthorized) (Next.js公式、実験的な機能) ※2026-12-31 確認
- [Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) (OWASP公式、対象ごとの権限の確認) ※2026-12-31 確認
- [認証基盤を入れても、APIから情報は抜ける。OAuth・NextAuth・Supabase・Cloudflareで認可が残る](https://zenn.dev/aeyesec/articles/d17f8a333b79c3) (Zenn、ログイン前の API を会員番号で順に引く実測) ※2026-11-22 確認

**バージョン**: Next.js 16+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. DAL の戻り値は、公開してよい項目だけを選んだオブジェクトにする

DB のレコードや API の応答を、そのまま返さない。返す項目を 1 つずつ選んだ DTO（受け渡し用のオブジェクト）を組み立てる。見てよい相手かどうかの確認（#2）とは別に行う。

**根拠**:
- Client Component に渡した props は、画面に出していない項目も含めて HTML に載る
- 型の注釈、`Pick`、`satisfies` は、実行時の値から項目を取り除かない
- `schema.parse()` の戻り値を使う方法もある。`z.object()` は定義していない項目を取り除くが、`z.looseObject()` と `catchall()` は残す
- 重複確認のように真偽だけが要る処理では、真偽だけを返す

**コード例**:
```ts
// Good: app/_lib/dal/user.ts
import 'server-only';
import { db } from '@/lib/db';
import { verifySession } from './auth';
import { AuthorizationError } from './errors';

export type AccountDTO = { id: string; name: string; avatarUrl: string | null };

export async function getMyAccount(): Promise<AccountDTO> {
  const session = await verifySession();
  if (!session) throw new AuthorizationError();
  const user = await db.user.findUniqueOrThrow({ where: { id: session.userId } });
  return { id: user.id, name: user.name, avatarUrl: user.avatarUrl };
}
```

```ts
// Bad: 型は合っていても、passwordHash などが値に残ったまま返る
export async function getMyAccount(): Promise<AccountDTO> {
  const session = await verifySession();
  if (!session) throw new AuthorizationError();
  return db.user.findUniqueOrThrow({ where: { id: session.userId } });
}
```

**出典**:
- [Using Data Transfer Objects](https://nextjs.org/docs/app/guides/authentication#using-data-transfer-objects-dto) (Next.js公式) ※2026-12-31 確認
- [Next.js Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Nextjs_Security_Cheat_Sheet.html) (OWASP公式、ブラウザへ渡すデータの制限) ※2026-12-31 確認
- [Defining schemas: Objects](https://zod.dev/api#objects) (Zod公式、定義していない項目の扱い) ※2026-12-31 確認

**バージョン**: Next.js 16+（コード例は Prisma）
**確信度**: 高
**最終更新**: 2026-12-31

---
