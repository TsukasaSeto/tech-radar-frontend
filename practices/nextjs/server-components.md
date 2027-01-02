# Server Components のベストプラクティス

> 遅い取得を `<Suspense>` で分ける方法は [`data-fetching.md`](./data-fetching.md) #2 を参照。

## ルール

### 1. `'use client'` は操作や状態が必要な末端のモジュールに付け、Server Component は `children` で渡す

App Router のページと layout は、何も書かなければ Server Component になる。`'use client'` を付けたファイルと、そこから import したモジュールは、すべてブラウザに送られる。

**根拠**:
- 境界は、表示の親子関係ではなく import の関係で決まる。`children` や props で受け取った Server Component は、Client Component の中に表示してもサーバーで動く
- 必要になるのは、イベントハンドラー、state、Effect、ブラウザの API を使う部分だけ
- 大きなデータのファイルを Client Component から import すると、一部しか使わなくても全体が送られる。サーバー側で絞って props で渡す
- DB や秘密の値を扱うモジュールには `server-only` を付ける。誤って import すると、ビルドで止まる
- `children` で渡した部分は、閉じていてもサーバーでは描画される。隠すだけでは処理は減らない

**コード例**:
```tsx
// components/collapsible.tsx — Good: 開閉の部分だけを Client Component にする
'use client';
import { useState } from 'react';

export function Collapsible({ title, children }: { title: string; children: React.ReactNode }) {
  const [open, setOpen] = useState(false);
  return (
    <section>
      <button aria-expanded={open} onClick={() => setOpen(!open)}>
        {title}
      </button>
      {open && children}
    </section>
  );
}
```

```tsx
// app/reports/page.tsx（Server Component）
export default function Page() {
  return (
    <Collapsible title="詳細">
      <Report /> {/* サーバーで動いたまま */}
    </Collapsible>
  );
}

// Bad: page.tsx に 'use client' を付ける（import した Report とその依存も、すべてブラウザに送られる）
```

Context の Provider も同じ形で、専用の Client Component に分け、必要な範囲だけを囲む。

**出典**:
- [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components) (Next.js公式、使い分けと `children` で渡す形) ※2026-12-29 確認
- ['use client'](https://react.dev/reference/rsc/use-client) (React公式、境界は import の関係で決まる) ※2026-12-29 確認
- [Keeping a 609 KB Game Database Out of Next.js 16 Client Bundles](https://dev.to/jasonguo/keeping-a-609-kb-game-database-out-of-nextjs-16-client-bundles-rsc-projections-edge-hygiene-na) (dev.to、マスターデータの混入と対処) ※2026-12-27 fetch

**バージョン**: Next.js 15+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. Client Component に渡す props は、画面に必要な項目だけに絞ったプレーンな値にする

渡した値は、使うかどうかに関係なく、ページの HTML に埋め込まれてブラウザに届く。DB のレコードをそのまま渡すと、内部の項目まで見える。

| 値 | 渡せるか |
|---|---|
| 文字列、数値、真偽値、`null`、`undefined`、`bigint` | 渡せる |
| 配列、プレーンなオブジェクト、`Date`、`Map`、`Set` | 渡せる（中身も渡せる値であること） |
| JSX、`Promise`、Server Function | 渡せる |
| 普通の関数、クラスとそのインスタンス（Prisma の `Decimal` など） | 渡せない |

**根拠**:
- Client Component の中で `.slice(0, 10)` しても、届くデータは全件のまま。件数はサーバー側で絞る
- 「Event handlers cannot be passed to Client Component props」は、Server Component の中で作った関数を渡したときに出る。受け取る側に `'use client'` を足しても直らない。関数を Client Component の中で作る
- 渡せる値かどうかと、見せてよい値かどうかは別の判断。公開用の形（DTO）には DAL で変換する（[`architecture/data-access-layer.md`](../architecture/data-access-layer.md) #3）
- `Promise` を渡すと、サーバーで待たずに Client 側の `use()` で読める。描画中に作った Promise は、毎回新しくなるので使わない

**コード例**:
```tsx
// app/products/[id]/page.tsx（Cache Components が無効のとき）
export default async function ProductPage({ params }: PageProps<'/products/[id]'>) {
  const { id } = await params;
  const product = await getProduct(id); // DAL が { id, name, price } だけを返す
  if (!product) notFound();
  const reviewsPromise = getReviews(id); // await しない

  return (
    <>
      <ProductDetail product={product} />
      <Suspense fallback={<ReviewsSkeleton />}>
        <Reviews reviewsPromise={reviewsPromise} />
      </Suspense>
    </>
  );
}

// Bad: レコードをそのまま渡す（仕入れ値も届き、Decimal でエラーになる）
// <ProductDetail product={await db.product.findUnique({ where: { id } })} />
```

```tsx
// components/reviews.tsx
'use client';
import { use } from 'react';

export function Reviews({ reviewsPromise }: { reviewsPromise: Promise<Review[]> }) {
  const reviews = use(reviewsPromise);
  return <ul>{reviews.map((review) => <li key={review.id}>{review.body}</li>)}</ul>;
}
```

**出典**:
- ['use client' — Serializable types](https://react.dev/reference/rsc/use-client#serializable-types) (React公式、渡せる型の一覧) ※2026-12-29 確認
- [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components) (Next.js公式、props が RSC Payload に入る) ※2026-12-29 確認
- [Next.js App Routerで3,265件のリストを「初期10件表示」にしたらHTMLが4.9MBになった話](https://zenn.dev/anycode/articles/1ac204b1bb1f33) (Zenn Anycode、CSS で隠す / Client 側で `slice` / Server 側で絞る の 3 通りの実測と再現コード) ※2026-12-24に実際にfetch成功
- [「Event handlers cannot be passed to Client Component props」は 'use client' を付けても直らない](https://qiita.com/kai_kou/items/31edab0b35b2ce93f1e1) (Qiita、'use client' を付けても直らない理由と2つの修正方法の実機検証) ※2026-08-19 fetch

**バージョン**: Next.js 15+、React 19+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. サーバーとブラウザで最初の表示が食い違わないよう、値の種類ごとに読む場所を決める

Client Component も、最初はサーバーで描画される。`window` を直接読むとサーバーでエラーになり、`typeof window` で分けると、表示が食い違う（Hydration Mismatch）。

| 使いたい値 | 方法 |
|---|---|
| `id` 属性 | `useId()` |
| 保存した設定、画面の幅など、変わりうる値 | `useSyncExternalStore`。サーバー用の初期値も渡す |
| 操作したときにだけ要る値 | イベントハンドラーの中で読む |
| 現在時刻、乱数 | サーバーで決めて props で渡す |
| サーバーで描画できないコンポーネント | `use(browser())` と `<Suspense>`（[`react/suspense.md`](../react/suspense.md) #1） |

**根拠**:
- 食い違うと、React はその部分をブラウザで描画し直す。遅くなり、入力中の内容が消えることもある
- ビルド時に作った HTML の「今年」は、年が変わると食い違う。`useState(() => new Date().getFullYear())` はブラウザの最初の描画でも今の年を返すので、Effect で直しても間に合わない。時計を 1 年進めた E2E でエラーが出ないかを確かめる（[`e2e-testing.md`](../testing/e2e-testing.md) #7、#9）
- `<p>` の中の `<div>` のような誤った入れ子も原因になる。ブラウザが HTML を直すので、サーバーの出力と変わる
- JavaScript が届く前に打った文字は、画面に見えていても `useState` には入らない。`defaultValue` で描画し、送信時に `new FormData(form)` で欄から読む
- React 19.3 では、初期値のある `<textarea>` は `FormData` で読んでも初期値に戻る。保存済みの文を編集する画面は、JavaScript の配信を止めた E2E で打った文字が残るかを確かめる
- `useId()` は、一覧の `key` や乱数の代わりにはならない
- `suppressHydrationWarning` は警告を消すだけで、食い違った文字は直らない。違って当然で、サーバーの値のまま見えてもよい要素に限る
- 最初に別の配色が一瞬見えるのを防ぐには、描画の前に動く小さなインラインスクリプトが要る

**コード例**:
```tsx
'use client';
import { useSyncExternalStore } from 'react';

const query = '(max-width: 640px)';

function subscribe(onChange: () => void) {
  const media = window.matchMedia(query);
  media.addEventListener('change', onChange);
  return () => media.removeEventListener('change', onChange);
}

// Good: サーバーと最初の表示は false でそろえ、その後に実際の値へ切り替わる
export function useIsNarrow() {
  return useSyncExternalStore(
    subscribe,
    () => window.matchMedia(query).matches,
    () => false,
  );
}

// Bad: サーバーでは window が無く、エラーになる
// const isNarrow = window.innerWidth <= 640;
// Bad: サーバーとブラウザで結果が変わる
// const isNarrow = typeof window !== 'undefined' && window.innerWidth <= 640;
```

見た目だけの切り替えなら、JavaScript ではなく CSS のメディアクエリで行う。

**出典**:
- [useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore) (React公式、サーバー用の初期値) ※2026-12-29 確認
- [useId](https://react.dev/reference/react/useId) (React公式、使わない場面) ※2026-12-29 確認
- [Text content does not match server-rendered HTML](https://nextjs.org/docs/messages/react-hydration-error) (Next.js公式、原因の一覧) ※2026-12-29 確認
- [Preventing flash before hydration](https://nextjs.org/docs/app/guides/preventing-flash-before-hydration) (Next.js公式、インラインスクリプトと `suppressHydrationWarning`) ※2026-12-29 確認
- [入力したのに「入力してください」と出る：React の hydration の前に打った文字を useState に渡す](https://qiita.com/SBGGCSAIX/items/1030cfd1757a5a5513de) (Qiita SBGGCSAIX、欄の種類ごとの結果と再現用の E2E) ※2027-01-01 確認
- [hydrateRoot](https://react.dev/reference/react-dom/client/hydrateRoot) (React公式、最初の描画をそろえる必要と、`suppressHydrationWarning` が文字を直さないこと) ※2027-01-02 確認

**バージョン**: Next.js 15+、React 19+
**確信度**: 高
**最終更新**: 2027-01-02

---

### 4. Cookie の書き込みは Server Action か Route Handler で行い、共通の取得関数に隠さない

`cookies()` の `set` と `delete` は、描画中には使えない。Server Component から呼ぶ取得関数に「トークンが切れていたら更新して Cookie に保存する」処理を入れると、呼ぶ場所によって失敗する。

**根拠**:
- 表示を送り始めた後では、`Set-Cookie` ヘッダーを付けられない
- `'use server'` を付けた関数でも、Server Component から直接 `await` すれば描画中の呼び出しになり、同じエラーになる
- 読み取りも、`'use cache'` の中ではできない（`caching.md` #6）
- Proxy で書くときは、`NextResponse` の `cookies.set()` を使う

**コード例**:
```ts
// app/_actions/session.ts — Good: 書き込みを Action に置き、ブラウザから呼ぶ
'use server';
import { cookies } from 'next/headers';
import { redirect } from 'next/navigation';
import { rotateSession } from '@/app/_lib/dal/session.mutations'; // 今のセッションを検証し、新しいものを発行する

export async function refreshSessionAction(): Promise<void> {
  const next = await rotateSession();
  if (!next) redirect('/login');
  (await cookies()).set('session', next.token, {
    httpOnly: true,
    secure: true,
    sameSite: 'lax',
    path: '/',
    expires: next.expiresAt,
  });
}
```

```ts
// Bad: 取得関数の中で書く（Server Component から呼ぶと失敗する）
export async function apiFetch(path: string) {
  const res = await fetch(`${process.env.API_URL}${path}`);
  const token = res.headers.get('x-new-token');
  if (token) (await cookies()).set('session', token);
  return res.json();
}
```

**出典**:
- [cookies](https://nextjs.org/docs/app/api-reference/functions/cookies) (Next.js公式、書き込める場所) ※2026-12-29 確認
- [Next.js App RouterでCookie操作制約について — Server ActionとRoute Handlerの使い分け](https://zenn.dev/wn_engineering/articles/99acbb3b5c6d17) (Zenn、共通 fetcher に隠れた Cookie 書き込みと `'use server'` の誤解の事例) ※2026-12-02 fetch

**バージョン**: Next.js 15+
**確信度**: 高
**最終更新**: 2026-12-29

---
