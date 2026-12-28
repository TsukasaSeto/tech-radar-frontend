# React Hooks のベストプラクティス

## ルール

### 1. useEffect でデータ取得しない（Reactの公式立場）

データ取得は Server Components、ライブラリ（TanStack Query、SWR）、
またはフレームワークの仕組み（Next.js の Server Components / Server Actions）に委ねる。
useEffect でのfetchはレース条件、メモリリーク、ウォーターフォールを招く。
エージェントにコードを書かせるプロジェクトでは、`useEffect` の直接 import を `no-restricted-imports` で禁止し、用途を絞った共通フックのファイルだけで許可する運用も報告されている。

**根拠**:
- React公式はデータ取得をフレームワークやライブラリに任せるよう勧めており、Effect で取得する場合はレース条件を避ける cleanup が必要だと説明している
- レース条件の発生（古いリクエストの結果が新しい状態を上書き）
- StrictModeで二重実行される副作用への対処が複雑化
- microCMS の事例では、入力のたびに `useEffect` でプレビューを再取得する自前実装が「古い結果のまま保存できる」「同じ条件で二重リクエスト」「エラー時に無反応」を起こし、`useSuspenseQuery` + `useDeferredValue` へ移して解消したと報告されている。同記事は、プロンプトやルールファイルの自然言語の禁止は守られるとは限らないため、`useEffect` の import 自体を Lint で禁止し、エラーメッセージに代替フック名を書いてエージェントを誘導したとしている
- やむを得ず自前で取得と再試行を書く場合、古いリクエストの判定は成功時だけでなく `catch` と `finally` にも入れる。`finally` は `return` の後でも実行されるため、`setLoading(false)` を無条件に書くと、古いリクエストの完了が再試行中のスピナーを消す。cleanup のたびに `ignore` を立てる公式の書き方で足りるが、同じ Effect の中から何度も再試行する作りでは、呼び出しごとに番号を振って最新かどうかを判定する。テストは両方の完了後ではなく、新しいリクエストが未完了のうちに古い方だけを終わらせて `loading` を確認する

**コード例**:
```tsx
// Bad: useEffectでのfetch
function Profile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null);
  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(setUser);
  }, [userId]);
  return user ? <div>{user.name}</div> : null;
}

// Good: ライブラリに委ねる
function Profile({ userId }: { userId: string }) {
  const { data: user } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId),
  });
  return user ? <div>{user.name}</div> : null;
}

// Better (Next.js): Server Componentでデータ取得
async function Profile({ userId }: { userId: string }) {
  const user = await fetchUser(userId);
  return <div>{user.name}</div>;
}
```

```tsx
// 自前で再試行を書く場合: 共有する表示を更新できるのは最新のリクエストだけ
function useRevision(fetchRevision: () => Promise<string>) {
  const latest = useRef(0);
  const [state, setState] = useState({ revision: '', error: false, loading: false });

  // アンマウント後に届いた応答も無効にする
  useEffect(() => () => { latest.current++; }, []);

  async function load() {
    const id = ++latest.current;
    setState((s) => ({ ...s, error: false, loading: true }));
    try {
      const revision = await fetchRevision();
      if (id === latest.current) setState((s) => ({ ...s, revision }));
    } catch {
      if (id === latest.current) setState((s) => ({ ...s, error: true }));
    } finally {
      // Bad: ここを無条件にすると、古いリクエストが再試行中のスピナーを消す
      if (id === latest.current) setState((s) => ({ ...s, loading: false }));
    }
  }
  return { ...state, load };
}
```

**出典**:
- [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect) (React公式 / 2024)
- [人類とAIにuseEffectは早すぎたのでLintで禁止した](https://zenn.dev/microcms/articles/b46c5028f73452) (Zenn microCMS、useEffect 取得の不具合と `useSuspenseQuery` への移行、`no-restricted-imports` による import 禁止) ※2026-12-10 fetch
  > "そこで、データ取得をuseSuspenseQueryへ移行し、useEffectを削除しました。"
  > (セクション "データ取得")
- [useEffect – React](https://react.dev/reference/react/useEffect) (React 公式、`ignore` フラグによるレース条件の回避) ※2026-12-22に実際にfetch成功
  > "network responses may arrive in a different order than you sent them."
- [React で再試行した直後にスピナーが消える理由 ── X-Agent の画面設計から](https://zenn.dev/lessthanno/articles/3077a9ebb487f6) (Zenn Zihao Xiao、`catch` / `finally` の判定漏れを完了順の入れ替えで再現するテスト) ※2026-12-22に実際にfetch成功
  > "両方の Promise が終わってから画面を検査するだけでは、このバグは見つかりません。"
  > (セクション "待ち時間を決めずに、完了順だけを入れ替える")

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-22

---

### 2. 派生状態は state ではなく計算で表現する

他のstateやpropsから導出できる値は、`useState` + `useEffect` で同期するのではなく、
レンダリング時に計算する。

**根拠**:
- 二重ソース・オブ・トゥルースの回避
- 不要な再レンダリングの削減
- バグの温床（同期漏れ）を排除
- 計算が軽い場合は `useMemo` を「とりあえず」付けない。React が依存配列を比較するコスト自体が、値を再計算するコストを上回ることがあるため、計測してから初めて `useMemo` を検討する

**コード例**:
```tsx
// Bad
function TodoList({ todos, filter }: Props) {
  const [visible, setVisible] = useState<Todo[]>([]);
  useEffect(() => {
    setVisible(todos.filter(t => t.status === filter));
  }, [todos, filter]);
  return <List items={visible} />;
}

// Good
function TodoList({ todos, filter }: Props) {
  const visible = todos.filter(t => t.status === filter);
  return <List items={visible} />;
}

// 計算が重い場合のみ useMemo
function TodoList({ todos, filter }: Props) {
  const visible = useMemo(
    () => expensiveFilter(todos, filter),
    [todos, filter]
  );
  return <List items={visible} />;
}
```

**出典**:
- [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect) (React公式 / 2024)
- [Reactのパフォーマンス改善で迷わないために。現場で学んだ「とりあえずuseMemo」が危険な理由](https://qiita.com/NekoByte/items/8f98eb37e0d44e121984) (Qiita、軽い計算への安易な `useMemo` 付与が逆効果になりうる理由の補強) ※2026-07-27 fetch

> "むしろ、Reactが「このオブジェクトは変わっていないか？」を判定するためのコストの方が、オブジェクトを新しく作るコストよりも高くなってしまうことすらあるのです。"
> ([Reactのパフォーマンス改善で迷わないために。現場で学んだ「とりあえずuseMemo」が危険な理由](https://qiita.com/NekoByte/items/8f98eb37e0d44e121984), Qiita, セクション "「とりあえずメモ化」がコードを複雑にする理由") ※2026-07-27に実際にfetch成功

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-07-27

---

### 3. `useEffect` の依存配列は正確に記述する

ESLint の `exhaustive-deps` ルールに従い、`useEffect` 内で使用する全ての値を
依存配列に含める。依存配列を意図的に省略してエフェクトを無効化しない。

**根拠**:
- 依存配列が不正確だと古い値を参照する（Stale Closure）
- 意図的な省略はバグの原因になる
- `useEffectEvent`（React 19.2+）でエフェクトのイベントハンドラー部分を分離できる（#6）

**コード例**:
```tsx
// Bad: 依存配列に count が抜けている
useEffect(() => {
  document.title = `Count: ${count}`;
}, []); // count が変わっても更新されない

// Good: 依存配列に全て含める
useEffect(() => {
  document.title = `Count: ${count}`;
}, [count]);

// Bad: 無限ループ（毎回新しいオブジェクトが deps に入る）
useEffect(() => {
  fetchUser(options);
}, [{ userId, token }]); // 毎回新しいオブジェクト

// Good: プリミティブ値を依存配列に
useEffect(() => {
  fetchUser({ userId, token });
}, [userId, token]);
```

**Stale Closure 検出パターン**:

「依存配列を省略すれば古い値を参照する」のはバグ。意図的に「最新の値を読みたいが、それで再実行はしたくない」という要件は、以下のパターンで分離する。

```tsx
// 問題: 1秒ごとに count を console.log したいが、interval は1回だけ張りたい
// Bad: count を deps に入れると interval が毎回張り直されて重い
useEffect(() => {
  const id = setInterval(() => {
    console.log(count); // ← deps に count が必要だが、interval は再設定したくない
  }, 1000);
  return () => clearInterval(id);
}, [count]);

// Bad: deps を空にすると stale closure（count が常に初期値）
useEffect(() => {
  const id = setInterval(() => {
    console.log(count); // 常に初期値の 0 が出る
  }, 1000);
  return () => clearInterval(id);
}, []);

// Good (React 19.1 以前): useRef で最新値を保持し、更新は Effect の中で行う
import { useEffect, useLayoutEffect, useRef } from 'react';

function useLatest<T>(value: T) {
  const ref = useRef(value);
  useLayoutEffect(() => {
    ref.current = value;     // レンダー中に ref.current を読み書きしない（初期化を除く。公式の useRef の注意事項）
  });
  return ref;
}

function Example({ count }: { count: number }) {
  const latestCount = useLatest(count);
  useEffect(() => {
    const id = setInterval(() => {
      console.log(latestCount.current); // 常に最新値
    }, 1000);
    return () => clearInterval(id);
  }, []); // interval は1回だけ張る
}

// Good (React 19.2+): useEffectEvent で「非反応的なロジック」を分離する（書き方は #6）
```

**Object / Array deps の対処**:

```tsx
// Bad: オブジェクトリテラルを deps に入れる（参照が毎回変わる）
useEffect(() => {
  fetcher.get('/users', { filter });
}, [{ filter }]); // 毎回新規オブジェクト → 無限ループ

// Bad: 親から渡された配列・オブジェクトを deps に（親の再レンダリングで参照変化）
function List({ items }: { items: Item[] }) {
  useEffect(() => {
    saveItems(items);
  }, [items]); // items の中身が同じでも参照が変われば再実行
}

// Good: プリミティブに展開する
useEffect(() => {
  fetcher.get('/users', { filter });
}, [filter]);

// Good: そもそも Effect ではなくイベントハンドラーで実行する（推奨）
// 「items が変わったら保存」ではなく「ユーザー操作時に保存」が本来のセマンティクス
function List({ items }: { items: Item[] }) {
  return <button onClick={() => saveItems(items)}>保存</button>;
}

// どうしても「内容の変化」に反応させたい場合は、ID だけでなく内容全体を比較する（use-deep-compare-effect など）。
// ID を連結したキーだけを deps にすると、同じ ID のまま内容が変わったときに保存されない
```

**React Compiler 移行への影響**:

- React Compiler 1.0（2025年10月 stable。導入方法は [`rendering.md`](./rendering.md) #7）は自動的に memoization を行うため、`useMemo` / `useCallback` の手動使用が大幅に減る
- ただし **`useEffect` の依存配列は引き続き正確に記述する必要がある**。Compiler は副作用の依存関係を推論しない
- 移行前後で `exhaustive-deps` ルールを違反していたコードは、Compiler 後に動作差分が出る可能性がある（参照同一性が変わるため）。移行前に lint エラーをゼロにしておく

**チェックリスト（Code Review）**:
- [ ] `// eslint-disable-next-line react-hooks/exhaustive-deps` がない（あれば理由をコメント必須）
- [ ] deps にオブジェクト・配列リテラルが直接入っていない
- [ ] 「最新値を読みたいが再実行はしたくない」要件は `useEffectEvent` または `useRef` で分離
- [ ] Effect 内で setState する場合、無限ループにならないか確認
- [ ] そもそも `useEffect` が必要か（[Rule 5: イベントハンドラーに置く](#5-ユーザー操作に起因する処理は-useeffect-ではなくイベントハンドラーに置く) と [Rule 1: useEffect でデータ取得しない](#1-useeffect-でデータ取得しないreactの公式立場) を再確認）

**出典**:
- [React Docs: Specifying Reactive Dependencies](https://react.dev/learn/lifecycle-of-reactive-effects#react-verifies-that-you-specified-every-reactive-value-as-a-dependency) (React公式)
- [React Docs: Separating Events from Effects](https://react.dev/learn/separating-events-from-effects) (React公式)
- [React Docs: useEffectEvent](https://react.dev/reference/react/useEffectEvent) (React公式) ※2026-10-25 確認
- [React Docs: useRef — Caveats](https://react.dev/reference/react/useRef) (React公式、初期化以外でレンダー中に `ref.current` を読み書きしない) ※2026-10-25 確認

**バージョン**: React 18+ / `useEffectEvent` は React 19.2+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 4. カスタムフックは `use` プレフィックスを必ず付ける

カスタムフックの命名は必ず `use` で始める。
React はこの命名規則を元に、フックのルール（コンポーネント外での呼び出し禁止など）を強制する。

**根拠**:
- ESLint の `react-hooks/rules-of-hooks` ルールが `use` プレフィックスで判定する
- 呼び出し側がフックであることを視覚的に識別できる
- React DevTools がカスタムフックを適切に表示する

**コード例**:
```tsx
// Bad: フックのルールが適用されない
function fetchUserData(userId: string) {
  const [data, setData] = useState(null);
  // ...
}

// Good: use プレフィックスで命名
function useUserData(userId: string) {
  const { data } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId),
  });
  return data;
}
```

**出典**:
- [React Docs: Custom Hooks - Hook names always start with use](https://react.dev/learn/reusing-logic-with-custom-hooks#hook-names-always-start-with-use) (React公式)

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-05-05

---

### 5. ユーザー操作に起因する処理は `useEffect` ではなくイベントハンドラーに置く

「ユーザーがボタンをクリックした」「フォームを送信した」など、特定のインタラクションに
応じた副作用（APIコール・通知表示など）は `useEffect` ではなくイベントハンドラーに記述する。
`useEffect` は「コンポーネントが表示されたことに同期する処理」に限定する。

**根拠**:
- イベントハンドラー内ではなぜ処理が発生したかが明確（ユーザー操作）
- `useEffect` に置くと誰が副作用を引き起こしたか不明になりデバッグが困難
- `useEffect` のチェーンは不要な中間レンダリングを生み、パフォーマンスを悪化させる

**コード例**:
```tsx
// Bad: ユーザー操作を useEffect で処理
function Form() {
  const [submitted, setSubmitted] = useState(false);
  useEffect(() => {
    if (submitted) {
      postForm(data);       // なぜ実行されたか不明
      showNotification();   // 条件を追うのが困難
    }
  }, [submitted]);

  return <button onClick={() => setSubmitted(true)}>送信</button>;
}

// Good: イベントハンドラーで直接処理
function Form() {
  const handleSubmit = async () => {
    await postForm(data);   // クリックが原因であることが明確
    showNotification();
  };
  return <button onClick={handleSubmit}>送信</button>;
}
```

**出典**:
- [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect) (React公式 / 2024)

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-05-06

---

### 6. `useEffectEvent` でエフェクトの「非反応的なロジック」を分離する（React 19.2+）

エフェクト内で「再実行のトリガーにしたくない値」を参照する場合、
`useEffectEvent` でその部分を切り出す。依存配列を意図的に省略する代わりに使うことで、
Stale Closure を回避しつつ再実行条件を正確に制御できる。

**根拠**:
- `eslint-plugin-react-hooks` の `exhaustive-deps` に準拠しながら意図を明確化できる
- テーマ・設定値など「最新値を読むが変更で再実行したくない」ケースに対応
- `useEffectEvent` はエフェクト内からのみ呼び出し可能で、他のHookへの引き渡しは禁止

**コード例**:
```tsx
import { useEffect, useEffectEvent } from 'react';

function ChatRoom({ roomId, theme }: { roomId: string; theme: string }) {
  // theme が変わっても接続を張り直したくない
  const onConnected = useEffectEvent(() => {
    showNotification(`${roomId} に接続しました`, theme); // 最新の theme を参照
  });

  useEffect(() => {
    const connection = createConnection(roomId);
    connection.on('connected', onConnected); // EffectEvent は deps に不要
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]); // roomId のみが再実行トリガー
}

// Bad: theme も deps に入れると theme 変更で再接続が走る
useEffect(() => {
  const connection = createConnection(roomId);
  connection.on('connected', () => showNotification(roomId, theme));
  connection.connect();
  return () => connection.disconnect();
}, [roomId, theme]); // theme 変更で不要な再接続
```

**出典**:
- [Separating Events from Effects](https://react.dev/learn/separating-events-from-effects) (React公式 / 2024)
- [React 19.2](https://react.dev/blog/2025/10/01/react-19-2) (React公式ブログ、19.2 の新機能として `useEffectEvent` を追加) ※2026-10-25 確認

**バージョン**: React 19.2+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 7. `key` プロパティでコンポーネントの state を完全リセットする

props の変化に応じてコンポーネントの state 全体をリセットしたい場合、
`useEffect` + `setState` の組み合わせではなく `key` プロパティを使う。
`key` が変わると React はコンポーネントをアンマウント→マウントし直し、state が完全にクリアされる。

**根拠**:
- `useEffect` でのリセットは「古い state でレンダリングされた後にリセットされる」という二重レンダリングを引き起こす
- `key` を使えばレンダリング1回で正しい初期 state から開始できる
- React公式が "resetting all state with a key" として明示推奨している（You Might Not Need an Effect より）
- `key` は DOM 要素を使い回させたくないときにも使う。複数ステップのフォームで、同じ位置の「次へ」（`type="button"`）を「公開」（`type="submit"`）に切り替えると、React は同じ `<button>` の `type` だけを書き換える。書き換えがクリックの既定動作より先に終わるため、「次へ」を押しただけで送信されたと報告されている。別々の `key` を付ければ別の要素になる（Chromium 159 でも、クリック中に `type` を書き換えると送信され、別の要素に差し替えると送信されなかった）

**コード例**:
```tsx
// Bad: useEffect で state をリセット（二重レンダリングが起きる）
function ProfileEditor({ userId }: { userId: string }) {
  const [name, setName] = useState('');
  useEffect(() => {
    setName(''); // userId が変わるたびにリセット（古い値で1回レンダリングされる）
  }, [userId]);
  return <input value={name} onChange={e => setName(e.target.value)} />;
}

// Good: key で完全リセット（マウント時に初期 state から始まる）
function ProfileEditorPage({ userId }: { userId: string }) {
  return <ProfileEditor key={userId} />;
}

function ProfileEditor() {
  const [name, setName] = useState(''); // userId が変わると完全に初期化される
  return <input value={name} onChange={e => setName(e.target.value)} />;
}

// 実用例: 「次へ」と「公開」を別の DOM 要素にする（key が無いと同じ button が submit に変わる）
function StepButtons({ isLastStep, onNext }: { isLastStep: boolean; onNext: () => void }) {
  return isLastStep
    ? <button key="publish" type="submit">公開</button>
    : <button key="next" type="button" onClick={onNext}>次へ</button>;
}

// 実用例: タブ切り替えでフォームをリセット
function TabPanel({ activeTab }: { activeTab: string }) {
  return <TabContent key={activeTab} tab={activeTab} />;
}
```

**出典**:
- [You Might Not Need an Effect: Resetting all state when a prop changes](https://raw.githubusercontent.com/reactjs/react.dev/main/src/content/learn/you-might-not-need-an-effect.md) (reactjs/react.dev / mainブランチ) ※2026-05-06に実際にfetch成功
- [Preserving and Resetting State](https://github.com/reactjs/react.dev/blob/main/src/content/learn/preserving-and-resetting-state.md) (React 公式、同じ位置の要素の扱いと `key`) ※2026-12-28 fetch
  > "You can use keys to make React distinguish between any components."
  > (セクション "Option 2: Resetting state with a key")
- [Five bugs we hit making React 19 forms remember what you typed](https://dev.to/propertyfiesta/five-bugs-we-hit-making-react-19-forms-remember-what-you-typed-3jpo) (dev.to Nishant、同じ位置のボタンの `type` 切り替えで意図せず送信された事例) ※2026-12-28 fetch
  > "React saw a button in the same place in both renders, so it kept the same DOM node and changed its type to submit."
  > (セクション "2. "Continue" pressed "Publish"")

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-28

---

#### 追加根拠 (2026-05-06) — ルール1「useEffect でデータ取得しない」

新たに以下の記事/ドキュメントで同じプラクティスが推奨された:
- [Synchronizing with Effects](https://raw.githubusercontent.com/reactjs/react.dev/main/src/content/learn/synchronizing-with-effects.md) (reactjs/react.dev / mainブランチ) ※2026-05-06に実際にfetch成功

同ドキュメントは「Effects are an escape hatch from the React paradigm」と明記し、Effects は React の外部システム（ブラウザ API、サードパーティウィジェット、ネットワーク接続）との同期にのみ使うべきと定義している。特にデータフェッチは「Effects alone create architectural problems: waterfalls, missing caches, and complex cleanup requirements」として問題視されており、フレームワーク（Next.js Server Components）・SWR・TanStack Query などの専用ツールへの委譲を強く推奨している。

**確信度**: 既存（高）→ 高（公式文書で実証済み）

---

#### 追加根拠 (2026-05-06) — ルール5「ユーザー操作はイベントハンドラーに置く」

新たに以下の記事/ドキュメントで同じプラクティスが推奨された:
- [You Might Not Need an Effect](https://raw.githubusercontent.com/reactjs/react.dev/main/src/content/learn/you-might-not-need-an-effect.md) (reactjs/react.dev / mainブランチ) ※2026-05-06に実際にfetch成功

公式ドキュメントは「Effects are caused by rendering itself, not by a particular event」と明確に定義し、ユーザーのボタンクリック・フォーム送信などのインタラクションに伴う副作用（通知表示・APIコール）は必ずイベントハンドラーに置くべきと述べている。Effects チェーン（state 変化 → Effect → state 変化 → Effect...）は中間レンダリングが増え、デバッグが困難になるため避けるべきパターンとして明示されている。

**確信度**: 既存（高）→ 高（公式文書で実証済み）

---

### 8. `useEffect` は「独立した同期処理」1 つにつき 1 つ書く — 依存値が違う処理は分け、購読先が接続に依存する処理は 1 つにまとめる

同じタイミングで動かしたいという理由だけで、別の外部システムとの同期を既存の `useEffect` に足さない。削除しても他方が壊れない処理（チャット接続と休憩通知のタイマー、接続と訪問ログ）は別々の `useEffect` にする。逆に、WebSocket の生成とその `message` 購読のように、購読対象が接続そのものに依存する処理は 1 つの `useEffect` にまとめ、`useRef` で別のエフェクトへ参照を受け渡さない。依存配列が同じかどうかではなく、「1 つの同期処理か」で境界を決める。

**根拠**:
- React 公式は各エフェクトを独立した同期処理として扱うよう求め、無関係なロジックを既存エフェクトに足すと、後で依存値を足して再同期したときに意図しない処理（例: 同じ部屋への訪問ログの再送）まで再実行されると説明している
- 同じ公式ページは、まとまったロジックを複数のエフェクトに分けると「見た目は整うが保守が難しくなる」とし、判断基準をコードの見た目ではなく処理が同じか別かに置いている
- Zenn の記事は、接続とタイマーを 1 つのエフェクトにまとめると通知間隔の変更だけで再接続が起き、逆に WebSocket 生成と購読を分けると `socketUrl` 変更時に新しいソケットへハンドラが登録されない、という両方向の不具合を示している

**コード例**:
```tsx
'use client';
import { useEffect } from 'react';

// Good: 依存値が異なる独立した同期処理は分ける
function ChatRoom({ roomId, intervalMs }: { roomId: string; intervalMs: number }) {
  useEffect(() => {
    const connection = createConnection(roomId);
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]); // roomId が変わったときだけ再接続

  useEffect(() => {
    const id = setInterval(() => showToast('そろそろ休憩しましょう'), intervalMs);
    return () => clearInterval(id);
  }, [intervalMs]); // 間隔を変えても接続は維持される
  // ...
}

// Good: 購読対象が接続に依存するなら 1 つの同期処理としてまとめる
function Notifications({ socketUrl }: { socketUrl: string }) {
  useEffect(() => {
    const socket = new WebSocket(socketUrl);
    const handleMessage = (event: MessageEvent) => {
      if (typeof event.data === 'string') showToast(event.data);
    };
    socket.addEventListener('message', handleMessage);
    return () => {
      socket.removeEventListener('message', handleMessage);
      socket.close();
    };
  }, [socketUrl]);
  return null;
}

// Bad: 独立した処理を 1 つにまとめる（intervalMs の変更だけで再接続が起きる）
// useEffect(() => { connect(roomId); const id = setInterval(...); return () => { ... }; }, [roomId, intervalMs]);

// Bad: 生成と購読を分け、useRef で受け渡す（socketUrl が変わっても購読側は再実行されない）
// useEffect(() => { socketRef.current = new WebSocket(socketUrl); ... }, [socketUrl]);
// useEffect(() => { socketRef.current?.addEventListener('message', ...); ... }, []);
```

**アンチパターン**:
- 「同じ `roomId` に依存しているから」という理由だけで、互いに独立した外部システムとの同期を 1 つのエフェクトにまとめる
- エフェクト間でインスタンスを受け渡すために `useRef` を使う（受け取る側が再同期のタイミングを失う）

**出典引用**:
> "Each Effect in your code should represent a separate and independent synchronization process."
> ([Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects), セクション "Each Effect represents a separate synchronization process") ※2026-12-15に実際にfetch成功

> "あくまで、一つの独立した同期処理として捉えることができるかどうか に着目して useEffect の分割境界を考えることが重要です。"
> ([useEffect は経験則に頼らず「外部システムとのやり取りのパターン」に応じて使おう](https://zenn.dev/calloc134/articles/react-side-effect-patterns), セクション "useEffect の分割境界を判断するための指標") ※2026-12-15に実際にfetch成功

**出典**:
- [Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects) (React 公式、エフェクトごとに独立した同期処理を表す・まとまったロジックを分けない) ※2026-12-15 fetch
  > "if you split up a cohesive piece of logic into separate Effects, the code may look “cleaner” but will be more difficult to maintain."
- [useEffect は経験則に頼らず「外部システムとのやり取りのパターン」に応じて使おう](https://zenn.dev/calloc134/articles/react-side-effect-patterns) (Zenn calloc134、接続とタイマー / WebSocket と購読の分割・統合の具体例) ※2026-12-15 fetch

**バージョン**: React 16.8+（Hooks）
**確信度**: 高
**最終更新**: 2026-12-15

---
