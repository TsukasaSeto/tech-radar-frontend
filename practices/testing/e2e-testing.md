# E2E テストのベストプラクティス

## ルール

### 1. E2E テストは止まると困る流れに絞り、操作の結果まで確かめる

ログイン、購入、投稿など、止まると事業や利用者に大きく響く流れを選ぶ。画面に要素があることだけでなく、操作で何が変わったかを確かめる。

**根拠**:
- E2E テストは、実行にも調査にも時間がかかる。部品や関数のテストで見つけられる不具合は、そちらで確かめる
- `toBeVisible()` だけのテストは、数や文言が間違っていても通る。値まで比べる
- `toBeDisabled()` は `aria-disabled="true"` でも通る。`aria-disabled` は処理を止めず、`click()` は有効になるまで待つので、処理が動いてしまう不具合に気づけない。`press('Enter')` で押し、結果が変わらないことを確かめる
- 書いたテストは、対象の処理を一度わざと壊し、落ちることを確かめる。AI が書いたテストも同じ
- JavaScript が動かなくても使えることが要件のフォームは、`javaScriptEnabled: false` でも確かめる。すべてのテストで行う必要はない

**コード例**:
```ts
import { test, expect } from '@playwright/test';

// Good: 操作の前後で、件数と文言が変わる
test('完了にすると、残りの件数が減る', async ({ page }) => {
  await page.goto('/todos');
  await expect(page.getByRole('status')).toHaveText('残り 2 件');
  await page.getByRole('checkbox', { name: '牛乳を買う' }).check();
  await expect(page.getByRole('status')).toHaveText('残り 1 件');
});

// Good: JavaScript なしで使えることが要件のフォーム
test.describe('JavaScript が無効', () => {
  test.use({ javaScriptEnabled: false });
  test('問い合わせを送れる', async ({ page }) => {
    await page.goto('/contact');
    await page.getByLabel('内容').fill('営業時間を教えてください');
    await page.getByRole('button', { name: '送信' }).click();
    await expect(page.getByRole('heading', { name: '送信しました' })).toBeVisible();
  });
});

// Bad: 件数が間違っていても通る
test('残りの件数が出る', async ({ page }) => {
  await page.goto('/todos');
  await expect(page.getByRole('status')).toBeVisible();
});
```

**出典**:
- [Playwright Docs: Best Practices](https://playwright.dev/docs/best-practices) (Playwright公式) ※2026-12-29 確認
- [Playwright Docs: Auto-waiting](https://github.com/microsoft/playwright/blob/main/docs/src/actionability.md#enabled) (Playwright公式、`aria-disabled` を無効とみなす条件) ※2027-01-01 確認
- [AIが生成したPlaywrightテストは「通る」けど「守らない」― toBeVisible() がバグを見逃した実験](https://zenn.dev/qingshanfeihu/articles/pw-ai-e2e-01-d3xm70) (Zenn qingshanfeihu、MCP で生成したテストの `toBeVisible()` が変異を見逃した実測) ※2026-11-25 fetch

**バージョン**: Playwright 1.40+
**確信度**: 高
**最終更新**: 2027-01-01

---

### 2. 何度も使う画面の操作は、Page Object にまとめる

複数のテストで使う要素の探し方と操作を、画面ごとのクラスにまとめる。1 つのテストでしか使わない操作は、テストの中に直接書く。

**根拠**:
- ラベルや画面の構成が変わっても、直す場所が 1 か所で済む
- 期待する結果の検証はテスト側に書く。何を確かめるテストかが、テストだけを読んで分かる
- 失敗を `try` で受けて `false` を返す形にしない。Playwright が出す失敗の理由が消える
- 要素の代入はコンストラクタの中で行う。Playwright 1.65 以降は、クラスのフィールドの初期値で引数の `page` を使うと、設定によっては `TypeError` になる

**コード例**:
```ts
// e2e/pages/login-page.ts
import type { Locator, Page } from '@playwright/test';

// Good
export class LoginPage {
  readonly email: Locator;
  readonly password: Locator;
  readonly submit: Locator;

  constructor(readonly page: Page) {
    this.email = page.getByLabel('メールアドレス');
    this.password = page.getByLabel('パスワード');
    this.submit = page.getByRole('button', { name: 'ログイン' });
  }

  async login(email: string, password: string) {
    await this.page.goto('/login');
    await this.email.fill(email);
    await this.password.fill(password);
    await this.submit.click();
  }
}

// Bad: page が代入される前に初期値が動くことがある
export class BrokenLoginPage {
  readonly submit = this.page.getByRole('button', { name: 'ログイン' });
  constructor(readonly page: Page) {}
}
```

**出典**:
- [Playwright Docs: Page Object Models](https://playwright.dev/docs/pom) (Playwright公式)
- [Playwright Release notes: Version 1.65](https://github.com/microsoft/playwright/blob/main/docs/src/release-notes-js.md) (Playwright 公式、Breaking Changes: `useDefineForClassFields` に従うクラスフィールド) ※2026-11-11 fetch（playwright.dev が egress 不可のため GitHub 上の docs ソースで取得）

**バージョン**: Playwright 1.40+（フィールドの初期値の注意は 1.65+）
**確信度**: 高
**最終更新**: 2026-12-30

---

### 3. テストのデータは互いに分け、本番のデータに触れない環境で動かす

どのテストも、単独で、どの順番でも動くようにする。サーバーのデータを変えるテストは、並列に動くワーカーごとに別のアカウントを使う。

**根拠**:
- 同じアカウントを使い回すと、並列に動くテストがカートや設定を消し合う。読むだけのテストなら、1 つのアカウントを共有してよい
- 複数の CI ジョブが同じ環境を使うなら、ワーカーの番号だけでは重なる。実行の ID もデータの名前に含める
- 初期化の応答が成功したことを確かめる。失敗したまま進むと、原因の分かりにくいテストの失敗になる
- 手元の `.env.local` に本番の接続先があると、テストが本番のデータを書き換える。E2E 用のサーバーには、専用の環境変数を渡す

**コード例**:
```ts
// e2e/cart.spec.ts（認証の状態は、ワーカーごとに分けた fixture から受け取る）
import { test, expect } from './fixtures';

// Good
test.beforeEach(async ({ page }) => {
  const response = await page.request.delete('/api/cart');
  await expect(response).toBeOK();
});

test('カートに入れると 1 件になる', async ({ page }) => {
  await page.goto('/products/1');
  await page.getByRole('button', { name: 'カートに追加' }).click();
  await page.goto('/cart');
  await expect(page.getByRole('listitem')).toHaveCount(1);
});

// Bad: 前のテストが入れた商品に頼る
test('カートの商品を購入できる', async ({ page }) => {
  await page.goto('/cart');
  await page.getByRole('button', { name: '購入する' }).click();
});
```

**出典**:
- [Playwright Docs: Authentication](https://playwright.dev/docs/auth) (Playwright公式、"Moderate: one account per parallel worker" — "This is the recommended approach for tests that modify server-side state.") ※2026-10-25 確認
- [ローカル Playwright テストが本番 Supabase DB に書き込む罠](https://zenn.dev/joemike/articles/supabase-playwright-test-data-pollution-2026) (Zenn joemike、E2E の接続先 DB 隔離と `[TEST]` プレフィックス。単一の個人記事のため補足根拠) ※2026-10-31 fetch

**バージョン**: Playwright 1.40+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 4. テストの準備は fixture にまとめ、API のモックは本物と同じスキーマで検証する

ログイン済みの状態や Page Object は `test.extend()` で定義し、必要なテストだけが受け取る。外部 API の応答は `page.route()` で差し替え、返す前に本物のスキーマで確かめる。

**根拠**:
- fixture は、使うテストの前だけで準備され、後片付けも同じ場所に書ける
- 形のずれたモックは、エラー画面のまま通るテストを作る。本物の応答の検証に使うスキーマ（[type-safety.md](../api-client/type-safety.md) #2）を、モックにも使う
- モックしていない API への通信は失敗させる。何でも `{ success: true }` で返すと、呼び出し先の誤りに気づけない
- `page.route()` が差し替えるのは、ブラウザからの通信だけ。Server Component がサーバーで行う通信には効かないので、接続先をテスト用のサーバーに変える
- 操作には `page.click('.save')` ではなく `page.getByRole(...).click()` を使う。操作のたびに要素を探し直し、複数に一致すればエラーになる
- 画面の準備が終わる前のクリックは、効かないことがある。準備が終わるまでボタンを `disabled` にする

**コード例**:
```ts
// e2e/fixtures.ts
import { test as base, expect } from '@playwright/test';
import type { ZodType } from 'zod';

type MockApi = (path: string, schema: ZodType, body: unknown) => Promise<void>;

// Good
export const test = base.extend<{ mockApi: MockApi }>({
  mockApi: async ({ page }, use) => {
    const unexpected: string[] = [];
    await page.route('**/api/**', async (route) => {
      unexpected.push(`${route.request().method()} ${route.request().url()}`);
      await route.abort();
    });
    await use(async (path, schema, body) => {
      schema.parse(body);
      await page.route(`**${path}`, (route) => route.fulfill({ json: body }));
    });
    expect(unexpected, 'モックしていない API を呼んだ').toEqual([]);
  },
});
export { expect };
```

```ts
// e2e/profile.spec.ts
import { test, expect } from './fixtures';
import { UserSchema } from '@/lib/api/schemas';

test('名前を表示する', async ({ page, mockApi }) => {
  await mockApi('/api/user', UserSchema, { id: '1', name: 'Alice' });
  await page.goto('/profile');
  await expect(page.getByRole('heading', { name: 'Alice' })).toBeVisible();
});

// Bad: 何を呼んでも成功するので、URL の誤りに気づけない
test('名前を表示する（すべて成功で返す）', async ({ page }) => {
  await page.route('**/api/**', (route) => route.fulfill({ json: { success: true } }));
});
```

**出典**:
- [Playwright Docs: Fixtures](https://playwright.dev/docs/test-fixtures) (Playwright公式)
- [Playwright Docs: Network](https://playwright.dev/docs/network) (Playwright公式、page.route() によるリクエストインターセプト)
- [なぜ Playwright のモックを本物の API のスキーマで検証するのか](https://qiita.com/YujiNaramoto/items/127462b39b0fd9947ce0) (Qiita YujiNaramoto、基準画像にエラー画面が入った原因と、モックを本物のスキーマで検証する関数) ※2026-12-24に実際にfetch成功

**バージョン**: Playwright 1.40+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 5. 画像の比較は、撮る環境をそろえ、画面の完成を待ってから行う

`toHaveScreenshot()` で、見た目の意図しない変化を見つける。基準の画像と比べる画像は、同じ OS・ブラウザ・フォントで撮る。

**根拠**:
- 文字の描画は OS や機器で変わる。CI で比べるなら、基準の画像も CI と同じ環境で撮る
- 撮る前に、画面の完成を示す要素を `toBeVisible()` などで待つ。`networkidle` は公式がテストでの使用を勧めていない
- アニメーションは、既定で止めた状態で撮られる。止めるための CSS は要らない
- 日時など毎回変わる部分は `mask` で隠すか、値を固定する（#9）
- 許容する差は、環境をそろえてから必要な分だけ広げる。画面全体の 2% を許すと、小さなボタンの崩れを見逃す
- 基準の画像を更新するときは、差分を人が見る。エラー画面を正解として保存していないかを確かめる。まとめて定期的に更新すると、崩れた画面も正解になる
- 基準の画像を Git LFS に置くなら、CI の checkout に `lfs: true` を付ける。付けないと、画像ではなく参照用の小さなファイルと比べて失敗する
- 保護されたプレビューを撮るには、テスト用の鍵で保護を通る。通れないと、ログイン画面を撮ってしまう

**コード例**:
```ts
import { test, expect } from '@playwright/test';

// Good
test('商品の一覧の見た目が変わらない', async ({ page }) => {
  await page.goto('/products');
  await expect(page.getByRole('listitem')).toHaveCount(12);
  await expect(page).toHaveScreenshot('products.png', {
    fullPage: true,
    mask: [page.getByTestId('updated-at')],
  });
});

// Bad: 完成を待たず、大きな差も許す
test('商品の一覧を撮る', async ({ page }) => {
  await page.goto('/products', { waitUntil: 'networkidle' });
  await expect(page).toHaveScreenshot({ maxDiffPixelRatio: 0.1 });
});
```

Vercel のプレビューで動かすときは、鍵を最初の 1 回だけ送り、Cookie を受け取る。設定の `extraHTTPHeaders` に書くと、外部のサイトへの通信にも鍵が付く。
```ts
// e2e/preview.ts — テストではこの test を使う
import { test as base } from '@playwright/test';

export const test = base.extend({
  context: async ({ context, baseURL }, use) => {
    const secret = process.env.VERCEL_AUTOMATION_BYPASS_SECRET;
    if (secret && baseURL) {
      await context.request.get(baseURL, {
        maxRedirects: 0,
        headers: { 'x-vercel-protection-bypass': secret, 'x-vercel-set-bypass-cookie': 'true' },
      });
    }
    await use(context);
  },
});
```

`baseURL` には、デプロイごとの URL を渡す（[`ci-cd/preview-deploy.md`](../ci-cd/preview-deploy.md) #1）。CI で URL が空なら、`localhost` に切り替えずに失敗させる。

**出典**:
- [Playwright Docs: Visual Comparisons](https://playwright.dev/docs/test-snapshots) (Playwright公式)
- [Playwright API: toHaveScreenshot](https://playwright.dev/docs/api/class-pageassertions#page-assertions-to-have-screenshot-1) (Playwright公式、`animations` の既定は `"disabled"`) ※2026-10-25 確認
- [Playwright API: Page.waitForLoadState](https://playwright.dev/docs/api/class-page#page-wait-for-load-state) (Playwright公式、`'networkidle'` は "DISCOURAGED") ※2026-10-25 確認
- [Protection Bypass for Automation](https://vercel.com/docs/deployment-protection/methods-to-bypass-deployment-protection/protection-bypass-automation) (Vercel公式、保護を通るヘッダーと Cookie) ※2026-12-30 確認

**バージョン**: Playwright 1.40+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 6. CI の E2E テストは、開発サーバーではなくビルドした成果物に対して動かす

本番と同じ手順でビルドし、本番と同じ形で配信したものをテストする。開発サーバーは、手元で書きながら確かめるときに使う。

**根拠**:
- 開発サーバーでは表示できても、ビルドした成果物にはページがないことがある。`generateStaticParams()` の漏れはその例
- Next.js をサーバーで動かすなら `next build` と `next start`、静的に書き出すなら `out/` を配信する。`output: 'standalone'` で配るなら、その `server.js` を動かす
- Vite なら `vite build` と `vite preview` を使う。開発サーバーは多数のファイルを個別に配るので、画面を開くのも遅い
- ビルドを使い回すなら、入力が同じだと確かめられたときだけにする。判定できなければビルドする

**コード例**:
```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';

// Good: CI ではビルドしたものを動かす
export default defineConfig({
  use: { baseURL: 'http://localhost:3000' },
  webServer: {
    command: process.env.CI ? 'npm run build && npm run start' : 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
    timeout: 180_000,
  },
});

// Bad: CI でも開発サーバーを使う
// webServer: { command: 'npm run dev', url: 'http://localhost:3000' }
```

**出典**:
- [Next.js Docs: Playwright](https://nextjs.org/docs/app/guides/testing/playwright) (Next.js公式、本番のコードに対して動かすことを勧める) ※2026-12-29 確認
- [dev サーバではなく、デプロイする静的 HTML に対して E2E を回す](https://qiita.com/kodomo-news/items/b2e1222a6e6da1fe2ee0) (Qiita kodomo-news)
- [Playwright実行時間を半減させ開発スピードに寄与するためのDeveloper Experience改善備忘録](https://zenn.dev/techbiz/articles/62981737621aa7) (Zenn テックビズ、Vite dev サーバー配信が CI を遅くする計測と `vite preview` への切り替え) ※2026-11-30 fetch

**バージョン**: Playwright 1.40+ / Next.js 16+ / Vite 8+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 7. 画面が正しくても、`pageerror` と `console.error` が出たら失敗にする

テスト中に起きた未処理の例外と `console.error` を集め、残っていればテストを落とす。共通の fixture に書き、すべてのテストに効かせる。

**根拠**:
- 画面が期待どおりでも、裏で例外が起きていることがある。見た目の検証だけでは分からない
- 失敗させたいのは、想定していない異常だけ。403 の画面を確かめるテストのように、エラーの出力が正しい動きの場合は、そのテストで許す文言を指定する
- 許す文言を全体の設定で増やしていくと、本当の異常も隠れる

**コード例**:
```ts
// e2e/fixtures.ts
import { test as base, expect } from '@playwright/test';

type Options = { allowedErrors: RegExp[]; failOnErrors: void };

// Good: 想定したエラーだけを、テストごとに許す
export const test = base.extend<Options>({
  allowedErrors: [[], { option: true }],
  failOnErrors: [async ({ page, allowedErrors }, use) => {
    const errors: string[] = [];
    page.on('pageerror', (error) => errors.push(error.message));
    page.on('console', (message) => {
      if (message.type() === 'error') errors.push(message.text());
    });
    await use();
    const unexpected = errors.filter((text) => !allowedErrors.some((allowed) => allowed.test(text)));
    expect(unexpected).toEqual([]);
  }, { auto: true }],
});

test.describe('権限のない画面', () => {
  test.use({ allowedErrors: [[/status of 403/], { scope: 'test' }] });
  test('権限がないことを伝える', async ({ page }) => {
    await page.goto('/admin');
    await expect(page.getByRole('heading', { name: '権限がありません' })).toBeVisible();
  });
});

// Bad: 例外が起きても、見出しが出ていれば通る
base('管理画面を開ける', async ({ page }) => {
  await page.goto('/admin');
  await expect(page.getByRole('heading')).toBeVisible();
});
```

**出典**:
- [Playwright API: Page events](https://playwright.dev/docs/api/class-page#page-event-page-error) (Playwright公式、`pageerror` と `console`) ※2026-12-29 確認
- [console warning／pageerrorもE2Eの失敗条件にする【第39回】](https://qiita.com/mild_bonobo5557/items/57647eb7b494f0458940) (Qiita) ※2026-09-19 fetch

**バージョン**: Playwright 1.40+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 8. 対応するブラウザに Safari があるなら、WebKit でも動かし、大事な操作は実機で確かめる

`playwright.config.ts` に `webkit` のプロジェクトを足す。カメラ、決済、画面上のキーボードなど、機器に左右される操作は、対応する実機でも確かめる。

**根拠**:
- Chromium だけでは、Safari で起きるレイアウトや入力の違いに気づけない
- Playwright の WebKit は、Safari の元になるエンジンを使うが、Safari そのものではない
- `devices['iPhone 15']` は、画面の大きさやタッチの有無などをまねる設定。実機の動作は再現しない
- すべてのテストを全ブラウザで動かす必要はない。利用者の割合と、壊れたときの影響で選ぶ

**コード例**:
```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

// Good: 主な流れだけを WebKit でも動かす
export default defineConfig({
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] }, grep: /@critical/ },
    { name: 'mobile-webkit', use: { ...devices['iPhone 15'] }, grep: /@critical/ },
  ],
});

// Bad: Safari の利用者がいるのに、Chromium だけで済ませる
// projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }]
```

**出典**:
- [Playwright Docs: Browsers](https://playwright.dev/docs/browsers) (Playwright公式、WebKit と Safari の違い) ※2026-12-29 確認
- [Chromiumだけで終わらせない――WebKit・iPhone・A11yまで確認する【第40回】](https://qiita.com/mild_bonobo5557/items/ad1cd95d6eb702bfdccf) (Qiita、アクセシビリティ関連の主張は `web-standards/accessibility.md` #1/#2/#3/#7 と重複するため本ルールでは多ブラウザ/実機確認の観点のみ採用) ※2026-09-19 fetch

**バージョン**: Playwright 1.40+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 9. 今日の日付で変わる画面は、`page.goto` の前に時計を固定する

`page.clock.setFixedTime()` でブラウザの日時を決め、タイムゾーンと言語は設定でそろえる。固定した日のデータだけが出ることまで確かめる。

**根拠**:
- 固定しないと、月末や特定の曜日だけ落ちる。CI のタイムゾーンは UTC のことが多く、手元とも結果が変わる
- ページを開いた時点で日付を読むアプリでは、`page.goto` の後に固定しても間に合わない
- `setFixedTime` が変えるのは、現在の日時だけ。`setTimeout` は普段どおり進む。時間を進めるなら、`page.goto` の前に `page.clock.install()` を呼ぶ
- 定期的な取得の回数を数えるなら `runFor()` で進める。`fastForward()` は、たまったタイマーを 1 回しか動かさないので、10 分進めても取得は 1 回増えるだけ
- 変わるのはブラウザの時計だけ。サーバーで日付を決める画面では、サーバー側にも日時を渡す仕組みが要る
- 日本時間に固定したテストだけでは、UTC のサーバーで起きるずれを見つけられない。日付の計算は、`TZ=UTC` の単体テストでも確かめる

**コード例**:
```ts
import { test, expect } from '@playwright/test';

test.use({ locale: 'ja-JP', timezoneId: 'Asia/Tokyo' });

// Good: 前日と翌日の予約が出ないことも確かめる
test('今日の予約だけを表示する', async ({ page }) => {
  await page.route('**/api/reservations', (route) =>
    route.fulfill({
      json: [
        { id: '1', name: '佐藤', startsAt: '2026-11-24T23:30:00+09:00' },
        { id: '2', name: '鈴木', startsAt: '2026-11-25T00:30:00+09:00' },
        { id: '3', name: '高橋', startsAt: '2026-11-26T00:00:00+09:00' },
      ],
    }),
  );
  await page.clock.setFixedTime(new Date('2026-11-25T10:00:00+09:00'));
  await page.goto('/reservations/today');

  await expect(page.getByRole('listitem')).toHaveText([/鈴木/]);
});

// Bad: 開いた後に固定し、見出ししか確かめない
test('今日の予約を開く', async ({ page }) => {
  await page.goto('/reservations/today');
  await page.clock.setFixedTime(new Date('2026-11-25T10:00:00+09:00'));
  await expect(page.getByRole('heading', { name: '今日の予約' })).toBeVisible();
});
```

```ts
// Good: 定期的な取得をやめたことを、10 分進めて確かめる
import { test, expect } from '@playwright/test';

test('開いたままでは取得し直さない', async ({ page }) => {
  let calls = 0;
  await page.route('**/api/status', (route) => {
    calls += 1;
    return route.fulfill({ json: { label: '処理中' } });
  });

  await page.clock.install();
  await page.goto('/exports');
  await expect(page.getByRole('status')).toHaveText('処理中');

  await page.clock.runFor('10:00'); // やめた取得の間隔より長くする
  expect(calls).toBe(1);
});
```

**出典**:
- [Playwright Docs: Clock](https://github.com/microsoft/playwright/blob/main/docs/src/clock.md) (Playwright 公式。playwright.dev が egress 不可のため GitHub 上の docs ソースで取得。`setFixedTime` / `install` / `setSystemTime` の使い分け) ※2026-11-22 fetch
- [Playwright Docs: Emulation](https://github.com/microsoft/playwright/blob/main/docs/src/emulation.md) (Playwright 公式、`timezoneId` / `locale` の設定) ※2026-11-22 fetch
- [日付に左右されないテストにする：Vitest と Playwright の page.clock](https://zenn.dev/takahkok0812/articles/d6b26f71011c42) (Zenn、`goto` 前の固定・`TZ=UTC` でのテスト追加の実例) ※2026-11-22 fetch
- [Clock](https://playwright.dev/docs/api/class-clock) (Playwright 公式、`runFor` と `fastForward` の違い) ※2026-12-31 確認

**バージョン**: Playwright 1.45+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 10. 再試行で通ったテストも数え、再試行は原因ごとに回数を分ける

再試行で通ったテストは `flaky` に分類されるが、CI は成功になる。件数を毎回残し、増えたら原因を直す。再試行を増やすのは、ブラウザのクラッシュなど環境の問題だけにする。

**根拠**:
- 一律に回数を増やすと、ときどき失敗する本物の不具合が隠れる
- Playwright 1.66 からは、`retries` にエラーの文言ごとの回数を書ける。条件のない行はすべての失敗に当てはまり、直前の失敗に一致した中で最大の回数が使われる
- 件数を集計するステップは、テストが失敗しても動かす。`if: ${{ !cancelled() }}` を付けないと、失敗した日の記録が残らない
- 定期のジョブで `--retries=0 --repeat-each=10` を付けて動かすと、再試行に隠れた失敗が見える
- `waitForTimeout()` の後に `isVisible()` で判定しない。`await expect(locator).toBeVisible()` なら、表示されるまで待つ
- 最初の失敗を調べたいなら、`trace` は `retain-on-failure` にする。`on-first-retry` が記録するのは、1 回目の再試行

**コード例**:
```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';

// Good: 普通の失敗は 1 回、クラッシュは 3 回まで
export default defineConfig({
  retries: process.env.CI
    ? [{ count: 1 }, { count: 3, condition: /Target crashed|worker process exited unexpectedly/ }]
    : 0,
  reporter: [['list'], ['json', { outputFile: 'results.json' }]],
  use: { trace: 'retain-on-failure' },
});

// Bad: 値の間違いも 3 回まで見逃す
// export default defineConfig({ retries: 3 });
```

```yaml
# .github/workflows/e2e.yml（steps の一部）
- run: npx playwright test
- name: flaky の件数を残す
  if: ${{ !cancelled() }}
  run: echo "flaky=$(jq '.stats.flaky' results.json)" >> "$GITHUB_STEP_SUMMARY"
```

**出典**:
- [Retries - Playwright docs](https://github.com/microsoft/playwright/blob/main/docs/src/test-retries-js.md) (Playwright 公式 docs のソース、エラー別の再試行と `retryStrategy`) ※2026-12-26に実際にfetch成功
- [Command line - Playwright docs](https://github.com/microsoft/playwright/blob/main/docs/src/test-cli-js.md) (Playwright 公式 docs のソース、`--repeat-each` / `--fail-on-flaky-tests`) ※2026-11-25 fetch
- [retries=2 は失敗率55%のテストを「緑」にする ― Playwrightのフレーキーを数字で測る](https://zenn.dev/qingshanfeihu/articles/pw-ai-e2e-02-56oxe8) (Zenn qingshanfeihu、Playwright 1.65.1 でリトライが flaky を隠す実測と flake-hunt ジョブ) ※2026-11-25 fetch

**バージョン**: Playwright 1.66+（1.65 以前は `retries` に回数だけを書く）
**確信度**: 高
**最終更新**: 2026-12-30

---
