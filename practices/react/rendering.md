# React レンダリングの基本パターン

> **役割分担**: このファイルは **React の基本パターン**（`memo` / `useMemo` / `useCallback` の使いどころ、`startTransition` / `useDeferredValue` の意味論）を扱う。
> **計測駆動の最適化テクニック**（Profiler での再レンダー特定、仮想スクロール、コンテキスト分割、Core Web Vitals 連携）は [`performance/rendering.md`](../performance/rendering.md) を参照。
> 両者は重なる API（`memo`, `startTransition`）を扱うが、**「いつどう書くか」は react 側、「測ってどう調整するか」は performance 側** の分担。

## ルール

### 1. `memo` は実際にパフォーマンス問題が発生してから使う

`React.memo` はプロファイラーで問題を確認する前に使うのは早すぎる。

**根拠**:
- `memo` 自体も props の比較コストがかかる
- 無駄な最適化はコードを複雑にする
- React Compiler 1.0（2025年10月 stable リリース）が `memo` の最適化を自動化するため、Compiler 有効プロジェクトでは手動 `memo` はほぼ不要になった

**コード例**:
```tsx
// 適切: プロファイラーで重い再レンダリングが確認された後に使用
const HeavyList = memo(function HeavyList({
  items,
  onItemClick,
}: {
  items: Item[];
  onItemClick: (id: string) => void;
}) {
  return (
    <ul>
      {items.map(item => (
        <li key={item.id} onClick={() => onItemClick(item.id)}>
          {item.name}
        </li>
      ))}
    </ul>
  );
});

// memo の効果を出すには props も安定させる
function Parent() {
  const handleClick = useCallback((id: string) => {
    console.log(id);
  }, []);
  return <HeavyList items={items} onItemClick={handleClick} />;
}
```

**出典**:
- [React Docs: memo](https://react.dev/reference/react/memo) (React公式)
- [React Compiler 1.0 Is Here — And It Changes Everything You Know About Performance](https://medium.com/@Ardhendu_init_/react-compiler-1-0-is-here-and-it-changes-everything-you-know-about-performance-59a0f5554a36) (Medium、Compiler 1.0 stable と自動 memo 化) ※2026-06-17 fetch

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-06-17

---

### 2. `useMemo` は高コストな計算のキャッシュに、`useCallback` は `memo` 化した子に渡す関数の参照安定化に使う

`useMemo` は計算結果をキャッシュするためのもので、軽い計算には付けない。
`useCallback` は計算を省くものではなく、`memo` 化した子コンポーネントや Effect の依存に渡す関数の参照を安定させるために使う（#1 の `Parent` の例）。どちらも、効果がない場所に付けるとコストだけが残る。

**根拠**:
- メモ化は「記憶する」コストがかかる（メモリ使用量増加）
- 依存配列の比較もコストがかかる
- プリミティブ値の計算ならメモ化は不要
- React Compiler 1.0（2025年10月 stable）有効環境では `useMemo` / `useCallback` の手動記述はほぼ不要。「新しいコードはコンパイラに任せ、詳細な制御が必要な場合にのみ使用することが推奨」（Qiita, 2026-06-17）

**コード例**:
```tsx
// Bad: 不要な useMemo
const doubled = useMemo(() => count * 2, [count]);

// Good: メモ化なしで十分
const doubled = count * 2;

// Good: useMemo が有効なケース（高コストな計算のキャッシュ）
const sortedItems = useMemo(
  () => items.slice().sort((a, b) => a.price - b.price),
  [items]
);

// Bad: memo 化していない子に渡す関数を useCallback で包む（再レンダリングは減らない）
const handleClick = useCallback(() => setOpen(true), []);
return <PlainButton onClick={handleClick} />;
```

**出典**:
- [React Docs: useMemo](https://react.dev/reference/react/useMemo) (React公式)
- [【React Compiler v1.0】useMemo・useCallback はもう書かなくていい？導入手順と実測結果まで解説](https://qiita.com/yuuue/items/c8a395c17ea3ccd995ec) (Qiita、Compiler で手動 memo 化が不要になる根拠と実測) ※2026-06-17 fetch

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 3. リストには必ず安定した `key` を使う

`key` には配列インデックスではなく、データの一意のIDを使う。
レンダリング中に `Math.random()` や `crypto.randomUUID()` を呼ぶと、再レンダリングのたびに key が変わりコンポーネントが毎回マウントし直される。

**根拠**:
- React は `key` を使ってコンポーネントのidentityを判断する
- インデックスが key だと並び替え時に誤ったコンポーネントを再利用する
- フォーカスは DOM ノードに乗るため、key が安定していれば並び替え後もフォーカスは移動した項目に付いていく。`key={index}` では同じ位置のノードが別データを表示し、フォーカスが位置に残る。↑↓ ボタンでカードを並び替える UI で、`key={index}` にすると押した直後にフォーカスが隣のカードのボタンへ移り、続けて Enter を押すと意図しないカードが動いたと報告されている（見た目の順序は正しいので、キーボード操作で試さないと気づかない）
- `Math.random()` を key に使うとレンダリングのたびに全リストアイテムが再マウントされ、入力状態・フォーカス・アニメーションがリセットされる
- UUID を使う場合はオブジェクト生成時に一度だけ払い出し、render 関数内では生成しない

**コード例**:
```tsx
// Bad: インデックスをkeyに使用
{items.map((item, index) => (
  <TodoItem key={index} item={item} />
))}

// Bad: renderごとにランダム生成 → 毎回再マウント
{items.map(item => (
  <TodoItem key={Math.random()} item={item} />
))}

// Good: 安定したIDをkeyに使用
{items.map(item => (
  <TodoItem key={item.id} item={item} />
))}

// Good: UUIDを使う場合は生成をrender外で行う
const newItem = { id: crypto.randomUUID(), name: '...' }; // 追加時に一度だけ
```

**出典引用**:
> "The key is React's way to identify list items; without it, React cannot properly match previous items to current ones when reordering occurs."
> ([なんとなく付けていたReactのkeyの役割を理解する](https://zenn.dev/uraaaa24/articles/bfeb6d3dcb01ba), Zenn, セクション "key がないと何が起きるか") ※2026-05-31に実際にfetch成功

**出典**:
- [React Docs: Rendering Lists](https://react.dev/learn/rendering-lists#keeping-list-items-in-order-with-key) (React公式)
- [なんとなく付けていたReactのkeyの役割を理解する](https://zenn.dev/uraaaa24/articles/bfeb6d3dcb01ba) (Zenn、Math.random anti-pattern と UUID 生成タイミング) ※2026-05-31 fetch
- [Reactのkeyが決めていたのは描画の速さではなく、フォーカスの行き先だった —— key={index}で対照実験した](https://zenn.dev/matsutake_prgrm/articles/key-decides-focus-continuity) (Zenn、並び替え後のフォーカスの行き先を key ごとに比較。React 19.2.8 / Next.js 16.3.0) ※2026-11-20に実際にfetch成功
  > "key が決めているのは「どの DOM ノードが同じものか」で、フォーカスはノードに乗っています。"
  > (セクション "なぜそうなるのか")

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-11-20

---

### 4. 状態更新はできるだけバッチ処理される（React 18以降）

React 18 では、全ての状態更新が自動的にバッチ処理される（Automatic Batching）。
次の行で更新後の DOM が必要なときだけ `flushSync` で同期反映し、イベントハンドラーかブラウザのイベントのコールバックから呼ぶ。公式 docs は最後の手段としている。

**根拠**:
- 複数の `setState` 呼び出しが一回のレンダリングにまとめられる
- React 17以前は非同期コールバック内の更新はバッチされなかった
- `flushSync` が要るのは、`beforeprint` のように、コールバックが終わるまでに DOM が書き換わっている必要があるブラウザ API や外部ライブラリとの連携。React の API だけで作るアプリなら不要なはずだと公式 docs は書いている
- レンダー中・`useEffect` / `useLayoutEffect`・クラスのライフサイクルメソッドの中で呼ぶと、同期反映されず警告が出る
- 保留中の Suspense がフォールバック表示に戻ることがあり、コールバックの外の更新や保留中の Effect も一緒に処理されうる

**コード例**:
```tsx
// React 18+: 全て自動バッチ（1回のレンダリング）
function handleClick() {
  setCount(c => c + 1);
  setFlag(f => !f); // ここでまとめて1回再レンダリング
}

// Good: 表示した直後の input にフォーカスする（イベントハンドラーから呼ぶ）
import { useEffect, useRef, useState } from 'react';
import { flushSync } from 'react-dom';

function InlineEdit() {
  const [editing, setEditing] = useState(false);
  const inputRef = useRef<HTMLInputElement>(null);

  function handleEdit() {
    flushSync(() => setEditing(true)); // この行の後では input が DOM にある
    inputRef.current?.focus();
  }

  return editing
    ? <input ref={inputRef} aria-label="名前" />
    : <button type="button" onClick={handleEdit}>編集</button>;
}

// Bad: Effect の中で呼ぶ（同期反映されず警告が出る）
function Bad({ value }: { value: string }) {
  const [text, setText] = useState('');
  useEffect(() => {
    flushSync(() => setText(value));
  }, [value]);
  return <p>{text}</p>;
}
```

**出典**:
- [React 18 Automatic Batching](https://react.dev/blog/2022/03/29/react-v18#new-feature-automatic-batching) (React公式ブログ)
- [flushSync](https://react.dev/reference/react-dom/flushSync) (React 公式リファレンス、用途・副作用・呼べない場所) ※2026-12-26に実際にfetch成功
  > "If your app only uses React APIs, and does not integrate with third-party libraries, `flushSync` should be unnecessary."
  > (セクション "Flushing updates for third-party integrations")
- [React `flushSync`: The Rare Cases That Justify Forcing a Synchronous Render](https://dev.to/jsmanifest/react-flushsync-the-rare-cases-that-justify-forcing-a-synchronous-render-2e4a) (dev.to jsmanifest、条件付きで表示する要素へのフォーカスの例と代替手段) ※2026-12-26に実際にfetch成功
  > "Focus management on elements that are always mounted (just conditionally visible via CSS or opacity) avoids the problem entirely."
  > (セクション "Before You Reach for flushSync: Alternatives Worth Trying First")

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-26

---

### 5. `startTransition` / `useTransition` で緊急度の低い更新を後回しにする

ユーザー入力（タイピング）などの緊急な更新と、検索結果一覧の再描画などの非緊急な更新を
`startTransition` で分離する。非緊急な更新はより優先度の低いレーンでスケジュールされ、
ユーザーインタラクションの応答性が向上する。

**根拠**:
- `startTransition` で包まれた更新は「Transition」扱いとなり、入力など緊急更新に割り込まれる
- 後回しになるのは、Transition 内の state 更新が引き起こすレンダーだけ。`startTransition(() => setResults(searchItems(q)))` と書くと、`searchItems(q)` は引数の評価としてその場で同期実行され、入力をブロックする。重い計算はレンダー側（Transition でレンダーされる子コンポーネント）に置く
- レンダーは中断できるが、1 回の同期計算そのものは分割されない。単発で数十 ms を超える計算は Web Worker などに移す
- `useTransition` の `isPending` フラグでローディングインジケーターを表示できる
- `Suspense` と組み合わせると、Transition中は古いUIを維持しつつ新しいUIを準備できる

**コード例**:
```tsx
import { memo, useState, useTransition } from 'react';

function SearchPage() {
  const [query, setQuery] = useState('');
  const [searchQuery, setSearchQuery] = useState('');
  const [isPending, startTransition] = useTransition();

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    // 入力の更新は緊急 → startTransition の外
    setQuery(e.target.value);

    // 検索結果のレンダーは非緊急 → startTransition の中では state を更新するだけにする
    startTransition(() => {
      setSearchQuery(e.target.value);
    });
  };

  return (
    <>
      <input value={query} onChange={handleChange} />
      <div style={{ opacity: isPending ? 0.5 : 1 }}>
        <ResultList query={searchQuery} />
      </div>
    </>
  );
}

// 重い計算は Transition でレンダーされる子の中で行う
const ResultList = memo(function ResultList({ query }: { query: string }) {
  const results = searchItems(query);
  return <ul>{results.map(r => <li key={r.id}>{r.name}</li>)}</ul>;
});

// Bad: 重い計算を startTransition の中で呼ぶ（引数の評価として同期実行され、入力をブロックする）
function SearchPageBad() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState<Item[]>([]);
  const [, startTransition] = useTransition();
  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setQuery(e.target.value);
    startTransition(() => {
      setResults(searchItems(e.target.value)); // searchItems はここで同期実行される
    });
  };
  // ...
}
```

**出典**:
- [React Docs: startTransition](https://react.dev/reference/react/startTransition) (React公式)
- [React Docs: useTransition](https://react.dev/reference/react/useTransition) (React公式)

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 6. `useDeferredValue` で重い子コンポーネントの再レンダリングを遅延させる

`useDeferredValue` は特定の値の「遅延コピー」を返す。遅延コピーは緊急な更新が
完了した後に非同期で更新されるため、入力フィールドなどの応答性を維持しながら
重い描画処理（大きなリストなど）を後回しにできる。

**根拠**:
- `useTransition` が使えない外部ライブラリのstateに対しても適用できる
- `memo` と組み合わせることで、遅延値が変わるまで子コンポーネントの再レンダリングをスキップできる
- Concurrent Rendering の仕組みを活用し、UI のジャンクを削減する

**コード例**:
```tsx
import { useState, useDeferredValue, memo } from 'react';

function SearchPage() {
  const [query, setQuery] = useState('');
  // query の遅延コピー。タイピング中は古い値を保持
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  return (
    <>
      <input
        value={query}
        onChange={e => setQuery(e.target.value)}
      />
      <div style={{ opacity: isStale ? 0.5 : 1 }}>
        {/* deferredQuery が変わったときだけ再レンダリング */}
        <HeavyResultList query={deferredQuery} />
      </div>
    </>
  );
}

// memo と組み合わせて deferredQuery が変わるまでスキップ
const HeavyResultList = memo(function HeavyResultList({ query }: { query: string }) {
  const results = expensiveSearch(query);
  return <ul>{results.map(r => <li key={r.id}>{r.name}</li>)}</ul>;
});
```

**出典**:
- [React Docs: useDeferredValue](https://react.dev/reference/react/useDeferredValue) (React公式)

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-05-06

---

### 7. 大規模コードベースへの React Compiler 導入は `compilationMode: "annotation"` で漸進的に行う

7,000 ファイル超の大規模プロジェクトへ React Compiler を全ファイル一括適用するのではなく、`compilationMode: "annotation"` でファイル単位のオプトインに限定し、Oxlint のデュアルルールと組み合わせてリスクを抑えながら段階的に導入する。

**根拠**:
- React Compiler 1.0 は 2025年10月に stable リリース。実測で**総レンダリング時間 17.2%、平均レンダリング時間 17.2%、最大 12.4%** の削減（既存の手動 memo と共存した状態でも改善）
- 新規プロジェクトでは `next.config.ts` に `reactCompiler: true` のワンライン設定のみで十分。大規模レガシーコードベースでは `compilationMode: "annotation"` での段階導入が安全
- 全ファイル一括（`compilationMode: "all"`）は TanStack Table v8・react-hook-form 等の非互換ライブラリが混在する場合に高リスク
- eslint-plugin-react-hooks の Compiler 系ルール（`purity` / `refs` / `immutability` / `incompatible-library` など。単一の `react-compiler` ルールではなく個別ルールに分かれている）を Oxlint の JS プラグインとして読み込むと、コンパイラ非互換パターンをデプロイ前に静的検出できる
- `panicThreshold` の既定値は `'none'` で、コンパイルできないコンポーネントはビルドを止めずに**黙ってスキップ**される（公式。本番は `'none'` 推奨、`'critical_errors'` / `'all_errors'` は開発時のデバッグ用）。ビルドが通っても全コンポーネントに適用されたとは限らないので、手動の `memo` / `useMemo` を消す前に Compiler 系 lint ルールと React DevTools の Memo ✨ バッジで対象コンポーネントへの適用を確かめる。props を `items.sort()` で破壊的に変更していたためにコンポーネントごとスキップされ、同じ PR で手動メモ化を消して性能が後退した事例が報告されている
- `"use no memo";` ディレクティブで非互換ファイルを明示的にオプトアウトでき、互換性の問題範囲を局所化できる
- **Interior Mutability 問題**: TanStack Table など「参照は安定しているが内部状態を変更する」ライブラリのオブジェクトを子コンポーネントに props として渡すと、Compiler が参照変化を検出できず再レンダリングをスキップする。修正はオブジェクト自体を渡すのをやめ `table.getHeaderGroups()` のような**派生値（新しい参照が生まれる）を props に渡す**こと。`"use no memo"` はこの問題の根本解決にならない
- 導入前の実装を Compiler の ON/OFF で比較する（テストを両設定で実行し差分を見る）と非互換箇所を見つけやすい。報告された事例では、React Hook Form の `register()` の戻り値（ref コールバック）が Compiler にメモ化され、`reset()` 後に終了アニメーション中の入力欄へ編集値が残った。検証環境は React 19.2.8 / babel-plugin-react-compiler 1.0.0 / React Hook Form 7.82.0 で、他の組み合わせへ一般化しない

**コード例**:
```ts
// react-compiler.config.ts
export const ReactCompilerConfig = {
  target: "18",
  compilationMode: "annotation",
} as const;
```

```tsx
// Good: コンパイラ対象ファイルには "use memo"; を冒頭に追加
// モジュール単位なら import より前のファイル先頭、関数単位なら関数本体の先頭に置く
"use memo";
export function ProductCard({ product }: { product: Product }) {
  return <div>{product.name}</div>;
}

// ライブラリ非互換ファイルには "use no memo"; で明示的にオプトアウト
"use no memo";
import { useForm } from 'react-hook-form'; // Compiler 非互換
```

```jsonc
// .oxlintrc.json — Compiler 非互換パターンを事前検出するデュアルルール
{
  "plugins": ["react"],
  // eslint-plugin-react-hooks を JS プラグインとして読み込む（ネイティブのルールと区別するため別名を付ける）
  "jsPlugins": [
    { "name": "react-hooks-js", "specifier": "eslint-plugin-react-hooks" }
  ],
  "rules": {
    "react/rules-of-hooks": "error",                  // 従来のフックルール（Oxlint ネイティブ）
    "react-hooks-js/purity": "error",                 // 以下は Compiler 系の非互換検出
    "react-hooks-js/refs": "error",
    "react-hooks-js/immutability": "error",
    "react-hooks-js/incompatible-library": "warn"
  }
}
```

**コード例（Interior Mutability の修正パターン）**:
```tsx
// Bad: ミュータブルオブジェクトをそのまま渡す → Compiler が変化を検出できない
<TableHeader table={table} />

// Good: 派生値を渡す → 列変更時に新しい配列参照が生まれ Compiler が再レンダリングできる
<TableHeader headerGroups={table.getHeaderGroups()} />

// Bad: ステート値をオブジェクト経由で読み取る
export function Panel({ table }) {
  const { columnVisibility } = table.getState(); // stale になる
}

// Good: tracked な値を親から明示的に props に渡す
<Panel table={table} columnVisibility={columnVisibility} columnOrder={columnOrder} />
```

**アンチパターン**:
- 非互換ライブラリの確認なしに `compilationMode: "all"` で全ファイルを一括最適化する
- Compiler 非互換ライブラリを使うファイルに `"use memo";` を付けてビルドエラーを発生させる
- `oxlint-disable` をファイル単位で無効化して非互換を長期放置する
- Interior Mutability 問題に対して `"use no memo"` で回避する → 最適化を全オフにするだけで根本原因（不安定な参照渡し）が残る

**出典引用**:
> "全ファイル一括は早々に諦め、**`compilationMode: "annotation"`**（annotationモード）でファイル単位のオプトインに切り替えることにしました。"
> ([React CompilerをannotationモードとOxlintで漸進的に導入する](https://zenn.dev/dress_code/articles/92dfb9206f50f3), セクション "annotationモードの採用") ※2026-05-20に実際にfetch成功

> "新しいコードにおいてはメモ化をコンパイラに任せ、詳細な制御が必要な場合にのみ使用することが推奨されています"
> ([【React Compiler v1.0】useMemo・useCallback はもう書かなくていい？導入手順と実測結果まで解説](https://qiita.com/yuuue/items/c8a395c17ea3ccd995ec), セクション "これからの useMemo・useCallback との付き合い方") ※2026-06-17に実際にfetch成功

**追加出典**:
- [React Docs: Incremental Adoption](https://react.dev/learn/react-compiler/incremental-adoption) (React公式、`compilationMode: 'annotation'` での段階導入) ※2026-10-25 確認
- [React Docs: Directives](https://react.dev/reference/react-compiler/directives) (React公式、`"use memo"` / `"use no memo"` は関数本体の先頭か、import より前のファイル先頭に置く) ※2026-10-25 確認
- [React Docs: eslint-plugin-react-hooks](https://react.dev/reference/eslint-plugin-react-hooks) (React公式、Compiler 系の個別ルール一覧) ※2026-10-25 確認
- [Oxlint: JS Plugins](https://oxc.rs/docs/guide/usage/linter/js-plugins.html) (Oxc公式、`jsPlugins` と `{ name, specifier }` の別名指定) ※2026-10-25 確認
- [React Compiler 1.0 Is Here — And It Changes Everything You Know About Performance](https://medium.com/@Ardhendu_init_/react-compiler-1-0-is-here-and-it-changes-everything-you-know-about-performance-59a0f5554a36) (Medium、v1.0 stable と新規プロジェクト setup) ※2026-06-17 fetch
- [React Compiler Broke Our Tables, And "use no memo" Is Not the Fix](https://medium.com/@kshahbaghi/react-compiler-broke-our-tables-and-use-no-memo-is-not-the-fix-f8d849f6eb79) (Medium kshahbaghi、Interior Mutability 問題・派生値を渡すパターン・TanStack Table / react-hook-form 事例) ※2026-06-23 fetch
- [React Compiler 導入で画面が更新されなくなった話](https://developers.cyberagent.co.jp/blog/archives/67298/) (CyberAgent Developers Blog、ON/OFF 比較と React Hook Form 事例、単一記事) ※2026-11-02 fetch
- [panicThreshold](https://react.dev/reference/react-compiler/panicThreshold) (React公式、既定値 `'none'` でコンパイルできないコンポーネントをスキップしてビルドを続ける・本番は `'none'`) ※2026-12-15 fetch
  > "'none' (default, recommended): Skip components that can’t be compiled and continue building"
- [Your React Compiler Is Opting Out and Not Telling You](https://dev.to/johnnylemonny/your-react-compiler-is-opting-out-and-not-telling-you-3ckl) (dev.to johnnylemonny、スキップされたコンポーネントから手動メモ化を消して後退した事例・lint と DevTools バッジでの確認。記事中の既定値の記述は公式と異なるため公式を正とする) ※2026-12-15 fetch
  > "That's the part nobody warns you about: compiler coverage is per-component, and the default failure mode is silence."

> "if a library returns a mutable object with a stable reference, do not pass that object as a prop to a child component"
> ([React Compiler Broke Our Tables, And "use no memo" Is Not the Fix](https://medium.com/@kshahbaghi/react-compiler-broke-our-tables-and-use-no-memo-is-not-the-fix-f8d849f6eb79), セクション "Key Rule") ※2026-06-23に実際にfetch成功

**バージョン**: React 19+, React Compiler 1.0 (stable), Oxlint 0.x
**確信度**: 高（annotation モードでの段階導入は公式で確認）/ 実測値と Interior Mutability の事例は 中（各 1 記事）
**最終更新**: 2026-12-15

---

### 8. 非表示にしても state を残したい UI は条件付きレンダーではなく `<Activity mode>` で切り替え、DOM 由来の副作用は Effect のクリーンアップで止める

`{isVisible && <Page />}` で隠すとアンマウントされ、state と DOM が破棄されて再表示時は初期状態に戻る。React 19.2 の `<Activity mode={isVisible ? 'visible' : 'hidden'}>` は、hidden の間は子を `display: none` で隠しつつ state と DOM を保持し、Effect は破棄（クリーンアップ）する。再び visible になると以前の state で表示を戻し、Effect を作り直す。タブ・サイドパネル・次に開かれそうな画面のように「また表示される可能性が高い UI」に使う。

**根拠**:
- 公式: hidden の間も子は新しい props に応じて再レンダーされるが、他のコンテンツより低い優先度で行われる。Effect は破棄されるので、隠れた UI の購読などは止まる
- 公式: hidden でも DOM は破棄されないため、DOM 自体が持つ副作用は残る。例として `<video>` はアンマウントなら再生が止まるが、Activity で隠しただけでは音声が流れ続ける。`ref` を使った Effect のクリーンアップで `pause()` するなど、アンマウント前提で書いていた後始末を Effect のクリーンアップに移す
- 公式: hidden の Activity で次に表示されそうな部分を事前レンダーできるが、事前に取得されるのは Suspense を起動するデータ源（`use` で読む Promise など）だけで、Effect の中で取得するデータは対象外
- 公式: 問題のある Effect を早めに見つけるには `<StrictMode>` を使う（Activity のアンマウント・マウントを積極的に実行する）
- 公式: hidden の Activity の中でテキストだけを返すコンポーネントは、表示の切り替えを適用する DOM 要素がないため何も描画されない
- `display: none` の切り替えでも state と DOM は残るが、Effect は動き続ける。Effect を止めたいかどうかで使い分ける（Zenn 記事の比較）

**コード例**:
```tsx
import { Activity, useLayoutEffect, useRef, useState } from 'react';

// Good: タブを隠しても入力途中の state と DOM を保持し、隠れている間の Effect は止める
function Tabs() {
  const [tab, setTab] = useState<'home' | 'video'>('home');
  return (
    <>
      <TabButtons current={tab} onChange={setTab} />
      <Activity mode={tab === 'home' ? 'visible' : 'hidden'}>
        <Home />
      </Activity>
      <Activity mode={tab === 'video' ? 'visible' : 'hidden'}>
        <VideoTab />
      </Activity>
    </>
  );
}

// Good: DOM が残っても再生が続かないよう、クリーンアップで止める
function VideoTab() {
  const ref = useRef<HTMLVideoElement>(null);
  useLayoutEffect(() => {
    const video = ref.current;
    return () => {
      video?.pause();
    };
  }, []);
  return <video ref={ref} src="/intro.mp4" controls />;
}

// Bad: 条件付きレンダーで隠すと、戻ったときに入力途中の state が消える
function TabsBad() {
  const [tab, setTab] = useState<'home' | 'video'>('home');
  return (
    <>
      <TabButtons current={tab} onChange={setTab} />
      {tab === 'home' && <Home />}
      {tab === 'video' && <VideoTab />}
    </>
  );
}
```

**アンチパターン**:
- state を残すためだけに、各タブの state を親へ持ち上げて巨大化させる
- 後始末をアンマウント任せにして Effect のクリーンアップを書かない（Activity で隠しただけでは `<video>` の再生などが続く）
- Activity の事前レンダーで、Effect 内の `fetch` も先に走ると期待する

**出典引用**:
> "When an Activity boundary is hidden, React will visually hide its children using the display: "none" CSS property. It will also destroy their Effects, cleaning up any active subscriptions."
> ([<Activity> – React](https://react.dev/reference/react/Activity), セクション "Reference") ※2026-12-03に実際にfetch成功

> "Most notably, since a hidden component’s DOM is not destroyed, any side effects from that DOM will persist, even after the component is hidden."
> ([<Activity> – React](https://react.dev/reference/react/Activity), セクション "Troubleshooting" > "My hidden components have unwanted side effects") ※2026-12-03に実際にfetch成功

**出典**:
- [<Activity> – React](https://react.dev/reference/react/Activity) (React 公式 docs、hidden 時の挙動・DOM 由来の副作用・事前レンダーの対象・StrictMode での検出) ※2026-12-03に実際にfetch成功
- [React v19.2 で出た `<Activity>` とは？](https://zenn.dev/gobo_cello/articles/react-activity-component) (Zenn、条件付きレンダー・`display: none` との比較) ※2026-12-03 fetch

**バージョン**: React 19.2+
**確信度**: 高（React 公式 docs）
**最終更新**: 2026-12-03

---
