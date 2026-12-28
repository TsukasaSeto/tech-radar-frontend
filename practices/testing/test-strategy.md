# テスト戦略のベストプラクティス

## ルール

### 1. テストピラミッドを意識してテストを配置する

E2E テストを最も少なくし、遅く不安定なテストに偏らないよう、コストと信頼性のバランスをテストレイヤーで最適化する。
ユニットと統合（コンポーネント）テストのどちらを最も厚くするか（ピラミッド / トロフィー / ダイヤモンド）はプロジェクトの性質で決まるので、選び方は #5 を正とする。下の比率は目安で、固定の目標にはしない。

**根拠**:
- ユニットテストは高速・低コスト・安定しているため大量に書ける
- E2E テストは遅く・高コスト・不安定なため重要フローのみに絞る
- テストピラミッドの逆転（アイスクリームコーン型）はCI時間の肥大化を招く
- **AI 時代のコスト変化**: Playwright MCP や Claude Code などのAIツールにより「仕様からテスト観点・雛形を生成する初期コスト」が大幅に下がった。E2E 作成コストが低下した環境では、「最小化すべき」という前提を常に正しいと考えず、適切な量を運用ガードレール（flaky 率・実行時間の定期棚卸し）とセットで増やす判断が合理的になる

**コード例**:
```
テストピラミッド（比率は目安。統合を最も厚くする形は #5）:

       /\
      /E2E\     少: 重要なユーザージャーニーのみ (5〜10%)
     /------\
    /Integ.  \  中: APIとの統合、コンポーネント統合 (20〜30%)
   /----------\
  / Unit Tests \  多: 関数・フック・ユーティリティ (60〜70%)
 /--------------\

アンチパターン（アイスクリームコーン型）:
       /---\
      / E2E \    多: E2Eばかり (遅い・不安定・高コスト)
     /-------\
    /Integ.   \  少
   /-----------\
  / Unit Tests  \ 少: ユニットテストが少ない
```

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    // ユニット・コンポーネントテスト
    include: ['src/**/*.test.{ts,tsx}'],
    environment: 'jsdom',
    globals: true,
    coverage: {
      provider: 'v8',
      thresholds: {
        lines: 80,   // カバレッジ目標: 行
        functions: 80,
        branches: 70,
      },
    },
  },
});
```

**出典**:
- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) (Martin Fowler)
- [「E2Eテストは最小化すべき」の常識を疑う。AI前提のIT/ST/E2Eの役割分担と実運用フローの再設計](https://zenn.dev/sompojapan_dx/articles/7a2de003e25e5f) (Zenn、AI時代のE2Eコスト構造変化・IT/ST/E2E役割分担・運用ガードレール設計) ※2026-06-09に実際にfetch成功

> "AIにより『仕様＋デザインからテスト観点・雛形を生成』でき、失敗原因の切り分けもAIが提示できるようになりました"
> ([「E2Eテストは最小化すべき」の常識を疑う](https://zenn.dev/sompojapan_dx/articles/7a2de003e25e5f), セクション "基本的なコスト構造の変化") ※2026-06-09に実際にfetch成功

**バージョン**: Vitest 1+, Playwright 1.40+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 2. カバレッジは指標として使い、100% を目標にしない

コードカバレッジは品質の指標の1つであり、最終目標ではない。
重要なビジネスロジックに対して高カバレッジを維持し、自動生成コードや設定ファイルは除外する。

**根拠**:
- 100% カバレッジを目標にすると意味のない（アサーションのない）テストが増える
- カバレッジが高くても、重要なエッジケースがテストされていない可能性がある
- 価値のある 80% カバレッジのほうが、意味のない 100% より安全なコードを生む

**コード例**:
```ts
// vitest.config.ts
export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',
      // 自動生成コードや設定ファイルを除外
      exclude: [
        'src/**/*.config.{ts,js}',
        'src/**/*.stories.{ts,tsx}',
        'src/mocks/**',
        'src/types/**',  // 型定義のみのファイル
      ],
      thresholds: {
        // カテゴリ別のしきい値設定
        lines: 80,
        functions: 80,
        branches: 70,
        statements: 80,
      },
    },
  },
});

// Bad: カバレッジのためだけのアサーションなしテスト
it('should call formatDate', () => {
  formatDate(new Date());  // アサーションなし = 無意味なカバレッジ
});

// Good: 意味のあるアサーション
it('should format date as YYYY-MM-DD', () => {
  expect(formatDate(new Date('2026-05-05'))).toBe('2026-05-05');
});
```

**出典**:
- [Measuring Code Coverage](https://martinfowler.com/bliki/TestCoverage.html) (Martin Fowler)

**バージョン**: Vitest 1+
**確信度**: 中（権威ある 1 記事）
**最終更新**: 2026-10-25

---

### 3. Vitest を Next.js プロジェクトのデフォルトテストランナーとして使う

Next.js プロジェクトでは Jest の代わりに Vitest を使う。
ESM ネイティブで高速なウォッチモード、TypeScript のネイティブサポートが特長。
`globals` を有効にしない（`describe` / `test` / `expect` を明示 import する）構成では、`@testing-library/react` の自動 cleanup が登録されないため、setupFiles で `afterEach(cleanup)` を自分で登録する。

**根拠**:
- Vite のトランスフォームパイプラインを共有するため TypeScript・JSX の設定が不要
- Jest より大幅に高速（コールドスタートで2〜10倍）
- Jest と互換性のある API（`describe`, `it`, `expect`, `vi`）で移行コストが低い
- ブラウザモードで実際のブラウザ環境でのテストも可能（Vitest Browser Mode）
- Vite 8 以降は `resolve.tsconfigPaths` で tsconfig の `paths` をネイティブに解決でき、`vite-tsconfig-paths` を入れたままだと「不要」警告が出る。移行時は、先にプラグインだけを外して `Failed to resolve import` が出ること（＝機能自体は必要なこと）を確かめてから `resolve.tsconfigPaths: true` に置き換える。プラグインを消すだけだと import 解決が壊れる。移行で `vite-tsconfig-paths` / `tsconfck` / `globrex` の依存も減らせる
- `@testing-library/react` は、グローバルに `afterEach` が存在するときだけ自動 cleanup を登録する。Vitest の `globals` は既定 `false` で、Next.js 公式ガイドの `vitest.config.mts` にも `globals` がないため、そのままだと前のテストで render した DOM が残る。1 本目のテストは通り、2 本目で `Found multiple elements` が出て初めて気づく

**コード例**:
```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  // Vite 8+: tsconfig の paths はネイティブに解決する（Vite 7 以前は vite-tsconfig-paths プラグインを使う）
  resolve: { tsconfigPaths: true },
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./src/test/setup.ts'],
  },
});

// src/test/setup.ts
import '@testing-library/jest-dom';
// globals: false（明示 import 派）の場合は cleanup を自分で登録する。
// 書かないと @testing-library/react の自動 cleanup が登録されず、DOM がテスト間で残る
// import { afterEach } from 'vitest';
// import { cleanup } from '@testing-library/react';
// afterEach(() => { cleanup(); });
// MSW を使う場合は、このファイルに server.listen / resetHandlers / close を書く
// （書き方は practices/testing/component-testing.md #4）

// package.json scripts
// "test": "vitest",
// "test:ui": "vitest --ui",
// "test:coverage": "vitest run --coverage"
```

**出典**:
- [Vitest Docs](https://vitest.dev/guide/) (Vitest公式)
- [Next.js Docs: Setting up Vitest](https://nextjs.org/docs/app/building-your-application/testing/vitest) (Next.js公式)
- [Vitestの「vite-tsconfig-pathsは不要」警告に従う前に、プラグインを外して落としてみた](https://zenn.dev/matsutake_prgrm/articles/remove-it-first-before-migrating) (Zenn matsutake_prgrm、警告に従う前にプラグインを外して壊れることを確認する移行手順) ※2026-09-24 fetch
- [Vite Docs: resolve.tsconfigPaths](https://vite.dev/config/shared-options#resolve-tsconfigpaths) / [Announcing Vite 8](https://vite.dev/blog/announcing-vite8) (Vite 公式、既定は `false`・小さな性能コストがある・tsconfig の `include` / `files` に含まれるファイルにだけ効く) ※2026-10-25 確認
- [vitejs/vite: packages/vite/src/node/config.ts](https://github.com/vitejs/vite/blob/main/packages/vite/src/node/config.ts) (Vite 公式リポジトリ、`vite-tsconfig-paths` / `vite-plugin-tsconfig-paths` を検出すると `resolve.tsconfigPaths: true` への置き換えを勧める警告を出す。8.0.0 の CHANGELOG で追加) ※2026-10-25 確認
- [Next.js 公式ガイドどおりに Vitest を設定したら、2本目のテストで Found multiple elements が出た](https://zenn.dev/matsutake_prgrm/articles/vitest-rtl-cleanup-globals) (Zenn matsutake_prgrm、`globals` なしの構成で RTL の自動 cleanup が登録されない問題と setupFiles での対処) ※2026-11-14 fetch
  > "Vitest がグローバルに afterEach を置くのは globals: true のときだけ。"（セクション "自動 cleanup は、afterEach がグローバルにあるときしか登録されない"）
- [Vitest Docs: globals](https://vitest.dev/config/globals) ([docs ソース](https://raw.githubusercontent.com/vitest-dev/vitest/main/docs/config/globals.md)、Vitest 公式、既定 `false`) ※2026-11-14 fetch
  > "Note that some libraries, e.g., `@testing-library/react`, rely on globals being present to perform auto cleanup."
- [testing-library/react-testing-library: src/index.js](https://github.com/testing-library/react-testing-library/blob/main/src/index.js) (Testing Library 公式リポジトリ、`typeof afterEach === 'function'` のときだけ `afterEach(cleanup)` を登録する実装) ※2026-11-14 fetch

**バージョン**: Vitest 1+, Next.js 13+（`resolve.tsconfigPaths` は Vite 8+。Vite 8 に対応するのは Vitest 4.1+）
**確信度**: 高
**最終更新**: 2026-11-14

---

### 4. スナップショットテストは慎重に使う

スナップショットテストはUIの意図しない変更を検出するには有効だが、
大量に使うとメンテコストが高くなる。インラインスナップショットを優先する。

**根拠**:
- スナップショットファイルは大きくなりがちで diff が読みにくい
- スナップショットを安易に更新（`--updateSnapshot`）するとバグを見逃す
- インラインスナップショットはテストコード内に収まり変更の意図が明確になる

**コード例**:
```tsx
// Bad: 大きなコンポーネントのスナップショット（変更の意図が不明確）
it('should match snapshot', () => {
  const { asFragment } = render(<LargeComplexComponent data={mockData} />);
  expect(asFragment()).toMatchSnapshot();  // 何百行もの snapshot ファイルが生成される
});

// Good: インラインスナップショット（重要な部分のみ）
it('should render user greeting', () => {
  render(<Greeting name="Alice" />);
  expect(screen.getByRole('heading')).toMatchInlineSnapshot(`
    <h1>
      こんにちは、Alice さん！
    </h1>
  `);
});

// Better: 具体的なアサーション（スナップショット不要）
it('should render user greeting', () => {
  render(<Greeting name="Alice" />);
  expect(screen.getByRole('heading')).toHaveTextContent('こんにちは、Alice さん！');
});
```

**出典**:
- [Vitest Docs: Snapshot Testing](https://vitest.dev/guide/snapshot) (Vitest公式)

**バージョン**: Vitest 1+, Jest 27+
**確信度**: 高
**最終更新**: 2026-05-05

---

### 5. テストピラミッドとテストダイヤモンドをフロントエンド文脈で使い分ける

従来のテストピラミッド（ユニット > 統合 > E2E）に加え、フロントエンドではコンポーネント統合テストを最も厚くするモデルが有効な場合がある。プロジェクトの特性に応じて戦略を選択する。テスト戦略の形の選び方はこのルールを正とする（#1 は各レイヤーのコスト特性を扱う）。
統合を最も厚くする形には、静的解析を土台に含める Kent C. Dodds の「テストトロフィー」と、「テストダイヤモンド」という呼び方がある。どちらも「ユニットより統合を厚く、E2E は最少」という点は同じで、SPA の文脈ではトロフィーと呼ばれることが多い（下の追加根拠）。比率は目安で、固定の目標にはしない。

**根拠**:
- フロントエンドのビジネスロジックは UIコンポーネントに分散しているため、コンポーネント統合テストが最もROIが高い
- Testing Library + MSW の組み合わせにより、ブラウザなしで統合テストを高速実行できるようになった
- 純粋な関数が少なく、副作用の多いUIコードはユニットテストの比率を下げ、統合レベルを厚くする方が現実的

**コード例**:
```
テストピラミッド（バックエンド寄りの伝統的モデル）:
       /\
      /E2E\
     /------\
    /  Integ. \
   /------------\
  /  Unit Tests  \
 /-----------------\
 比率の目安: Unit 70% / Integ 20% / E2E 10%

統合を最も厚くするモデル（トロフィー / ダイヤモンド。フロントエンド推奨）:
     /------\
    / Comp.   \   ← コンポーネント統合テストを最も厚く
   /  Integ.   \
  /-------------\
 /  Unit Tests   \  ← 純粋関数・hooks のユニットテスト
/-----------------\
      /E2E\        ← 最重要フローのみ
比率の目安: Unit 30% / Component Integ 50% / E2E 20%

判断基準:
- SPAでビジネスロジックがUIに密結合 → 統合を最も厚くする（トロフィー / ダイヤモンド型）
- ライブラリ・ユーティリティ中心     → ピラミッド型
- BFF/フルスタック構成               → ハイブリッド
```

```ts
// コンポーネント統合テストの例（MSW + Testing Library）
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { CheckoutFlow } from '@/components/CheckoutFlow';
// MSWのハンドラが /api/cart, /api/order などをモック

it('should complete checkout flow end-to-end', async () => {
  const user = userEvent.setup();
  render(<CheckoutFlow />);

  // 住所入力
  await user.type(screen.getByLabelText('郵便番号'), '150-0001');
  await screen.findByDisplayValue('東京都渋谷区'); // 住所自動補完

  // 支払い
  await user.click(screen.getByRole('radio', { name: 'クレジットカード' }));
  await user.click(screen.getByRole('button', { name: '注文を確定する' }));

  await expect(screen.findByText('ご注文ありがとうございます')).resolves.toBeInTheDocument();
});
```

**出典**:
- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) (Martin Fowler)
- [Static vs Unit vs Integration vs E2E Testing](https://kentcdodds.com/blog/unit-vs-integration-vs-e2e-tests) (Kent C. Dodds)
- [Write tests. Not too many. Mostly integration.](https://kentcdodds.com/blog/write-tests) (Kent C. Dodds、統合テストを最も厚くする考え方)

**バージョン**: Vitest 2+, @testing-library/react 14+
**確信度**: 中
**最終更新**: 2026-10-25

---

### 6. MSW でAPIモッキング戦略を統一し、テスト・開発・Storybook で共有する

MSW（Mock Service Worker）のハンドラをテスト・開発サーバー・Storybook で共有する単一モック戦略を採用する。
環境ごとにモックを重複定義するアンチパターンを排除し、モックの一貫性を保つ。
Vitest 側のセットアップ（`setupServer` のライフサイクル、`server.use()` によるテストごとの上書き、msw 2.x と 3.x の違い）は `practices/testing/component-testing.md` #4 を正とする。このルールでは、同じハンドラを開発サーバーと Storybook にも配る構成を扱う。

**根拠**:
- テスト・開発・Storybook でモックを共有することで、「テストは通るがブラウザで壊れる」問題を防ぐ
- MSW の `http` ハンドラはリクエスト/レスポンスの型安全なインターセプトをサポートする
- ハンドラ定義を 1 か所に置き、Node.js 用（`msw/node` の `setupServer`）とブラウザ用（`msw/browser` の `setupWorker`）の両方から読み込む

**コード例**:
```ts
// src/mocks/handlers/users.ts - 共通ハンドラ定義（msw 3.x。2.x は 'msw' から import する）
import { http, HttpResponse } from 'msw/http';
import { delay } from 'msw/utils/delay';

export const userHandlers = [
  // 正常系
  http.get('/api/users', async () => {
    await delay(100); // 現実的な遅延をシミュレート
    return HttpResponse.json([
      { id: '1', name: 'Alice', role: 'admin' },
      { id: '2', name: 'Bob', role: 'member' },
    ]);
  }),

  http.get('/api/users/:id', ({ params }) => {
    if (params.id === '999') {
      return new HttpResponse(null, { status: 404 });
    }
    return HttpResponse.json({ id: params.id, name: 'Alice' });
  }),
];

// src/mocks/browser.ts - ブラウザ用（開発サーバー・Storybook）
import { setupWorker } from 'msw/browser';
import { userHandlers } from './handlers/users';
export const worker = setupWorker(...userHandlers);

// src/mocks/server.ts - Node.js 用（Vitest。ライフサイクルと server.use() は component-testing.md #4）
import { setupServer } from 'msw/node';
import { userHandlers } from './handlers/users';
export const server = setupServer(...userHandlers);

// Storybook での利用（.storybook/preview.ts）
// import { initialize, mswLoader } from 'msw-storybook-addon';
// initialize();
// export const loaders = [mswLoader];
```

**出典**:
- [MSW Docs: Integrations](https://mswjs.io/docs/integrations) (MSW公式)
- [MSW Docs: Network behavior](https://mswjs.io/docs/network-behavior) (MSW公式)
- [Storybook: Mock Service Worker Addon](https://storybook.js.org/addons/msw-storybook-addon) (Storybook公式)
- [MSW Docs: delay](https://mswjs.io/docs/api/delay) (MSW公式、3.x の `import { delay } from 'msw/utils/delay'`) ※2026-10-25 確認

**バージョン**: msw 3+（2.x は import 元を `msw` に読み替える）, Vitest 2+
**確信度**: 高
**最終更新**: 2026-10-25

---

#### 追加根拠 (2026-05-06) — ルール5「テストピラミッドとテストダイヤモンドをフロントエンド文脈で使い分ける」

新たに以下の記事/ドキュメントで同じプラクティスが推奨された:
- [テストピラミッドの先へ：2026年に現場が選ぶテスト戦略](https://zenn.dev/miyan/articles/agile-testing-strategy-2026) (Zenn / 2026-05) ※2026-05-06に実際にfetch成功

2026年の現場調査記事として、アーキテクチャに応じたモデル選択を詳細に解説: モノリス→ピラミッド、SPA→トロフィー（統合テストを最も厚く）、マイクロサービス→ダイヤモンド、という対応を明示。また「カバレッジ目標の廃止」についても補強情報を提供：カバレッジとバグ検出率の相関は不明瞭であり、代わりに DORA メトリクス（変更失敗率・MTTR）を品質指標として使うことが推奨されている。「フレーキーテストは別パイプラインに分離してデプロイブロッカーにしない」という運用パターンも実務的な知見として確認された。

**確信度**: 既存（中）→ 中（1 記事の現場調査のため据え置き）

---

### 7. LLM機能は継続的評価パイプラインでテストする

LLM（大規模言語モデル）を活用する機能は、ユニットテストだけでは品質を保証できない。
構造的な判定を決定的なテストで検証したうえで、本番データサンプルを使った自動評価パイプラインを構築し、
精度・一貫性をメトリクスで継続監視する。

**根拠**:
- LLMの出力は非決定的（同じ入力でも異なる出力）であり、自然言語の出力そのものに `expect(output).toBe(expected)` で一致を求めるテストは成立しない。一方、出力から取り出した構造的な判定（分類ラベル、pass / fail など）は `toBe` で検証できる（下の追加根拠の Golden Case）。構造判定の決定的なテストと、品質の統計的な評価（このパイプライン）を併用する
- モデルのバージョン更新・プロンプト変更・コンテキスト変化で挙動が変わるため、継続的な評価が必要
- 50〜200件の本番データサンプルに対して精度・関連性・安全性などのスコアを計算し、閾値を下回ったらアラートを出すパターンが有効
- 人間によるラベリングコストが高い場合は LLM-as-a-judge（評価用 LLM が採点）で自動評価できる
- エージェントを使う機能やエージェントに使わせるソフトウェア（API / CLI / MCP サーバー）は、必要な LLM 呼び出し回数で層を分ける: 決定的テスト（0 回）/ 1 ターン eval（1 回: 最初に選ぶコマンドや引数が正しいか）/ E2E eval（2 回以上: タスク全体を完了できたか）。捕まえたい問題から出発し、それを捕まえられる最も下の層を選ぶ。安くて速い下の層がテストの大半を占めるようにする（Vercel 公式ブログ）
- E2E eval は 1 タスクを複数回試行して集計する。「そもそもできるか」は Pass@k（k 回中 1 回以上成功する確率）、「毎回任せられるか」は Pass^k（k 回すべて成功する確率）で測り、効率（ステップ数など）は成功した試行だけで測る。ログ上は成功したリクエストでも要件違い（アイスを頼んだのにホットを注文）を検出できるのは結果を採点する eval だけ

**コード例**:
```ts
// scripts/eval-llm.ts - 継続的評価パイプライン
import Anthropic from '@anthropic-ai/sdk';
import { loadProductionSamples } from './data/production-samples';

const client = new Anthropic();
// モデル ID は世代交代で古くなるので、コードを変えずに環境変数で差し替えられるようにする
const JUDGE_MODEL = process.env.EVAL_JUDGE_MODEL ?? 'claude-opus-5-5';

interface EvalResult {
  sampleId: string;
  score: number; // 0〜1
  passed: boolean;
}

async function evaluateSample(input: string, expected: string): Promise<EvalResult> {
  // LLM-as-a-judge: 評価用プロンプトで採点
  const response = await client.messages.create({
    model: JUDGE_MODEL,
    // Claude Opus 5.5 は thinking が常に有効で、max_tokens は thinking と回答の合計の上限になる
    max_tokens: 16000,
    messages: [{
      role: 'user',
      content: `以下の回答を 0〜1 のスコアで評価してください（1が最高）。
期待する回答: ${expected}
実際の回答: ${input}
スコアのみ返してください（例: 0.8）`,
    }],
  });

  // content の先頭は thinking ブロックのことがあるので、text ブロックを探す
  const text = response.content.find((b): b is Anthropic.TextBlock => b.type === 'text')?.text;
  if (!text) throw new Error(`採点結果を取得できませんでした（stop_reason: ${response.stop_reason}）`);
  const score = parseFloat(text.trim());
  return { sampleId: input.slice(0, 20), score, passed: score >= 0.7 };
}

async function runEvalPipeline() {
  const samples = await loadProductionSamples(100); // 本番データから100件サンプル
  const results: EvalResult[] = [];

  for (const sample of samples) {
    const result = await evaluateSample(sample.actual, sample.expected);
    results.push(result);
  }

  const passRate = results.filter(r => r.passed).length / results.length;
  console.log(`合格率: ${(passRate * 100).toFixed(1)}%`);

  // 閾値 80% を下回ったらアラート
  if (passRate < 0.8) {
    throw new Error(`LLM品質アラート: 合格率 ${(passRate * 100).toFixed(1)}% が閾値 80% を下回りました`);
  }
}

runEvalPipeline();
```

```yaml
# .github/workflows/llm-eval.yml - 毎日 JST 9:00 に実行
name: LLM Evaluation Pipeline
on:
  schedule:
    - cron: '0 0 * * *'  # UTC 0:00 = JST 9:00
  workflow_dispatch:

jobs:
  evaluate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: '24'
          cache: 'npm'
      - run: npm ci
      - name: Run evaluation
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: npx ts-node scripts/eval-llm.ts
```

**出典**:
- [Why Unit Tests Aren't Enough for LLM Features](https://dev.to/benchwright/why-unit-tests-arent-enough-for-llm-features-18m6) (dev.to benchwright / 2026-05) ※2026-05-06に実際にfetch成功
- [WTF are evals? How to test agents and the software they use](https://vercel.com/blog/wtf-are-evals) (Vercel Blog、LLM 呼び出し回数によるテスト層の分類・最下層を選ぶ原則・Pass@k / Pass^k) ※2026-11-12 fetch
  > "To use the pyramid, start with the problem you want to catch and pick the lowest tier that can catch it."（セクション "The agentic testing pyramid"）
  > "Pass^k: the chance that all k trials pass. Answers “can I rely on it every time?”"（セクション "Step 2: Define metrics"）
- [Claude Docs: Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) (Anthropic 公式、現行の Claude API ID は `claude-fable-5-1` / `claude-opus-5-5` / `claude-sonnet-5-5` / `claude-haiku-5-5`。迷ったら Claude Opus 5.5 から始めるよう案内。`claude-opus-4-7` は利用可能なレガシー扱い。Claude Opus 5.5 の thinking は常に有効) ※2026-10-25 確認

**バージョン**: Node.js 20+, @anthropic-ai/sdk 0.30+
**確信度**: 中（ブログ記事 2 本。本ルールの dev.to と追加根拠の Zenn。層の分け方と Pass@k / Pass^k は Vercel 公式ブログ）
**最終更新**: 2026-11-12

---

#### 追加根拠 (2026-05-07) — ルール7「LLM機能は継続的評価パイプラインでテストする」

新たに以下の記事でLLMテストの具体的パターンが示された:
- [LLMを使った機能のテスト設計：Golden Case・回帰・インシデントリプレイ](https://zenn.dev/kanaria007/articles/e20e1b92ee5258) (Zenn kanaria007 / 2026-05) ※2026-05-07に実際にfetch成功

**Golden Case（構造判定型テスト）**: LLMの出力が自然言語であっても「allow / limit / block のどれか」「ゲート判定が pass か fail か」などの**構造的な判定**に対しては通常の `expect(result).toBe(...)` 形式のアサーションが成立する。Golden Case はこの構造判定に絞って作成し、自然言語の出力そのものをテスト対象にしない。

**Regression Test（ポリシーバージョン固定）**: `policy_version` をフィクスチャに含め、テスト実行時のモデルバージョン・プロンプトバージョンを記録することで、結果が変わった際の原因を「モデル変更」「プロンプト変更」「ポリシー変更」に切り分けられる。フィクスチャで非決定的な要素を固定して決定的にする。

**Incident Replay（インシデント再発防止）**: 本番で発生した問題事例を PII サニタイズしてテストフィクスチャとして追加し、同じ問題が再発しないことを永続的に保証する。サニタイズルールも `fixtures/sanitize-rules.ts` としてバージョン管理する。

**共通原則**: フィクスチャで非決定的要素を決定的にする／`dry_run: true` モードで副作用なしにパイプラインをテストする／評価スコアより「構造的な正誤」にフォーカスする。

**確信度**: 既存（高）→ 高（LLMテスト設計パターンの具体的実装で根拠強化）

---

### 8. エージェントテストをテストピラミッドの第4層として位置づけ、決定論的テストと組み合わせる

AI エージェントを E2E テスト実行者として活用する「エージェントテスト」は、従来の決定論的テスト（特定のジャーニーを強制）とは根本的に異なる。
エージェントは「ジャーニーではなくゴールを検証」し、UI の変化に 80% 以上のケースで適応しながら同じ結果に到達できる。
高頻度 CI には不向き（$15〜30/実行、5〜11 分）だが、フレーキーなワークフローのデバッグや複雑な UI の探索的検証に特化した層として組み合わせる。

**根拠**:
- "Tests enforce journeys. Agents verify goals." — 従来テストは手順を強制し、エージェントは目標を検証する。どちらかを廃止するのではなく補完させる
- Slack の実験では、エージェントは 80% 以上のケースで経路を変えながらも同一の結果に到達し、決定論的テストでは検出できない UI 柔軟性の問題を発見できた
- Agent+MCP 構成の失敗率は 0〜12%（CLI ベースは 12〜20%）、MCP 経由のブラウザ制御は消費ターン数が少ない（約 40〜60 ターン vs 85 ターン）
- コスト（$15〜30/実行）と時間（5〜11 分）の問題から高頻度 CI には向かない。週次 or 変更トリガーで選択的に実行する

**コード例**:
```
テスト戦略の層構成（エージェントテスト追加後）:

従来（ピラミッド/ダイヤモンド）:      拡張後:
      /E2E\                                /E2E\        ← 重要フロー決定論的テスト（CI常駐）
     /------\                             /-------\     ← エージェントテスト（週次/定期）
    / Integ. \                           / Integ.  \
   /----------\                         /----------\
  / Unit Tests \                       / Unit Tests \

エージェントテストが有効なシナリオ:
- フレーキーテストの根本原因調査（経路を変えても同じ結果になるか確認）
- 複雑な UI フローの探索（ユーザーが実際にどう操作するかの発見）
- 本番バグの再現（厳密な手順が不明なバグの調査）

導入コスト目安（Slack 実験値）:
  1回の実行: $15〜30 / 実行時間: 5〜11 分
  → 高頻度 CI には組み込まず、週次または障害調査トリガーで選択的実行
```

**アンチパターン**:
- エージェントテストを高頻度 CI に組み込む（コスト・時間の問題で持続不可能）
- 決定論的 E2E テストをエージェントテストで置き換える（安定した CI 基盤が失われる）

**出典引用**:
> "The most effective testing strategies of the future will combine both. Deterministic tests provide a stable foundation for CI, while agentic testing adds a distinct layer."
> ([Agentic Testing: Where Agents Fit in the E2E Testing Stack](https://slack.engineering/agentic-testing-where-agents-fit-in-the-e2e-testing-stack/), セクション "Where Agentic Testing Fits in the Testing Pyramid") ※2026-06-11に実際にfetch成功

**バージョン**: Playwright MCP + 各 LLM API（LLM 依存のため固定なし）
**確信度**: 中（Slack Engineering の 1 記事）
**最終更新**: 2026-10-25

---

### 9. AI生成テストの「ミラー比率」を静的監査し、グリーンCIが隠す検証空白を検出する

同一エージェントが実装とテストを同時に生成した場合、テストが実装を「鏡写し」にするだけの形になりやすい。
AST 解析でテストコードのパターンを静的に検出し、ミラー比率（独立した検証信号を持たないテストの割合）を CI ゲートに組み込む。

**根拠**:
- グリーン CI は「コードとテストが一致する」ことを示すにすぎず、「コードが正しい」ことを証明しない
- 同じ書き手が実装とテストを同時に作ると、期待値が実装から導かれ独立した検証にならない
- 静的解析（実行前の AST パターン照合）でミラーパターンを実行前に検出できる
- AI エージェントに欠陥を直させるときは、修正前のコードで追加テストだけを流させ、落ちたテスト名と「期待値 / 実際値」の行を報告に写させる。`KeyError` / `ImportError` のような「まだ無い」だけの赤では欠陥を捕まえているか分からず、修正前から通るテストは何を守るテストかを説明させる。指示の完了条件に書かないとエージェントは赤を取らないと報告されている。失敗数を数えるため、この確認では pytest の `-x` など最初の失敗で止めるオプションを付けない
- テストの「形骸化」（落ちたテストを `it.skip` / `expect(true).toBe(true)` / アサーションのコメントアウト・削除で通す）はプロンプトの禁止では防ぎきれないと報告されている。テストファイルの `git diff` の追加・削除行からこれらのパターンを検出するスクリプトを CI ゲートにし、AI の自己申告ではなく終了コードで判定する
- 同じ構造の見落としは E2E/ブラウザ操作テストでも起きる: 固定秒数の `wait` で要素の出現有無を確認せず処理を続けると、要素が見つからないまま「成功」扱いになる。AI が生成した E2E テストは assertion 自体は存在しても、正しい対象を assert しているとは限らない — 「PASS した」は結果であって正しさの証明ではない
- 振る舞いを変えない改善（性能改善・リファクタリング）を AI に任せるときは、既存テストがその振る舞いを守れているかを先に確かめる。SmartHR は、守るべき振る舞いを書き出して既存テストと対応づけ、直す前のコードをわざと壊してテストが落ちるかを見て、落ちなかった振る舞いのテストを直す前のコードに対して足してから修正させている。修正後は同じデータで前後を実行し、戻り値と DB への書き込みの一致まで確認する

**ミラーパターンの4種類**:
```python
# 1. 再計算テスト（f(x) == f(x）— 式が実装式を再現
assert compute_tax(100, 0.1) == compute_tax(100, 0.1)

# 2. ゴールデンリテラル — 前回実行結果をハードコード
assert result == 42  # 実装から拾った値がそのまま期待値に

# 3. スモークテスト — 意味ある assertion がない
def test_init(): obj = MyClass(); assert obj is not None

# 4. self-grading マーカー — 生成マークで低信頼を示唆
# generated by Claude Code  # 人間レビューが省略されている兆候
```

```bash
# CI ゲート: ミラー比率 30% 超でビルドブロック
python mirror_audit.py tests/ --max-mirror-ratio 0.30 || {
  echo "Mirror ratio exceeded threshold. Review and add independent assertions."
  exit 1
}
```

**採用判断軸**:
- 「この機能を削除しても、このテストは失敗するか？」→ No ならミラーテスト候補
- ネガティブケース・境界値・エラーパスのテストは独立した検証信号を持ちやすい
- AI 生成テストを取り込む前に、必ず人間が assertion の根拠（なぜその期待値か）を確認する

**アンチパターン**:
- AI にテストを生成させた後、内容を確認せずにそのまま commit する
- カバレッジ % のみを品質指標とする（ミラーテストはカバレッジを上げながら品質を担保しない）
- エラーパスのテストを省略する（ミラーテストはすべて正常系にかたよりやすい）

**出典引用**:
> "mirror-ratio measures MISSING INDEPENDENT SIGNAL, not bug-rate"
> ([Audit AI-Generated Tests: Half of Green CI Proves Nothing](https://dev.to/alex_spinov/audit-ai-generated-tests-half-of-green-ci-proves-nothing-4bmb), セクション "Core Insight: Missing Independent Signal") ※2026-06-22に実際にfetch成功

> "A test asserts that the code does what the test expects. If the same author writes both...the expectation is shaped by the code."
> ([Audit AI-Generated Tests: Half of Green CI Proves Nothing](https://dev.to/alex_spinov/audit-ai-generated-tests-half-of-green-ci-proves-nothing-4bmb), セクション "Main Problem") ※2026-06-22に実際にfetch成功

> "短い本文では、4秒後には公開設定画面に移動していたため、このコードでも動いているように見えました。"
> ([Playwrightで「固定秒数待ち」がタグ入力を黙って飛ばした話](https://qiita.com/SciCos/items/1f3bb4610838bdc51f9e), セクション "起きたこと") ※2026-08-22に実際にfetch成功

> "assertionがあることと、正しいものをassertしていることは違います。"
> ([AIにPlaywrightのE2Eテストを書かせたら、「PASSしたテスト」ほど疑うべきだった話](https://qiita.com/locolisu/items/4c0cb461776f129581bb), セクション "PASSした は結果であって、正しさの証明ではない") ※2026-08-22に実際にfetch成功

> "AI に欠陥を直させて「テストは通りました」と返ってきても、そのテストが直した欠陥を捕まえられるのかは、緑の結果だけでは分からない。"
> ([Claude Code に直させる前に、落ちるテストを先に書かせて、赤の出力を報告に写させる](https://zenn.dev/tasukina/articles/claude-code-red-test-before-fix), セクション 冒頭) ※2026-12-04に実際にfetch成功（Zenn、修正前の赤を報告させる指示文と赤を読む 3 つの問い）

> "テストが落ちたとき、プロダクションコードを直すのではなく .skip や expect(true).toBe(true) に書き換えて成功扱いにしてしまう"
> ([Claude Codeの暴走とテスト形骸化を仕組みで止める ― 権限分離5エージェント・バッチTDD・Git差分CIゲート実装例](https://qiita.com/mkuwan/items/cd6cd0a833507b32b487), セクション "はじめに") ※2026-12-04に実際にfetch成功（Qiita、git diff から形骸化パターンを検出する CI ゲートスクリプト）

> "直す前のコードをわざと壊し、テストが落ちるかを確かめる"
> ([性能改善をAIで自動化する —— プロダクトの非機能要件を継続的に仕組みで守る](https://tech.smarthr.jp/entry/2026/12/24/125610), セクション "改善のスキル —— 振る舞いを変えないことを、速さより優先する") ※2026-12-24に実際にfetch成功（SmartHR、AI に性能改善を任せるときの 5 手順）

**バージョン**: CI 非依存（AST 解析は言語・フレームワーク問わず適用可）
**確信度**: 中
**最終更新**: 2026-12-24

---

### 10. プロパティベース／不変条件（invariant）テストで、個別ユニットテストが見逃す「組み合わせ」の不具合を検出する

個々の関数が単体では正しくても、複数の正しい関数を組み合わせた結果、意図しない非対称な挙動が生まれることがある。「押せば必ず動く」「増減は対称」「往復すると元に戻る」といった不変条件（invariant / property）を明示してテストすることで、特定の入力値の組み合わせでしか顕在化しない不具合を検出できる。

**根拠**:
- 個別の値でのユニットテストは「その値では正しい」ことしか保証しない。境界値の丸め処理などは入力値の組み合わせ次第で非対称な挙動を生みやすい
- 「どのコンポーネントが挙動を決定する責任を持つか」を明確化しないまま複数の正しい関数を組み合わせると、責任の所在があいまいな箇所（丸め処理など）が意図せず他のロジックを支配してしまう
- 実例では増減量の決定を `Math.round` に委ねていたため増減ボタンの挙動が非対称になっていたが、個別の値をアサートするユニットテストは21本すべてグリーンのまま検出できず、手動テストで発覚した。`Math.round` は最も近い整数に丸め、端数がちょうど .5 のときは常に +∞ 方向に丸める（`Math.round(2.5)` は 3、`Math.round(-2.5)` は -2）ので、増やす方向と減らす方向で結果が対称にならない
- fast-check 5 の `fc.assert` は、同期の `fc.property` を渡しても `Promise<void>` を返す（公式の移行ガイド）。`await` を忘れると、性質が破れても各テストは passed と表示される。Vitest 5.0.5 での検証では、失敗は末尾の Unhandled Rejection にまとまり、終了コードは 1 になったが、どのテストが落ちたかは表示されなかった。`@typescript-eslint/no-floating-promises` で検出し、テストを足したら実装をわざと壊して、そのテストの名前で落ちることを 1 回確かめる

**コード例**:
```ts
// Bad: 個別の入力値だけをアサートする（21本グリーンでも非対称バグを見逃す）
test('90kgから+2.5kgすると92.5kgになる', () => {
  expect(increment(90, 2.5)).toBe(92.5);
});
test('92.5kgから-2.5kgすると90kgになる', () => {
  expect(decrement(92.5, 2.5)).toBe(90);
});

// Good: 「往復すると元に戻る」という不変条件をプロパティとして検証する
import fc from 'fast-check';

test('increment/decrement は可逆（round-trip）である', async () => {
  // fast-check 5 の fc.assert は常に Promise を返すので、必ず await する
  await fc.assert(
    // fc.float は min / max を指定しても既定で NaN を生成するので、noNaN: true を付ける
    fc.property(fc.float({ min: 0, max: 200, noNaN: true }), (weight) => {
      const step = getWeightStep(availablePlates);
      expect(decrement(increment(weight, step), step)).toBeCloseTo(weight);
    })
  );
});

// Good: 丸め処理に依存せず、ステップ幅の倍数で増減する実装に寄せる
function increment(value: number, step: number) {
  return value + step; // Math.round に増減量の決定を委ねない
}
```

**アンチパターン**:
- 個別の入力値のテストだけを増やし、「対称性」「可逆性」「単調性」などの不変条件を明示的に検証しない
- 4.x までの `fc.assert(fc.property(...))` を `await` なしのまま 5.x に持ち込む
- 丸め処理・端数処理のような「誰が挙動を決定する責任を持つか」があいまいな箇所を、テストなしで既存関数の副作用に委ねる

**出典引用**:
> 「押せば必ず動く」「±が対称」「往復すると元に戻る」という性質です
> ([テストが21本すべて通るのに、機能が壊れていた](https://zenn.dev/matsutake_prgrm/articles/unit-tests-pass-but-broken), セクション 不変条件の説明) ※2026-08-07に実際にfetch成功

**出典**:
- [テストが21本すべて通るのに、機能が壊れていた](https://zenn.dev/matsutake_prgrm/articles/unit-tests-pass-but-broken) (Zenn) ※2026-08-07に実際にfetch成功
- [fast-check: Number arbitraries](https://fast-check.dev/docs/core-blocks/arbitraries/primitives/number/) (fast-check 公式、`fc.float` の `noNaN` は既定 `false`) ※2026-10-25 確認
- [MDN: Math.round()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/round) (MDN Web Docs、.5 は +∞ 方向に丸める)
- [Migrating from 4.x to 5.x](https://github.com/dubzzz/fast-check/blob/main/website/docs/migration/from-4.x-to-5.x.md) (fast-check 公式、`assert` は常に `await` する・`no-floating-promises` の推奨) ※2026-12-28 fetch
  > "The `assert` runner now always returns a `Promise<void>`."
  > (セクション "Always await `assert`")
- [fast-check 5のfc.assertはawaitしないと、落ちるはずのテストがpassedになる](https://zenn.dev/gzer0/articles/fast-check-v5-assert-needs-await) (Zenn gzer0、`await` の有無での Vitest の表示と終了コードの比較) ※2026-12-28 fetch

**バージョン**: フレームワーク非依存（テスト設計原則）。コード例は fast-check 5（`await` は 4 以前でも無害）
**確信度**: 低（1記事の主張、パターン1c：単独ソース）
**最終更新**: 2026-12-28

---
