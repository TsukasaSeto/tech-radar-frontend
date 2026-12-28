# ユニットテストのベストプラクティス

## ルール

### 1. テストは振る舞い（behavior）をテストし、実装詳細をテストしない

「何をするか」ではなく「何ができるか」をテストする。
内部のメソッド名・変数名・状態の持ち方に依存したテストを書かない。
何が「公開契約」かは対象によって決まる。Hook を単体で公開している（他のコンポーネントが使う API として提供している）なら、その戻り値（`renderHook` の `result.current`）は公開契約なので検証してよい。debounce の「最後の呼び出しから 1 回だけ呼ぶ」のように、呼び出し回数そのものが仕様なら回数も検証してよい（#5）。避けるのは、検証したい振る舞いの代わりに内部構造を見ること。

**根拠**:
- 実装詳細に依存したテストはリファクタリング時に壊れやすく、メンテコストが高い
- 振る舞いをテストすることで、実装を変えてもテストが生き続ける
- テストが壊れたとき「ロジックが壊れた」のか「リファクタリングしただけ」なのかが明確になる

**コード例**:
```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

// Bad: 実装詳細のテスト
it('should call _formatPrice internal method', () => {
  const cart = new ShoppingCart();
  expect(cart._formatPrice).toHaveBeenCalled();  // プライベートな実装詳細
});

// Good: 振る舞いのテスト
it('should display formatted price with currency symbol', () => {
  const cart = new ShoppingCart([{ price: 1000, quantity: 2 }]);
  expect(cart.getTotalDisplay()).toBe('¥2,000');  // ユーザーが見る結果
});

// Bad: フォームの振る舞いを確かめたいのに、フォームが内部で使う Hook の state を見る
it('should set isLoading state to true', () => {
  const { result } = renderHook(() => useSubmit());
  expect(result.current.isLoading).toBe(true);  // SubmitForm の内部で使う state 名に依存
});

// Good: ユーザーが体験する振る舞いをテスト（操作は userEvent。component-testing.md #2）
it('should show loading indicator while submitting', async () => {
  const user = userEvent.setup();
  render(<SubmitForm />);
  await user.click(screen.getByRole('button', { name: '送信' }));
  expect(screen.getByRole('status')).toBeInTheDocument();  // UIの振る舞い
});
```

**実装詳細テストの 8 つの兆候（コードレビュー時のチェック）**:

以下のいずれかに該当するテストは「実装詳細をテストしている」可能性が高い。リファクタリング耐性が低いため、書き換えを検討する。

1. **`_` プレフィックスの private メソッドを直接呼ぶ** — 例: `expect(cart._calculate).toHaveBeenCalled()` → ユーザーが触れない関数。public API 経由でテスト
2. **`useState` の戻り値の `setState` を直接アサート** — 例: `expect(setState).toHaveBeenCalledWith('loading')` → 内部 state を観測している。レンダリング結果をテスト
3. **コンポーネントのテストで、内部で使う変数名・hook の state に依存** — 例: コンポーネントの振る舞いを確かめるのに、内部の Hook の `result.current.isLoading` を直接見る → 名前変更でテスト崩壊。`screen.getByRole('status')` 等の UI 経由（Hook 自体を公開 API として提供しているなら、その戻り値は検証してよい）
4. **回数が仕様ではない Mock の呼び出し回数を厳密に検証** — 例: `expect(fetcher).toHaveBeenCalledTimes(1)` → リトライ実装の変更で壊れる。最終的な結果（"ユーザーにデータが表示される"）を検証（debounce のように回数そのものが仕様なら検証してよい。#5）
5. **CSS クラス名・テストID・data-\* 属性で要素を取得** — 例: `getByTestId('submit-btn')` → クラスリネームで壊れる。`getByRole('button', { name: '送信' })` 等のセマンティック検索
6. **スナップショットテストのみで振る舞いを保証** — DOM ツリー全体のスナップショットは「何が壊れたか」を伝えない（`test-strategy.md` Rule 4 参照）
7. **コンポーネントの内部 import をモック** — 例: 子コンポーネントを `vi.mock` で全部スタブ化 → 統合の壊れを検出できない。MSW で外部 API のみモック
8. **アサーションが実装と 1:1 対応** — 「コードの言い換え」になっている。例: `if (x > 0) { add(); }` というロジックに対して `if x > 0 のとき add が呼ばれる` のテスト → ロジックリファクタで即座に壊れる

**書き換えガイド**:

| 兆候 | 書き換え方針 |
|---|---|
| 内部メソッド呼び出し | public API / UI を呼んで結果を検証 |
| setState アサート | `screen.findBy*` で表示される結果を検証 |
| Hook 内部 state | `<TestComponent>` で使い、UI 出力を検証 |
| Mock 回数 | 「最終結果」（DB 状態 / UI 表示）を検証 |
| testid | `getByRole` + `name` で意味的に検索 |
| スナップショット | 重要な要素だけを個別 assert |
| 子コンポーネント mock | MSW で API のみモック、子は本物を使う |
| 1:1 対応 | テスト名に「何のために」を書き、結果のみ assert |

**「振る舞い」の定義**:

ユーザー（人間 or 上位コード）から観測可能な入出力。具体的には:
- レンダリングされる DOM（テキスト・ロール・aria 属性）
- 発火するイベント・URL 遷移
- 外部 API へのリクエスト内容（method / URL / body）
- ローカルストレージ・Cookie・DB の最終状態

**出典**:
- [Testing Implementation Details](https://kentcdodds.com/blog/testing-implementation-details) (Kent C. Dodds)
- [Write tests. Not too many. Mostly integration.](https://kentcdodds.com/blog/write-tests) (Kent C. Dodds)
- [Testing Library: Guiding Principles](https://testing-library.com/docs/guiding-principles) (Testing Library 公式)
- [Common mistakes with React Testing Library](https://kentcdodds.com/blog/common-mistakes-with-react-testing-library) (Kent C. Dodds)

**バージョン**: Vitest 1+, Jest 27+, Testing Library 14+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 2. AAA（Arrange・Act・Assert）パターンでテストを構造化する

テストを「準備（Arrange）→ 実行（Act）→ 検証（Assert）」の3フェーズで明確に書く。

**根拠**:
- テストの読みやすさが向上し、何をテストしているか一目で分かる
- フェーズが混在した「スパゲッティテスト」を防げる
- CI失敗時にどのフェーズで落ちたか即座に把握できる

**コード例**:
```ts
import { calculateDiscount } from '@/lib/pricing';

describe('calculateDiscount', () => {
  it('should apply 10% discount for premium members', () => {
    // Arrange: テストデータと前提条件を準備
    const price = 10000;
    const user = { tier: 'premium' as const };

    // Act: テスト対象を実行
    const discountedPrice = calculateDiscount(price, user);

    // Assert: 結果を検証
    expect(discountedPrice).toBe(9000);
  });

  it('should not apply discount for regular members', () => {
    // Arrange
    const price = 10000;
    const user = { tier: 'regular' as const };

    // Act
    const discountedPrice = calculateDiscount(price, user);

    // Assert
    expect(discountedPrice).toBe(10000);
  });

  it('should throw for negative price', () => {
    // Arrange
    const price = -100;
    const user = { tier: 'regular' as const };

    // Act & Assert (例外の場合はまとめることが多い)
    expect(() => calculateDiscount(price, user)).toThrow('Price must be non-negative');
  });
});
```

**出典**:
- [Arrange-Act-Assert](https://docs.microsoft.com/en-us/visualstudio/test/unit-test-basics) (Microsoft Docs)

**バージョン**: Vitest 1+, Jest 27+
**確信度**: 高
**最終更新**: 2026-05-05

---

### 3. `describe` でテストをグループ化し、`it` の説明を「should ～」形式で書く

テストの説明は仕様書として読めるように書く。
`describe` でテスト対象をグループ化し、`it` で具体的なシナリオを記述する。

**根拠**:
- テストが実行可能な仕様書（Living Documentation）として機能する
- テスト失敗時のエラーメッセージが「何が期待されているか」を明確に伝える
- `describe` のネストでエッジケースを整理できる

**コード例**:
```ts
// vitest / jest 共通
describe('formatCurrency', () => {
  describe('日本円のフォーマット', () => {
    it('should format positive amount with yen symbol', () => {
      expect(formatCurrency(1000, 'JPY')).toBe('¥1,000');
    });

    it('should format zero as ¥0', () => {
      expect(formatCurrency(0, 'JPY')).toBe('¥0');
    });

    it('should format large amount with comma separators', () => {
      expect(formatCurrency(1000000, 'JPY')).toBe('¥1,000,000');
    });
  });

  describe('無効な入力', () => {
    it('should throw for negative amount', () => {
      expect(() => formatCurrency(-1, 'JPY')).toThrow(RangeError);
    });

    it('should throw for unsupported currency code', () => {
      expect(() => formatCurrency(100, 'XYZ')).toThrow('Unsupported currency');
    });
  });
});
```

**出典**:
- [Vitest Docs: Test Organization](https://vitest.dev/guide/) (Vitest公式)

**バージョン**: Vitest 1+, Jest 27+
**確信度**: 高
**最終更新**: 2026-05-05

---

### 4. `vi.mock` と `vi.spyOn` を目的に応じて使い分ける

モジュール全体を差し替える場合は `vi.mock`、既存オブジェクトの一部メソッドだけを監視・置換する場合は `vi.spyOn` を使う。
用途を混同するとテストの意図が不明確になり、意図しない副作用が生じる。

**根拠**:
- `vi.mock` はモジュール解決時点でホイストされ、インポート後の全呼び出しを置換するため副作用の完全な排除に向く
- `vi.spyOn` は元の実装を保持しつつ呼び出しを記録できるため、実装の一部だけを差し替えたい場合に適する
- `vi.spyOn` は `afterEach(() => vi.restoreAllMocks())` と組み合わせることで元の実装への復元が保証される
- ホイストされる `vi.mock` は**ファイルのトップレベルに置く**。Vitest 5.0 ではトップレベル以外（関数・ブロック・`describe` / `test` のコールバック内）の `vi.mock` / `vi.unmock` / `vi.hoisted` はエラーになる（4.x は警告のみ）。あわせて `clearMocks` の既定値が `true` になり、各テストの前に `vi.clearAllMocks()` が呼ばれてモックの呼び出し履歴がクリアされる（実装は残る）。テスト本体の外（setup ファイル・モジュールのトップレベル・`beforeAll`）で記録した呼び出しを後のテストで検証している場合は影響を受ける
- `vi.mock` はファイル全体に効くので、同じファイルで同じモジュールに `vi.spyOn` を重ねても意味がない。両者を使い分けるなら、テストファイルを分ける

**コード例**:
```ts
// user-service.test.ts — vi.mock: 依存モジュール全体を差し替える（副作用を完全に除去したい場合）
import { vi, describe, it, expect } from 'vitest';
import { fetchUser } from '@/lib/api';
import { UserService } from '@/lib/user-service';

// トップレベルに書く（ファイル先頭へホイストされる）
vi.mock('@/lib/api', () => ({
  fetchUser: vi.fn(),
}));

describe('UserService', () => {
  it('should return display name of the fetched user', async () => {
    vi.mocked(fetchUser).mockResolvedValue({ id: '42', name: 'Bob' });

    // Good: テスト対象（UserService）を呼び、その結果を検証する
    const name = await new UserService().getDisplayName('42');

    expect(name).toBe('Bob さん');
    expect(fetchUser).toHaveBeenCalledWith('42');
  });
});
```

```ts
// user-service.cache.test.ts — vi.spyOn: 既存オブジェクトの 1 メソッドだけを置き換える（他は元の実装のまま）
import { vi, describe, it, expect, afterEach } from 'vitest';
import { cache } from '@/lib/cache';
import { UserService } from '@/lib/user-service';

describe('UserService', () => {
  afterEach(() => {
    vi.restoreAllMocks(); // spyOn で変更したメソッドを元に戻す
  });

  it('should use cached user without calling the API', async () => {
    const spy = vi.spyOn(cache, 'get').mockReturnValue({ id: '42', name: 'Bob' });

    const name = await new UserService().getDisplayName('42');

    expect(name).toBe('Bob さん');
    expect(spy).toHaveBeenCalledWith('user:42');
  });

  // Bad: cache.get だけ差し替えたいのに vi.mock('@/lib/cache') でモジュール全体を置き換える
  // → set / delete など他のエクスポートも巻き込み、モックの範囲が不要に広がる
});
```

**出典**:
- [Vitest Docs: Mocking](https://vitest.dev/guide/mocking) (Vitest公式)
- [Vitest API: vi.mock / vi.spyOn](https://vitest.dev/api/vi#vi-mock) (Vitest公式)
- [Vitest Docs: Migrating to Vitest 5.0](https://vitest.dev/guide/migration) (Vitest公式、"Hoisted Mocking Calls Must Be at the Top Level"、"clearMocks is Enabled by Default") ※2026-10-25 確認
- [Vitest 5 RC に上げてみたら、テストより先に npm が落ちた](https://zenn.dev/clopy/articles/vitest5-rc-breaking-changes) (Zenn、5.0.0-rc.1 での `vi.mock` 位置制約と `clearMocks` 既定値変更の検証) ※2026-10-09 fetch
  > "Hoisted Mocking Calls Must Be at the Top Level"（移行ガイドの見出しを記事が引用）

**バージョン**: Vitest 2+（トップレベル必須と `clearMocks` の既定 `true` は 5.0+）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 5. `vi.useFakeTimers()` でタイマー依存のロジックをコントロールする

`setTimeout`・`setInterval`・`Date` などの時間依存ロジックは `vi.useFakeTimers()` で制御し、
実際の時間待機なしにテストを高速・安定化させる。

**根拠**:
- 実時間を待つテストは不安定（フレーキー）になりやすく CI で失敗しやすい
- `vi.advanceTimersByTime()` で時間を任意に進められるため、debounce・throttle・ポーリングのテストが容易になる
- `vi.setSystemTime()` で現在時刻を固定することで、日付依存のロジックを決定論的にテストできる
- `setTimeout` を「コールバックをその場で呼ぶ」モックに差し替えない。待ち時間が消えるだけでなく実行順が変わる。「古いパネルを 200ms 後に隠す → 新しいパネルを表示する」処理は、ブラウザでは「表示 → 隠す」、同期モックでは「隠す → 表示」の順になる。この差で、初期表示のパネルが消える不具合が 791 件のテストをすべて通り、5 か月間リリースされ続けたと報告されている。`vi.useFakeTimers()` なら登録した順番と時刻が保たれる

**コード例**:
```ts
import { vi, describe, it, expect, beforeEach, afterEach } from 'vitest';
import { debounce } from '@/lib/utils';
import { formatRelativeTime } from '@/lib/date';

describe('debounce', () => {
  beforeEach(() => {
    vi.useFakeTimers(); // タイマーを偽物に切り替え
  });

  afterEach(() => {
    vi.useRealTimers(); // テスト後に必ず元に戻す
  });

  it('should not call function before delay', () => {
    const fn = vi.fn();
    const debounced = debounce(fn, 500);

    debounced();
    vi.advanceTimersByTime(400); // 400ms 進める（まだ呼ばれない）
    expect(fn).not.toHaveBeenCalled();

    vi.advanceTimersByTime(100); // さらに 100ms（合計 500ms）
    expect(fn).toHaveBeenCalledTimes(1);
  });

  it('should reset timer on repeated calls', () => {
    const fn = vi.fn();
    const debounced = debounce(fn, 500);

    debounced();
    vi.advanceTimersByTime(300);
    debounced(); // タイマーリセット
    vi.advanceTimersByTime(300); // 合計 600ms だが最後の呼び出しから 300ms しか経っていない
    expect(fn).not.toHaveBeenCalled();

    vi.advanceTimersByTime(200); // 最後の呼び出しから 500ms 経過
    expect(fn).toHaveBeenCalledTimes(1);
  });
});

describe('formatRelativeTime', () => {
  beforeEach(() => {
    vi.useFakeTimers();
  });

  afterEach(() => {
    vi.useRealTimers(); // setSystemTime で固定した時刻も元に戻る
  });

  it('should return "1時間前" for 1 hour ago', () => {
    // 現在時刻を固定
    vi.setSystemTime(new Date('2026-05-06T12:00:00Z'));
    const oneHourAgo = new Date('2026-05-06T11:00:00Z');
    expect(formatRelativeTime(oneHourAgo)).toBe('1時間前');
  });
});

// Bad: 遅延を消すつもりで、処理の順番まで変えてしまう
vi.spyOn(window, 'setTimeout').mockImplementation((cb) => {
  (cb as () => void)();
  return 0 as unknown as ReturnType<typeof setTimeout>;
});
```

**出典**:
- [Vitest API: vi.useFakeTimers](https://vitest.dev/api/vi#vi-usefaketimers) (Vitest公式)
- [Vitest API: vi.advanceTimersByTime](https://vitest.dev/api/vi#vi-advancetimersbyTime) (Vitest公式)
- [My tabs deleted their own content for five months. 791 tests said they were fine.](https://dev.to/chejholloway_30/my-tabs-deleted-their-own-content-for-five-months-791-tests-said-they-were-fine-4pg3) (dev.to Che' J. Holloway、`setTimeout` の同期モックで実行順が変わり不具合を見逃した事例) ※2026-12-28 fetch
  > "It reads like it removes the delay. It also reorders the program."
  > (セクション "The mock did it")

**バージョン**: Vitest 2+
**確信度**: 高
**最終更新**: 2026-12-28

---

### 6. `unauthorized()` / `forbidden()` の throw を内部実装非依存で検証する

Next.js App Router の `unauthorized()` / `forbidden()` / `notFound()` は内部で特殊な Error を throw する。これらをテストする際、エラー型・`digest` プロパティ・メッセージ文字列など内部構造に依存して assert すると、Next.js のバージョンアップで簡単に壊れる。原則は **「throw されたことだけを検証する」**（`rejects.toThrow()`）。ただし `rejects.toThrow()` だけでは、認可チェックを消しても後続の処理（DB の戻り値が空で `notFound()` に落ちる等）が例外を投げればテストが通ってしまうので、保護対象へのアクセスが起きていないこと（DB や API のモックが呼ばれていないこと）もあわせて検証する。より厳密に判別したい場合は DAL 内で独自エラーラッパーを設計し、呼び出し側（Server Component / Server Action）で `unauthorized()` に変換する。
なお `unauthorized()` / `forbidden()` は experimental で、`next.config.ts` の `experimental.authInterrupts: true` が前提になる。

**根拠**:
- Next.js の `unauthorized()` / `forbidden()` が throw する Error の構造（`digest` 値や内部クラス名）は **公開 API ではなく実装詳細**であり、マイナーバージョンアップでも変わりうる
- `rejects.toThrow(/UNAUTHORIZED/)` のようなメッセージ正規表現マッチングは将来の i18n / メッセージ変更で壊れる
- テストの目的は「**認可で守られているか**」であって「**Next.js が何を throw したか**」ではない。throw の有無に加えて、認可前に保護対象のデータへアクセスしていないことを検証すれば十分
- 独自エラーラッパー（例: `AuthorizationError` クラス）を設けると、DAL の単体テストを Next.js から独立させられ、クラス判定で厳密に検証できる。トレードオフとして変換層が必要

**コード例**:
```ts
// Good: throw されたことだけ検証（内部実装非依存）
import { vi, test, expect, beforeEach } from 'vitest';

vi.mock('./auth', () => ({ verifySession: vi.fn() }));
vi.mock('@/lib/db', () => ({ db: { post: { findUnique: vi.fn() } } }));

beforeEach(() => vi.clearAllMocks());

test('未ログインなら認可エラーを投げる', async () => {
  const { verifySession } = await import('./auth');
  const { db } = await import('@/lib/db');
  const { getMyDraft } = await import('./post');
  vi.mocked(verifySession).mockResolvedValue(null);

  // unauthorized() の内部エラー型に依存せず、throw 自体だけ検証
  await expect(getMyDraft('post-1')).rejects.toThrow();
  // 認可チェックを消しても後続の notFound() などで throw されるので、保護対象に触れていないことも確かめる
  expect(db.post.findUnique).not.toHaveBeenCalled();
});

// Good: 独自エラーラッパー設計（DAL を Next.js から独立させたい場合）
// app/_lib/dal/errors.ts
export class AuthorizationError extends Error {
  constructor() { super('AUTHORIZATION_FAILED'); }
}

// DAL は独自エラーを投げる純粋関数として設計
export async function getMyDraft(id: string) {
  const session = await verifySession();
  if (!session) throw new AuthorizationError();
  // ...
}

// 呼び出し側（Server Component / Server Action）で Next.js の関数に変換
import { unauthorized } from 'next/navigation';
try {
  const draft = await getMyDraft(id);
} catch (e) {
  if (e instanceof AuthorizationError) unauthorized();
  throw e;
}

// テスト: クラス判定で厳密に検証できる
test('未ログインなら AuthorizationError を投げる', async () => {
  vi.mocked(verifySession).mockResolvedValue(null);
  await expect(getMyDraft('post-1')).rejects.toBeInstanceOf(AuthorizationError);
});

// Bad: Next.js 内部実装に依存した検証
await expect(getMyDraft('post-1')).rejects.toThrow(/UNAUTHORIZED/); // メッセージに依存
await expect(getMyDraft('post-1')).rejects.toMatchObject({
  digest: 'NEXT_HTTP_ERROR_FALLBACK;401', // 内部 digest 値に依存
});
```

**出典**:
- [Next.jsの考え方 / DAL のテストと特殊エラーの検証](https://zenn.dev/akfm/books/nextjs-basic-principle)
- [Next.js Docs: unauthorized](https://nextjs.org/docs/app/api-reference/functions/unauthorized) (Next.js公式、Experimental。`experimental.authInterrupts` の有効化が必要) ※2026-10-25 確認

**取り込み元**: 別プロジェクト sstf-5461-admin-app チームドキュメント (2026-05-16 手動取り込み、akfm_sato 氏の Zenn book を原典として参照)

**バージョン**: Next.js 16+（`unauthorized()` / `forbidden()` は `experimental.authInterrupts: true` が前提）
**確信度**: 中（出典は 1 冊の Zenn book のみ）
**最終更新**: 2026-10-25

---

### 7. 判別可能ユニオンの結果をテストするときは `expect(...).toBe(true)` ではなく `expect.assert` で型を絞り込み、共有する検証は `vi.defineHelper` で包む

`safeParse` の戻り値のような判別可能ユニオンは、`expect(result.success).toBe(true)` を書いても型が絞り込まれず、続く `result.data` で型エラーになる。`as` や `!` で消さず、`expect.assert(result.success, message)` で実行時の検証と型の絞り込みを同時に行う。
失敗時に期待値との差分も見たい場合は、`if` の中で `expect.assert.fail(actual, expected, message)` を呼ぶ。複数のテストで使うなら関数に切り出し、`vi.defineHelper` で包んで失敗位置を呼び出し側の行にする。

**根拠**:
- `expect.to*` のマッチャーは型を絞り込まない。`expect.assert` は chai の `assert` の再エクスポートで、型を絞り込みたいときに使う（Vitest 公式）
- `expect.assert.fail` は `never` を返すので、`if` の中に置けば以降の型が絞り込まれる。第 2 引数に `expect.objectContaining({ success: true })` を渡すと差分のマーカーが `success` の行だけに付いた、と報告されている（Vitest 5.1.2）
- `expect.unreachable` でも型は絞り込めるが、メッセージが「到達してはいけない場所に来た」という形になり、どの値が期待と違ったのかが直接は出ない（同記事）
- `vi.defineHelper` で包むと、エラーのスタックトレースがヘルパーの内部ではなく呼び出した行を指す（Vitest 公式、4.1.0+）

**コード例**:
```ts
import { expect, test, vi } from 'vitest';
import { z } from 'zod';

const UserSchema = z.object({ name: z.string(), age: z.number() });

// Good: 検証と型の絞り込みを 1 行で行う
test('年齢を読み取れる', () => {
  const result = UserSchema.safeParse({ name: 'John', age: 25 });
  expect.assert(result.success, 'safeParse should succeed');
  expect(result.data.age).toBe(25);
});

// Good: 差分と失敗理由も出す共有ヘルパー
// アサーション関数は呼び出す名前に明示的な型注釈が必要なので、型は const 側に書く（無いと TS2775）
type AssertParsed = <T>(result: z.ZodSafeParseResult<T>) => asserts result is z.ZodSafeParseSuccess<T>;

export const assertParsed: AssertParsed = vi.defineHelper(
  (result: z.ZodSafeParseResult<unknown>) => {
    if (!result.success) {
      expect.assert.fail<unknown>(
        result,
        expect.objectContaining({ success: true }),
        `expected success to be true\n${result.error.message}`,
      );
    }
  },
);

// Bad: 実行時は検証されるが型は絞り込まれず、アサーションで消すことになる
test('年齢を読み取れる', () => {
  const result = UserSchema.safeParse({ name: 'John', age: 25 });
  expect(result.success).toBe(true);
  expect(result.data!.age).toBe(25);
});
```

**アンチパターン**:
- 型を絞り込むための `if (result.success) { expect(...) }`（失敗時に中の `expect` が実行されず、テストが通る）
- ヘルパーを `vi.defineHelper` で包まず、失敗位置がどのテストでもヘルパー内の同じ行になる

**出典引用**:
> "This is especially useful if you need to narrow down the type, since `expect.to*` methods do not support that"
> ([Vitest Docs のソース: api/expect.md](https://github.com/vitest-dev/vitest/blob/main/docs/api/expect.md), セクション "assert") ※2026-12-22に実際にfetch成功

> "expect.assert.fail は never を返す、つまり、大域脱出する関数なので、if の中に置けば、型の絞り込みが expect.unreachable と同様に効かせられます。"
> ([型絞り込みは expect.unreachable ではなく expect.assert.fail を使おう【Vitest】【訂正】](https://zenn.dev/yumemi_inc/articles/vitest-expect-assert-fail), セクション "読みやすい「判別用プロパティ」差分を出すための fail の使い方") ※2026-12-22に実際にfetch成功

**出典**:
- [Vitest Docs のソース: api/expect.md](https://github.com/vitest-dev/vitest/blob/main/docs/api/expect.md) (Vitest 公式、`expect.assert` による型の絞り込みと `expect.unreachable`) ※2026-12-22に実際にfetch成功
- [Vitest Docs のソース: api/vi.md](https://github.com/vitest-dev/vitest/blob/main/docs/api/vi.md) (Vitest 公式、`vi.defineHelper`) ※2026-12-22に実際にfetch成功
- [Vitest Docs のソース: api/assert.md](https://github.com/vitest-dev/vitest/blob/main/docs/api/assert.md) (Vitest 公式、`assert.fail` のシグネチャ) ※2026-12-22に実際にfetch成功
- [型絞り込みは expect.unreachable ではなく expect.assert.fail を使おう【Vitest】【訂正】](https://zenn.dev/yumemi_inc/articles/vitest-expect-assert-fail) (Zenn ゆめみ Honey32、メッセージ・差分・型の絞り込みの比較と Valibot 用ヘルパー) ※2026-12-22に実際にfetch成功

**バージョン**: Vitest 4.1.0+（`vi.defineHelper`）。記事の検証は Vitest 5.1.2 / Valibot 1.6.0
**確信度**: 高（型の絞り込みと `vi.defineHelper` は Vitest 公式。差分の見え方は記事の検証）
**最終更新**: 2026-12-22

---

### 8. Vitest の `isolate: false` は `projects` で分けて段階的に入れ、`vi.mock` を使うファイルは隔離を残す — 導入時はファイル順をシャッフルして状態の漏れを探す

Vitest は既定でテストファイルごとに隔離した環境を作るため、ファイル数が多いと準備とモジュールの読み込みに時間がかかる。
副作用に頼らず後片付けができているテストなら、`isolate: false` で短縮できる。
ただしファイル間でグローバルな状態が共有されるので、一括で無効にせず、`projects` で隔離を残すファイルを分ける。

**根拠**:
- Vitest 公式 docs は、隔離がテスト時間を大きく増やすこと、副作用に頼らず状態を片付けているプロジェクトなら無効化で速くなること、`projects` で一部のファイルだけ無効にできることを説明している。`vmThreads` / `vmForks` プールでは `isolate` は効かない
- 共通 UI パッケージ（179 ファイル・821 テスト）で `threads` + `isolate: false` にし、`vi.mock` を使う 5 ファイルだけ隔離を残すと、Vitest の Duration が 45.07 秒から 6.75 秒になったと報告されている（各 1 回の計測。プールの変更と同時なので、`isolate` だけの効果ではない）
- 同じ報告では、`--sequence.shuffle.files` で順番を変えて流すと 3 ファイルで問題が出た。`Object.defineProperty(globalThis, ...)` で定義した `localStorage` などが、同じスレッドで後に動くファイルへ残っていた
- 単体テストに実ブラウザの起動が混ざっていないかも確認する。同じ報告の別パッケージでは、ブラウザを使うテストを `*.browser.test.*` に分けて単体テストから外し、`isolate: false` も入れて 125.27 秒から 12.53 秒になった（内訳は未計測）
- 時間は減っても、メモリの最大使用量は 4 アプリ中 2 つで増えた。並列数を上げる根拠にはしない

**コード例**:
```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config';

// vi.mock を使うファイル（隔離を残す）
const mocked = ['src/a.test.tsx', 'src/b.test.tsx'];
const browser = '**/*.browser.test.*'; // 実ブラウザを使うテストは別のジョブで動かす

// Good: 隔離の有無を projects で分ける
export default defineConfig({
  test: {
    projects: [
      {
        extends: true,
        test: {
          name: 'unit',
          pool: 'threads',
          isolate: false,
          exclude: ['**/node_modules/**', browser, ...mocked],
        },
      },
      {
        extends: true,
        test: { name: 'unit-isolated', pool: 'threads', isolate: true, include: mocked },
      },
    ],
  },
});

// Bad: 全ファイルで一括して無効にし、いつもの順番で通ったことだけを確認する
// export default defineConfig({ test: { isolate: false } });
```

```bash
# 導入する変更の中で、ファイル順を変えて何度か流す
npx vitest run --sequence.shuffle.files
```

**アンチパターン**:
- シャッフルで落ちたテストを、順番を固定して通す（状態を残しているテストの側を直す）
- どこに時間がかかっているかを見ずに設定を変える（先に `Duration` の内訳を確認する。`tests` が大半なら設定変更の効果は小さい）

**出典引用**:
> "In this case disabling isolation will improve the speed of your tests."
> ([Improving Performance - Vitest docs](https://github.com/vitest-dev/vitest/blob/main/docs/guide/improving-performance.md), セクション "Test Isolation") ※2026-12-26に実際にfetch成功

> "isolate:false を入れるなら、シャッフル実行を同じ変更の中で必ず流す、というのがこの日の学びである。"
> ([Vitest単体テストに隠れたChromium｜125秒が12.5秒に](https://zenn.dev/torcheees/articles/vitest-hidden-chromium-unit-test), セクション "2. isolate:false で壊れたテストと、隔離を残した5本") ※2026-12-26に実際にfetch成功

**出典**:
- [Improving Performance - Vitest docs](https://github.com/vitest-dev/vitest/blob/main/docs/guide/improving-performance.md) (Vitest 公式 docs のソース、隔離のコスト・`projects` での分割・`Duration` の読み方) ※2026-12-26に実際にfetch成功
- [isolate - Vitest docs](https://github.com/vitest-dev/vitest/blob/main/docs/config/isolate.md) (Vitest 公式 docs のソース、既定値と効かないプール) ※2026-12-26に実際にfetch成功
- [Vitest単体テストに隠れたChromium｜125秒が12.5秒に](https://zenn.dev/torcheees/articles/vitest-hidden-chromium-unit-test) (Zenn torcheees株式会社、短縮の実測・壊れたテストの原因・メモリが増えた例) ※2026-12-26に実際にfetch成功

**バージョン**: Vitest（`projects` に対応した版）
**確信度**: 高（隔離の仕組みと `projects` は公式 docs。`vi.mock` のファイルだけ隔離を残す分け方と計測値は単一記事の報告）
**最終更新**: 2026-12-26

---
