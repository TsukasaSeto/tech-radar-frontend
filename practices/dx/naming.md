# 命名規約のベストプラクティス

React と TypeScript のコードで、名前だけで役割が分かるようにする規則を扱う。既存のプロジェクトでは、そこでの規則に合わせることを優先する。

## ルール

### 1. コンポーネントは PascalCase にし、ファイル名と Props の型名もそろえる

コンポーネント名は大文字で始める。ファイル名は、コンポーネント名と対応が分かる形で、プロジェクト全体でそろえる。外から使う Props の型は `<コンポーネント名>Props` にする。

**根拠**:
- 小文字で始まる JSX は、HTML の要素として扱われる。`<userAvatar />` は、自作のコンポーネントとして呼ばれない
- `index.tsx` ばかりだと、エディターのタブや検索結果で区別できない。入口をまとめる `index.ts` と、実装のファイルを分ける
- ファイル名は `UserAvatar.tsx` でも `user-avatar.tsx` でもよい。混在させない。大文字と小文字だけが違う名前は、OS によって同じファイルとみなされる
- そのファイルの中でしか使わない Props は、`Props` でも困らない。export するときに名前を付ける

**コード例**:
```tsx
// Good: UserAvatar.tsx
export type UserAvatarProps = {
  name: string;
  imageUrl: string;
};

export function UserAvatar({ name, imageUrl }: UserAvatarProps) {
  return <img src={imageUrl} alt={name} width={40} height={40} />;
}
```

```tsx
// Bad: HTML の要素とみなされ、画像は表示されない
function userAvatar() {
  return <img src="/avatar.png" alt="" />;
}

export const profile = <userAvatar />;
```

**出典**:
- [Your First Component](https://react.dev/learn/your-first-component) (React、大文字で始める理由) ※2026-12-31 確認
- [TypeScript: JSX](https://www.typescriptlang.org/docs/handbook/jsx.html) (TypeScript、要素の見分け方) ※2026-12-31 確認

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 2. Hook は `use` で始め、何を扱うかが分かる名前にする

React の Hook を呼ぶ関数は `useOnlineStatus` のように名付ける。中で Hook を呼ばない関数には `use` を付けない。

**根拠**:
- lint は、`use` の後に大文字か数字が続く名前を Hook とみなし、条件分岐の中での呼び出しなどを検査する。名前が違うと、検査から漏れる
- Hook でない関数に `use` を付けると、条件の中で呼べないように見え、不要な制約が付く
- `useData` や `useUser` では、どのデータか、誰のことかが分からない。`useCurrentUser` や `useOrderHistory` のように範囲を書く
- 複数の値を返すときは、名前の付いたオブジェクトにする。値と更新関数の 2 つだけなら、`useState` と同じ配列でもよい

**コード例**:
```tsx
// Good
import { useState } from 'react';

export function useDisclosure(initiallyOpen = false) {
  const [isOpen, setIsOpen] = useState(initiallyOpen);
  return {
    isOpen,
    open: () => setIsOpen(true),
    close: () => setIsOpen(false),
  };
}
```

```ts
// Bad: Hook を呼ばないのに use を付け、条件の中で使えないように見える
export function useSortedNames(names: string[]) {
  return names.toSorted();
}
```

**出典**:
- [Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks) (React、名前の付け方) ※2026-12-31 確認
- [rules-of-hooks](https://react.dev/reference/eslint-plugin-react-hooks/lints/rules-of-hooks) (React、lint の対象) ※2026-12-31 確認

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 3. 真偽値は `is`・`has`・`can`・`should` で始め、肯定形にする

真偽値の名前は、「はい」か「いいえ」で答えられる形にする。HTML と同じ意味の props だけは、HTML の名前をそのまま使う。

**根拠**:
- `loading` や `comments` だけでは、真偽値か、値そのものか、処理なのか分からない
- `isNotReady` のような否定形は、`!isNotReady` で二重否定になる
- `disabled`・`required`・`checked`・`readOnly` は、HTML（JSX）の属性名に合わせる。`isDisabled` に変えると、渡し忘れや変換が増える
- 状態が 3 つ以上あるなら、真偽値を増やさず 1 つの値にする。`isLoading` と `hasError` が同時に真になる組み合わせを作らない（[`typescript/type-design.md`](../typescript/type-design.md) #2）
- `is...` という名前の型ガード（`value is T`）は、名前も型も実装の正しさを保証しない。判定に使う項目で型が決まるようにする（[`typescript/inference.md`](../typescript/inference.md) #3）

**コード例**:
```tsx
// Good
type CommentFormProps = {
  canPost: boolean;
  hasDraft: boolean;
  isAnonymous: boolean;
  disabled?: boolean; // HTML と同じ意味なので、そのまま使う
};
```

```tsx
// Bad: 値なのか状態なのか分からず、否定形は読み違えやすい
type CommentFormProps = {
  post: boolean;
  draft: boolean;
  isNotAnonymous: boolean;
};
```

**出典**:
- [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html#naming) (Google、説明的な名前) ※2026-12-31 確認
- [Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure) (React、矛盾する状態を避ける) ※2026-12-31 確認
- [input](https://react.dev/reference/react-dom/components/input) (React、props の名前) ※2026-12-31 確認

**バージョン**: ツールに依存しない
**確信度**: 中
**最終更新**: 2026-12-31

---

### 4. イベントの props は `on`、受け取って処理する関数は `handle` で始める

部品が外へ知らせる props は `onSelect` のように、部品の中で処理する関数は `handleSelect` のように名付ける。自作の部品では、操作の方法ではなく、起きたことを名前にする。

**根拠**:
- `on` は「知らせる側の約束」、`handle` は「受け取った側の処理」を表す。どちらの話か、名前で分かる
- `onClick` より `onDelete` のほうが、キーボードや確認画面を通した場合にも名前が合う
- 受け取った関数をそのまま渡すだけなら、`onClick={onDelete}` でよい。名前のためだけの関数は作らない
- 型も部品の言葉で決める。必要のない DOM のイベントを外に出すと、中の要素を変えにくくなる

**コード例**:
```tsx
// Good: 外には「削除された項目」だけを知らせる
type TodoItemProps = {
  id: string;
  title: string;
  onDelete: (id: string) => void;
};

export function TodoItem({ id, title, onDelete }: TodoItemProps) {
  function handleDelete() {
    if (window.confirm(`「${title}」を削除しますか？`)) onDelete(id);
  }

  return (
    <li>
      {title}
      <button type="button" onClick={handleDelete}>
        削除
      </button>
    </li>
  );
}
```

```tsx
// Bad: props が処理の名前で、内部のイベントまで外に漏れている
import type { MouseEvent } from 'react';

type TodoItemProps = {
  handleButtonClick: (event: MouseEvent<HTMLButtonElement>) => void;
};
```

**出典**:
- [Responding to Events](https://react.dev/learn/responding-to-events#naming-event-handler-props) (React、props とハンドラーの名前) ※2026-12-31 確認

**バージョン**: React 18+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 5. 型は PascalCase、値は camelCase にし、全部大文字の定数は使う範囲を決める

型と値は、名前の形で区別する。`MAX_ITEMS` のような全部大文字の名前は、コードに直接書いた、変わらない設定値にだけ使う。

**根拠**:
- `const` で宣言した値をすべて大文字にすると、設定値と計算した値の区別が付かない
- 型の `I` や `T` の接頭辞（`IUser`）は付けない。実装か型かは、エディターで分かる
- 型引数は、1 つで意味が明らかなら `T` でよい。複数あるなら `TKey`・`TValue` のように役割を書く
- 略語は `userId`・`HttpClient` のように 1 つの単語として扱うと、区切りが分かる
- 規則を lint で強制するなら、例外まで含めて試す。すべての形を許す設定では、何も検査していないのと同じになる
- 選択肢を enum にするか `as const` にするかは [`typescript/type-design.md`](../typescript/type-design.md) #5

**コード例**:
```ts
// Good
const MAX_ATTACHMENTS = 5;

type Attachment = { fileName: string; sizeInBytes: number };

export function canAttach(current: Attachment[], added: Attachment[]) {
  const totalCount = current.length + added.length;
  return totalCount <= MAX_ATTACHMENTS;
}
```

```ts
// Bad: 型と値の区別が付かず、計算した値まで定数に見える
type attachment = { fileName: string };
interface IAttachment { fileName: string }
const TOTAL_COUNT = attachments.length + 1;
```

**出典**:
- [Google TypeScript Style Guide: Naming](https://google.github.io/styleguide/tsguide.html#naming-style) (Google、型・値・定数・略語) ※2026-12-31 確認
- [naming-convention](https://typescript-eslint.io/rules/naming-convention/) (typescript-eslint) ※2026-12-31 確認

**バージョン**: TypeScript 5.0+
**確信度**: 高
**最終更新**: 2026-12-31

---
