# レンダリングパフォーマンスのベストプラクティス

> **役割分担**: このファイルは計測とメモ化（`memo` / `useMemo` / `useCallback`）、仮想スクロール、コンテキスト分割を扱う。
> `key`、`flushSync`、Transition、React Compiler、`<Activity>` の意味論は [`react/rendering.md`](../react/rendering.md) を参照。

## ルール

### 1. 不要な再レンダリングを `React DevTools Profiler` で特定してから最適化する

最適化は計測なしに行わない。`React DevTools Profiler` でボトルネックを特定してから
`memo`・`useMemo`・`useCallback` を適用する。
React Compiler が適用されているコンポーネントでは、手動の `memo` / `useMemo` / `useCallback` は原則書かない。コンパイルできないコンポーネントは黙ってスキップされるので、適用されているかを先に確かめる（`practices/react/rendering.md` #5）。

**根拠**:
- 計測なしの最適化はコードを複雑にするだけで効果がないことが多い
- `React.memo` 自体もレンダリングコストを持つ（props比較のオーバーヘッド）
- `memo` は、同じ props で頻繁に再レンダリングされ、かつレンダーが重いコンポーネントでだけ効く。props の参照も安定させないと効果がない
- 問題のある再レンダリングは一部のコンポーネントに集中していることが多い
- `useMemo` / `useCallback` を使う理由があるのは、重い計算の結果を使い回すとき、`memo` 化した子に渡す値や関数の参照を安定させるとき、別のフックの依存に入る値や関数の参照を安定させるとき
- メモ化は最適化であり、再レンダリングしないことの保証ではない。外すと動かないコードにしない

**コード例**:
```tsx
import { memo, useCallback, useState } from 'react';

// Step 1: Profiler で計測して問題のあるコンポーネントを特定
// React DevTools → Profiler → Record → 操作 → Stop

// Step 2: 問題のあるコンポーネントにのみ最適化を適用

// 親コンポーネントが再レンダリングされるたびに子も再レンダリングされる問題
// ↓ memo で解決
const ExpensiveChild = memo(function ExpensiveChild({
  data,
  onAction,
}: {
  data: ComplexData;
  onAction: () => void;
}) {
  return <ComplexVisualization data={data} onAction={onAction} />;
  // data と onAction の参照が変わらなければ再レンダリングをスキップ
});

// 関数を props として渡す場合、参照が毎回変わる問題
// ↓ useCallback で解決
function Parent({ data }: { data: ComplexData }) {
  const [count, setCount] = useState(0);

  // useCallback なしでは毎回新しい関数参照 → ExpensiveChild が再レンダリング
  const handleAction = useCallback(() => {
    console.log('action');
  }, []);  // 依存が変わらない限り、同じ関数の参照が返る

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>{count}</button>
      <ExpensiveChild data={data} onAction={handleAction} />
    </>
  );
}

// Bad: 軽いコンポーネントや計算まで予防的に包む
const SimpleLabel = memo(function SimpleLabel({ text }: { text: string }) {
  return <span>{text}</span>;
});
const total = useMemo(() => items.length, [items]);
```

**出典**:
- [React Docs: Profiling React App Performance](https://react.dev/learn/react-developer-tools) (React公式)
- [React Docs: memo](https://react.dev/reference/react/memo) / [useCallback](https://react.dev/reference/react/useCallback) (React公式、効果がある場面) ※2026-12-29 確認
- [React Docs: React Compiler](https://react.dev/learn/react-compiler) (React公式)

**バージョン**: React 18+（React Compiler は 1.0+）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. 大量のリストは仮想スクロールにし、行の高さを固定するか実測する

DOM の数が原因で遅いと計測で分かったリストには、`@tanstack/react-virtual` などを使い、見えている範囲と前後の数行だけを描画する。

**根拠**:
- 大量の DOM は、レイアウトと描画のコストを増やす
- `estimateSize` は推定値にすぎない。実際の高さが違うと、行の重なりや隙間ができる。固定の高さなら CSS で同じ値を指定し、内容で高さが変わるなら `measureElement` で実測する
- 描画されていない行はページ内検索で見つからない。検索や印刷が必要な画面では、ページ分割も検討する

**コード例**:
```tsx
'use client';
import { useVirtualizer } from '@tanstack/react-virtual';
import { useRef } from 'react';

function VirtualList({ items }: { items: Item[] }) {
  const parentRef = useRef<HTMLDivElement>(null);
  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 56,
    getItemKey: (index) => items[index].id,
    overscan: 5,
  });

  return (
    <div ref={parentRef} style={{ height: 600, overflow: 'auto' }}>
      <div style={{ height: virtualizer.getTotalSize(), position: 'relative' }}>
        {virtualizer.getVirtualItems().map((row) => (
          <div
            key={row.key}
            data-index={row.index}
            ref={virtualizer.measureElement} // 高さが固定なら外し、style に height: row.size を書く
            style={{ position: 'absolute', top: 0, left: 0, width: '100%', transform: `translateY(${row.start}px)` }}
          >
            <ListItem item={items[row.index]} />
          </div>
        ))}
      </div>
    </div>
  );
}
```

**出典**:
- [Virtualizer API](https://tanstack.com/virtual/latest/docs/api/virtualizer) (TanStack公式、`estimateSize` と `measureElement`) ※2026-12-29 確認

**バージョン**: @tanstack/react-virtual 3+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. コンテキストの過剰な更新を分割・メモ化で防ぐ

React Context はすべての Consumer を再レンダリングする。
頻繁に更新される値と静的な値を別々の Context に分割する。

**根拠**:
- `Context.Provider` の value が変わると、すべての Consumer が再レンダリングされる
- グローバルな状態管理に Context を使いすぎるとパフォーマンス問題が起きやすい
- `value` にオブジェクトをその場で書くと、中身が同じでも毎回新しい参照になり、すべての Consumer が再レンダリングされる。React Compiler が適用されていなければ `useMemo` で包む
- 更新頻度の異なる値を分離することで再レンダリングの範囲を最小化できる

**コード例**:
```tsx
// Bad: 頻繁に更新されるカウンターと静的なユーザー情報を同じ Context に入れる
const AppContext = createContext<{
  user: User;
  cartCount: number;  // 頻繁に変わる
  setCartCount: (n: number) => void;
}>({ ... });

// Good: 更新頻度で Context を分割
const UserContext = createContext<User | null>(null);  // 静的

type CartContextType = { count: number; setCount: (n: number) => void };
const CartContext = createContext<CartContextType>({ count: 0, setCount: () => {} });  // 動的

function AppProviders({ children }: { children: React.ReactNode }) {
  const [cartCount, setCartCount] = useState(0);
  const user = useUser();  // 変わらないユーザー情報

  const cartValue = useMemo(
    () => ({ count: cartCount, setCount: setCartCount }),
    [cartCount],
  );

  // cartCount の変化は CartContext の Consumer のみを再レンダリング
  return (
    <UserContext.Provider value={user}>
      <CartContext.Provider value={cartValue}>
        {children}
      </CartContext.Provider>
    </UserContext.Provider>
  );
}
```

**出典**:
- [React Docs: useContext](https://react.dev/reference/react/useContext#optimizing-re-renders-when-passing-objects-and-functions) (React公式、オブジェクトを渡すときの再レンダリング)
- [React Docs: Scaling Up with Reducer and Context](https://react.dev/learn/scaling-up-with-reducer-and-context) (React公式)

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-29

---
