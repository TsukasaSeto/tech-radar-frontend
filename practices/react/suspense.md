# Suspense のベストプラクティス

> Suspense と Error Boundary の組み合わせは [`architecture/error-handling.md`](../architecture/error-handling.md) #3、Server Component から渡した Promise を `use` で読む方法は [`nextjs/server-components.md`](../nextjs/server-components.md) #3 を参照。

## ルール

### 1. SSR できないコンポーネントは `use(browser())` で明示し、Suspense のフォールバックに落とす

`localStorage` などブラウザでしか描画できないコンポーネントは、`react-dom` の `browser()` の戻り値を `use()` に渡す。サーバーでは最も近い `<Suspense>` のフォールバックを HTML に残し、ブラウザでは通常どおり描画する。

**根拠**:
- `typeof window === 'undefined'` で throw する方法と違い、サーバーの `onError` と `hydrateRoot` の `onRecoverableError` が呼ばれず、エラー監視のノイズにならない。SSR から外れた件数は、サーバーレンダラーの `onBrowserBailout` で数える
- `use` は条件分岐の中でも呼べるので、「初期データがないときだけ SSR を止める」書き方もできる

**制約**:
- Client Component から呼ぶ
- `<Suspense>` の内側で呼ぶ。境界がないとサーバーレンダーが失敗する
- `browser()` は呼ぶだけでは何も起きない。必ず `use` に渡す
- `browser()` の引数は SSR を止める理由（文字列か、理由を返す関数）。Promise を渡してもデータ取得にはならない

**コード例**:
```tsx
'use client';
import { Suspense, use, useState } from 'react';
import { browser } from 'react-dom';

function SavedDraft() {
  use(browser('下書きは localStorage に保存している'));
  const [draft] = useState(() => localStorage.getItem('draft') ?? '');
  return <textarea defaultValue={draft} />;
}

export function DraftSection() {
  return (
    <Suspense fallback={<p>下書きを読み込み中...</p>}>
      <SavedDraft />
    </Suspense>
  );
}
```

**出典**:
- [browser](https://react.dev/reference/react-dom/browser) (React公式、制約と `onBrowserBailout`) ※2026-11-26 fetch
- [React 19.3](https://react.dev/blog/2026/09/09/react-19-3) (React公式ブログ) ※2026-10-25 確認

**バージョン**: React 19.3+
**確信度**: 高
**最終更新**: 2026-12-29

---
