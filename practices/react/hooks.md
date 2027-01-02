# React Hooks のベストプラクティス

## ルール

### 1. データ取得はフレームワークかキャッシュライブラリに任せ、`useEffect` で直接取得するのは最後の手段にする

Next.js なら Server Components、クライアントなら TanStack Query / SWR で取得する。どちらも使えない場合だけ `useEffect` で取得し、古いリクエストの結果を無効にする処理を必ず書く。

**根拠**:
- React 公式は、フレームワークの取得機構かクライアントキャッシュを優先し、どちらも合わない場合は Effect での直接取得を続けてよいとしている
- Effect での直接取得は、古い応答が新しい状態を上書きするレース条件、ウォーターフォール、キャッシュの欠如を自分で扱うことになる
- 古いリクエストの判定は `catch` と `finally` にも要る。`finally` は `return` の後でも実行されるので、`setLoading(false)` を無条件に書くと、古いリクエストの完了が再試行中のスピナーを消す
- テストは、新しいリクエストが未完了のうちに古い方だけを終わらせて `loading` を確認する

**コード例**:
```tsx
// Good: ライブラリに任せる
function Profile({ userId }: { userId: string }) {
  const { data: user } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId),
  });
  return user ? <div>{user.name}</div> : null;
}

// Bad: 古い応答を無効にしていない
useEffect(() => {
  fetchUser(userId).then(setUser);
}, [userId]);

// やむを得ず Effect で取得する場合
useEffect(() => {
  let ignore = false;
  setLoading(true);
  setError(null);
  fetchUser(userId)
    .then((user) => { if (!ignore) setUser(user); })
    .catch((error) => { if (!ignore) setError(error); })
    .finally(() => { if (!ignore) setLoading(false); });
  return () => { ignore = true; };
}, [userId]);
```

**出典**:
- [useEffect: Fetching data with Effects](https://react.dev/reference/react/useEffect#fetching-data-with-effects) (React公式) ※2026-12-29 確認
- [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect) (React公式)
- [React で再試行した直後にスピナーが消える理由](https://zenn.dev/lessthanno/articles/3077a9ebb487f6) (Zenn、`catch` / `finally` の判定漏れとテスト方法) ※2026-12-22 fetch

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. 派生状態は state ではなく計算で表現する

他の state や props から導出できる値は、`useState` + `useEffect` で同期せず、レンダー中に計算する。計算が重い場合のメモ化は [`performance/rendering.md`](../performance/rendering.md) #1 に従う。

**根拠**:
- 同じ情報を 2 か所に持つと、片方だけ更新されて不整合になる。取り消し機能のように元データを巻き戻す処理で表面化しやすい
- Effect での同期は、古い値で 1 回描画してから更新する余分なレンダーを生む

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
```

**出典**:
- [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect) (React公式)

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. `useEffect` の依存配列には、Effect が読むリアクティブな値をすべて書く

props、state、コンポーネント本体で宣言した変数や関数のうち、Effect が読むものはすべて依存配列に入れる。依存配列は「いつ実行したいか」の指定ではない。再実行を減らしたいときは、配列から抜くのではなくコードの構造を変える。

**根拠**:
- 必要な値を配列から抜くと、Effect は古い値を読み続ける（stale closure）
- レンダー中に作ったオブジェクトや関数は毎回参照が変わるため、依存に入れると必要以上に再実行される。その Effect が state を更新し、再レンダーで依存がまた変わると無限ループになる
- React Compiler を導入しても、依存配列は正確に書く必要がある

**再実行を減らす方法**:

| 状況 | 対処 |
|---|---|
| Effect でだけ使うオブジェクトや関数 | Effect の中で作り、依存をプリミティブ値にする |
| 最新値を読みたいが、変化しても再実行したくない | `useEffectEvent` に切り出す（#5）。React 19.1 以前は ref に最新値を入れる |
| 親から渡された配列やオブジェクトの参照が毎回変わる | 依存から外さず、渡す側で参照を安定させる |
| ユーザー操作への反応 | Effect をやめてイベントハンドラーに置く（#4） |

**コード例**:
```tsx
// Bad: count が抜けているので更新されない
useEffect(() => {
  document.title = `Count: ${count}`;
}, []);

// Bad: options はレンダーごとに新しい参照になり、毎回つなぎ直す
const options = { serverUrl, roomId };
useEffect(() => {
  const connection = createConnection(options);
  connection.connect();
  return () => connection.disconnect();
}, [options]);

// Good: Effect の中で作り、プリミティブ値に依存する
useEffect(() => {
  const connection = createConnection({ serverUrl, roomId });
  connection.connect();
  return () => connection.disconnect();
}, [serverUrl, roomId]);
```

**アンチパターン**:
- `eslint-disable-next-line react-hooks/exhaustive-deps` で警告を消す

**出典**:
- [useEffect](https://react.dev/reference/react/useEffect) (React公式、リアクティブな値の定義、不要なオブジェクト依存の除去、無限ループの条件) ※2026-12-29 確認
- [Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects#react-verifies-that-you-specified-every-reactive-value-as-a-dependency) (React公式)

**バージョン**: React 18+ / `useEffectEvent` は React 19.2+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. ユーザー操作に起因する処理は `useEffect` ではなくイベントハンドラーに置く

クリックや送信に応じた API 呼び出しや通知は、イベントハンドラーに書く。`useEffect` は、表示中の props や state に合わせて外部システムと同期する処理に限る。

**根拠**:
- Effect はレンダーの結果として動くため、どの操作が原因で実行されたかがコードから分からない
- state の変化から Effect、さらに state の変化へと続く連鎖は、余分なレンダーを生み、追跡しにくい

**コード例**:
```tsx
// Bad: 送信フラグを経由して Effect で送る
const [submitted, setSubmitted] = useState(false);
useEffect(() => {
  if (submitted) {
    postForm(data);
    showNotification();
  }
}, [submitted, data]);

// Good: イベントハンドラーで直接送る
const handleSubmit = async () => {
  await postForm(data);
  showNotification();
};
```

**出典**:
- [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect) (React公式)

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. Effect から発火するイベントのうち、再同期させたくない値の読み取りは `useEffectEvent` に切り出す

Effect の中で最新値を読みたいが、その値が変わっても再同期したくない部分を `useEffectEvent` に分ける。変化したら再同期すべき値まで隠す手段として使わない。

**根拠**:
- Effect Event は常に最新の props と state を読み、依存配列には入れない
- 呼び出せるのは Effect か別の Effect Event の中だけで、レンダー中に呼ぶことも、他のコンポーネントや Hook に渡すこともできない
- 依存を省くために使うとバグが隠れる、と公式が注意している
- 接続先のように Effect が同期している値は引数で渡す。最新値として読むと、古い接続の通知が遅れて届いたときに別の部屋の名前を表示しうる

**コード例**:
```tsx
import { useEffect, useEffectEvent } from 'react';

function ChatRoom({ roomId, theme }: { roomId: string; theme: string }) {
  const onConnected = useEffectEvent((connectedRoomId: string) => {
    showNotification(`${connectedRoomId} に接続しました`, theme); // theme は最新値を読む
  });

  useEffect(() => {
    const connection = createConnection(roomId);
    connection.on('connected', () => onConnected(roomId));
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]); // theme が変わっても再接続しない
}
```

**出典**:
- [useEffectEvent](https://react.dev/reference/react/useEffectEvent) (React公式、制約、依存を省く目的で使わないこと、接続通知の例) ※2026-12-29 確認

**バージョン**: React 19.2+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 6. `key` を変えてコンポーネントの state をまとめてリセットする

編集対象が切り替わったときに state をすべて初期化したい場合は、`useEffect` で `setState` せず `key` を変える。React は別のコンポーネントとして扱い、作り直す。

**根拠**:
- Effect でのリセットは、古い state で描画した後にもう一度更新する
- 同じ位置でも、別の種類のコンポーネントに替われば、`key` が無くても state は消える。`key` が要るのは、同じコンポーネントを使い回すとき
- `key` は、同じ位置にある DOM 要素を使い回させたくないときにも使える。複数ステップのフォームで「次へ」（`type="button"`）を「公開」（`type="submit"`）に切り替えると、React は同じ `<button>` の `type` だけを書き換えるため、「次へ」のクリックで送信された事例がある

**コード例**:
```tsx
// Bad: 古い name で描画した後にリセットされる
useEffect(() => {
  setName('');
}, [userId]);

// Good: userId が変わると ProfileEditor の state がすべて初期化される
<ProfileEditor key={userId} userId={userId} />

// Good: 役割の違うボタンを別の DOM 要素にする
isLastStep
  ? <button key="publish" type="submit">公開</button>
  : <button key="next" type="button" onClick={onNext}>次へ</button>
```

**出典**:
- [Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state) (React公式、同じ位置の要素の扱いと `key`) ※2027-01-02 確認
- [Five bugs we hit making React 19 forms remember what you typed](https://dev.to/propertyfiesta/five-bugs-we-hit-making-react-19-forms-remember-what-you-typed-3jpo) (dev.to、ボタンの `type` 切り替えで意図せず送信された事例) ※2026-12-28 fetch

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2027-01-02

---

### 7. `useEffect` は「独立した同期処理」1 つにつき 1 つ書く

片方を削除しても他方が壊れない処理は、別々の `useEffect` にする。WebSocket の生成とその `message` 購読のように、購読対象が接続そのものに依存する処理は 1 つにまとめる。依存配列が同じかどうかではなく、1 つの同期処理かどうかで決める。

**根拠**:
- 独立した処理を 1 つにまとめると、片方の依存値が変わっただけで、もう片方まで再同期する
- 接続と購読を分けて `useRef` で受け渡すと、接続先が変わっても購読側が再実行されず、新しい接続にハンドラーが登録されない

**コード例**:
```tsx
// Good: 独立した処理は分ける（通知間隔を変えても再接続しない）
useEffect(() => {
  const connection = createConnection(roomId);
  connection.connect();
  return () => connection.disconnect();
}, [roomId]);

useEffect(() => {
  const id = setInterval(() => showToast('そろそろ休憩しましょう'), intervalMs);
  return () => clearInterval(id);
}, [intervalMs]);

// Good: 接続に依存する購読は 1 つにまとめる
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
```

**出典**:
- [Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects) (React公式) ※2026-12-15 fetch
- [useEffect は経験則に頼らず「外部システムとのやり取りのパターン」に応じて使おう](https://zenn.dev/calloc134/articles/react-side-effect-patterns) (Zenn、分割と統合の具体例) ※2026-12-15 fetch

**バージョン**: React 16.8+（Hooks）
**確信度**: 高
**最終更新**: 2026-12-29

---
