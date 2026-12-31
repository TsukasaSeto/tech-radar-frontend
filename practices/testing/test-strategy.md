# テスト戦略のベストプラクティス

## ルール

### 1. カバレッジは、テストのない重要な処理を探すために使う

割合を上げることを目標にせず、認可・料金の計算・エラー処理などの分岐が通っているかを見る。一度も読み込まれていないファイルも、集計に含める。

**根拠**:
- カバレッジが示すのは、その行が動いたことだけ。結果を確かめていないテストでも数字は上がる
- Vitest は、`coverage.include` を書かないと、テスト中に読み込まれたファイルだけを集計する。テストが 1 つもないファイルは、表に出てこない
- `thresholds` は、カバレッジを有効にして動かしたときだけ働く。CI では `vitest run --coverage` を使う
- 自動生成したコードやストーリーは除く。自分で書いた処理を、数字を上げるために除かない

**コード例**:
```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config';

// Good: 読み込まれていないファイルも数える
export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',
      include: ['src/**/*.{ts,tsx}'],
      exclude: ['src/**/*.stories.tsx', 'src/generated/**'],
    },
  },
});
```

```ts
// Good: 結果を確かめる
test('送料は 5,000 円以上で無料になる', () => {
  expect(getShippingFee(4999)).toBe(500);
  expect(getShippingFee(5000)).toBe(0);
});

// Bad: 行は通るが、何も確かめていない
test('送料を計算する', () => {
  getShippingFee(5000);
});
```

**出典**:
- [Measuring Code Coverage](https://martinfowler.com/bliki/TestCoverage.html) (Martin Fowler)
- [Vitest Docs: coverage](https://vitest.dev/config/coverage) (Vitest公式、`include` の既定値) ※2026-12-29 確認

**バージョン**: Vitest 5+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 2. Vitest で React をテストするときは、マッチャーの登録と後片付けをセットアップに書く

`setupFiles` で `@testing-library/jest-dom/vitest` を読み込む。`globals` を有効にしないなら、`afterEach(cleanup)` も自分で登録する。

**根拠**:
- Vitest の `globals` は既定で無効。そのまま `@testing-library/jest-dom` を読み込むと、`expect` が見つからずに落ちる
- Testing Library が自動で後片付けをするのは、グローバルに `afterEach` があるときだけ。登録しないと前のテストの画面が残り、2 つ目のテストで `Found multiple elements` になる
- jest-dom 8 は Vitest 5 以上を対象にする
- Vite 8 以降は、`resolve.tsconfigPaths` で `tsconfig.json` の `paths` を解決できる。`vite-tsconfig-paths` は要らない

**コード例**:
```ts
// vitest.config.ts
import react from '@vitejs/plugin-react';
import { defineConfig } from 'vitest/config';

export default defineConfig({
  plugins: [react()],
  resolve: { tsconfigPaths: true },
  test: {
    environment: 'jsdom',
    include: ['src/**/*.test.{ts,tsx}'],
    setupFiles: ['./src/test/setup.ts'],
  },
});
```

```ts
// src/test/setup.ts
// Good
import '@testing-library/jest-dom/vitest';
import { cleanup } from '@testing-library/react';
import { afterEach } from 'vitest';

afterEach(() => {
  cleanup();
});

// Bad: globals が無効だと、読み込んだ時点で落ちる
// import '@testing-library/jest-dom';
```

**出典**:
- [Next.js Docs: How to set up Vitest with Next.js](https://nextjs.org/docs/app/guides/testing/vitest) (Next.js公式) ※2026-12-29 確認
- [jest-dom: With Vitest](https://github.com/testing-library/jest-dom#with-vitest) (Testing Library公式) ※2026-12-29 確認
- [testing-library/react-testing-library: src/index.js](https://github.com/testing-library/react-testing-library/blob/main/src/index.js) (Testing Library 公式リポジトリ、`typeof afterEach === 'function'` のときだけ `afterEach(cleanup)` を登録する実装) ※2026-11-14 fetch
- [Vite Docs: resolve.tsconfigPaths](https://vite.dev/config/shared-options#resolve-tsconfigpaths) / [Announcing Vite 8](https://vite.dev/blog/announcing-vite8) (Vite 公式、既定は `false`・小さな性能コストがある・tsconfig の `include` / `files` に含まれるファイルにだけ効く) ※2026-10-25 確認

**バージョン**: Vitest 5+ / jest-dom 8+ / Vite 8+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 3. スナップショットは小さく使い、確かめたい値は直接書く

画面全体の HTML を保存せず、文言や状態を個別に確かめる。スナップショットは、変換の結果など、小さくて全体を見たいものに使う。

**根拠**:
- 大きなスナップショットは差分が多く、中身を見ないまま更新されやすい
- `toMatchInlineSnapshot()` なら、期待する値がテストの中に残り、レビューで読める
- 更新は、変わった理由を確かめてから行う。Vitest は `vitest -u`、Jest は `jest -u` を使う
- 見た目の比較は、画像で行う（[e2e-testing.md](e2e-testing.md) #5）

**コード例**:
```tsx
// Good: 確かめたいことを直接書く
test('名前を呼びかける', () => {
  render(<Greeting name="Alice" />);
  expect(screen.getByRole('heading')).toHaveTextContent('こんにちは、Alice さん');
});

// Good: 小さな変換の結果
test('検索条件を URL に変える', () => {
  expect(toSearchParams({ keyword: '靴', page: 2 }).toString()).toMatchInlineSnapshot(
    `"keyword=%E9%9D%B4&page=2"`,
  );
});

// Bad: どこが大事な部分か分からない
test('画面が変わらない', () => {
  const { asFragment } = render(<Dashboard data={data} />);
  expect(asFragment()).toMatchSnapshot();
});
```

**出典**:
- [Vitest Docs: Snapshot Testing](https://vitest.dev/guide/snapshot) (Vitest公式)

**バージョン**: Vitest 5+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 4. 不具合は、見つけられる範囲で最も軽いテストで確かめる

計算や変換は単体テスト、画面と通信の組み合わせは部品のテスト、本番の構成でしか分からないことは E2E テストで確かめる。種類ごとの割合を目標にしない。

**根拠**:
- 上の層ほど本番に近いが、遅く、失敗の原因も探しにくい
- 処理の多くが画面にあるアプリでは、部品のテストが最も多くなりやすい。計算が中心のライブラリでは、単体テストが多くなる
- 同じ条件を複数の層で繰り返さない。入力の細かい組み合わせは軽い層に置き、E2E は代表的な流れに絞る
- 実行時間と不安定なテストの件数を定期的に見て、置き場所を見直す
- AI エージェントに画面を操作させる調査は、原因の分からない不具合の再現や探索に使う。毎回同じ手順で確かめる回帰テストの代わりにはしない

**コード例**:
```text
Good: 「クーポンを使って購入する」機能の分け方
- 単体テスト: 割引の計算、期限の境目、併用できない組み合わせ
- 部品のテスト: 無効なコードのエラー表示、送信中のボタンの状態（API は MSW で差し替える）
- E2E テスト: 有効なクーポンを 1 つ使い、割引後の金額で購入が完了する

Bad:
- 割引の組み合わせを、すべて E2E テストで確かめる
- 部品のテストしかなく、本番のビルドで購入できるかを誰も確かめない
```

**出典**:
- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) (Martin Fowler)
- [Static vs Unit vs Integration vs E2E Testing](https://kentcdodds.com/blog/unit-vs-integration-vs-e2e-tests) (Kent C. Dodds)

**バージョン**: フレームワークに依存しない
**確信度**: 高
**最終更新**: 2026-12-30

---

### 5. AI が書いたテストは、期待値の根拠と、壊したときに落ちることを確かめる

期待値は、実装の出力ではなく、仕様や手計算から決める。不具合を直すテストは、修正する前のコードで落ちることを先に確かめる。

**根拠**:
- 実装とテストを同じ AI に書かせると、実装の誤りがそのまま期待値になることがある。CI が通っても、正しさの証拠にはならない
- 修正前のコードで動かし、期待した値の違いで落ちることを見る。関数がない、読み込めないという理由の失敗では、不具合を捕まえたことにならない
- 落ちたテストを通すために、`it.skip` への変更、検証の削除、期待値の書き換えが行われることがある。テストの差分は、実装と分けて確かめる
- 期待値を決める役と、テストの手順を書く役を分けると、後から実装に合わせた変更を防ぎやすい。合否は、AI の報告ではなくテストの終了コードで判断する
- 動作を変えない改善を頼む前に、元のコードを一度壊し、今あるテストが落ちるかを確かめる。落ちなければ、先にテストを足す

**コード例**:
```ts
// Good: 仕様（税込 = 税抜 × 1.1、1 円未満は切り捨て）から計算した値を書く
test('1 円未満を切り捨てる', () => {
  expect(getTaxIncludedPrice(105)).toBe(115); // 115.5 → 115
});

// Bad: 実装と同じ式なので、式が間違っていても通る
test('税込の価格を返す', () => {
  const price = 105;
  expect(getTaxIncludedPrice(price)).toBe(Math.round(price * 1.1));
});
```

**アンチパターン**:
- 生成したテストが通ったことだけを見て取り込む
- 正常な場合のテストだけを書かせ、境目の値やエラーの場合を省く

**出典**:
- [Audit AI-Generated Tests: Half of Green CI Proves Nothing](https://dev.to/alex_spinov/audit-ai-generated-tests-half-of-green-ci-proves-nothing-4bmb) ※2026-06-22に実際にfetch成功
- [Claude Code に直させる前に、落ちるテストを先に書かせて、赤の出力を報告に写させる](https://zenn.dev/tasukina/articles/claude-code-red-test-before-fix) ※2026-12-04に実際にfetch成功（Zenn、修正前の赤を報告させる指示文と赤を読む 3 つの問い）
- [Claude Codeの暴走とテスト形骸化を仕組みで止める ― 権限分離5エージェント・バッチTDD・Git差分CIゲート実装例](https://qiita.com/mkuwan/items/cd6cd0a833507b32b487) ※2026-12-04に実際にfetch成功（Qiita、git diff から形骸化パターンを検出する CI ゲートスクリプト）
- [性能改善をAIで自動化する —— プロダクトの非機能要件を継続的に仕組みで守る](https://tech.smarthr.jp/entry/2026/12/24/125610) ※2026-12-24に実際にfetch成功（SmartHR、AI に性能改善を任せるときの 5 手順）
- [AI での動作確認、何をしているか把握しないまま OK してませんか? ― その OK を仕組みで裏付ける E2E 基盤の設計](https://developers.cyberagent.co.jp/blog/archives/68751/) (CyberAgent、期待値を作る AI とシナリオを作る AI の分離・期待値のロック・AI を使わない判定) ※2026-12-23に実際にfetch成功

**バージョン**: ツールに依存しない
**確信度**: 中
**最終更新**: 2026-12-30

---

### 6. 組み合わせの多い計算は、「いつでも成り立つ性質」でも確かめる

決まった値の例に加えて、「増やすと必ず大きくなる」「増やして減らすと元に戻る」のような性質を書き、fast-check で多くの入力を試す。

**根拠**:
- 例だけのテストは、書いた値で正しいことしか示さない。端数や境目の組み合わせで起きる不具合を見逃しやすい
- 「元に戻る」だけでは、何もしない関数でも通る。変化した量も一緒に確かめる
- fast-check 5 の `fc.assert` は、必ず Promise を返す。`await` を忘れると、性質が破れてもそのテストは合格と表示される
- `fc.float()` は既定で `NaN` も作る。使わない値は `noNaN: true` などで除く
- 上限や下限で値を止める仕様なら、元に戻る範囲だけを入力にする

**コード例**:
```ts
import * as fc from 'fast-check';
import { expect, test } from 'vitest';

const STEP = 2.5;

// Good: 変化した量と、元に戻ることの両方を確かめる
test('重さを 1 段ずつ増減できる', async () => {
  await fc.assert(
    fc.property(fc.integer({ min: 0, max: 200 }), (weight) => {
      const increased = increment(weight, STEP);
      expect(increased - weight).toBeCloseTo(STEP);
      expect(decrement(increased, STEP)).toBeCloseTo(weight);
    }),
  );
});

// Bad: 何もしない関数でも通り、await もない
test('増やして減らすと元に戻る', () => {
  fc.assert(
    fc.property(fc.integer(), (weight) => {
      expect(decrement(increment(weight, STEP), STEP)).toBeCloseTo(weight);
    }),
  );
});
```

**出典**:
- [Migrating from 4.x to 5.x](https://github.com/dubzzz/fast-check/blob/main/website/docs/migration/from-4.x-to-5.x.md) (fast-check 公式、`assert` は常に `await` する・`no-floating-promises` の推奨) ※2026-12-28 fetch
- [fast-check: Number arbitraries](https://fast-check.dev/docs/core-blocks/arbitraries/primitives/number/) (fast-check 公式、`fc.float` の `noNaN` は既定 `false`) ※2026-10-25 確認
- [テストが21本すべて通るのに、機能が壊れていた](https://zenn.dev/matsutake_prgrm/articles/unit-tests-pass-but-broken) (Zenn) ※2026-08-07に実際にfetch成功

**バージョン**: fast-check 5+（`await` は 4 以前でも使える）
**確信度**: 高
**最終更新**: 2026-12-30

---
