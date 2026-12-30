# コンポーネントテストのベストプラクティス

## ルール

### 1. 要素は役割と名前で探し、`data-testid` は最後の手段にする

まず `getByRole` に `name` を付けて探す。入力欄は `getByLabelText`、操作しない文章は `getByText` を使う。どれでも特定できないときだけ `getByTestId` を使う。

**根拠**:
- 役割と名前は、利用者が画面から受け取る情報に近い。`<div>` で作ったボタンのように、役割が抜けた部品にも気づける
- パスワード欄には役割がない。`getByRole('textbox')` では見つからないので、ラベルで探す
- `getByTestId` は表示が変わっても壊れにくいが、役割や名前の誤りには気づけない
- 補足の説明文は、画面にあることだけでなく、対象のボタンに結び付いていることを `toHaveAccessibleDescription` で確かめる。同じ部品が並ぶ画面では、項目ごとに違う説明文を使うと、`id` の重複による取り違えを見つけられる
- 分かるのは DOM から計算した役割・名前・説明まで。キーボード操作や読み上げは別に確かめる（[accessibility.md](../web-standards/accessibility.md) #2、#11）

**コード例**:
```tsx
import { render, screen } from '@testing-library/react';

// Good
test('ログインに必要な欄とボタンがある', () => {
  render(<LoginForm />);
  expect(screen.getByLabelText('パスワード')).toBeRequired();
  expect(screen.getByRole('button', { name: 'ログイン' })).toBeEnabled();
});

// Good: 説明が、それぞれのボタンに結び付いている
test('操作できない理由が、ボタンごとに伝わる', () => {
  render(
    <LockedActions
      items={[
        { key: 'o/r.js#1', label: 'マージ', reason: 'ブランチが保護されています' },
        { key: 'o/r-js#1', label: '公開', reason: 'レビュー待ちです' },
      ]}
    />,
  );
  expect(screen.getByRole('button', { name: 'マージ' })).toHaveAccessibleDescription('ブランチが保護されています');
  expect(screen.getByRole('button', { name: '公開' })).toHaveAccessibleDescription('レビュー待ちです');
});

// Bad: 役割も名前も確かめていない
test('ボタンがある', () => {
  render(<LoginForm />);
  expect(screen.getByTestId('submit-button')).toBeInTheDocument();
});
```

**出典**:
- [Testing Library: Which query should I use?](https://testing-library.com/docs/queries/about#priority) (Testing Library公式)
- [jest-dom: toHaveAccessibleDescription](https://github.com/testing-library/jest-dom#tohaveaccessibledescription) (Testing Library 公式) ※2026-12-28 fetch
- [When two different UI keys turn into the same DOM ID](https://dev.to/nima000006/when-two-different-ui-keys-turn-into-the-same-dom-id-2g62) (dev.to Nima Chehreh、id の衝突で別の説明が結び付く不具合と検出方法) ※2026-12-28 fetch

**バージョン**: @testing-library/react 16+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 2. 利用者の操作は `userEvent` で再現する

クリックや入力には `@testing-library/user-event` を使う。`userEvent.setup()` を描画の前に呼び、操作は必ず `await` する。

**根拠**:
- `userEvent` は、1 回の操作で起きる一連のイベントを発生させる。`fireEvent` は指定したイベントを 1 つ送るだけ
- `userEvent` は、`disabled` のボタンや `pointer-events: none` の要素を押せない。利用者ができない操作でテストが通ることを防げる
- `userEvent` が対応していない操作にだけ `fireEvent` を使う

**コード例**:
```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

// Good
test('入力した言葉で検索する', async () => {
  const user = userEvent.setup();
  const onSearch = vi.fn();
  render(<SearchInput onSearch={onSearch} />);

  await user.type(screen.getByRole('textbox', { name: '検索' }), 'React{Enter}');

  expect(onSearch).toHaveBeenCalledWith('React');
});

// Bad: change イベントだけを送り、キー入力やフォーカスの処理を通らない
fireEvent.change(input, { target: { value: 'React' } });
```

**出典**:
- [Testing Library: user-event](https://testing-library.com/docs/user-event/intro) (Testing Library公式)

**バージョン**: @testing-library/user-event 14+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 3. 後から現れる要素は `findBy*`、それ以外の条件は `waitFor` で待つ

通信の後に出る要素は `await screen.findBy*` で取得する。件数や消えたことなど、要素の出現だけでは決まらない条件は `waitFor` で待つ。

**根拠**:
- `findAllBy*` は、1 件でも見つかった時点で終わる。件数が決まっているなら、`waitFor` の中で件数を確かめる
- `waitFor` の中の処理は、通るまで何度も実行される。クリックや送信を中に書かない
- 固定の時間だけ待つと、遅い環境で落ち、速い環境では無駄に待つ
- `render` や `userEvent` は内部で `act()` を使う。自分で `act()` を書くのは、`renderHook` で受け取った関数を直接呼ぶときなどに限る

**コード例**:
```tsx
import { act, render, renderHook, screen, waitFor } from '@testing-library/react';

// Good: 件数がそろうまで待つ（#4 のハンドラは 2 件を返す）
test('ユーザーの一覧を表示する', async () => {
  render(<UserList />);
  await waitFor(() => expect(screen.getAllByRole('listitem')).toHaveLength(2));
  expect(screen.queryByRole('status')).not.toBeInTheDocument();
});

// Good: 自分で state の更新を起こすときは act で囲む
test('1 つ増える', async () => {
  const { result } = renderHook(() => useCounter());
  await act(async () => result.current.increment());
  expect(result.current.count).toBe(1);
});

// Bad: 通信が終わる前に探す
test('ユーザーの一覧を表示する（待っていない）', () => {
  render(<UserList />);
  expect(screen.getAllByRole('listitem')).toHaveLength(2);
});
```

**出典**:
- [Testing Library: Async Utilities](https://testing-library.com/docs/dom-testing-library/api-async) (Testing Library公式)
- [React Docs: act](https://react.dev/reference/react/act) (React公式、"We recommend using `act` with `await` and an `async` function.") ※2026-10-25 確認

**バージョン**: @testing-library/react 16+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 4. API のモックは MSW にまとめ、テストと開発サーバーで同じハンドラを使う

`fetch` や API クライアントを直接モックせず、MSW で通信を差し替える。ハンドラの定義は 1 か所に置き、起動の処理だけを Node.js 用とブラウザ用に分ける。

**根拠**:
- 通信の手前までは本物のコードが動く。URL、メソッド、ヘッダーの組み立てまで確かめられる
- `onUnhandledFrame: 'error'` にすると、モックし忘れた通信でテストが落ちる
- `server.use()` で上書きした内容は、`afterEach` の `resetHandlers()` で戻す。戻さないと、次のテストに影響する
- ブラウザでは、`worker.start()` の完了を待ってからアプリを描画する。待たないと、最初の通信がモックされない
- Storybook の `msw-storybook-addon` 3.0.4 は `msw` 2 系だけに対応する。`msw` 3 のハンドラはそのままでは使えないので、導入前に対応する版を確かめる
- `msw` 2 系では、`http` を `msw` から読み込み、`onUnhandledFrame` の代わりに `onUnhandledRequest` を使う

**コード例**:
```ts
// src/mocks/handlers.ts
import { http, HttpResponse } from 'msw/http';

export const handlers = [
  http.get('/api/users', () =>
    HttpResponse.json([{ id: '1', name: 'Alice' }, { id: '2', name: 'Bob' }]),
  ),
];

// src/mocks/server.ts（テスト用）
import { setupServer } from 'msw/node';
export const server = setupServer(...handlers);

// src/mocks/browser.ts（開発サーバー用）
import { setupWorker } from 'msw/browser';
export const worker = setupWorker(...handlers);
```

```ts
// src/test/setup.ts（Vitest の setupFiles に登録する）
import { afterAll, afterEach, beforeAll } from 'vitest';
import { server } from '@/mocks/server';

beforeAll(() => server.listen({ onUnhandledFrame: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

```tsx
// Good: このテストだけ 404 に変え、画面の表示まで確かめる
test('ユーザーがいないことを伝える', async () => {
  server.use(http.get('/api/users/:id', () => new HttpResponse(null, { status: 404 })));
  render(<UserDetail id="999" />);
  expect(await screen.findByRole('alert')).toHaveTextContent('ユーザーが見つかりません');
});

// Bad: 通信の組み立てを確かめられず、fetch 以外に変えると壊れる
vi.spyOn(globalThis, 'fetch').mockResolvedValue(new Response('[]'));
```

**出典**:
- [MSW Docs: Migrating from 2.x to 3.x](https://mswjs.io/docs/migrations/2.x-to-3.x) (MSW公式、`msw/http` などのエントリポイントへの移動、`onUnhandledFrame` への改名、Node.js 22 以上) ※2026-10-25 確認
- [MSW Docs: Node.js integration](https://mswjs.io/guides/integrations/node) (MSW公式、`setupServer` と Vitest のライフサイクル) ※2026-10-25 確認
- [MSW Docs: Browser integration](https://mswjs.io/guides/integrations/browser) (MSW公式) ※2026-12-29 確認
- [msw-storybook-addon README](https://github.com/mswjs/msw-storybook-addon#readme) (MSW公式、`msw` 2 系が前提) ※2026-12-29 確認

**バージョン**: msw 3+（Node.js 22+）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 5. async Server Component は E2E で確かめ、表示だけの部品を単体でテストする

Vitest は async Server Component に対応していない。データを取得する部品と表示する部品を分け、props を受け取るだけの部品を Testing Library でテストする。ページ全体は E2E で確かめる。

**根拠**:
- `render(<Page />)` に async コンポーネントを渡しても描画できない。`render(await Page())` は通ることもあるが、中に別の async コンポーネントがあると失敗する。Suspense やストリーミングの動きも確かめられない
- async でない部品も、`server-only` やサーバーの資源に依存していると、そのままでは読み込めない
- Storybook の `experimentalRSC` は、データの取得をモックして見た目を確かめる用途に使える。まだ実験的な機能
- `vitest-plugin-rsc` は、ブラウザの中で Next.js のページを描画してテストできる。alpha 版で、Next.js 16.4 以上、Vite 8 以上、Vitest 5.0.4 以上が必要。本番のビルドは確かめられないので、E2E の代わりにはしない

**コード例**:
```tsx
// Good: 取得は async の部品、表示は props だけを受け取る部品に分ける
export async function PostContainer({ postId }: { postId: string }) {
  const post = await getPost(postId); // DAL の関数
  return post ? <PostPresentational post={post} /> : <p>記事が見つかりません</p>;
}

export function PostPresentational({ post }: { post: { title: string; body: string } }) {
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
    </article>
  );
}
```

```tsx
import { render, screen } from '@testing-library/react';

// Good: 表示だけの部品に props を渡す
test('題名と本文を表示する', () => {
  render(<PostPresentational post={{ title: 'お知らせ', body: '本文です' }} />);
  expect(screen.getByRole('heading', { name: 'お知らせ' })).toBeInTheDocument();
});

// Bad: async Server Component を直接描画する
test('記事のページを表示する', () => {
  render(<Page params={Promise.resolve({ postId: '1' })} />);
});
```

**出典**:
- [Next.js Docs: How to set up Vitest with Next.js](https://nextjs.org/docs/app/guides/testing/vitest) (Next.js公式、async Server Component は E2E を勧める) ※2026-12-29 確認
- [storybookjs/vitest-plugin-rsc README](https://github.com/storybookjs/vitest-plugin-rsc) (プラグイン提供元、Vitest Browser Mode で RSC / App Router を描画する) ※2026-11-24に実際にfetch成功
- [Storybook Docs: Next.js with Vite — React Server Components](https://storybook.js.org/docs/get-started/frameworks/nextjs-vite#react-server-components-rsc) (Storybook公式、`experimentalRSC`) ※2026-12-29 確認

**バージョン**: Next.js 16+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 6. 部品の状態は 1 か所で定義し、実ブラウザでのテストにも使い回す

「無効なボタン」「入力エラーのあるフォーム」のような状態は、ストーリーとして定義する。Storybook を使っているなら `@storybook/addon-vitest` でそのままテストし、使っていないなら Playwright の `mount` を選ぶ。両方に同じ状態を書かない。

**根拠**:
- レイアウト、スクロール、CSS による表示の切り替えは、jsdom では確かめられない。実ブラウザで動かす
- `@storybook/addon-vitest` が既定で確かめるのは、エラーなく描画できることだけ。操作の結果は `play` に書く
- `@storybook/addon-vitest` は、Vite を使うフレームワークで動く。Next.js では `@storybook/nextjs-vite` を使う
- Playwright の `mount` は、アプリの開発サーバーが配信する一覧ページ（gallery）を開き、`*.story.tsx` の状態を描画する。gallery は `npx playwright init-skills` で入るスキルを使って用意できる
- 以前の `@playwright/experimental-ct-*` は 1.62.1 で更新が終わった。新しく採用しない

**コード例**:
```tsx
// Good: Storybook のストーリーに、操作と検証を書く
import type { Meta, StoryObj } from '@storybook/nextjs-vite';
import { expect } from 'storybook/test';
import { SignupForm } from './SignupForm';

const meta = { component: SignupForm } satisfies Meta<typeof SignupForm>;
export default meta;

export const Filled: StoryObj<typeof meta> = {
  play: async ({ canvas, userEvent }) => {
    const submit = canvas.getByRole('button', { name: '登録' });
    await expect(submit).toBeDisabled();
    await userEvent.type(canvas.getByLabelText('メールアドレス'), 'user@example.com');
    await expect(submit).toBeEnabled();
  },
};
```

```ts
// Storybook を使わない場合: Playwright に状態の名前を渡す
import { test, expect } from '@playwright/test';

test('入力すると登録できる', async ({ mount }) => {
  const form = await mount('components/SignupForm/Default');
  await expect(form.getByRole('button', { name: '登録' })).toBeDisabled();
  await form.getByLabel('メールアドレス').fill('user@example.com');
  await expect(form.getByRole('button', { name: '登録' })).toBeEnabled();
});
```

**出典**:
- [Storybook Docs: Vitest addon](https://storybook.js.org/docs/writing-tests/integrations/vitest-addon) (Storybook公式、対応するフレームワークと検証の範囲) ※2026-12-29 確認
- [Playwright Docs: Component testing](https://playwright.dev/docs/test-components) (Playwright公式、story・gallery・`mount` と移行の手順) ※2026-12-29 確認

**バージョン**: Storybook 10+ / Vitest 4+、または Playwright 1.62.1+
**確信度**: 高
**最終更新**: 2026-12-30

---
