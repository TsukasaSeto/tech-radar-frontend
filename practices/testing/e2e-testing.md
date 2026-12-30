# E2E テストのベストプラクティス

## ルール

### 1. E2E テストはユーザーの重要なジャーニーに絞る

E2E テストはコスト（実行時間・メンテコスト）が高いため、
ビジネスクリティカルなユーザーフローのみをカバーする。

**根拠**:
- E2E テストはユニット・コンポーネントテストより10〜100倍遅い
- すべての機能をE2EでカバーしようとするとCI時間が数時間になる
- テストピラミッドの最上位として、ユニット/コンポーネントテストでカバーできないフローのみ担う
- **「破壊テスト（sabotage method）」で実効性を検証する**: テストを追加・保守する前に「このテストが対象機能を削除しても通るか？」を問う。通る場合は存在を確認しているだけの「劇場テスト」であり、削除または書き直すべきである
- AI エージェントや Playwright のテスト用 MCP サーバーが生成したテストも同じ点検が要る。計画で「`2 items left` と表示される」と指示したのに `expect(getByTestId('todo-count')).toBeVisible()` だけが記録され、操作を 1 つ削った変異でも PASSED になった（`toHaveText('0 items left')` に直すと失敗した）と報告されている（Playwright 1.65.1）。コメントに計画の文言が残るため、レビューでは検証しているように見える

**コード例**:
```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  timeout: 30_000,
  retries: process.env.CI ? 2 : 0,  // CI では最大2回リトライ
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',  // 失敗時のみトレース保存
  },
});

// e2e/auth.spec.ts - 重要なジャーニー: 認証フロー
import { test, expect } from '@playwright/test';

test.describe('認証フロー', () => {
  test('ユーザーがログインしてダッシュボードを見られる', async ({ page }) => {
    await page.goto('/login');
    await page.getByLabel('メールアドレス').fill('user@example.com');
    await page.getByLabel('パスワード').fill('password123');
    await page.getByRole('button', { name: 'ログイン' }).click();

    await expect(page).toHaveURL('/dashboard');
    await expect(page.getByRole('heading', { name: 'ダッシュボード' })).toBeVisible();
  });

  test('無効な認証情報でエラーメッセージが表示される', async ({ page }) => {
    await page.goto('/login');
    await page.getByLabel('メールアドレス').fill('wrong@example.com');
    await page.getByLabel('パスワード').fill('wrongpassword');
    await page.getByRole('button', { name: 'ログイン' }).click();

    await expect(page.getByRole('alert')).toContainText('メールアドレスまたはパスワードが間違っています');
  });
});
```

**破壊テストの判定チェックリスト**:
```
E2E テストを追加・レビューするとき:
  [ ] このテストが対象機能を削除したら失敗するか？（No → 劇場テスト）
  [ ] action → state change を検証しているか？（ボタンを押す → エラーが出る）
  [ ] 単なる要素の存在確認だけでないか？（toBeVisible() のみ → 劇場テスト候補）

劇場テストの例:
  expect(page.locator('body')).toBeVisible()  // body が存在するだけを確認
  expect(page.getByRole('button')).toBeVisible()  // ボタンが存在するだけを確認

実効テストの例:
  await page.getByRole('button', { name: '送信' }).click()
  await expect(page.getByRole('alert')).toContainText('入力内容を確認してください')
  // → 送信ボタンのバリデーション動作を検証
```

**出典**:
- [Playwright Docs: Getting Started](https://playwright.dev/docs/intro) (Playwright公式)
- [Google Testing Blog: Just Say No to More End-to-End Tests](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html)
- [I Had 160 Playwright Tests. I Deleted All of Them. Here's Why.](https://dev.to/madan_dhoundiyal_61ef7c1e/i-had-160-playwright-tests-i-deleted-all-of-them-heres-why-2ma9) (dev.to、破壊テスト法・劇場テストの排除) ※2026-06-22に実際にfetch成功
- [AIが生成したPlaywrightテストは「通る」けど「守らない」― toBeVisible() がバグを見逃した実験](https://zenn.dev/qingshanfeihu/articles/pw-ai-e2e-01-d3xm70) (Zenn qingshanfeihu、MCP で生成したテストの `toBeVisible()` が変異を見逃した実測) ※2026-11-25 fetch
  > "文字列を比較していません。"
  > (セクション "計画では「文字列を確認しろ」と書いた")

> "These aren't tests. They're theater."
> ([I Had 160 Playwright Tests. I Deleted All of Them. Here's Why.](https://dev.to/madan_dhoundiyal_61ef7c1e/i-had-160-playwright-tests-i-deleted-all-of-them-heres-why-2ma9), セクション "The Core Problem") ※2026-06-22に実際にfetch成功

**バージョン**: Playwright 1.40+
**確信度**: 高
**最終更新**: 2026-11-25

---

### 2. Page Object Model でテストコードを保守しやすくする

E2E テストの操作ロジックを Page Object クラスに抽出し、テストコードとUI実装を分離する。

**根拠**:
- UIの変更（ボタンのテキスト変更など）があっても Page Object だけ修正すればよい
- テストコードが「何をするか」に集中し、「どうやるか」が隠蔽される
- Page Object の再利用で複数テスト間の重複を削減できる
- **規模が大きくなると Page Object 1層だけでは変更が散る**。「UI要素の定義」「複数画面をまたぐ業務操作」「アサーション」「環境設定・定数」の4種類の変更はそれぞれ異なる頻度・理由で発生するため、責務ごとに層を分けると変更の影響範囲が層内に閉じる: ①Page Object（ロケータと基本操作のみ）②Actions（複数画面にまたがる業務フロー、`expect()` は使わず成否を `boolean` で返す）③Tests（アサーションのみ。UI構造を知らない）④Config/Env（環境設定・定数）
- Actions 層が `expect()` を持たず boolean を返す設計にすると、「操作の成否判定」と「テストとしての合否判定」が分離され、同じ Actions を複数のテストパターン（正常系・異常系）で再利用しやすくなる
- ロケータはコンストラクタの中で代入する（下のコード例の形）。Playwright 1.65 から TypeScript のクラスフィールドが `tsconfig.json` の `useDefineForClassFields` に従う（`ES2022` 以降の `target` と `target` 未指定で有効）ため、`readonly submit = this.page.getByRole(...)` のようにフィールド初期化子からコンストラクタ引数プロパティを読むと、初期化子が先に走って `TypeError` になる

**コード例**:
```ts
// e2e/pages/login-page.ts
import { Page, Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitButton: Locator;
  readonly errorMessage: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.getByLabel('メールアドレス');
    this.passwordInput = page.getByLabel('パスワード');
    this.submitButton = page.getByRole('button', { name: 'ログイン' });
    this.errorMessage = page.getByRole('alert');
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }
}

// e2e/auth.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from './pages/login-page';

test('正しい認証情報でログインできる', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login('user@example.com', 'password123');

  await expect(page).toHaveURL('/dashboard');
});
```

**4層構造のコード例（大規模プロジェクト向け拡張）**:
```ts
// Layer 1: Page Object — ロケータと基本操作のみ
export class SearchPage {
  readonly searchButton: Locator;
  async search(keyword: string): Promise<void> {
    await this.keywordInput.fill(keyword);
    await this.searchButton.click();
  }
}

// Layer 2: Actions — 複数画面をまたぐ業務操作。expect() は使わず boolean を返す
export class SearchAction {
  async isProductDetailVisible(): Promise<boolean> {
    try {
      await this.productPage.detailPanel.waitFor({ state: 'visible' });
      return true;
    } catch {
      return false;
    }
  }
}

// Layer 3: Tests — アサーションのみ。UI構造を一切知らない
test('商品を検索して詳細を開く', async ({ searchAction }) => {
  await searchAction.searchAndOpenFirst('ノート');
  expect(await searchAction.isProductDetailVisible()).toBe(true);
});
```

**出典引用**:
> "継続性は意志や体制で維持するものではなく、「捨てる」が合理的にならない構造を保つこと"
> ([Structured Playwright —— 継続性から設計するE2Eテストの4層構造とハーネス](https://zenn.dev/mov_ish/articles/structured-playwright-e2e), セクション本文) ※2026-08-19に実際にfetch成功

**出典**:
- [Playwright Docs: Page Object Models](https://playwright.dev/docs/pom) (Playwright公式)
- [Structured Playwright —— 継続性から設計するE2Eテストの4層構造とハーネス](https://zenn.dev/mov_ish/articles/structured-playwright-e2e) (Zenn、Page Object/Actions/Tests/Config の4層分離とActions層のboolean返却パターン) ※2026-08-19 fetch
- [Playwright Release notes: Version 1.65](https://github.com/microsoft/playwright/blob/main/docs/src/release-notes-js.md) (Playwright 公式、Breaking Changes: `useDefineForClassFields` に従うクラスフィールド) ※2026-11-11 fetch（playwright.dev が egress 不可のため GitHub 上の docs ソースで取得）
  > "A field initializer that reads a constructor parameter property now fails, because the initializer runs first"

**バージョン**: Playwright 1.40+（フィールド初期化子の注意は 1.65+）
**確信度**: 高
**最終更新**: 2026-11-11

---

### 3. テストデータは各テストで独立させ、`beforeEach` でリセットする

テスト間でデータが共有・依存しないようにする。
各テストは独立して実行でき、順序に依存しないようにする。

**根拠**:
- テストの実行順序に依存すると並列実行ができなくなる
- 前のテストが失敗したとき、後続テストが誤った状態でスタートして偽陰性になる
- テストの独立性は再実行可能性（Idempotency）を保証する
- サーバー側の状態（カートなど）を書き換えるテストで全テストが 1 つの storageState（同じアカウント）を共有すると、並列実行したテスト同士が互いのカートを消し合ってフレーキーになる。Playwright 公式は、サーバー側の状態を変えるテストにはワーカーごとに別アカウントで認証する方法を推奨している（状態を変えないテストは 1 アカウントの共有でよい）
- ローカルで E2E を走らせるときも、開発サーバーが `.env.local` の本番 Supabase `SERVICE_ROLE_KEY` を読んでいると、テスト経由の insert が RLS を迂回して本番テーブルに届く、と報告されている。E2E 用の `webServer` は本番キーを含まない専用の環境変数ファイル（ローカル DB など）で起動し、テスト作成データには `[TEST]` のような識別プレフィックスを付けて `globalTeardown` で削除できるようにする

**コード例**:
```ts
// playwright/fixtures.ts — ワーカーごとに別アカウントで 1 回だけログインし、storageState を差し替える
import { test as baseTest, expect } from '@playwright/test';
import fs from 'node:fs';
import path from 'node:path';

export { expect };

export const test = baseTest.extend<{}, { workerStorageState: string }>({
  storageState: ({ workerStorageState }, use) => use(workerStorageState),

  workerStorageState: [async ({ browser }, use) => {
    const id = test.info().parallelIndex;
    const fileName = path.resolve(test.info().project.outputDir, `.auth/${id}.json`);
    if (fs.existsSync(fileName)) {
      await use(fileName);
      return;
    }

    // storageState を外したクリーンな状態でログインする
    const page = await browser.newPage({
      baseURL: test.info().project.use.baseURL,
      storageState: undefined,
    });
    // ワーカー番号ごとのテスト用アカウント（ワーカー数ぶん事前に用意しておく）
    await page.goto('/login');
    await page.getByLabel('メールアドレス').fill(`e2e-user-${id}@example.com`);
    await page.getByLabel('パスワード').fill(process.env.TEST_USER_PASSWORD!);
    await page.getByRole('button', { name: 'ログイン' }).click();
    await page.waitForURL('/dashboard');

    await page.context().storageState({ path: fileName });
    await page.close();
    await use(fileName);
  }, { scope: 'worker' }],
});
```

```ts
// e2e/checkout.spec.ts
import { test, expect } from '../playwright/fixtures';

test.beforeEach(async ({ page }) => {
  // このワーカーのアカウントのカートだけをリセットする（page.request はページと Cookie を共有する）
  await page.request.delete('/api/cart');
});

test('商品をカートに追加して購入できる', async ({ page }) => {
  await page.goto('/products/1');
  await page.getByRole('button', { name: 'カートに追加' }).click();

  await page.goto('/cart');
  await expect(page.getByRole('listitem')).toHaveCount(1);

  await page.getByRole('button', { name: '購入する' }).click();
  await expect(page).toHaveURL('/order/confirmation');
});

// playwright.config.ts での並列実行設定
// workers: process.env.CI ? 1 : 4,  // CI では直列、ローカルは並列
```

**出典**:
- [Playwright Docs: Test Isolation](https://playwright.dev/docs/test-isolation) (Playwright公式)
- [Playwright Docs: Authentication](https://playwright.dev/docs/auth) (Playwright公式、"Moderate: one account per parallel worker" — "This is the recommended approach for tests that modify server-side state.") ※2026-10-25 確認
- [ローカル Playwright テストが本番 Supabase DB に書き込む罠](https://zenn.dev/joemike/articles/supabase-playwright-test-data-pollution-2026) (Zenn joemike、E2E の接続先 DB 隔離と `[TEST]` プレフィックス。単一の個人記事のため補足根拠) ※2026-10-31 fetch
  > ".env.local に本番 SERVICE_ROLE_KEY が入ったままローカル Playwright テストを走らせると、本番テーブルに直接 insert されます。"
  > (同記事、冒頭「結論：この3つを確認する」)

**バージョン**: Playwright 1.40+
**確信度**: 高
**最終更新**: 2026-10-31

---

### 4. Playwright の Fixture でテストの前提条件を宣言的に共有し、`page.route()` で外部 API を差し替える

認証状態・DBシード・共通コンテキストなどの前提条件は `test.extend()` で Fixture として定義し、
テストファイルをまたいで再利用する。`beforeEach` のコピーペーストを排除できる。
外部 API には `page.route()` でモックを挟み、テストを決定的にする。

**根拠**:
- Fixture は依存関係を宣言的に記述でき、必要なテストだけがセットアップコストを払う
- `scope: 'worker'` を使うと同じワーカー内で Fixture を1度だけ初期化でき、認証などの重い処理を最小化できる
- Page Object と組み合わせることでテストコードを最大限に簡潔にできる
- `page.click(selector)` ではなく `page.getByRole('button', { name: '保存' }).click()` のような Locator API を使う（`page.click()` は公式で非推奨）。actionability（visible・enabled・stable などの自動待機）はどちらも行うので、違いはそこではない。Locator は操作のたびに要素を取り直し（再解決）、複数の要素に一致するとエラーにする（strict）ため、再描画で要素が差し替わる SPA や、意図しない要素を押す取り違えに強い。セレクタは CSS クラスではなくロールで書く（#1 の方針）。記事では Locator への移行などで成功率が 72% → 99.5% に改善したと報告されている
- ハイドレーション前のクリックは Locator にしても防げない（enabled なボタンはイベントハンドラの登録前でも押せる）。準備が整うまでボタンを disabled にしておくか、準備完了を示す表示を `expect(...).toBeVisible()` などで待ってから操作する
- `page.route()` で外部 API をモックすると「実サーバーの応答タイミングによるフレーキー」が 8% → 1.2% に低下する（実測値）
- モックの応答は、本物の API が応答の検証に使うスキーマで検証してから返す。形がずれたモックは画面をエラー表示にするだけで、テストは落ちないことがある。モックで撮った基準画像に「並び順の更新に失敗しました」が写ったまま正解として残っていた事例が報告されている。想定外の API を `{ success: true }` で埋める catch-all も同じ見落としを生むので、未定義の API は失敗させる。`route` のハンドラーで投げた例外は実行中のテストの失敗になる（Playwright 1.63 で確認）。省略可能な項目の名前違いは検証を通るため、そこまで止めるなら `z.strictObject` のように未知の項目を拒む

**コード例**:
```ts
// e2e/fixtures.ts
import { test as base, expect } from '@playwright/test';
import { LoginPage } from './pages/login-page';
import { DashboardPage } from './pages/dashboard-page';

// Fixture の型定義
type TestFixtures = {
  loginPage: LoginPage;
  dashboardPage: DashboardPage;
  authenticatedPage: void; // 認証済み状態を保証するフィクスチャ
};

export const test = base.extend<TestFixtures>({
  // loginPage フィクスチャ: Page Object を自動的に用意
  loginPage: async ({ page }, use) => {
    const loginPage = new LoginPage(page);
    await use(loginPage);
  },

  // authenticatedPage フィクスチャ: ログイン済み状態を保証
  authenticatedPage: async ({ page }, use) => {
    // ストレージから認証状態を復元（global setup で保存済み）
    await page.goto('/dashboard');
    await expect(page).toHaveURL('/dashboard'); // 認証済みであることを確認
    await use(); // テスト実行
  },

  dashboardPage: async ({ page, authenticatedPage }, use) => {
    // authenticatedPage フィクスチャに依存（自動的に認証処理が走る）
    const dashboardPage = new DashboardPage(page);
    await use(dashboardPage);
  },
});

export { expect };

// e2e/dashboard.spec.ts - フィクスチャを使ったテスト
import { test, expect } from './fixtures';

test('ダッシュボードに統計データが表示される', async ({ dashboardPage }) => {
  // authenticatedPage フィクスチャが自動的に認証処理を済ませてくれる
  await expect(dashboardPage.statsSection).toBeVisible();
  await expect(dashboardPage.totalSalesCard).toContainText('売上');
});

test('ログインページのテスト（認証不要）', async ({ loginPage }) => {
  await loginPage.goto();
  await expect(loginPage.submitButton).toBeEnabled();
});
```

**`page.route()` による API モック**:
```ts
test('ユーザー情報が表示される', async ({ page }) => {
  // 外部 API を差し替え — ネットワーク依存を排除
  await page.route('**/api/user', async (route) => {
    await route.fulfill({
      status: 200,
      contentType: 'application/json',
      body: JSON.stringify({ id: 1, name: 'Test User' }),
    });
  });
  await page.goto('/dashboard');
  await expect(page.getByText('Test User')).toBeVisible();
});
```

**モックの応答を本物のスキーマで検証する**:
```ts
import type { Route } from '@playwright/test';
import type { ZodType } from 'zod';

// schema には、テスト用に書き直したものではなく API 側と共有しているスキーマを渡す
export async function fulfillMock(route: Route, schema: ZodType, body: unknown) {
  const result = schema.safeParse(body);
  if (!result.success) {
    const req = route.request();
    throw new Error(`モックが API の形と合わない: ${req.method()} ${req.url()}\n${result.error.message}`);
  }
  await route.fulfill({ json: body });
}
```

**出典**:
- [Playwright Docs: Fixtures](https://playwright.dev/docs/test-fixtures) (Playwright公式)
- [Playwright Docs: Authentication](https://playwright.dev/docs/auth) (Playwright公式)
- [Playwright Docs: Network](https://playwright.dev/docs/network) (Playwright公式、page.route() によるリクエストインターセプト)
- [Playwright導入で地獄を見た話 - 本番運用までに踏んだ罠と解決策](https://zenn.dev/devex12/articles/playwright-e2e-testing-guide) (Zenn devex12、Locator API と page.route() の実測改善値) ※2026-06-15 fetch
- [Playwright API: Page.click](https://playwright.dev/docs/api/class-page#page-click) (Playwright公式、"Discouraged: Use locator-based locator.click() instead."、`page.click()` も actionability チェックを行う) ※2026-10-25 確認
- [Playwright Docs: Auto-waiting](https://playwright.dev/docs/actionability) (Playwright公式、Enabled / Stable / Receives Events の定義) ※2026-10-25 確認
- [なぜ Playwright のモックを本物の API のスキーマで検証するのか](https://qiita.com/YujiNaramoto/items/127462b39b0fd9947ce0) (Qiita YujiNaramoto、基準画像にエラー画面が入った原因と、モックを本物のスキーマで検証する関数) ※2026-12-24に実際にfetch成功
  > "画面は応答をそのとおりに描いただけで、ずれていたのはモックの応答の形でした。"
  > (セクション "背景: テストは通るのに、画面は失敗していた")

**出典引用**:
> "Locator API を使え。page.click() ではなく page.locator().click() を使うだけで大半の問題は解決する。"
> ([Playwright導入で地獄を見た話](https://zenn.dev/devex12/articles/playwright-e2e-testing-guide), セクション "落とし穴1: ゴースト要素クリック") ※2026-06-15に実際にfetch成功

**バージョン**: Playwright 1.40+
**確信度**: 高
**最終更新**: 2026-12-24

---

### 5. `toHaveScreenshot()` で視覚的回帰テストを自動化する

Playwright の `expect(page).toHaveScreenshot()` でスクリーンショットを撮影・比較し、
UIの意図しない見た目の変化を自動的に検出する。
ピクセル単位の差分検出でリグレッションを防ぐ。

**根拠**:
- CSSの変更やサードパーティライブラリのアップデートによる意図しないUI崩れを自動検出できる
- スクリーンショットは CI のアーティファクトとして保存でき、差分を視覚的にレビューできる
- `maxDiffPixelRatio` で許容誤差を設定でき、アンチエイリアスや描画差異によるフレーキーを軽減できる
- 撮影前の待機に `waitForLoadState('networkidle')` は使わない。公式で非推奨（"Don't use this method for testing"）で、アニメーションの完了とも関係がない。画面が完成したことを示す要素を web-first アサーション（`expect(...).toBeVisible()` など）で待つ。アニメーションは `toHaveScreenshot()` の既定（`animations: 'disabled'`）で止まり、有限のアニメーションは完了まで早送りされる
- 日時やランダム ID など毎回変わる要素は `mask` で隠す
- Sentry をすでに使用するチームは Sentry Snapshots（beta）で CI 統合型スクリーンショット差分を追加できる。PR ごとに差分を検出して自動ブロックし、メタデータをエージェントのコンテキストとして渡せる点が特徴
- **Playwright 専用ではなく Vitest 4 の Browser Mode でも同種の視覚的回帰テストが書ける**（`toMatchScreenshot()`）。実運用の初回導入では複数の詰まりどころが報告されている: ブラウザプロバイダー設定、非同期レンダリング完了待ち、初回実行時のベースライン画像未存在エラー、依存パッケージ解決、オプションのネスト構造の違い。Playwright と Vitest どちらもコンポーネント/ページ単位のツールを既に使っている場合は、E2E とユニット/コンポーネントテストで視覚的回帰の仕組みを分けずに揃えられる

**コード例**:
```ts
// e2e/visual.spec.ts
import { test, expect } from '@playwright/test';

test.describe('視覚的回帰テスト', () => {
  test('トップページが期待通りに表示される', async ({ page }) => {
    await page.goto('/');

    // 画面の完成を示す要素を待ってから撮影（networkidle は使わない）
    await expect(page.getByRole('heading', { level: 1 })).toBeVisible();

    // ページ全体のスクリーンショットと比較（アニメーションは既定の animations: 'disabled' で止まる）
    await expect(page).toHaveScreenshot('top-page.png', {
      fullPage: true,
      mask: [page.getByTestId('updated-at')], // 毎回変わる日時は隠す
      maxDiffPixelRatio: 0.02, // 2%以内の差異は許容
    });
  });

  test('商品カードコンポーネントが正しく表示される', async ({ page }) => {
    await page.goto('/products');

    // 特定の要素だけをスクリーンショット
    const productCard = page.getByTestId('product-card').first();
    await expect(productCard).toHaveScreenshot('product-card.png');
  });

  test('ダークモードでも正しく表示される', async ({ page }) => {
    // カラースキームを設定
    await page.emulateMedia({ colorScheme: 'dark' });
    await page.goto('/');
    await expect(page.getByRole('heading', { level: 1 })).toBeVisible();

    await expect(page).toHaveScreenshot('top-page-dark.png', {
      maxDiffPixelRatio: 0.02,
    });
  });
});

// playwright.config.ts - スクリーンショット設定
// expect: {
//   toHaveScreenshot: { threshold: 0.2 }, // ピクセル差異の許容閾値
// },
// スクリーンショット更新: npx playwright test --update-snapshots
```

**出典**:
- [Playwright Docs: Visual Comparisons](https://playwright.dev/docs/test-snapshots) (Playwright公式)
- [Playwright API: toHaveScreenshot](https://playwright.dev/docs/api/class-pageassertions#page-assertions-to-have-screenshot-1) (Playwright公式、`animations` の既定は `"disabled"`) ※2026-10-25 確認
- [Playwright API: Page.waitForLoadState](https://playwright.dev/docs/api/class-page#page-wait-for-load-state) (Playwright公式、`'networkidle'` は "DISCOURAGED") ※2026-10-25 確認
- [Catch visual regressions with Snapshots, now in beta](https://blog.sentry.io/snapshots-available-beta/) (Sentry Blog、CI 統合型スクリーンショット差分 + エージェントコンテキスト対応) ※2026-06-11 fetch
- [Vitest 4 の Browser Mode で toMatchScreenshot を初めて書いてみた](https://zenn.dev/clopy/articles/vitest4-browser-mode-visual-regression-log) (Zenn Clopy、初回導入で遭遇した5つの詰まりどころの実体験ログ) ※2026-07-08に実際にfetch成功

> "プロバイダー設定・非同期レンダリング待ち・ベースライン未存在・依存解決・オプションのネストという5つの壁に順番にぶつかった"
> ([Vitest 4 の Browser Mode で toMatchScreenshot を初めて書いてみた](https://zenn.dev/clopy/articles/vitest4-browser-mode-visual-regression-log), セクション "つまずいたポイント") ※2026-07-08に実際にfetch成功

**バージョン**: Playwright 1.40+ / Vitest 4+（Browser Mode）
**確信度**: 高
**最終更新**: 2026-10-25

---

#### 追加根拠 (2026-05-06) — ルール1「E2E テストはユーザーの重要なジャーニーに絞る」

新たに以下の記事/ドキュメントで同じプラクティスが推奨された:
- [Playwright README](https://raw.githubusercontent.com/microsoft/playwright/main/README.md) (microsoft/playwright / mainブランチ) ※2026-05-06に実際にfetch成功

Playwright の公式 README は3つの重要な実装詳細を強調: (1) **Auto-waiting** — "No artificial timeouts. Playwright waits for elements to be actionable, and assertions automatically retry until conditions are met." 人工的な `setTimeout` や `waitForTimeout` は不要で、`await expect(locator).toBeVisible()` のようなアサーションが自動リトライを行う。(2) **User-centric locators** — `page.getByRole()`, `page.getByLabel()`, `page.getByPlaceholder()`, `page.getByTestId()` を優先し、脆弱な CSS セレクタを避ける。(3) **トレース/デバッグ** — 失敗時に実行トレース・スクリーンショット・動画を自動保存し、Trace Viewer で「すべてのアクション・DOMスナップショット・ネットワークリクエスト・コンソールメッセージ」を詳細確認できる。`trace: 'on-first-retry'` 設定（rule 1 のコード例に記載）はこの機能を活用する推奨設定。

**確信度**: 既存（高）→ 高（公式 README で実証済み）

---

#### 追加根拠 (2026-05-06) — ルール2「Page Object Model でテストコードを保守しやすくする」

新たに以下の記事/ドキュメントで同じプラクティスが推奨された:
- [Playwright README](https://raw.githubusercontent.com/microsoft/playwright/main/README.md) (microsoft/playwright / mainブランチ) ※2026-05-06に実際にfetch成功
- [React Testing Library README](https://raw.githubusercontent.com/testing-library/react-testing-library/main/README.md) (testing-library / mainブランチ) ※2026-05-06に実際にfetch成功

Playwright README は「Page Objects Pattern for maintainable, scalable test suites」として POM を明示推奨。React Testing Library README はフレームワーク横断で「The more your tests resemble the way your software is used, the more confidence they can give you.」という哲学を提示。テスト実装の詳細（内部状態・コンポーネント構造）ではなくユーザーの操作（what）に着目することが、POM と RTL 両方で共通した原則として確認された。

**確信度**: 既存（高）→ 高（複数の公式 README で実証済み）

---

#### 追加根拠 (2026-05-16) — ルール1「E2E テストはユーザーの重要なジャーニーに絞る」 — 手動取り込み

新たに sstf-5461-admin-app チームドキュメント（原典: akfm_sato 氏 Zenn book）から以下の知見を追加:

**Server Actions のテスト二層構造**:
- **単体テスト**: Server Action を直接呼び出して入力 → 出力を検証（FormData / Zod スキーマ / 認可失敗・バリデーション失敗・正常系・`revalidateTag` 呼び出し）
- **E2E テスト**: form 経由で実行し、ユーザー操作と完全に同じパスを通す（ブラウザの実 submit、Next.js のシリアライズ層・同一オリジン保護まで含めた検証）

ログイン・認証フロー（rule 1 のコード例）は Server Action ベースの form submit で実装されることが多く、この二層構造の代表例になる。

**JS 無効でも動作確認する重要フロー**:
重要なミューテーション（決済、投稿、削除、ログイン）はブラウザの JS 無効化状態でも form submit が成功することを確認する。
Server Actions は progressive enhancement で JS 無効でも動作するため、これを検証することで完全な可用性を担保する（アクセシビリティ / ネットワーク不安定環境 / ボット耐性の観点でも重要）。

**Playwright での JS 無効テスト**:
```typescript
// Playwright: context レベルで JS 無効化
import { test, expect } from '@playwright/test';

test('checkout form works without JS', async ({ browser }) => {
  const context = await browser.newContext({ javaScriptEnabled: false });
  const page = await context.newPage();
  await page.goto('/checkout');
  await page.fill('[name="email"]', 'test@example.com');
  await page.click('button[type="submit"]');
  await expect(page).toHaveURL('/checkout/complete');
});

// describe ブロック全体を JS 無効コンテキストにする書き方
test.describe('プログレッシブ・エンハンスメント', () => {
  test.use({ javaScriptEnabled: false });

  test('JS 無効でも投稿フォームが submit できる', async ({ page }) => {
    await page.goto('/posts/new');
    await page.fill('[name=title]', 'JS なし投稿');
    await page.fill('[name=body]', '本文');
    await page.click('button[type=submit]');
    await expect(page).toHaveURL(/\/posts\/[a-z0-9-]+/);
  });
});
```

重要なフロー（決済、投稿、認証）だけ JS 無効でもテストする運用が現実的。全テストで JS 無効化すると CI コストが倍増するため、対象を絞ること。

**出典**:
- [Next.jsの考え方 / Server Actions のテスト](https://zenn.dev/akfm/books/nextjs-basic-principle)

**確信度**: 既存（高） → 高

---

#### 追加根拠 (2026-05-06) — ルール5「`toHaveScreenshot()` で視覚的回帰テストを自動化する」

新たに以下の記事/ドキュメントで同じプラクティスが推奨された:
- [PlaywrightでVRT環境を構築し偽陽性を撲滅する](https://qiita.com/y_harada/items/b8a20797340a8ffcd75f) (Qiita y_harada / 2026-05) ※2026-05-06に実際にfetch成功
- [Visual Regression Testing: The Missing Piece in Your Testing Stack](https://dev.to/andresclua/visual-regression-testing-the-missing-piece-in-your-testing-stack-1c79) (dev.to andresclua / 2026-05) ※2026-05-06に実際にfetch成功

Dockerコンテナ内でPlaywrightを実行することで、CIとローカル環境のフォントレンダリング差異・サブピクセルアンチエイリアシングの違いを完全に排除し、スクリーンショット比較の偽陽性をゼロにできると両記事で実証された。共通した実装ポイント3点: (1) **CSSアニメーション無効化** — `page.addStyleTag({ content: '*, *::before, *::after { animation-duration: 0s !important; transition-duration: 0s !important; }' })` をVRTテスト前に実行し、アニメーション起因の差分を排除する。(2) **動的コンテンツのマスキング** — `toHaveScreenshot({ mask: [page.getByTestId('dynamic-date')] })` で日付・タイムスタンプなど毎回変わる要素をグレーボックスで隠す。(3) **Storybookとの連携** — `@storybook/test-runner` でStorybookのストーリーを全件VRTの対象にすることで、コンポーネント単位のリグレッションをCI段階で検出できる。

**確信度**: 既存（高）→ 高（Docker環境統一・Storybook連携で実証済み）

---

### 6. TypeScript インターフェースで定義した JSON テストデータでテストケースを動的生成する

テストデータを TypeScript インターフェースで型定義した JSON ファイルに外出しし、
`for` ループでテストケースを動的生成する。
テストコードと入力データを分離し、ケース追加コストをゼロにする。

**根拠**:
- テストデータをコード内にハードコードすると、ケース追加のたびにテストファイルを修正する必要がある
- JSON ファイルに分離することで、エンジニア以外（QA・企画）がテストデータを追加できる
- `satisfies` で JSON の推論型を TypeScript インターフェースと照合すると、項目の欠落や型の違いをコンパイル時に検出できる。`as ArticleData[]` は型を言い張るだけで何も検査しない（欠けた項目があっても通る）ので使わない。実行時に読み込むファイルや外部から受け取るデータは、型ではなくスキーマ検証（Zod など。`practices/api-client/type-safety.md` #2）で確かめる
- 認証情報は JSON に含めず環境変数から取得し、リポジトリへの機密情報漏洩を防ぐ

**コード例**:
```ts
// e2e/data/types.ts - テストデータの型定義
export interface ArticleData {
  id: string;
  title: string;
  body: string;
  tags: string[];
}

// e2e/data/test-articles.json
// [
//   { "id": "1", "title": "React入門", "body": "Reactの基礎...", "tags": ["react", "frontend"] },
//   { "id": "2", "title": "TypeScript基礎", "body": "TSの基礎...", "tags": ["typescript"] }
// ]

// e2e/article.spec.ts
import { test, expect } from '@playwright/test';
import type { ArticleData } from './data/types';
import testArticlesJson from './data/test-articles.json'; // tsconfig の resolveJsonModule が必要

// Good: JSON の中身がインターフェースに合わないとコンパイルエラーになる
const testArticles = testArticlesJson satisfies ArticleData[];
// Bad: const testArticles = testArticlesJson as ArticleData[];  // 項目が欠けていても通る

for (const article of testArticles) {
  test(`記事「${article.title}」を投稿できる`, async ({ page }) => {
    // 認証情報は環境変数から取得（JSON ファイルには含めない）
    await page.goto('/login');
    await page.getByLabel('メールアドレス').fill(process.env.TEST_USER_EMAIL!);
    await page.getByLabel('パスワード').fill(process.env.TEST_USER_PASSWORD!);
    await page.getByRole('button', { name: 'ログイン' }).click();

    await page.goto('/articles/new');
    await page.getByLabel('タイトル').fill(article.title);
    await page.getByLabel('本文').fill(article.body);

    for (const tag of article.tags) {
      await page.getByLabel('タグ').fill(tag);
      await page.keyboard.press('Enter');
    }

    await page.getByRole('button', { name: '投稿する' }).click();
    await expect(page.getByRole('heading', { name: article.title })).toBeVisible();
  });
}
```

**出典引用**:
> "TypeScript インターフェースで JSON スキーマを定義することで、データの型安全性を保証できる"
> ([PlaywrightのE2EテストでJSONデータを使ってテストケースを動的生成する](https://qiita.com/jptools_jp/items/7f5cdff3bf3fa77dffd3), Qiita jptools_jp / 2026-05) ※2026-05-06に実際にfetch成功

**出典**:
- [Playwright Docs: Parameterize tests](https://playwright.dev/docs/test-parameterize) (Playwright公式、ループでのテスト生成と外部ファイル（CSV）からのテスト生成) ※2026-10-25 確認

**バージョン**: Playwright 1.40+, TypeScript 5+（`satisfies` は 4.9+）
**確信度**: 高（テストの動的生成は公式ドキュメント、JSON + インターフェースの構成は 1 記事）
**最終更新**: 2026-10-25

---

### 7. Claude Code + Playwright CLI でコード不要の自然言語 E2E テストを実現する

Playwright CLI のスナップショット機能と Claude Code Agent Skills を組み合わせることで、
テストコードを書かずに自然言語でE2Eテストシナリオを記述・実行できる。
膨大な操作組み合わせのテストや、非エンジニアによるテスト定義に有効。

**根拠**:
- `playwright-cli snapshot` がYAML形式のページ構造と要素の `ref` 番号を生成し、
  AIが要素を自動特定・操作できるため、セレクタ管理が不要になる
- Agent Skills でテスト操作手順を Markdown で定義すると再利用可能なリファレンスになり、
  誰が書いても同じ操作が再現できる属人化を解消できる
- 期待値計算ロジックを TypeScript で独立実装することで、
  システム実装と分離した仕様適合性の検証が可能（単なる一貫性チェックを超える）
- エージェントに期待値とシナリオの両方を書かせると、テストを通すために期待値のほうを実装に合わせる余地が残る。CyberAgent の設計では、期待値は実装を読めない別のサブエージェントが仕様だけから作り、ファイルのハッシュを記録してロックする。シナリオを書くエージェントは期待値を変更できず、合否とレポートは AI を使わないプログラムが出す（バックエンド API の E2E で設計・検証中の事例）
- 権限は Claude Code の hooks で分け、hook 入力の `agent_type` で判別し、判別できないときは拒否する。hooks はコマンド文字列の照合なのでシェル経由の書き換えなどを止めきれず、ハッシュの照合で補っている

**コード例**:
```bash
# Playwright CLI スナップショットによるページ操作例
# AIが ref 番号で要素を自動特定し、人間は操作内容を自然言語で記述するだけ
playwright-cli click e42 --session=pc        # カートに追加ボタン
playwright-cli fill e15 "test@example.com" --session=pc
playwright-cli screenshot --output screenshots/cart-top.png --session=pc
```

**適用時のポイント**:
1. **テストケースプラン承認フロー**: AI実行前に生成した計画をレビューし、解釈ズレを事前検出
2. **期待値計算の独立実装**: TypeScript で別途実装しシステム実装と分離（仕様適合性の検証）
3. **従来テストとの使い分け**: 組み合わせ爆発するテスト（100ケース以上）に有効。
   シンプルなフローは従来の Playwright コードが適切

**出典引用**:
> "テスト手順を自然言語で書くだけで、AIが要素を自動で見つけて操作し、計算検証まで完結する仕組み"
> ([テストケースをコードで書かないE2Eテスト ── Claude CodeとPlaywright CLIで実現する自然言語テスト自動化](https://techblog.zozo.com/entry/claude-code-with-playwright-cli), ZOZOテクノロジーズ / 2026-05-13) ※2026-05-13に実際にfetch成功

**出典**:
- [AI での動作確認、何をしているか把握しないまま OK してませんか? ― その OK を仕組みで裏付ける E2E 基盤の設計](https://developers.cyberagent.co.jp/blog/archives/68751/) (CyberAgent、期待値を作る AI とシナリオを作る AI の分離・期待値のロック・AI を使わない判定) ※2026-12-23に実際にfetch成功
  > "期待値を作る側は実装を読めず、仕様だけから期待値を作る。シナリオを作る側は期待値を変更できない。"
  > (セクション "取り組んでいること")

**バージョン**: Playwright 1.40+, Claude Code（全バージョン）
**確信度**: 中
**最終更新**: 2026-12-23

---

### 8. E2E は dev サーバではなく、デプロイする静的ビルド成果物に対して回す

`next dev` に対する E2E は本番挙動を保証しない。`next build` の出力（例: `output: 'export'` を設定した `next build` が出力する `out/`。`next export` コマンドは廃止済み）を `serve` などで配信し、そのサーバーに対して Playwright を実行する。Vite 構成でも CI では `vite build` → `vite preview` の配信に切り替え、dev サーバー（未バンドル ESM 配信）はローカル開発用に残す。

**根拠**:
- `generateStaticParams()` の実装が誤っていると、dev サーバでは該当ページが表示できてしまうのに、ビルド成果物にはそのページ自体が生成されていない、という dev と本番で挙動が異なるバグが起こり得る。dev に対する E2E はこの種のバグを一切検出できない
- ビルドが重い場合は「入力が同じならビルドを省略する」キャッシュを入れてよいが、判定できないときは必ずビルドする側に倒す。省略判定が壊れたまま古い成果物を検証し続けるのが最も気づきにくい失敗パターンになる
- git worktree 等で並列実行する場合はポートの動的割当てが必要
- Playwright のワーカー数は CPU コア数の 50% 程度に抑えると安定する（Playwright の既定値も論理コア数の半分なので、`workers: '50%'` は既定を明示しているだけ）
- 正しさだけでなく速度の問題もある。Vite の dev サーバーはモジュールを未バンドルの ESM のまま個別に配信するため、`page.goto` のたびに大量のファイル取得が発生する。React + Vite の約 640 件のシナリオテストで、1 画面あたりのリクエストが dev サーバー 991 件 / 21.7 MB に対しビルド済みバンドル 33 件 / 0.4 MB、ロード時間の最悪値が 3,549 ms → 1,486 ms となり、CI だけ `vite preview` に切り替えて最遅シャードを 13.3 分 → 6.3 分に短縮したと報告されている（シャードごとのビルドは約 3 秒）

**コード例**:
```ts
// playwright.config.ts
export default defineConfig({
  webServer: {
    command: 'npx serve web/out -l 4173',
    url: 'http://localhost:4173',
    reuseExistingServer: !process.env.CI,
  },
  workers: '50%',
});
```

**出典引用**:
> "ページを増やしたときに `generateStaticParams` の実装が間違っていると、dev では見えるのに `web/out` にファイルが無い、ということが起きます。dev に対する E2E は、これを一切検出できません。"
> ([dev サーバではなく、デプロイする静的 HTML に対して E2E を回す](https://qiita.com/kodomo-news/items/b2e1222a6e6da1fe2ee0), セクション "Dev と本番で挙動が違うclass がある") ※2026-08-15に実際にfetch成功

> "判定できないときは必ずビルドする側に倒しています。省略の判定が壊れたときに古い成果物を検証し続けるのが、いちばん困る失敗だからです。"
> ([dev サーバではなく、デプロイする静的 HTML に対して E2E を回す](https://qiita.com/kodomo-news/items/b2e1222a6e6da1fe2ee0), セクション "ビルドが重いので、入力が同じなら省略する") ※2026-08-15に実際にfetch成功

> "1つのシャードの中で page.goto は約160回呼ばれます。画面遷移のたびに約1,000件のファイルフェッチが走るため"
> ([Playwright実行時間を半減させ開発スピードに寄与するためのDeveloper Experience改善備忘録](https://zenn.dev/techbiz/articles/62981737621aa7), セクション "調査 2：全シャードを重くしていた未バンドルの Vite devサーバー") ※2026-11-30に実際にfetch成功

**出典**:
- [dev サーバではなく、デプロイする静的 HTML に対して E2E を回す](https://qiita.com/kodomo-news/items/b2e1222a6e6da1fe2ee0) (Qiita kodomo-news)
- [Playwright実行時間を半減させ開発スピードに寄与するためのDeveloper Experience改善備忘録](https://zenn.dev/techbiz/articles/62981737621aa7) (Zenn テックビズ、Vite dev サーバー配信が CI を遅くする計測と `vite preview` への切り替え) ※2026-11-30 fetch

**バージョン**: Next.js 15+（`output: 'export'` を使う構成を想定）, Vite, Playwright 1.40+
**確信度**: 中
**最終更新**: 2026-11-30

---

### 9. E2E テストは `console` / `pageerror` イベントを監視し、ブラウザ内部の異常も失敗条件にする

E2E テストは最終画面の見た目だけでなく、テスト実行中の `console.error` と `pageerror`（未捕捉例外）を収集し、それぞれ空配列であることをアサーションで強制する。ビジネス上意図されたメッセージ（バリデーション表示等）とプログラムの異常（未処理例外）を区別した上で、後者をゼロ件に保つ運用にすることで、「画面は正しく表示されたが内部では何か壊れている」状態を検出できる。

**根拠**:
- 画面が期待通り表示されていても、ブラウザ内部で `console.error` や未捕捉例外（`pageerror`）が発生している場合がある。見た目のアサーションだけでは検出できない
- ビジネス上意図されたメッセージと、プログラムの異常を区別した上で、後者をゼロ件に保つ
- 監視ロジックはテストケースごとではなく E2E のセットアップ/フィクスチャ層に共通実装し、監視漏れを防ぐ

**コード例**:
```ts
// fixtures.ts
import { test as base, expect } from '@playwright/test';

export const test = base.extend<{ failOnConsoleErrors: void }>({
  failOnConsoleErrors: [async ({ page }, use) => {
    const errors: string[] = [];
    page.on('console', (msg) => {
      if (msg.type() === 'error') errors.push(msg.text());
    });
    page.on('pageerror', (err) => {
      errors.push(err.message);
    });
    await use();
    expect(errors, `console/pageerror errors detected: ${errors.join(', ')}`).toEqual([]);
  }, { auto: true }],
});
```

**出典引用**:
> 「テストが最後まで進み、期待した画面が表示されたとしても、ブラウザ内部では問題が起きている可能性があります」
> ([console warning／pageerrorもE2Eの失敗条件にする【第39回】](https://qiita.com/mild_bonobo5557/items/57647eb7b494f0458940), 記事本文/導入部) ※2026-09-19に実際にfetch成功

**出典**:
- [console warning／pageerrorもE2Eの失敗条件にする【第39回】](https://qiita.com/mild_bonobo5557/items/57647eb7b494f0458940) (Qiita) ※2026-09-19 fetch

**バージョン**: Playwright（`page.on('console')` / `page.on('pageerror')`、全バージョン共通）
**確信度**: 中（Playwright 公式 API の正しい用法だが、単一著者・単一記事のみで独立ソースでの裏付けなし）
**最終更新**: 2026-09-19

---

### 10. E2E は Chromium 単体で終わらせず、WebKit エンジンと実機モバイルまで確認する

Playwright の `devices[]` によるモバイルエミュレーションだけでなく、`webkit` プロジェクトも `playwright.config.ts` に追加し、Safari 系エンジン特有のレンダリング・入力・フォーカス・イベント処理の差分を検出する。エミュレーションでの一次確認に加え、実機 Safari での確認をリリースゲートに組み込む。アクセシビリティ要件（タッチターゲットサイズ・コントラスト等）は `web-standards/accessibility.md` の該当ルールを参照し、本ルールでは重複記述しない。

**根拠**:
- Chromium 系ブラウザのみの E2E では、Safari/WebKit 特有のレンダリング崩れ・フォーカス順序・タッチイベントの差分を検出できない
- `devices['iPhone 13']` 等のエミュレーションは一次スクリーニングとして有効だが、実機での挙動と完全には一致しないため、最終確認は実機（または実機に近い環境）で行う
- 横スクロールの発生有無は `scrollWidth` / `clientWidth` の比較で機械的に検証できる

**コード例**:
```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } },
    { name: 'mobile-safari', use: { ...devices['iPhone 13'] } },
  ],
});
```

```ts
// 横スクロール発生の機械的検出
const hasHorizontalScroll = await page.evaluate(
  () => document.documentElement.scrollWidth > document.documentElement.clientWidth
);
expect(hasHorizontalScroll).toBe(false);
```

**出典引用**:
> 「主対象の利用環境で遊び続けられることを確認する」
> ([Chromiumだけで終わらせない――WebKit・iPhone・A11yまで確認する【第40回】](https://qiita.com/mild_bonobo5557/items/ad1cd95d6eb702bfdccf), 該当セクション) ※2026-09-19に実際にfetch成功

**出典**:
- [Chromiumだけで終わらせない――WebKit・iPhone・A11yまで確認する【第40回】](https://qiita.com/mild_bonobo5557/items/ad1cd95d6eb702bfdccf) (Qiita、アクセシビリティ関連の主張は `web-standards/accessibility.md` #1/#2/#3/#7 と重複するため本ルールでは多ブラウザ/実機確認の観点のみ採用) ※2026-09-19 fetch

**バージョン**: Playwright（`devices`、マルチプロジェクト構成、全バージョン共通）
**確信度**: 中（Playwright 公式 API 使用だが単一著者・単一記事のみ）
**最終更新**: 2026-09-19

---

### 11. Playwright のテストランナーを Bun に移すときは `bunx --bun` で起動し、`--only-changed`・`tsconfig` 依存・エラー文の機械照合が無いかを先に確認する

Playwright 1.65 からテストランナーが Bun 上で動く。起動は `bunx --bun playwright test` とし、`--bun` を付け忘れない（付けないと `bunx` から起動しても Node.js で動く）。Bun では一部の機能の挙動が Node.js と違うため、移行前に自分の CI がそれに依存していないか確認し、まず CI のジョブを 1 本だけ Bun にして Node.js のジョブと並走させる。

**根拠**:
- 公式リリースノートが Bun での相違点を明記している: watch モードが無い / `--only-changed` が import をたどらない / `--tsconfig` と `tsconfig.json` の JSX 設定が効かず、独自 ESM ローダーも使えない / スタックトレースに async フレームが無く、API 名がクラス名なし（`locator.click` → `click`）になりエラーメッセージやステップ名が変わる / テスト内のコンソール出力が trace と UI モードに入らない
- `--only-changed` は最も気づきにくい。テストが import する補助モジュールだけを変えると、Node.js では該当テスト 2 本が選ばれたのに Bun では 0 本・終了コード 0 になり、E2E が 1 本も走らないまま CI が緑になったと報告されている（Playwright 1.65 / Bun 1.4.4 / GitHub Actions ubuntu-latest で実測）
- 同じ実測（E2E 30 本・各 2 回・2 vCPU）でランナーの RSS は中央値 733.8 MB → 333.0 MB に減ったが、実行時間の差は実行間のぶれと同程度で、速くなるとは言えなかったと報告されている。この実測で確かめられた利点はメモリの削減で、速度を移行の理由にするなら自分の CI で計測してから決める
- 失敗時のコードフレームと `at` で始まるスタック行が Bun では出なかったとの報告もある（Bun 1.4.4 / Node.js v22.23.4 比較）。落ちた行の特定が要るときは Node.js で流し直す
- 公式 CI が確認しているのは Linux 上の Bun 1.4.3。1.65 から公式は Node.js 20 でのテストを行わない（Node.js 22 / 24 / 26 を使う）

**コード例**:
```yaml
# .github/workflows/e2e.yml — まず Bun のジョブを 1 本だけ足し、Node.js のジョブと並走させる
jobs:
  e2e-node:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with: { node-version: 24 }
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npx playwright test
  e2e-bun:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with: { node-version: 24 }
      # 実運用ではサードパーティ action を SHA でピン留めする（`practices/ci-cd/github-actions.md` #9）
      - uses: oven-sh/setup-bun@v2
      - run: npm ci                        # 依存の導入は npm のまま、変えるのは起動コマンドだけ
      - run: npx playwright install --with-deps chromium
      # Good: --bun を付けてテストランナーを Bun で動かす
      - run: bunx --bun playwright test
      # Bad: --bun なし（bunx から起動しても Node.js で動き、Bun の検証にならない）
      # - run: bunx playwright test
      # Bad: Bun では --only-changed が import をたどらず、補助モジュールだけの変更で 0 本・exit 0 になる
      # - run: bunx --bun playwright test --only-changed=origin/main
```

```ts
// Bad: CI の通知が Node.js 版のエラー文を文字列照合している（Bun では "locator.click" が "click" になり一致しなくなる）
if (log.includes('locator.click: Timeout')) notifyFlaky();
```

**アンチパターン**:
- `process.version` で Node.js かどうかを判定する（Bun 上では Node.js 互換のバージョン文字列が返る。Bun の判定は `process.versions.bun` で行う、と報告されている）
- パス別名を `--tsconfig` だけで渡したまま Bun に移す（Bun では効かない）

**出典引用**:
> "Pass the `--bun` flag, because without it `bunx playwright test` runs on Node.js"
> ([Playwright Release notes](https://github.com/microsoft/playwright/blob/main/docs/src/release-notes-js.md), セクション "Version 1.65" > "Run tests with Bun") ※2026-11-11に実際にfetch成功

> "Bun は 0 本で、終了コードは 0。"
> ([Playwright を Bun に移す前に確認したい 3 つのこと。メモリは半分、挙動は 6 つ違った](https://zenn.dev/nabeyan_dev/articles/fsfn-playwright-bun-test-runner), セクション "1. --only-changed を使ってへんか") ※2026-11-11に実際にfetch成功

> "--bun を省くと、bunx から起動しても Node.js で動きます"
> ([Playwright 1.65入門、Bunでテストを動かすと失敗表示の何が変わるか](https://qiita.com/kai_kou/items/a4f99fdc02193d07d62f), セクション "TL;DR") ※2026-11-11に実際にfetch成功

**出典**:
- [Playwright Release notes: Version 1.65](https://github.com/microsoft/playwright/blob/main/docs/src/release-notes-js.md) (Playwright 公式。playwright.dev が egress 不可のため GitHub 上の docs ソースで取得) ※2026-11-11 fetch
- [Playwright を Bun に移す前に確認したい 3 つのこと。メモリは半分、挙動は 6 つ違った](https://zenn.dev/nabeyan_dev/articles/fsfn-playwright-bun-test-runner) (Zenn、GitHub Actions での Node.js / Bun 比較実測と `--only-changed` の 0 本・exit 0) ※2026-11-11 fetch
- [Playwright 1.65入門、Bunでテストを動かすと失敗表示の何が変わるか](https://qiita.com/kai_kou/items/a4f99fdc02193d07d62f) (Qiita、`--bun` の有無と失敗表示の違い) ※2026-11-11 fetch

**バージョン**: Playwright 1.65+（公式 CI は Bun 1.4.3 / Linux）
**確信度**: 高
**最終更新**: 2026-11-11

---

### 12. 日付・時刻に依存する画面の E2E は `page.goto` の前に `page.clock.setFixedTime` で時計を固定し、`timezoneId` / `locale` も設定で揃える

「今日の予約」「今週」のように現在時刻で表示が変わる画面は、実行日や CI のタイムゾーン（GitHub Actions は UTC）で結果が変わる。Playwright の `page.clock.setFixedTime` で `Date.now()` / `new Date()` を固定し、ページ側の初期化が走る `page.goto` より前に呼ぶ。タイムゾーンと言語は `playwright.config.ts` の `use.timezoneId` / `use.locale` で固定する。

**根拠**:
- `setFixedTime` は `Date.now()` と `new Date()` だけを固定し、`setTimeout` などのタイマーはそのまま動く。トーストが数秒後に消えるといった画面の動きを確かめつつ、表示する日付だけを決められる（公式）
- 公式は「まず `setFixedTime` を使い、合わない場合に `install`（時間の停止・早送り・tick）を使う。`setSystemTime` は高度な用途のみ」としている（公式）
- ページを開いた時点で現在時刻を元にデータを作るアプリでは、`page.goto` の後に固定しても間に合わない（Zenn 記事の報告）
- タイムゾーンを日本時間に固定すると安定する一方、本番（UTC で動くサーバー）でだけ起きるずれを隠す。固定したテストとは別に、日付計算のユニットテストを `TZ=UTC` でも回すと報告されている（Zenn 記事）

**コード例**:
```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  use: {
    baseURL: 'http://localhost:4173/',
    locale: 'ja-JP',
    timezoneId: 'Asia/Tokyo',
  },
});

// e2e/today.spec.ts
import { test, expect } from '@playwright/test';

// Good: 固定する時刻は定数にまとめ、なぜその時刻かをコメントで残す
/** 2026-11-25（水）10:00。サンプルデータはこの日を基準に作られる */
export const NOW = new Date('2026-11-25T10:00:00+09:00');

test('今日の予約が表示される', async ({ page }) => {
  // Good: goto の前に固定する
  await page.clock.setFixedTime(NOW);
  await page.goto('./');
  await expect(page.getByText('今日の予約').first()).toBeVisible();
});

// Bad: ページを開いた後に固定する（初期化時の new Date() は実際の日時のまま）
test('今日の予約が表示される（Bad）', async ({ page }) => {
  await page.goto('./');
  await page.clock.setFixedTime(NOW);
});
```

**アンチパターン**:
- 実行日の曜日や月末に依存するテストを、時計を固定せずに書く（特定の日だけ落ちる）
- タイムゾーン固定のテストだけで日付計算を検証し、`TZ=UTC` の実行を持たない

**出典引用**:
> "Often you only need to fake `Date.now` while keeping the timers going."
> ([Playwright Docs: Clock](https://github.com/microsoft/playwright/blob/main/docs/src/clock.md), セクション "Test with predefined time") ※2026-11-22に実際にfetch成功

> "ポイントは、page.goto より前に時計を固定することです。"
> ([日付に左右されないテストにする：Vitest と Playwright の page.clock](https://zenn.dev/takahkok0812/articles/d6b26f71011c42), セクション "3. ブラウザの時計を固定する（page.clock）") ※2026-11-22に実際にfetch成功

**出典**:
- [Playwright Docs: Clock](https://github.com/microsoft/playwright/blob/main/docs/src/clock.md) (Playwright 公式。playwright.dev が egress 不可のため GitHub 上の docs ソースで取得。`setFixedTime` / `install` / `setSystemTime` の使い分け) ※2026-11-22 fetch
- [Playwright Docs: Emulation](https://github.com/microsoft/playwright/blob/main/docs/src/emulation.md) (Playwright 公式、`timezoneId` / `locale` の設定) ※2026-11-22 fetch
- [日付に左右されないテストにする：Vitest と Playwright の page.clock](https://zenn.dev/takahkok0812/articles/d6b26f71011c42) (Zenn、`goto` 前の固定・`TZ=UTC` でのテスト追加の実例) ※2026-11-22 fetch

**バージョン**: Playwright 1.45+（`page.clock`）
**確信度**: 高
**最終更新**: 2026-11-22

---

### 13. Playwright の `retries` を使うなら `flaky` 件数を集計して可視化し、定期ジョブで `--retries=0 --repeat-each=N` を回して失敗率を測る

CI で `retries` を有効にすると、1 回目に失敗してリトライで通ったテストは `flaky` に分類されるが、終了コードは 0 で CI は緑になる。リトライ自体は一時的な環境要因の吸収に有効なので外さなくてよいが、`flaky` 件数を JSON / JUnit レポートから毎回数えて 0 でなければ通知する。加えて、手動・定期のジョブで `--retries=0 --repeat-each=10` を回し、テストごとの失敗率を測る。flaky を CI で失敗させたいなら `--fail-on-flaky-tests` を使う。

**根拠**:
- Playwright 公式 docs は、1 回目に失敗しリトライで通ったテストを "flaky"、全リトライで失敗したテストを "failed" に分類すると説明している。CLI には `--repeat-each <N>` と `--fail-on-flaky-tests`（既定 false）がある
- Playwright 1.65.1 で、`waitForTimeout(800)` の後に `isVisible()` で判定するテストを `--repeat-each=20 --retries=0` で回すと 9/20 成功（失敗率 55%）だったが、同じテストを `--retries=2` で回すと `unexpected: 0`・`flaky: 7` となりパイプラインは緑だったと報告されている
- 同じ報告では、web-first アサーション（`await expect(locator).toBeVisible()`）は 20/20 で成功した。flaky の原因が固定時間の待機であれば、リトライではなく待ち方を直す
- 失敗の原因が環境ではなくコードのとき、リトライはバグを隠す。約 19% の確率で壊れる値を返す関数（0 埋め忘れ）を 1 万回検査した報告では、再実行なしの緑が 8,156 回、2 回まで再実行すると 9,922 回になった。乱数・時刻・並び順が原因なら、リトライせず値を固定する（時刻は #12。乱数は生成関数を引数で受け取り、最小と最大を直接渡す）

**コード例**:
```yaml
# .github/workflows/e2e.yml
jobs:
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npx playwright install --with-deps chromium
      # Good: PR ではリトライを許すが、flaky 件数を JSON レポートから数えて残す
      - run: npx playwright test --reporter=json > results.json
      - run: echo "flaky=$(jq '.stats.flaky' results.json)" >> "$GITHUB_STEP_SUMMARY"

  # Good: 手動・定期ジョブではリトライなしで繰り返し、失敗率を測る
  flake-hunt:
    if: github.event_name == 'workflow_dispatch' || github.event_name == 'schedule'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npx playwright install --with-deps chromium
      - run: npx playwright test --repeat-each=10 --retries=0

# Bad: retries: 2 を設定しただけで flaky 件数を誰も見ない
# → 失敗率 55% のテストでも、ほとんどの実行で緑として報告される
```

**アンチパターン**:
- CI が緑であることを「フレーキーなテストが無い」根拠にする
- `waitForTimeout()` で待ってから `isVisible()` で判定する（記事の実測では、待たずにその瞬間の値を返す `isVisible()` は遅い画面で 0/20 成功だった）

**出典引用**:
> "tests that failed on the first run, but passed when retried"
> ([Retries - Playwright docs (microsoft/playwright docs/src/test-retries-js.md)](https://github.com/microsoft/playwright/blob/main/docs/src/test-retries-js.md), セクション "Retries") ※2026-11-25に実際にfetch成功

> "Playwright はこの 7 回を flaky に分類しますが、終了コードは 0 なので、CI 上は成功扱いになります。"
> ([retries=2 は失敗率55%のテストを「緑」にする ― Playwrightのフレーキーを数字で測る](https://zenn.dev/qingshanfeihu/articles/pw-ai-e2e-02-56oxe8), セクション "retries=2 を付けると何が起きるか") ※2026-11-25に実際にfetch成功

**出典**:
- [Retries - Playwright docs](https://github.com/microsoft/playwright/blob/main/docs/src/test-retries-js.md) (Playwright 公式 docs のソース、passed / flaky / failed の分類) ※2026-11-25 fetch
- [Command line - Playwright docs](https://github.com/microsoft/playwright/blob/main/docs/src/test-cli-js.md) (Playwright 公式 docs のソース、`--repeat-each` / `--fail-on-flaky-tests`) ※2026-11-25 fetch
- [retries=2 は失敗率55%のテストを「緑」にする ― Playwrightのフレーキーを数字で測る](https://zenn.dev/qingshanfeihu/articles/pw-ai-e2e-02-56oxe8) (Zenn qingshanfeihu、Playwright 1.65.1 でリトライが flaky を隠す実測と flake-hunt ジョブ) ※2026-11-25 fetch
- [【検証】5回に1回落ちるテストを「2回まで再実行」にしたら、1万回中9,922回が緑になった](https://qiita.com/hashito/items/a3e65ebbd5cbfee796e5) (Qiita hashito、再実行がコードのバグを隠す確率の実測と、乱数を固定するテスト) ※2026-12-26に実際にfetch成功
  > "再実行は、この2つを区別してくれません。"
  > (セクション "再実行は、落ちる確率を掛け算で小さくする")

**バージョン**: Playwright Test（実測は 1.65.1）
**確信度**: 中（分類と CLI オプションは公式 docs。リトライで失敗率 55% のテストが緑になる実測は単一記事の報告）
**最終更新**: 2026-12-26

---

### 14. Playwright 1.66 以降の `retries` はエラー別のルールで書き、クラッシュだけを多めに再試行する — アサーション失敗の回数は増やさない

`retries` を一律に増やすと、ブラウザのクラッシュを吸収できる一方で、アサーションの失敗まで何度も再実行される。
1.66 からは `retries` にルールの配列を書けるので、通常の失敗は少なく、環境要因の失敗だけを多くする。
`flaky` 件数の集計（#13）は、この設定にしても続ける。

**根拠**:
- 各ルールは `count` と、省略できる `condition`（エラーメッセージに対する正規表現）を持つ。一致したルールのうち最大の `count` が使われ、`condition` の無いルールは常に一致する（公式 docs）
- 回数を決めるのは直近の失敗。クラッシュの後にアサーションで落ちたテストには、アサーション失敗側の回数だけが適用される（公式 docs）
- `condition` 付きのルールだけを書くと、一致しない失敗は再試行されない（1.66.1 での実測報告）
- `retryStrategy` で再試行の順番も選べる。`'deferred'` は未実行のテストの後ろに回すので、CI に時間制限があるとき全テストの初回結果を先にそろえられる。並列実行の負荷が失敗の原因なら、最後に 1 件ずつ動かす `'isolated'` を使う（公式 docs）
- 1.66 には破壊的変更もある。`locator.waitForFunction()` は非同期の述語の結果を待つようになった。1.65.2 では待たずに完了していたと報告されているので、更新後にここでタイムアウトしたら、待機時間を延ばす前に条件が満たされるかを確認する。先に 1.66 へ上げてテストを通し、その後で新しい設定を入れると原因を切り分けやすい

**コード例**:
```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';

// Good: 通常の失敗は 1 回、ブラウザやワーカーのクラッシュは 3 回まで
export default defineConfig({
  retries: process.env.CI
    ? [
        { count: 1 },
        { count: 3, condition: /Target crashed|worker process exited unexpectedly/ },
      ]
    : 0,
  retryStrategy: 'deferred', // 全テストの初回結果を先に出す
});

// Bad: クラッシュ対策として一律に増やす（アサーションの失敗も 3 回まで再実行される）
// export default defineConfig({ retries: 3 });
```

**アンチパターン**:
- `condition` にアサーションのエラー文や広すぎる正規表現（`/Error/` など）を書き、本物の不具合まで多く再試行する
- 1.65 以前が残る環境に同じ設定を配る（1.65.2 では `retries` の配列も `'deferred'` も設定エラーで止まると報告されている）

**出典引用**:
> "The latest failed attempt decides: a test that first crashes and then fails on an assertion only gets the retries of the assertion failure."
> ([Retries - Playwright docs](https://github.com/microsoft/playwright/blob/main/docs/src/test-retries-js.md), セクション "Conditional retries") ※2026-12-26に実際にfetch成功

> "回数を決めているのは初回ではなく直近の失敗です。"
> ([Playwright 1.66入門、エラー別リトライの設定と移行で変わる4つの挙動](https://qiita.com/kai_kou/items/0d3dfd93b0164276e80f), セクション "途中でエラーの種類が変わる場合") ※2026-12-26に実際にfetch成功

**出典**:
- [Retries - Playwright docs](https://github.com/microsoft/playwright/blob/main/docs/src/test-retries-js.md) (Playwright 公式 docs のソース、エラー別の再試行と `retryStrategy`) ※2026-12-26に実際にfetch成功
- [Release notes - Playwright docs: Version 1.66](https://github.com/microsoft/playwright/blob/main/docs/src/release-notes-js.md) (Playwright 公式 docs のソース、追加された設定と破壊的変更) ※2026-12-26に実際にfetch成功
- [Playwright 1.66入門、エラー別リトライの設定と移行で変わる4つの挙動](https://qiita.com/kai_kou/items/0d3dfd93b0164276e80f) (Qiita kai_kou、1.66.1 と 1.65.2 の対照実行) ※2026-12-26に実際にfetch成功

**バージョン**: Playwright Test 1.66+（`retryStrategy` は 1.62+、`'deferred'` は 1.66+）
**確信度**: 高
**最終更新**: 2026-12-26

---

### 15. ポーリングをやめた・間隔を変えた画面の E2E は `page.clock.runFor()` で時計を進めて呼び出し回数を数える — `fastForward()` では回数を検査できない

「別のウィンドウを見ている間は API を呼ばない」のような仕様は、実時間で待たずに確かめられる。`page.clock.install()` を `page.goto` の前に呼び、`runFor()` で時計を進めて、その間の API の呼び出し回数を数える。
`fastForward()` は、期限の来たタイマーを最大 1 回しか動かさない。無操作でのログアウトの確認には向くが、「10 分間に何回呼ばれたか」の確認には使えない。日付の表示を固定するだけなら #12 の `setFixedTime` を使う。

**根拠**:
- 公式: `runFor` は時間に関わるコールバックをすべて動かす。`fastForward` は期限の来たタイマーを最大 1 回だけ動かし、ノート PC を閉じてしばらく後に開いた状態に相当する
- 1 分ごとの `setInterval` を残した画面で 10 分進めると、初回を含む呼び出しは `runFor` で 11 回、`fastForward` で 2 回だった（Playwright + Chromium 159 で確認）
- 画面の表示だけを見ると、同じ内容を返す余分な呼び出しに気づけない。回数と表示の両方を確かめる

**コード例**:
```ts
import { test, expect } from '@playwright/test';

test('定期取得をせず、focus を受けたら取り直す', async ({ page }) => {
  let label = '処理中';
  let calls = 0;
  await page.route('**/api/status', async (route) => {
    calls += 1;
    await route.fulfill({ json: { label } });
  });

  await page.clock.install(); // goto の前に入れる
  await page.goto('/exports');
  await expect(page.getByRole('status')).toHaveText('処理中');
  expect(calls).toBe(1);

  label = '完了'; // 次の取得が画面に反映されたと分かるように、先に変えておく
  await page.clock.runFor('10:00'); // 削除した定期取得の間隔より長く進める
  await expect(page.getByRole('status')).toHaveText('処理中');
  expect(calls).toBe(1);

  await page.evaluate(() => window.dispatchEvent(new FocusEvent('focus')));
  await expect(page.getByRole('status')).toHaveText('完了');
  expect(calls).toBe(2);
});

// Bad: 1 分ごとの定期取得が何回分たまっていても、最大 1 回しか動かない
// await page.clock.fastForward('10:00');
```

**アンチパターン**:
- 元の間隔より短い時間しか進めない（15 分ごとの定期取得が復活しても、10 分では気づけない）
- `dispatchEvent` だけで「タブに戻った」ことまで確かめたと考える。届くのはイベントだけで、フォーカスや `document.visibilityState` は変わらない

**出典引用**:
> "Advance the clock by jumping forward in time. Only fires due timers at most once."
> ([Playwright Docs: class Clock](https://github.com/microsoft/playwright/blob/main/docs/src/api/class-clock.md), セクション "Clock.fastForward") ※2026-12-30に実際にfetch成功

> "元のタイマーが少なくとも一度は動く長さを選び、回数を数える対象と、取得後に変わるはずの表示を決めます。"
> ([Playwrightの仮想時計で、定期取得をやめた画面をテストする](https://qiita.com/innovatelink/items/a80cb06b7bfd2ad75848), セクション "実際に待たずに、10分間の呼び出しを確かめる") ※2026-12-30に実際にfetch成功

**出典**:
- [Playwright Docs: class Clock](https://github.com/microsoft/playwright/blob/main/docs/src/api/class-clock.md) (Playwright 公式 docs のソース、`runFor` と `fastForward` の違い) ※2026-12-30に実際にfetch成功
- [Playwrightの仮想時計で、定期取得をやめた画面をテストする](https://qiita.com/innovatelink/items/a80cb06b7bfd2ad75848) (Qiita innovatelink、呼び出し回数と表示を分けて確かめるテストと、壊したときの失敗の仕方) ※2026-12-30に実際にfetch成功

**バージョン**: Playwright 1.45+（`page.clock`）
**確信度**: 高
**最終更新**: 2026-12-30

---
