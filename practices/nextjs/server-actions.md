# Next.js Server Actions のベストプラクティス

> データの読み書きと認可の置き場所は [`architecture/data-access-layer.md`](../architecture/data-access-layer.md) を参照。

## ルール

### 1. アプリの画面からの変更は Server Actions、外部から呼ばれる窓口は Route Handler にする

| 呼び出し元 | 使うもの |
|---|---|
| 自分のアプリのフォームやボタン | Server Actions |
| 外部サービスの Webhook、公開 API、モバイルアプリ | Route Handler |
| 画面に表示するデータの取得 | Server Component（DAL を直接呼ぶ） |

**根拠**:
- Server Actions なら、API の定義と `fetch` を書かずに、型の付いた関数として呼べる
- Action の ID はビルドで変わりうる。外部に公開する、安定した窓口には使えない
- Server Actions は 1 つずつ順番に実行される。並列に取得したいデータの読み込みには向かない
- Server Component のフォームに渡した Action は、JavaScript を読み込む前でも送信できる

**コード例**:
```tsx
// app/users/new/page.tsx — Good: 画面からの変更は Action を渡すだけ
import { createUserAction } from '@/app/_actions/user';

export default function NewUserPage() {
  return (
    <form action={createUserAction}>
      <input name="name" required />
      <button>作成</button>
    </form>
  );
}

// Bad: 自分の画面からしか呼ばないのに、API を作って fetch する
// await fetch('/api/users', { method: 'POST', body: JSON.stringify({ name }) });
```

Action の中身に必要な検証は #4 を参照。

**出典**:
- [Mutating Data](https://nextjs.org/docs/app/getting-started/mutating-data) (Next.js公式、Server Functions の呼び出し方と順次実行) ※2026-12-29 確認
- [Backend for Frontend](https://nextjs.org/docs/app/guides/backend-for-frontend) (Next.js公式、Route Handler を使う場面) ※2026-12-29 確認

**バージョン**: Next.js 14+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. フォームの結果は `useActionState` で受け取り、入力値も返して `defaultValue` に渡す

`<form action>` に渡した関数が例外なく終わると、React は入力欄を `defaultValue` に戻す。入力エラーを戻り値で返したときも消えるので、送られた値も一緒に返す。

**根拠**:
- 編集画面では、保存した後に古い値や空欄へ戻り、もう一度押すとその値が送られる。保存後の値を `defaultValue` に渡すか、`redirect()` で画面を離れる
- 入力エラーのように予想できる失敗は戻り値で、予想外の失敗は例外で扱う
- `useActionState` に渡す Action は、第 1 引数に前回の状態、第 2 引数に `FormData` を受け取る
- `register` で値を直接書き込むライブラリ（React Hook Form など）を `<form action>` と組み合わせたときも、同じことが起きる

**コード例**:
```ts
// app/_actions/item.ts
'use server';
import { redirect } from 'next/navigation';
import { z } from 'zod';
import { verifySession } from '@/app/_lib/dal/auth';
import { saveTitle } from '@/app/_lib/dal/item.mutations'; // 対象の項目への権限は DAL で確かめる

const Input = z.object({ id: z.uuid(), title: z.string().trim().min(1).max(100) });
export type EditState = { title: string; error?: string };

export async function updateTitle(_prev: EditState, formData: FormData): Promise<EditState> {
  if (!(await verifySession())) redirect('/login');
  const raw = formData.get('title');
  const parsed = Input.safeParse({ id: formData.get('id'), title: raw });
  if (!parsed.success) {
    return { title: typeof raw === 'string' ? raw : '', error: '1〜100 文字で入力してください' };
  }
  const saved = await saveTitle(parsed.data.id, parsed.data.title);
  return { title: saved.title };
}
```

```tsx
// app/items/[id]/edit-form.tsx
'use client';
import { useActionState } from 'react';
import { updateTitle } from '@/app/_actions/item';

export function EditForm({ id, initialTitle }: { id: string; initialTitle: string }) {
  const [state, action, pending] = useActionState(updateTitle, { title: initialTitle });
  return (
    <form action={action}>
      <input type="hidden" name="id" value={id} />
      <label>
        題名
        <input name="title" defaultValue={state.title} aria-invalid={Boolean(state.error)} />
      </label>
      {state.error && <p role="alert">{state.error}</p>}
      <button disabled={pending}>保存</button>
    </form>
  );
}

// Bad: 最初の値のままにする（保存した後に、古い値へ戻る）
// <input name="title" defaultValue={initialTitle} />
```

**出典**:
- [`<form>`](https://react.dev/reference/react-dom/components/form) (React公式、Action の後のリセットと値の残し方) ※2026-12-29 確認
- [useActionState](https://react.dev/reference/react/useActionState) (React公式) ※2026-12-29 確認
- [React Hook Formの値が送信後に消えるのは、React 19がform.reset()を呼ぶから](https://zenn.dev/matsutake_prgrm/articles/value-and-defaultvalue-are-different) (Zenn、React Hook Form と `<form action>` の組み合わせで `form.reset()` が全項目を空に戻した実測と `redirect()` での回避) ※2026-11-16に実際にfetch成功

**バージョン**: Next.js 15+、React 19+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. 楽観的更新では確定した値を 1 か所に置き、同じ更新が二度適用されても結果が変わらないようにする

`useOptimistic` には、サーバーから届いた props を渡す。サーバーへは「反転」ではなく「この状態にする」と伝える。

**根拠**:
- Action の途中で props が変わると、React は新しい値に対して更新関数をもう一度呼ぶ。単純に 1 を足す書き方だと、反映済みの値にさらに足してしまう
- 同じデータを `useState` でも持つと、楽観的な分と確定した分が両方表示される
- 失敗すると、表示は確定した値に戻る。戻った理由は別に表示する

**コード例**:
```tsx
'use client';
import { startTransition, useOptimistic } from 'react';
import { setLike } from '@/app/_actions/post'; // Action の中で updateTag し、新しい post が props で届く

type Post = { id: string; liked: boolean; likeCount: number };

export function LikeButton({ post }: { post: Post }) {
  const [optimistic, setOptimistic] = useOptimistic(post, (state, liked: boolean) =>
    // Good: すでにその状態なら何もしない
    state.liked === liked ? state : { ...state, liked, likeCount: state.likeCount + (liked ? 1 : -1) },
  );

  function onClick() {
    const liked = !optimistic.liked;
    startTransition(async () => {
      setOptimistic(liked);
      await setLike(post.id, liked);
    });
  }

  return (
    <button onClick={onClick} aria-pressed={optimistic.liked}>
      いいね {optimistic.likeCount}
    </button>
  );
}

// Bad: 無条件に足す（props に反映済みだと二重に数える）
// (state) => ({ ...state, liked: true, likeCount: state.likeCount + 1 })
```

**出典**:
- [useOptimistic](https://react.dev/reference/react/useOptimistic) (React公式、更新関数が再び呼ばれる条件) ※2026-12-29 確認
- [useOptimistic を導入して、結局外した話](https://zenn.dev/ysaya_dev/articles/useoptimistic2) (Zenn、手動 state 管理との二重カウントの事例) ※2026-05-31 fetch

**バージョン**: Next.js 15+、React 19+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. Server Action の中で、認証・入力検証・対象への認可を毎回行う

Server Action は、誰でも直接 POST できる公開の窓口になる。画面でボタンを隠しても、Proxy やページで確かめていても、Action の中で確かめ直す。

**根拠**:
- ログインしているかだけを見ると、他人の ID を送って他人のデータを操作できる。対象の持ち主か、操作の権限があるかは DAL で確かめる
- 引数の TypeScript の型は、実行時には守られない。Zod などで検証し、受け付ける項目だけを取り出す
- hidden フィールドの `userId` や `role` は書き換えられる。本人の ID はセッションから取る
- ログインや新規登録のように認証前に呼ぶ Action でも、入力検証と回数の制限は要る
- DB の行単位の制御（RLS）は、DAL の漏れに備える追加の守り。使うなら、クエリと同じトランザクションの中で利用者の ID を設定する。テーブルの所有者には `FORCE ROW LEVEL SECURITY` を付けないと効かず、`BYPASSRLS` を持つロールには効かない

**コード例**:
```ts
// app/_actions/document.ts
'use server';
import { updateTag } from 'next/cache';
import { redirect } from 'next/navigation';
import { z } from 'zod';
import { verifySession } from '@/app/_lib/dal/auth';
import { deleteDocument } from '@/app/_lib/dal/document.mutations';

// Good
export async function deleteDocumentAction(rawId: unknown): Promise<void> {
  if (!(await verifySession())) redirect('/login'); // 認証
  const id = z.uuid().parse(rawId); // 入力検証
  await deleteDocument(id); // 対象への認可は DAL
  updateTag('documents');
}

// Bad: ログインしていれば、誰の文書でも消せる
// export async function deleteDocumentAction(id: string) {
//   if (!(await verifySession())) redirect('/login');
//   await db.document.delete({ where: { id } });
// }
```

```ts
// app/_lib/dal/document.mutations.ts
import 'server-only';
import { verifySession } from './auth';

export async function deleteDocument(id: string) {
  const session = await verifySession();
  if (!session) throw new Error('Unauthenticated');
  // 持ち主の条件を WHERE に入れ、他人の文書には一致させない
  const { count } = await db.document.deleteMany({ where: { id, ownerId: session.userId } });
  if (count === 0) throw new Error('Document not found');
}
```

`unauthorized()` と `forbidden()` を使うと 401 と 403 の画面を出せるが、`experimental.authInterrupts` が要る実験的な機能なので、例では使っていない。

**出典**:
- [Data Security](https://nextjs.org/docs/app/guides/data-security) (Next.js公式、Server Action の認証・認可・入力検証) ※2026-12-29 確認
- [OWASP Cheat Sheet Series: Next.js Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/commit/057627b3df718979f972bf7491a772f422229a37) (OWASP公式、Server Actions を独立エンドポイントとして扱う原則の公式裏付け) ※2026-08-31に実際にfetch成功
- [Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) (PostgreSQL公式、所有者と `BYPASSRLS` の扱い) ※2026-12-29 確認
- [Next.jsのServer Actionは関数に見えるが、実体はIDつきの公開エンドポイントだった](https://zenn.dev/matsutake_prgrm/articles/a-server-action-is-a-public-endpoint) (Zenn、ビルドごとのID再生成によるstaleクライアント問題) ※2026-09-27に実際にfetch成功

**バージョン**: Next.js 14+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. `'use server'` のファイルから export するのは、画面から呼ぶ Action だけにする

ファイルの先頭に `'use server'` を書くと、export した関数がすべて公開の窓口になる。計算や DB の処理は、`server-only` を付けた別のファイルに置く。

**根拠**:
- 使っていない Action はビルドで取り除かれるが、どれを公開するかを決める仕組みではない。使い始めた時点で公開される
- 複数の画面で使う Action を `app/_actions/` に集めると、公開している関数を一覧でき、認可の漏れをレビューしやすい
- 1 つの Server Component だけで使う小さな Action は、関数の先頭に `'use server'` を書いて、その場で定義してよい。公開されることは変わらない
- Client Component の中では定義できない。import するか、props で受け取る

**コード例**:
```ts
// app/_actions/score.ts
'use server';
import { redirect } from 'next/navigation';
import { verifySession } from '@/app/_lib/dal/auth';
import { recalculateScore } from '@/app/_lib/dal/score.mutations'; // server-only のファイル

// Good: 画面から呼ぶものだけを export する
export async function recalculateMyScoreAction(): Promise<void> {
  const session = await verifySession();
  if (!session) redirect('/login');
  await recalculateScore(session.userId);
}

// Bad: 内部の処理まで公開される。誰の ID でも渡せる
// export async function recalculateScoreFor(userId: string) { ... }
```

**出典**:
- [Mutating Data](https://nextjs.org/docs/app/getting-started/mutating-data) (Next.js公式、定義できる場所) ※2026-12-29 確認
- [Data Security](https://nextjs.org/docs/app/guides/data-security) (Next.js公式、使っていない Action の扱い) ※2026-12-29 確認
- [Next.jsの考え方 / 7.1 セキュリティの大前提・7.2 公開を絞るためのファイル分割](https://zenn.dev/akfm/books/nextjs-basic-principle)

**バージョン**: Next.js 15+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 6. `redirect()` や `notFound()` は `try` の外で呼び、`catch` で握りつぶさない

これらは例外を投げて動く。`try` の中で呼ぶと `catch` に入り、画面が移動しないまま処理が続く。`try` で囲むのは、失敗から回復したい処理だけにする。

**根拠**:
- 認証の関数が中で `redirect('/login')` を呼ぶ場合も同じ。`try` の中に置くと、未ログインが「保存に失敗しました」に変わる
- `error.message` や `digest` を自分で比べると、`notFound()` など別の種類を見落とす
- 囲む範囲を狭められないときは、`catch` の先頭で `unstable_rethrow(error)` を呼ぶ。名前のとおり、安定した API ではない

**コード例**:
```ts
// Good: 囲むのは保存だけにする
export async function createPostAction(_prev: State, formData: FormData): Promise<State> {
  const session = await requireSession(); // 未ログインなら redirect する
  const input = parsePost(formData);

  let post: { id: string };
  try {
    post = await createPost(session.userId, input);
  } catch (error) {
    reportError(error);
    return { error: '保存できませんでした' };
  }
  redirect(`/posts/${post.id}`);
}

// Bad: 成功しても catch に入り、エラーが表示される
// try { const post = await createPost(...); redirect(`/posts/${post.id}`); }
// catch { return { error: '保存できませんでした' }; }
```

**出典**:
- [redirect](https://nextjs.org/docs/app/api-reference/functions/redirect) (Next.js公式、`try` の外で呼ぶ) ※2026-12-29 確認
- [unstable_rethrow](https://nextjs.org/docs/app/api-reference/functions/unstable_rethrow) (Next.js公式、使う場面) ※2026-12-29 確認

**バージョン**: Next.js 15+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 7. 複数のサーバーで動かすなら、同じビルドを配り、`NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` をビルド時に固定する

鍵や成果物がサーバーごとに違うと、`Failed to find Server Action` で送信に失敗する。鍵はビルドのときに成果物へ埋め込まれるので、実行時の環境変数に設定しても効かない。

| 起きること | 対策 |
|---|---|
| サーバーごとに鍵が違う | 同じ鍵でビルドする |
| サーバーごとに別々にビルドしている | 1 つの成果物を全台に配る |
| 古い画面が、新しい版へ送信する | `deploymentId` を設定し、版の違いを検出して読み込み直させる |

**根拠**:
- 鍵を固定しても、Action を変更したり消したりすれば、古い画面からは見つからない。送信に失敗したら、再読み込みを案内する
- Dockerfile の `ARG` や `ENV` で渡すと、イメージの履歴やメタデータに残る。BuildKit の secret mount を使う
- 鍵は成果物の中に入る。イメージと `.next` を公開の場所に置かない

**コード例**:
```bash
openssl rand -base64 32 # 1 度だけ作り、シークレット管理に置く
```

```dockerfile
# Good: ビルドの間だけ渡す
RUN --mount=type=secret,id=actions_key,env=NEXT_SERVER_ACTIONS_ENCRYPTION_KEY,required=true \
    npm run build

# Bad: イメージに値が残る
# ARG NEXT_SERVER_ACTIONS_ENCRYPTION_KEY
# ENV NEXT_SERVER_ACTIONS_ENCRYPTION_KEY=${NEXT_SERVER_ACTIONS_ENCRYPTION_KEY}
```

```bash
docker build --secret id=actions_key,env=NEXT_SERVER_ACTIONS_ENCRYPTION_KEY .
```

**出典**:
- [Self-Hosting](https://nextjs.org/docs/app/guides/self-hosting) (Next.js公式、鍵の固定、同じビルド、`deploymentId`) ※2026-12-29 確認
- [Failed to find Server Action](https://nextjs.org/docs/messages/failed-to-find-server-action) (Next.js公式、ビルド時に設定する) ※2026-12-29 確認
- [Build secrets](https://docs.docker.com/build/building/secrets/) (Docker公式、`ARG` と `ENV` は秘密の受け渡しに向かない) ※2026-12-29 確認
- [【Next.js】デプロイをまたぐと Server Actions が失敗する問題は `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` で直る](https://qiita.com/bsj-k-hioki/items/03ba0d5f1801065522ad) ※2026-08-28に実際にfetch成功

**バージョン**: Next.js 14+（セルフホスト）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 8. ファイルを Server Action で受け取るのは小さいものだけにし、大きいものはストレージへ直接送る

Server Action の本文は、既定で 1MB まで。`bodySizeLimit` で上げられるが、ホスティング側の上限は変わらない。数 MB を超えるファイルは、署名付き URL を発行してブラウザから直接送る。

**根拠**:
- 上限は、大量のデータでサーバーの資源を使い切られるのを防ぐためにある。必要な分だけ上げる
- 上限は、ファイルだけでなく、ほかの項目や区切りの文字列も含む本文全体にかかる。ファイルの上限は、余裕を引いて決める
- Vercel Functions の上限は既定で 4.5MB。超えると、アプリに届く前に 413 になる
- ブラウザでの検査は、早く知らせるためのもの。種類と大きさは Action の中でも検査する

**コード例**:
```ts
// next.config.ts
const nextConfig: NextConfig = {
  experimental: { serverActions: { bodySizeLimit: '3mb' } }, // Good: 必要な分だけ
  // experimental: { serverActions: { bodySizeLimit: '100mb' } } // Bad
};
```

```ts
// app/_actions/avatar.ts
'use server';
import { redirect } from 'next/navigation';
import { verifySession } from '@/app/_lib/dal/auth';
import { saveAvatar } from '@/app/_lib/dal/avatar.mutations'; // 中身を読んで画像かどうかを確かめる

const MAX_BYTES = 2.5 * 1024 * 1024; // 本文全体の上限より小さくする

export async function uploadAvatar(_prev: { message: string }, formData: FormData) {
  const session = await verifySession();
  if (!session) redirect('/login');
  const file = formData.get('avatar');
  if (!(file instanceof File) || file.size === 0 || file.size > MAX_BYTES) {
    return { message: '2.5MB 以下の画像を選んでください' };
  }
  await saveAvatar(session.userId, file);
  return { message: '保存しました' };
}
```

**出典**:
- [serverActions](https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions) (Next.js公式、`bodySizeLimit` の対象と指定の場所) ※2026-12-29 確認
- [Vercel Functions Limits](https://vercel.com/docs/functions/limitations) (Vercel 公式 docs、リクエスト本文は既定 4.5MB・20MiB は Public Beta の opt-in とその条件・Edge runtime は 4.5MB のまま・超過時は `413: FUNCTION_PAYLOAD_TOO_LARGE`) ※2026-11-22 確認

**バージョン**: Next.js 14+（`bodySizeLimit` は実験的）
**確信度**: 高
**最終更新**: 2026-12-29

---
