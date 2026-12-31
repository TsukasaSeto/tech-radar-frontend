# 状態管理のベストプラクティス

## ルール

### 1. 状態は使う場所の近くに置き、共有するときだけ最も近い共通の親に上げる

1 つのコンポーネントだけが使うならローカル state、複数で共有するなら最も近い共通の親に置く。グローバルにするのは、それで足りないときだけにする。

**根拠**:
- 上位やグローバルに置くほど、更新の影響を受けるコンポーネントが増える
- ローカル state は、コンポーネントがなくなれば一緒に破棄される
- グローバルストアを使う場合も、必要な値だけをセレクターで購読する

**コード例**:
```tsx
// Bad: 1 画面でしか使わない開閉状態をグローバルに置く
const [isModalOpen, setIsModalOpen] = useAtom(modalOpenAtom);

// Good
function ParentComponent() {
  const [isModalOpen, setIsModalOpen] = useState(false);
  return (
    <>
      <Button onClick={() => setIsModalOpen(true)}>Open</Button>
      <Modal open={isModalOpen} onClose={() => setIsModalOpen(false)} />
    </>
  );
}
```

**出典**:
- [Sharing State Between Components](https://react.dev/learn/sharing-state-between-components) (React公式)

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. 連動する state の更新が複数の箇所に散らばったら `useReducer` にまとめる

state の個数では決めない。複数のイベントハンドラーが関連する state を更新していて、更新漏れや不整合が起きやすい場合に、状態遷移を reducer に集約する。元データから計算できる値は state に持たない（[`hooks.md`](./hooks.md) #2）。

**根拠**:
- 公式は、state の更新ミスによるバグが多く、構造を持たせたい場合に reducer を勧めている。単純な更新なら `useState` の方が読みやすい
- 遷移を純粋関数として、コンポーネントと切り離してテストできる
- 判別可能ユニオンと組み合わせると、不正な状態の組み合わせと action の処理漏れを型で防げる

**コード例**:
```tsx
type FormState =
  | { status: 'idle'; name: string; email: string }
  | { status: 'submitting'; name: string; email: string }
  | { status: 'success'; name: string; email: string }
  | { status: 'error'; name: string; email: string; error: Error };

type FormAction =
  | { type: 'SET_FIELD'; field: 'name' | 'email'; value: string }
  | { type: 'SUBMIT' }
  | { type: 'SUBMIT_SUCCESS' }
  | { type: 'SUBMIT_ERROR'; error: Error };

function formReducer(state: FormState, action: FormAction): FormState {
  switch (action.type) {
    case 'SET_FIELD':
      return action.field === 'name'
        ? { ...state, name: action.value }
        : { ...state, email: action.value };
    case 'SUBMIT':
      return { status: 'submitting', name: state.name, email: state.email };
    case 'SUBMIT_SUCCESS':
      return { status: 'success', name: state.name, email: state.email };
    case 'SUBMIT_ERROR':
      return { status: 'error', name: state.name, email: state.email, error: action.error };
    default: {
      // action の case を書き忘れると、ここが型エラーになる
      const unhandled: never = action;
      return unhandled;
    }
  }
}
```

**出典**:
- [Extracting State Logic into a Reducer](https://react.dev/learn/extracting-state-logic-into-a-reducer) (React公式、`useState` との比較と使い分け) ※2026-12-29 確認

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. 共有・ブックマーク・戻る操作に対応したい状態は URL に置く

フィルター・ページ番号・検索語は URL を正本にする。URL はユーザーが自由に書き換えられる入力なので、読み取るときに検証して既定値に正規化する。

**根拠**:
- 再読み込みしても残り、リンクで共有でき、ブラウザの戻る・進むと連動する
- 同じキーが複数あると `searchParams` の値は配列になる。`Number(page)` だけでは `NaN`・負数・小数を防げない
- 事前レンダーされるルートで `useSearchParams()` を使う Client Component は、`<Suspense>` で囲む
- `router.replace()` を呼んでも、`searchParams` は遷移後の画面が描画されるまで古いまま。続けて呼ぶと、2 回目が古い値から URL を組み立て、先の変更が消える
- 入力欄のデバウンスとボタンのように書き込みが重なる画面では、最後に渡したクエリを ref に残して次の元にするか、更新をまとめる nuqs などを使う

**コード例**:
```tsx
// app/todos/page.tsx — searchParams は Promise
type SearchParams = Promise<Record<string, string | string[] | undefined>>;

const FILTERS = ['all', 'active', 'done'] as const;
const first = (value: string | string[] | undefined) =>
  Array.isArray(value) ? value[0] : value;

export default async function TodosPage({ searchParams }: { searchParams: SearchParams }) {
  const params = await searchParams;
  const filter = FILTERS.find((f) => f === first(params.filter)) ?? 'all';
  const pageNumber = Number(first(params.page));
  const page = Number.isInteger(pageNumber) && pageNumber > 0 ? pageNumber : 1;
  return <TodoList filter={filter} page={page} />;
}
```

**出典**:
- [page.js: searchParams](https://nextjs.org/docs/app/api-reference/file-conventions/page#searchparams-optional) (Next.js公式)
- [useSearchParams](https://nextjs.org/docs/app/api-reference/functions/use-search-params) (Next.js公式、事前レンダー時の Suspense 境界) ※2026-12-29 確認
- [Next.jsでrouter.replaceを続けて呼ぶと、先に変えた検索条件が消える](https://zenn.dev/qluqlu/articles/8f7679f82d2932) (Zenn クルクル、ref を使う実装と再現テスト) ※2027-01-01 確認

**バージョン**: React 18+, Next.js 15+
**確信度**: 高
**最終更新**: 2027-01-01

---

### 4. サーバー状態とクライアント状態を別の仕組みで管理する

サーバーから取得したデータは TanStack Query / SWR のキャッシュを正本にし、`useState` やグローバルストアにコピーしない。グローバルストアには UI の状態だけを置く。

**選ぶ順序**:
1. 共有・再読み込みに耐えるべき状態 → URL（#3）
2. サーバー由来のデータ → TanStack Query / SWR（使い分けは [`api-client/caching.md`](../api-client/caching.md) #1）
3. ツリーで共有しない状態 → `useState`（#1）
4. 変更頻度が低い共有値（テーマなど） → Context（分割は [`performance/rendering.md`](../performance/rendering.md) #3）
5. 頻繁に変わる共有状態 → セレクターで部分購読できるストア（Zustand・Jotai・Redux Toolkit）。プロジェクトに既にあるものを優先する

**根拠**:
- サーバー状態には再検証・重複排除・楽観的更新が必要で、`useEffect` で同期する自作はその再実装になる
- Next.js の SSR でリクエスト固有の初期値を持つストアは、モジュールのグローバル変数にするとリクエスト間で共有されうる。リクエストごとに作って Context で渡す

**コード例**:
```tsx
// Good: isPending で分岐すると、以降 user は undefined にならない
function UserProfile({ userId }: { userId: string }) {
  const { data: user, isPending, isError, error } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId),
  });
  if (isPending) return <Spinner />;
  if (isError) return <ErrorView error={error} />;
  return <Profile user={user} />;
}

// Bad: オフラインで取得が止まると isLoading は false のまま、user は undefined
if (isLoading) return <Spinner />;
return <Profile user={user!} />;
```

**出典**:
- [TanStack Query: Queries](https://tanstack.com/query/latest/docs/framework/react/guides/queries) (TanStack公式、`isPending` と `fetchStatus`)
- [Zustand: Setup with Next.js](https://zustand.docs.pmnd.rs/learn/guides/nextjs) (Zustand公式、リクエストごとのストア)
- [Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context) (React公式)

**バージョン**: React 18+, TanStack Query v5+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. `useSelector` から返す配列やオブジェクトの参照を安定させる

セレクターが呼ばれるたびに新しい配列やオブジェクトを返すと、中身が同じでも再レンダリングされる。

| セレクターが返すもの | 対処 |
|---|---|
| state にある値や配列をそのまま | メモ化は不要 |
| `?? []` のような空配列のフォールバック | モジュールに置いた定数を返す |
| `filter` / `map` で作る派生配列 | `createSelector` でメモ化する |
| 複数の値をまとめたオブジェクト | 値ごとに `useSelector` を分けるか、`shallowEqual` を使う |

**根拠**:
- `useSelector` は既定で前回の結果と `===` で比べる
- `shallowEqual` は 1 段目のプロパティまでしか比べない。`{ ids: [] }` どうしは `ids` の参照が違うので等しくならない（空配列を直接返した場合の `[]` どうしは等しい）
- `createSelector` は、入力セレクターの結果がすべて前回と `===` で等しいときに前回の参照を返す。Reselect 5 の既定（`weakMapMemoize`）は引数ごとにキャッシュを持つので、引数付きセレクターも複数のコンポーネントで共有できる

**コード例**:
```ts
// Bad: docIds が毎回新しい [] になり、shallowEqual でも等しくならない
const { docIds } = useSelector(
  (state: RootState) => ({ docIds: state.docGroup?.docIds ?? [] }),
  shallowEqual,
);

// Good: 空配列は共有の定数にする
const EMPTY_IDS: readonly string[] = [];
const docIds = useSelector((state: RootState) => state.docGroup?.docIds ?? EMPTY_IDS);

// Good: 派生配列は createSelector でメモ化する
import { createSelector } from '@reduxjs/toolkit';

const selectActiveDocs = createSelector(
  [(state: RootState) => state.docs.items],
  (items) => items.filter((doc) => doc.active),
);
```

**出典**:
- [Deriving Data with Selectors](https://redux.js.org/usage/deriving-data-selectors) (Redux公式)
- [Handling Empty Array Results](https://reselect.js.org/usage/handling-empty-array-results/) (Reselect公式、空配列の定数) ※2026-12-29 確認
- [shallowEqual の実装](https://github.com/reduxjs/react-redux/blob/master/src/utils/shallowEqual.ts) (React-Redux公式) ※2026-12-29 確認
- [useSelector で配列を返すとき shallowEqual では不十分なケースがある](https://tech.smarthr.jp/entry/2026/05/20/190738) (SmartHR Tech Blog) ※2026-05-21 fetch

**バージョン**: Redux Toolkit v2+（Reselect v5 同梱）, React-Redux v8+
**確信度**: 高
**最終更新**: 2026-12-29

---
