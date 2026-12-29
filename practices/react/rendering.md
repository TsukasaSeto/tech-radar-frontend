# React レンダリングの基本パターン

> **役割分担**: このファイルは React の API の意味論（`key`、`flushSync`、Transition、React Compiler、`<Activity>`）を扱う。
> メモ化（`memo` / `useMemo` / `useCallback`）、Profiler での計測、仮想スクロール、コンテキスト分割は [`performance/rendering.md`](../performance/rendering.md) を参照。

## ルール

### 1. リストには安定した `key` を使う

`key` にはデータの ID を使う。並び替え・挿入・削除がある一覧では配列のインデックスを使わず、レンダー中に `Math.random()` や `crypto.randomUUID()` で作らない。

**根拠**:
- React は `key` で兄弟要素の同一性を判断する。インデックスだと、並び替え後に別のデータが同じ DOM と state を引き継ぐ
- レンダーごとに変わる `key` は、毎回の再マウントで入力状態やフォーカスを失わせる
- UUID を使う場合は、データを作るときに一度だけ払い出す
- 並び替え UI では、見た目の順序が正しくてもフォーカスが別の項目に残ることがある。並び替えた直後にキーボードで続けて操作し、同じ項目が動くか確かめる

**コード例**:
```tsx
// Bad
{items.map((item, index) => <TodoItem key={index} item={item} />)}
{items.map(item => <TodoItem key={Math.random()} item={item} />)}

// Good
{items.map(item => <TodoItem key={item.id} item={item} />)}

// Good: ID は追加時に一度だけ作る
const newItem = { id: crypto.randomUUID(), name: '...' };
```

**出典**:
- [Rendering Lists](https://react.dev/learn/rendering-lists#keeping-list-items-in-order-with-key) (React公式)
- [Reactのkeyが決めていたのは描画の速さではなく、フォーカスの行き先だった](https://zenn.dev/matsutake_prgrm/articles/key-decides-focus-continuity) (Zenn、並び替え後のフォーカスを key ごとに比較) ※2026-11-20 fetch

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. `flushSync` は、コールバックが終わるまでに DOM の反映が必要な外部連携に限る

state 更新はまとめて処理されるのが既定で、通常はそのままにする。`flushSync` は、`beforeprint` のようにコールバックが終わるまでに DOM が書き換わっている必要があるブラウザ API や外部ライブラリとの連携だけで使う。

**根拠**:
- 公式 docs は最後の手段とし、React の API だけで作るアプリなら不要なはずだとしている
- レンダー中、`useEffect` / `useLayoutEffect`、クラスのライフサイクルメソッドの中で呼ぶと、同期反映されず警告が出る
- 保留中の Suspense がフォールバック表示に戻ることや、コールバックの外の更新まで一緒に処理されることがある
- 表示した直後の要素へのフォーカスは、要素を常にマウントしておき CSS で隠すなど、`flushSync` を使わない方法を先に検討する

**コード例**:
```tsx
import { useEffect, useState } from 'react';
import { flushSync } from 'react-dom';

// Good: 印刷ダイアログが開く前に DOM へ反映する
function PrintableReport() {
  const [isPrinting, setIsPrinting] = useState(false);
  useEffect(() => {
    const handleBeforePrint = () => flushSync(() => setIsPrinting(true));
    const handleAfterPrint = () => setIsPrinting(false);
    window.addEventListener('beforeprint', handleBeforePrint);
    window.addEventListener('afterprint', handleAfterPrint);
    return () => {
      window.removeEventListener('beforeprint', handleBeforePrint);
      window.removeEventListener('afterprint', handleAfterPrint);
    };
  }, []);
  return <Report expanded={isPrinting} />;
}

// Bad: Effect の本体で呼ぶ（同期反映されず警告が出る）
useEffect(() => {
  flushSync(() => setText(value));
}, [value]);
```

**出典**:
- [flushSync](https://react.dev/reference/react-dom/flushSync) (React公式、用途・副作用・呼べない場所) ※2026-12-26 fetch

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. `startTransition` / `useTransition` で緊急度の低い更新を後回しにする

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

### 4. `useDeferredValue` で重い子コンポーネントの再レンダリングを遅延させる

`useDeferredValue` は特定の値の「遅延コピー」を返す。遅延コピーは緊急な更新が
完了した後に非同期で更新されるため、入力フィールドなどの応答性を維持しながら
重い描画処理（大きなリストなど）を後回しにできる。

**根拠**:
- `useTransition` が使えない外部ライブラリのstateに対しても適用できる
- 遅らせるのは重い表示だけにする。タブの選択状態のように操作への反応を示す値は遅らせず、すぐ更新する
- 固定時間の遅延（debounce）ではなく、通信の回数も減らさない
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
**最終更新**: 2026-12-29

---

### 5. 既存コードへの React Compiler 導入は範囲を絞って段階的に行い、適用されたことを確かめてから手動メモ化を消す

既存の大きなコードベースでは、Babel の `overrides` でディレクトリ単位に広げるか、`compilationMode: 'annotation'` で `"use memo"` を付けた関数だけを対象にする。新規プロジェクトは既定の `infer` でよい。

**根拠**:
- `panicThreshold` の既定値 `'none'` では、コンパイルできないコンポーネントはビルドを止めずに黙ってスキップされる。ビルドが通っても、適用されたとは限らない
- 手動の `memo` / `useMemo` を先に消すと、スキップされたコンポーネントで性能が後退する。`eslint-plugin-react-hooks` の Compiler 系ルールと React DevTools の Memo バッジで、適用を確かめてから消す
- 参照が同じまま内部状態だけが変わるオブジェクト（interior mutability）は、メモ化されると画面が更新されない。公式の `incompatible-library` ルールは、React Hook Form の `watch` と TanStack Table の `useReactTable` を例に挙げている
- テストを Compiler の ON / OFF 両方で実行して差分を見ると、非互換の箇所を見つけやすい

**設定**:
- `target` の既定値は `'19'`。React 17 / 18 では `target` の指定に加えて `react-compiler-runtime` が必要
- Next.js では `babel-plugin-react-compiler` をインストールし、`next.config.ts` に `reactCompiler: true` を書く

**コード例**:
```ts
// next.config.ts — "use memo" を付けた関数だけを対象にする
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  reactCompiler: { compilationMode: 'annotation' },
};
export default nextConfig;
```

```tsx
// 関数単位で対象にする（ディレクティブは関数本体の先頭）
export function ProductCard({ product }: { product: Product }) {
  'use memo';
  return <div>{product.name}</div>;
}
```

```tsx
// Bad: watch() はメモ化されると古い値のままになる
const { register, watch } = useForm<FormValues>();
const name = watch('name');

// Good: useWatch で購読する
const { register, control } = useForm<FormValues>();
const name = useWatch({ control, name: 'name' });

// Bad: 内部状態だけが変わるオブジェクトを子に渡す
<TableHeader table={table} />

// Good: 描画に使う値を取り出して渡す
<TableHeader headerGroups={table.getHeaderGroups()} />
```

**アンチパターン**:
- `compilationMode: 'all'` を使う（コンポーネントではない関数までコンパイルするため、公式が非推奨としている）
- 画面が更新されない問題を `"use no memo"` だけで済ませ、原因の渡し方を直さない

**出典**:
- [Incremental Adoption](https://react.dev/learn/react-compiler/incremental-adoption) / [compilationMode](https://react.dev/reference/react-compiler/compilationMode) / [target](https://react.dev/reference/react-compiler/target) / [panicThreshold](https://react.dev/reference/react-compiler/panicThreshold) (React公式) ※2026-12-29 確認
- [incompatible-library](https://react.dev/reference/eslint-plugin-react-hooks/lints/incompatible-library) (React公式、`watch` と `useReactTable` の例、`useWatch` への置き換え) ※2026-12-29 確認
- [reactCompiler](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactCompiler) (Next.js公式) ※2026-12-29 確認
- [React Compiler Broke Our Tables, And "use no memo" Is Not the Fix](https://medium.com/@kshahbaghi/react-compiler-broke-our-tables-and-use-no-memo-is-not-the-fix-f8d849f6eb79) (Medium、派生値を渡す修正) ※2026-06-23 fetch
- [React Compiler 導入で画面が更新されなくなった話](https://developers.cyberagent.co.jp/blog/archives/67298/) (CyberAgent、ON / OFF 比較) ※2026-11-02 fetch

**バージョン**: React Compiler 1.0+（React 19。17 / 18 は `react-compiler-runtime` が必要）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 6. 非表示にしても state を残したい UI は `<Activity>` で切り替え、DOM 由来の副作用は Effect のクリーンアップで止める

タブやサイドパネルのように、また表示される可能性が高い UI に使う。

| 非表示のときの要件 | 選択 |
|---|---|
| state も DOM も破棄してよい | 条件付きレンダー |
| state と DOM を残し、Effect も動かし続ける | CSS で隠す |
| state と DOM を残し、Effect は止める | `<Activity mode="hidden">` |

**根拠**:
- hidden の間、React は子を `display: none` で隠し、Effect をクリーンアップする。再び visible になると、以前の state で表示して Effect を作り直す
- DOM は破棄されないので、`<video>` の再生など DOM 自体の副作用は続く。アンマウント任せにしていた後始末を、Effect のクリーンアップに移す
- hidden の子を事前レンダーしても、Effect の中のデータ取得は走らない

**コード例**:
```tsx
import { Activity, useLayoutEffect, useRef } from 'react';

<Activity mode={tab === 'video' ? 'visible' : 'hidden'}>
  <VideoTab />
</Activity>

// 隠れたときに再生を止める
function VideoTab() {
  const ref = useRef<HTMLVideoElement>(null);
  useLayoutEffect(() => {
    const video = ref.current;
    return () => video?.pause();
  }, []);
  return <video ref={ref} src="/intro.mp4" controls />;
}
```

**出典**:
- [Activity](https://react.dev/reference/react/Activity) (React公式) ※2026-12-03 fetch

**バージョン**: React 19.2+
**確信度**: 高
**最終更新**: 2026-12-29

---
