# ユニットテストのベストプラクティス

## ルール

### 1. 内部の作りではなく、外から見える結果をテストする

戻り値、画面の表示、送った通信など、利用者や呼び出し元から見える結果を確かめる。内部の変数名、非公開の関数、呼び出しの順番には頼らない。

**根拠**:
- 内部の作りに頼るテストは、動作が同じままの書き換えでも落ちる
- 公開している Hook なら、戻り値が外から見える結果になる。`renderHook` で確かめてよい
- 「連打しても 1 回だけ送る」のように回数が仕様なら、回数を確かめてよい（#3）
- 子の部品を何でもモックすると、組み合わせの不具合を見逃す。差し替えるのは通信などの境界にする（[component-testing.md](component-testing.md) #4）

**コード例**:
```tsx
// Good: 計算の結果を確かめる
test('合計を通貨の形で返す', () => {
  const cart = new ShoppingCart([{ price: 1000, quantity: 2 }]);
  expect(cart.getTotalDisplay()).toBe('¥2,000');
});

// Good: 通信が終わる時期をテスト側で決め、送信中の表示を確かめる
test('送信中はボタンを押せない', async () => {
  const user = userEvent.setup();
  const { promise, resolve } = Promise.withResolvers<void>();
  render(<ContactForm onSubmit={() => promise} />);

  await user.click(screen.getByRole('button', { name: '送信' }));
  expect(screen.getByRole('button', { name: '送信中' })).toBeDisabled();

  resolve();
  expect(await screen.findByText('送信しました')).toBeInTheDocument();
});

// Bad: フォームの内部で使う Hook の state を見る
test('isLoading が true になる', () => {
  const { result } = renderHook(() => useContactFormState());
  act(() => result.current.submit());
  expect(result.current.isLoading).toBe(true);
});
```

**出典**:
- [Testing Implementation Details](https://kentcdodds.com/blog/testing-implementation-details) (Kent C. Dodds)
- [Testing Library: Guiding Principles](https://testing-library.com/docs/guiding-principles) (Testing Library 公式)

**バージョン**: Vitest 5+ / @testing-library/react 16+（`Promise.withResolvers` は Node.js 22+）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 2. モジュールごと差し替えるなら `vi.mock`、一部だけなら `vi.spyOn` を使う

通信などの依存先をまとめて差し替えるときは `vi.mock` を使う。既にあるオブジェクトの 1 つのメソッドだけを変えたいときは `vi.spyOn` を使い、テストの後で元に戻す。

**根拠**:
- `vi.mock` はファイルの先頭へ移され、そのファイル全体に効く。Vitest 5 では、`test` や関数の中に書くとエラーになる
- `vi.mock` は、同じモジュールの他の関数も置き換える。一部を残したいときは、`importOriginal` で元の内容を引き継ぐ
- `vi.restoreAllMocks()` は、`vi.spyOn` で変えた実装を元に戻す。呼び出しの記録は消さない
- 記録は `clearMocks` で消える。Vitest 5 では既定で有効なので、`beforeAll` などで記録した呼び出しは、テストの中では消えている

**コード例**:
```ts
import { afterEach, expect, test, vi } from 'vitest';
import { fetchUser } from '@/lib/api';
import { cache } from '@/lib/cache';
import { getDisplayName } from '@/lib/user-service';

// Good: 通信のモジュールは、まるごと差し替える
vi.mock('@/lib/api', () => ({ fetchUser: vi.fn() }));

afterEach(() => {
  vi.restoreAllMocks();
});

test('取得したユーザーの名前を返す', async () => {
  vi.mocked(fetchUser).mockResolvedValue({ id: '42', name: 'Bob' });
  await expect(getDisplayName('42')).resolves.toBe('Bob さん');
});

// Good: キャッシュは get だけを差し替え、通信しないことも確かめる
test('キャッシュがあれば通信しない', async () => {
  vi.spyOn(cache, 'get').mockReturnValue({ id: '42', name: 'Bob' });
  await expect(getDisplayName('42')).resolves.toBe('Bob さん');
  expect(fetchUser).not.toHaveBeenCalled();
});

// Bad: Vitest 5 ではエラーになる
test('テストの中で vi.mock を呼ぶ', () => {
  vi.mock('@/lib/cache');
});
```

**出典**:
- [Vitest Docs: Mocking](https://vitest.dev/guide/mocking) (Vitest公式)
- [Vitest API: vi.mock / vi.spyOn](https://vitest.dev/api/vi#vi-mock) (Vitest公式)
- [Vitest Docs: Migrating to Vitest 5.0](https://vitest.dev/guide/migration) (Vitest公式、"Hoisted Mocking Calls Must Be at the Top Level"、"clearMocks is Enabled by Default") ※2026-10-25 確認

**バージョン**: Vitest 5+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 3. 時間に依存する処理は、偽のタイマーで進める

`setTimeout` や現在の日時を使う処理は、`vi.useFakeTimers()` で時計を差し替えて確かめる。テストの後は `vi.useRealTimers()` で戻す。

**根拠**:
- 実際に待つテストは遅く、混んだ環境では結果が変わる
- `setTimeout` を「すぐに呼ぶ関数」へ置き換えない。「200 ミリ秒後に古い表示を隠し、すぐ新しい表示を出す」処理の順番が逆になり、不具合を見逃す
- コールバックの中で `await` している処理は、`await vi.advanceTimersByTimeAsync()` で進める
- 偽のタイマーのままだと、`userEvent` や `findBy*` は待ち続けて時間切れになる。`shouldAdvanceTime: true` を付ける。日付だけを固定したいなら、`toFake: ['Date']` で足りる

**コード例**:
```tsx
import { afterEach, expect, test, vi } from 'vitest';

afterEach(() => {
  vi.useRealTimers();
});

// Good: 最後の呼び出しから 500 ミリ秒後に 1 回だけ動く
test('続けて呼ぶと、最後の 1 回だけ実行する', () => {
  vi.useFakeTimers();
  const save = vi.fn();
  const debounced = debounce(save, 500);

  debounced();
  vi.advanceTimersByTime(300);
  debounced();
  vi.advanceTimersByTime(499);
  expect(save).not.toHaveBeenCalled();

  vi.advanceTimersByTime(1);
  expect(save).toHaveBeenCalledTimes(1);
});

// Good: 画面を操作するテストでは、日付だけを固定する
test('今日の日付を表示する', async () => {
  vi.useFakeTimers({ toFake: ['Date'], now: new Date('2026-05-06T12:00:00+09:00') });
  const user = userEvent.setup();
  render(<TodayButton />);
  await user.click(screen.getByRole('button', { name: '今日' }));
  expect(await screen.findByText('2026年5月6日')).toBeInTheDocument();
});

// Bad: 待ち時間だけでなく、処理の順番まで変わる
// vi.spyOn(globalThis, 'setTimeout').mockImplementation((cb) => { cb(); return 0; });
```

**出典**:
- [Vitest API: vi.useFakeTimers](https://vitest.dev/api/vi#vi-usefaketimers) (Vitest公式)
- [My tabs deleted their own content for five months. 791 tests said they were fine.](https://dev.to/chejholloway_30/my-tabs-deleted-their-own-content-for-five-months-791-tests-said-they-were-fine-4pg3) (dev.to Che' J. Holloway、`setTimeout` の同期モックで実行順が変わり不具合を見逃した事例) ※2026-12-28 fetch

**バージョン**: Vitest 5+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 4. 認可のテストでは、拒否の種類と、データに触れていないことを確かめる

DAL では独自の認可エラーを投げ、テストではその型を確かめる。あわせて、保護するデータを読んでいないことと、権限のある人なら成功することも確かめる。

**根拠**:
- `rejects.toThrow()` だけでは、設定の漏れや実装の誤りで起きた例外でも通る。Next.js の `unauthorized()` は、`experimental.authInterrupts` が無効だと設定エラーを投げる
- Next.js が投げるエラーの文言や `digest` は内部の作りなので、テストで頼らない
- 独自のエラーを使えば、DAL のテストは Next.js の設定に左右されない。`unauthorized()` への変換は、呼び出し側で行う
- `server-only` を読み込む DAL は、Vitest ではそのまま読み込めない。`server-only` を空のモジュールに差し替える
- 認可そのものの書き方は [data-access-layer.md](../architecture/data-access-layer.md) #2 にまとめる

**コード例**:
```ts
import { expect, test, vi } from 'vitest';
import { verifySession } from './auth';
import { AuthorizationError } from './errors';
import { getMyDraft } from './post';
import { db } from '@/lib/db';

vi.mock('server-only', () => ({}));
vi.mock('./auth', () => ({ verifySession: vi.fn() }));
vi.mock('@/lib/db', () => ({ db: { post: { findUnique: vi.fn() } } }));

// Good
test('未ログインなら拒否し、下書きを読まない', async () => {
  vi.mocked(verifySession).mockResolvedValue(null);
  await expect(getMyDraft('post-1')).rejects.toBeInstanceOf(AuthorizationError);
  expect(db.post.findUnique).not.toHaveBeenCalled();
});

test('本人なら下書きを返す', async () => {
  vi.mocked(verifySession).mockResolvedValue({ userId: 'u1' });
  vi.mocked(db.post.findUnique).mockResolvedValue({ id: 'post-1', authorId: 'u1', title: '下書き' });
  await expect(getMyDraft('post-1')).resolves.toMatchObject({ title: '下書き' });
});

// Bad: どの例外でも通る
test('未ログインなら例外になる', async () => {
  vi.mocked(verifySession).mockResolvedValue(null);
  await expect(getMyDraft('post-1')).rejects.toThrow();
});
```

**出典**:
- [Next.js Docs: unauthorized](https://nextjs.org/docs/app/api-reference/functions/unauthorized) (Next.js公式、Experimental。`experimental.authInterrupts` の有効化が必要) ※2026-10-25 確認
- [Next.jsの考え方 / DAL のテストと特殊エラーの検証](https://zenn.dev/akfm/books/nextjs-basic-principle)

**バージョン**: Next.js 16+ / Vitest 5+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 5. 成功と失敗で型が変わる結果は、`expect.assert` で絞り込んでから中身を確かめる

`safeParse` の戻り値は、`success` の値で持っている項目が変わる。`expect.assert(result.success)` と書くと、失敗ならそこでテストが落ち、その後は成功時の型として扱える。

**根拠**:
- `expect(result.success).toBe(true)` では型が絞り込まれない。続く `result.data` に `!` や `as` が必要になる
- `if (result.success) { expect(...) }` と書くと、失敗したときに検証が 1 つも動かず、テストが通る
- `if (!result.success) throw result.error` でも同じ目的を果たせる。検証の失敗理由を表示したいときに使う

**コード例**:
```ts
import { expect, test } from 'vitest';
import { z } from 'zod';

const UserSchema = z.object({ name: z.string(), age: z.coerce.number() });

// Good
test('文字列の年齢を数値に変える', () => {
  const result = UserSchema.safeParse({ name: 'Alice', age: '25' });
  expect.assert(result.success, 'ユーザーの検証に失敗した');
  expect(result.data.age).toBe(25);
});

// Bad: 検証に失敗しても、テストが通る
test('文字列の年齢を数値に変える（検証が動かない）', () => {
  const result = UserSchema.safeParse({ name: 'Alice' });
  if (result.success) {
    expect(result.data.age).toBe(25);
  }
});
```

**出典**:
- [Vitest Docs のソース: api/expect.md](https://github.com/vitest-dev/vitest/blob/main/docs/api/expect.md) (Vitest 公式、`expect.assert` による型の絞り込みと `expect.unreachable`) ※2026-12-22に実際にfetch成功
- [型絞り込みは expect.unreachable ではなく expect.assert.fail を使おう【Vitest】【訂正】](https://zenn.dev/yumemi_inc/articles/vitest-expect-assert-fail) (Zenn ゆめみ Honey32、メッセージ・差分・型の絞り込みの比較と Valibot 用ヘルパー) ※2026-12-22に実際にfetch成功

**バージョン**: Vitest 4+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 6. `isolate: false` は、状態を片付けているテストだけに使う

Vitest は、テストファイルごとに環境を分けて動かす。準備に時間がかかっているなら、`projects` で対象を絞って `isolate: false` にする。

**根拠**:
- 分けないと、グローバル変数、モジュール内の変数、DOM、ストレージの変更が、後のファイルに残る
- 先に `Duration` の内訳を見る。`tests` が大半なら、この設定では速くならない
- `vitest doctor` は、設定を変えた場合の時間を測り、`isolate: false` でテストが通るかも確かめる
- 対象は `include` で明示する。省くと、`*.spec.ts` という名前の E2E テストまで拾うことがある
- `vmThreads` と `vmForks` では、`isolate` の設定は効かない

**コード例**:
```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config';

// グローバルな状態を変えるファイル
const isolated = ['src/lib/storage.test.ts', 'src/lib/feature-flags.test.ts'];

// Good: 隔離しない対象を絞る
export default defineConfig({
  test: {
    projects: [
      { test: { name: 'shared', include: ['src/lib/**/*.test.ts'], exclude: isolated, isolate: false } },
      { test: { name: 'isolated', include: isolated } },
    ],
  },
});

// Bad: すべてのテストで隔離を外す
// export default defineConfig({ test: { isolate: false } });
```

```bash
# ファイルの順番を変えて動かし、状態の残りを探す
npx vitest run --sequence.shuffle.files
```

**アンチパターン**:
- 順番を変えて落ちたテストを、順番を固定して通す。状態を残している側を直す

**出典**:
- [Improving Performance - Vitest docs](https://github.com/vitest-dev/vitest/blob/main/docs/guide/improving-performance.md) (Vitest 公式 docs のソース、隔離のコスト・`projects` での分割・`Duration` の読み方) ※2026-12-26に実際にfetch成功
- [isolate - Vitest docs](https://github.com/vitest-dev/vitest/blob/main/docs/config/isolate.md) (Vitest 公式 docs のソース、既定値と効かないプール) ※2026-12-26に実際にfetch成功

**バージョン**: Vitest 5+
**確信度**: 高
**最終更新**: 2026-12-30

---
