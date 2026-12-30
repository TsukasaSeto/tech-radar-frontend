# ブラウザ API のベストプラクティス

## ルール

### 1. `IntersectionObserver` でスクロール連動処理を実装する

要素がビューポート（や指定した領域）に入った・出たことの検出（無限スクロールのトリガー、表示時のアニメーション、既読判定など）には、`scroll` イベントでの位置計算の代わりに `IntersectionObserver` を使う。
スクロール量そのものに連動する処理（パララックス・進捗バーなど）は対象外。画像の遅延読み込みは IO で自作せず、ネイティブの `loading="lazy"` を使う（`practices/web-standards/html.md` #12）。

**根拠**:
- `scroll` イベントはスクロールのたびに発火しメインスレッドを圧迫する
- `IntersectionObserver` はブラウザが最適なタイミングで非同期に呼び出す
- 無限スクロール・アニメーショントリガー・表示判定に適している
- `data-src` を IO で `src` に差し替える自前の遅延読み込みは、`width` / `height` を持たない `<img>` になりやすく CLS を起こし、JS が動くまで画像が読み込まれない。ネイティブの `loading="lazy"` なら不要

**コード例**:
```tsx
'use client';
import { useEffect, useRef } from 'react';

// 無限スクロールのトリガー（番兵要素が見えたら次のページを読み込む）
function InfiniteList({
  onLoadMore,
  children,
}: {
  onLoadMore: () => void;
  children: React.ReactNode;
}) {
  const sentinelRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const sentinel = sentinelRef.current;
    if (!sentinel) return;

    const observer = new IntersectionObserver(
      (entries) => {
        if (entries[0]?.isIntersecting) onLoadMore();
      },
      { rootMargin: '200px' },  // 200px 手前で読み込みを始める
    );
    observer.observe(sentinel);
    return () => observer.disconnect();
  }, [onLoadMore]);

  return (
    <>
      {children}
      <div ref={sentinelRef} />
    </>
  );
}

// Bad: 画像の遅延読み込みを IO で自作する（width / height なしで CLS、src prop の変更にも追従しない）
// <img ref={imgRef} data-src={src} alt={alt} />

// Good: 画像はネイティブの loading="lazy" に任せる
// <img src={src} alt={alt} width={800} height={600} loading="lazy" decoding="async" />
```

**出典**:
- [MDN: Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) (MDN Web Docs)

**バージョン**: Chrome 51+, Firefox 55+, Safari 12.1+
**確信度**: 高
**最終更新**: 2026-10-25

---

### 2. `ResizeObserver` でコンポーネントのサイズ変化を監視する

コンテナの幅変化に応じたレイアウト調整には `window.resize` イベントの代わりに
`ResizeObserver` を使う。

**根拠**:
- `window.resize` はウィンドウサイズ変化にしか反応しない（コンテナリサイズには非対応）
- `ResizeObserver` は要素単位でサイズ変化を監視できる
- Container Queries のポリフィルや動的なチャートリサイズに適している

**コード例**:
```tsx
'use client';
import { useEffect, useRef, useState } from 'react';

function useElementSize<T extends HTMLElement>() {
  const ref = useRef<T>(null);
  const [size, setSize] = useState({ width: 0, height: 0 });

  useEffect(() => {
    const observer = new ResizeObserver(entries => {
      const entry = entries[0];
      if (entry) {
        setSize({
          width: entry.contentRect.width,
          height: entry.contentRect.height,
        });
      }
    });

    if (ref.current) observer.observe(ref.current);
    return () => observer.disconnect();
  }, []);

  return { ref, ...size };
}

// チャートのコンテナサイズに応じてリサイズ
function ResponsiveChart({ data }: { data: DataPoint[] }) {
  const { ref, width, height } = useElementSize<HTMLDivElement>();

  return (
    <div ref={ref} className="w-full h-64">
      {width > 0 && (
        <Chart data={data} width={width} height={height} />
      )}
    </div>
  );
}
```

**出典**:
- [MDN: ResizeObserver API](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) (MDN Web Docs)

**バージョン**: Chrome 64+, Firefox 69+, Safari 13.1+
**確信度**: 高
**最終更新**: 2026-05-05

---

### 3. Web Storage は `localStorage` / `sessionStorage` を適切に使い分ける

クライアントサイドの永続化は `localStorage`（永続）と `sessionStorage`（タブスコープ）を
用途に応じて使い分け、機密情報は保存しない。

**根拠**:
- `localStorage` と `sessionStorage` はどちらもオリジン単位で隔離されている
- `sessionStorage` はタブを閉じると消えるため一時的なデータに適している
- アクセストークンなどの機密情報は Web Storage ではなく HttpOnly Cookie に保存すべき

**コード例**:
```tsx
// Good: ユーザー設定（永続的に保持する非機密データ）
'use client';
import { useSyncExternalStore } from 'react';

type Theme = 'light' | 'dark';
const THEME_KEY = 'user-theme';

function subscribe(callback: () => void) {
  // 他のタブでの変更は storage イベントで届く
  window.addEventListener('storage', callback);
  return () => window.removeEventListener('storage', callback);
}

function getSnapshot(): Theme {
  return localStorage.getItem(THEME_KEY) === 'dark' ? 'dark' : 'light';
}

// サーバーと hydration 直後は固定値を返し、初回描画をサーバーと一致させる（hydration mismatch を防ぐ）。
// useState(() => localStorage...) の初期化はサーバーとクライアントで値が変わるので使わない。
// 初回表示から保存済みのテーマで描画したい場合は、cookie に保存してサーバーで読む
function getServerSnapshot(): Theme {
  return 'light';
}

function useThemePreference() {
  const theme = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);

  const updateTheme = (newTheme: Theme) => {
    localStorage.setItem(THEME_KEY, newTheme);
    // storage イベントは書き込んだタブ自身には届かないので、自分で通知する
    window.dispatchEvent(new StorageEvent('storage', { key: THEME_KEY }));
  };

  return { theme, updateTheme };
}

// Good: フォームの下書き（タブを閉じたら捨てる）
function useDraftSave(key: string) {
  const save = (value: string) => sessionStorage.setItem(key, value);
  const load = () => sessionStorage.getItem(key) ?? '';
  const clear = () => sessionStorage.removeItem(key);
  return { save, load, clear };
}

// Bad: 機密情報を localStorage に保存
localStorage.setItem('authToken', token);  // XSS で盗まれる可能性がある

// Good: 機密情報は HttpOnly Cookie に保存（JS からアクセスできない）
// サーバーサイドで Set-Cookie: token=xxx; HttpOnly; Secure; SameSite=Strict
```

**出典**:
- [MDN: Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) (MDN Web Docs)
- [OWASP: HTML5 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html) (OWASP)
- [React: useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore) (React 公式、`getServerSnapshot` はサーバーと hydration で同じ値を返す必要があること) ※2026-10-25 確認

**バージョン**: すべてのモダンブラウザ
**確信度**: 高
**最終更新**: 2026-10-25

---

### 4. View Transitions API でページ・状態遷移にアニメーションを付ける

SPA でのルーティング遷移やUI状態の切り替えには `document.startViewTransition()` を使い、
宣言的なCSSアニメーションで滑らかな遷移を実装する。React 19.3+ で React が描画する UI は、`startViewTransition()` を自分で呼ばず `<ViewTransition>` と `startTransition` で動かす。
MPA のページ間遷移（Cross-Document）は `@view-transition { navigation: auto; }` を遷移元と遷移先の**両方**の CSS に書き、`prefers-reduced-motion` で囲む。Firefox 162 で対応したため、以前から opt-in していたサイトは Firefox でもコード変更なしでアニメーションするようになる。

**根拠**:
- ブラウザがスナップショットのキャプチャと合成を自動で行い、実装コストが低い
- CSS の `view-transition-name` で要素ごとにヒーローアニメーションが実現できる
- Same-Document は Chrome 111+、Safari 18+、Firefox 144+ でサポート済み（Baseline Newly available: 2025-10）。Cross-Document は Chrome 126+、Safari 18.2+、Firefox 162+（2026-12-08 リリースで `@view-transition`・`types` 記述子・`pageswap` / `pagereveal` に対応。MDN の Firefox 162 リリースノート）
- Cross-Document の遷移は、遷移元と遷移先の両方が `@view-transition` で opt-in したときだけ動く（MDN）。同一オリジンで、クロスオリジンのリダイレクトを含まない traverse / push / replace のナビゲーションが対象で、push / replace はページ内のユーザー操作で始まった場合に限る。Firefox 対応で既存の opt-in が新たに動き出すため、テンプレートごとの opt-in の有無、無条件の opt-in に `prefers-reduced-motion` の分岐が無いこと、遷移中に同じ `view-transition-name` が重複していないこと（重複すると遷移がスキップされる）を見直すよう 1 記事が勧めている
- `@view-transition` は、後から読み込む CSS ファイルではなく HTML の `<style>` か、描画を待たせる通常の `<link rel="stylesheet">` に書く。次のページを最初に描く時点で規則が適用されていないと動かない。クリティカル CSS だけを埋め込んで残りを遅延読み込みするサイトで、1 記事の計測ではキャッシュがある Chromium だけが動き、WebKit と Firefox は一度も動かなかった（Chrome だけで見ると気づけない）。遅れて届く CSS で動かないことは Chromium 159 でも確認した
- 画面は切り替わるのに画像だけつながらないときは、つなぐ相手の要素を読み終える前に描き始めている可能性がある。`<head>` に `<link rel="expect" href="#entry-hero" blocking="render">` を置くと、その要素を読み終えるまで描画を待つ。待つ間は何も表示されないので、`<head>` に近い要素だけを指定し、その要素があるページにだけ書く（要素が無いと HTML を読み終えるまで待つと同記事は述べている）
- 一覧の絞り込みなど画面の一部だけを動かすなら `element.startViewTransition()` を使う。遷移中に操作できなくなるのは対象の要素だけで、`document.startViewTransition()` はページ全体が操作できなくなる（MDN）。対応は Chrome 147+ のみで Firefox / Safari は未対応のため、分岐なしで呼ぶと例外になり、更新そのものが行われない
- 分岐を何か所も書くなら、Chrome チームの `view-transitions-mock` で API だけを補える（アニメーションは付かず、更新だけが行われる）。引数なしの `register()` は types 対応も条件にするため、types 未対応の Firefox 144〜146 などでは、動いていた `document.startViewTransition()` まで置き換えて動きが消える。types を使わないなら `register({ requireTypes: false })` にする（README）。1〜2 か所なら下の短い関数で足りる
- React の状態更新で DOM を変える場合は、コールバックの中で `flushSync` を使う。`startViewTransition` は新しい状態のスナップショットをコールバック完了直後に取るが、`setState` だけでは React がその時点までに DOM を更新する保証がない
- React 19.3+ で React が管理する DOM を動かすなら、`document.startViewTransition()` を自分で呼ばず `<ViewTransition>` + `startTransition` に寄せる。公式リファレンスは、React が内部で `startViewTransition` を呼ぶので自分では呼ばないこと、ページ上で別の View Transition が走っていると React がそれを中断することを明記し、既存の独自トリガーは組み込みの方法へ移行するよう勧めている。また Transition として扱われない更新（`startTransition` / `<Suspense>` の表示 / `useDeferredValue` 以外）ではアニメーションしない（React 公式ブログ）。下の `flushSync` の例は React 19.2 以前か、React の外で DOM を変える場合に限る

**コード例**:
```tsx
// Good（React 19.2 以前 / React 管理外の DOM 向け）: document.startViewTransition() を直接使う状態遷移の例
// React 19.3+ では下の「React での利用」の <ViewTransition> を使い、この形と混在させない
// （Next.js の experimental.viewTransition は React の <ViewTransition> を App Router の遷移と連携させる設定で、
//   ネイティブ API を直接呼ぶだけなら不要）
'use client';
import { useState } from 'react';
import { flushSync } from 'react-dom';

type Tab = { id: string; label: string; content: React.ReactNode };

function TabPanel({ tabs }: { tabs: Tab[] }) {
  const [active, setActive] = useState(0);

  const switchTab = (index: number) => {
    if (typeof document.startViewTransition !== 'function') {
      setActive(index);  // 非対応ブラウザは即時切り替え
      return;
    }
    document.startViewTransition(() => {
      // flushSync で、新しい状態のスナップショットを取る前に DOM へ反映させる
      flushSync(() => setActive(index));
    });
  };

  // ARIA の tab / tablist / tabpanel ロールを付けるなら、APG の Tabs パターン（矢印キー操作・
  // roving tabindex・aria-controls / aria-labelledby）をすべて実装する。この例ではロールを付けず、
  // 選択状態を aria-pressed で伝えるボタン群にしている
  return (
    <div>
      <div>
        {tabs.map((tab, i) => (
          <button
            key={tab.id}
            type="button"
            aria-pressed={active === i}
            onClick={() => switchTab(i)}
          >
            {tab.label}
          </button>
        ))}
      </div>
      {/* view-transition-name でヒーロー要素を指定 */}
      <div style={{ viewTransitionName: 'tab-content' }}>
        {tabs[active].content}
      </div>
    </div>
  );
}
```

```ts
// Good: 一部だけを切り替える。未対応ブラウザでも update() は必ず実行する
function updateWithTransition(element: Element, update: () => void) {
  if ('startViewTransition' in element) {
    element.startViewTransition(update);
    return;
  }
  update();
}

// Bad: Firefox / Safari では TypeError になり、絞り込み自体が行われない
// list.startViewTransition(() => applyFilter(kind));
```

```css
/* デフォルトのクロスフェードをカスタマイズ */
::view-transition-old(tab-content) {
  animation: 200ms ease-out both fade-out;
}
::view-transition-new(tab-content) {
  animation: 200ms ease-in both fade-in;
}

/* アクセシビリティ: モーション低減設定を尊重 */
@media (prefers-reduced-motion: reduce) {
  ::view-transition-old(*),
  ::view-transition-new(*) {
    animation: none;
  }
}

@keyframes fade-out { from { opacity: 1; } to { opacity: 0; } }
@keyframes fade-in  { from { opacity: 0; } to { opacity: 1; } }
```

```html
<!-- Good: ページ間遷移の規則は HTML に埋め込み、つなぐ画像を読み終えるまで描画を待つ -->
<head>
  <style>
    @media (prefers-reduced-motion: no-preference) {
      @view-transition { navigation: auto; }
    }
  </style>
  <link rel="expect" href="#entry-hero" blocking="render">
  <!-- Bad: この規則を、遅延読み込みする main.css の中にだけ書く -->
  <link rel="preload" as="style" href="/main.css" onload="this.rel='stylesheet'">
</head>
```

**React での利用（React 19.3+ で stable）**:
React は `<ViewTransition>` コンポーネントで `document.startViewTransition()` をラップし、`Suspense` の `fallback`（スケルトン画面）から実コンテンツへの切り替わりにもアニメーションを付けられる。React 19.3.0（2026-09-09リリース）で `<ViewTransition />` と `addTransitionType` が正式機能として安定版に入り、canary 限定ではなくなった。`<ViewTransition>` を使う画面では `document.startViewTransition()` の直接呼び出しと混在させない（React が実行中の遷移を中断するため）。アニメーションは `startTransition` 内の更新で発火し、通常の `setState` では動かない。ただしアニメーション自体が数百ミリ秒の遅延を追加するため、体感待ち時間を減らすはずのスケルトン画面の目的と部分的に矛盾しうる点は変わらず注意が必要。

```tsx
// React 19.3+ (stable): Suspense + ViewTransition でスケルトン→実コンテンツを滑らかに切り替え
<ViewTransition update="thumbnail-reveal">
  <Suspense fallback={<SkeletonThumbnail />}>
    <ThumbnailContent promise={promise} />
  </Suspense>
</ViewTransition>
```
```css
::view-transition-new(.thumbnail-reveal) {
  animation: thumbnail-circle-reveal 680ms cubic-bezier(0.16, 1, 0.3, 1) both;
}
```

**出典**:
- [View Transitions API - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API) (MDN Web Docs)
- [Smooth transitions with the View Transition API](https://developer.chrome.com/docs/web-platform/view-transitions/) (Chrome for Developers)
- [web-features: view-transitions](https://github.com/web-platform-dx/web-features/blob/main/features/view-transitions.yml) / [cross-document-view-transitions](https://github.com/web-platform-dx/web-features/blob/main/features/cross-document-view-transitions.yml) (W3C WebDX CG、Same-Document は 2025-10 に Baseline Newly available、Cross-Document は Firefox 未対応) ※2026-10-25 確認
- [Firefox 162 release notes for developers](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/162) (MDN、Cross-Document View Transitions と `blocking="render"` の対応) ※2026-12-08に実際にfetch成功
  > "Cross-document view transitions are now supported, using the @view-transition at-rule."
- [@view-transition - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/@view-transition) (MDN、遷移元・遷移先の両方で opt-in する・対象となるナビゲーションの条件) ※2026-12-08に実際にfetch成功
  > "The @view-transition at-rule is specified in the CSS for both your current and destination documents of a navigation to opt them both in to the view transition:"
- [Firefox 162 ships cross-document view transitions, so your old opt-in just went live](https://dev.to/pouyamoradzad/firefox-162-ships-cross-document-view-transitions-so-your-old-opt-in-just-went-live-2i35) (dev.to、既存の opt-in が Firefox で動き出す影響と見直し項目) ※2026-12-08に実際にfetch成功
  > "A cross-document transition only runs when the old page and the new page both opt in." (セクション "What to check this week")
- [スケルトンスクリーンからコンテンツへの切り替わりをアニメーションする（ViewTransition & Suspense）](https://zenn.dev/dentyu/articles/animate-skeleton-with-view-transition) (Zenn、React `<ViewTransition>` + `Suspense` の実装例、canary版の制約とレイテンシのトレードオフ) ※2026-08-06に実際にfetch成功
- [CHANGELOG.md (React 19.3.0)](https://github.com/facebook/react/blob/main/CHANGELOG.md) (React 公式リポジトリ、`<ViewTransition />` が "New React Features" として stable リリースに掲載されていることを確認、canary限定の記述を修正する根拠) ※2026-09-25に実際にfetch成功
- [<ViewTransition> – React](https://react.dev/reference/react/ViewTransition) (React 公式リファレンス、React が `startViewTransition` を内部で呼ぶので自分では呼ばない・別の View Transition を中断する) ※2026-12-11に実際にfetch成功
  > "React automatically calls startViewTransition itself behind the scenes so you should never do that yourself."
  > (セクション "How does <ViewTransition> work?")
- [React 19.3](https://react.dev/blog/2026/09/09/react-19-3) (React 公式ブログ、Transition として扱われない更新はアニメーションしない) ※2026-12-11に実際にfetch成功
  > "Note that updates not marked as Transitions don’t trigger animations"
  > (セクション "View Transitions")
- [React 19.3 の <ViewTransition> を調べてみる](https://qiita.com/miuram/items/438c82b4fa4205957c1e) (Qiita、`enter` / `exit` / `update` / `share` の使い分けと `name` の重複エラー、React 19.3.1 での実装例) ※2026-12-11 fetch
- [ページをまたぐ View Transitions: CSS を後から読み込むサイトでは、書く場所に注意](https://zenn.dev/annrie/articles/cross-document-view-transitions) (Zenn annrie、CSS の読み込み方ごとの発火回数と `rel="expect"` の効果を 3 エンジンで計測) ※2026-12-29に実際にfetch成功
  > "直すには、この規則だけを HTML の <style> に書きます。" (セクション "Safari と Firefox で動かなかった理由")
- [<link>: The External Resource Link element - MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/link) (MDN、`rel="expect"` と `blocking="render"` の意味) ※2026-12-29に実際にfetch成功
  > "With rel="expect", it indicates that operations should be blocked until a specific DOM node has been parsed."

> "Reactの`<ViewTransition>`は、ReactによるUIの更新とブラウザのView Transition APIを連携させるコンポーネントです。"
> ([スケルトンスクリーンからコンテンツへの切り替わりをアニメーションする（ViewTransition & Suspense）](https://zenn.dev/dentyu/articles/animate-skeleton-with-view-transition), セクション "ViewTransition") ※2026-08-06に実際にfetch成功

> "<ViewTransition />: Adds <ViewTransition /> and addTransitionType APIs to power View Transition animations in React"
> ([CHANGELOG.md (React 19.3.0, 2026-09-09)](https://github.com/facebook/react/blob/main/CHANGELOG.md), セクション "19.3.0 (September 9, 2026)") ※2026-09-25に実際にfetch成功
- [Element: startViewTransition() method](https://developer.mozilla.org/en-US/docs/Web/API/Element/startViewTransition) (MDN、要素単位の遷移と操作できなくなる範囲) ※2026-12-27に実際にfetch成功
  > "When running, only the view transition's scope ceases to be interactive until the transition is finished; the rest of the page continues to be interactive."
- [view-transitions-mock](https://github.com/GoogleChromeLabs/view-transitions-mock) (GoogleChromeLabs の README、補う API の範囲と `requireTypes`) ※2026-12-27に実際にfetch成功
- [View Transitions の分岐を view-transitions-mock で消す: 動きは付かない、消える場合もある](https://zenn.dev/annrie/articles/view-transitions-mock) (Zenn annrie、3 ブラウザでの比較と、短い関数との使い分け) ※2026-12-27に実際にfetch成功
  > "分岐を書かなくても、Firefox や Safari で画面が更新される"
  > (冒頭)

**バージョン**: Same-Document は Chrome 111+, Safari 18+, Firefox 144+ / 要素単位（`element.startViewTransition()`）は Chrome 147+ のみ（2026-12 時点）/ Cross-Document は Chrome 126+, Safari 18.2+, Firefox 162+；React `<ViewTransition>` は React 19.3+ で stable（2026-09-09リリース、canary限定ではない）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. `AbortController` で fetch リクエストをキャンセルする

コンポーネントのアンマウントやユーザーの操作によって不要になった fetch は
`AbortController` でキャンセルし、不要なネットワーク処理と、古いレスポンスが新しい状態を上書きする競合を防ぐ。

**根拠**:
- キャンセルしないと、`userId` が切り替わった後に古いリクエストの結果が届いて新しい表示を上書きする（競合状態）。アンマウント後の `setState` に対する警告は React 18 で削除されたが、不要な通信と処理は残る
- `AbortController` の signal は `fetch`・`axios`・`addEventListener` など signal を受け取る API で使える。`EventSource` は signal を受け取らないので `close()` で終了する
- React では `useEffect` のクリーンアップ関数でキャンセルするパターンが標準的
- 単純な時間経過での打ち切りだけなら `AbortSignal.timeout(ms)` が `AbortController` を手動生成せずにタイムアウト付き signal を返す。内部タイムアウトと呼び出し元からのキャンセルを同時に扱いたい場合は `AbortSignal.any([...])` で複数 signal を1つに合成できる
- 一度 abort した `AbortSignal` は abort 済み状態のまま再利用できない。同じ signal を使い回すと後続の `fetch` が即座に reject されるため、リクエストごとに signal を作り直す
- effect のクリーンアップは、その effect が始めた取得しか捨てない。初回表示・再読み込みボタン・エラー後の再試行が同じ一覧を書き換えるなら、入口ごとの判定では先に送った取得が後から届いて上書きする。書き換え先の状態ごとに 1 つの連番を持ち、送るときに進めて、届いたときに最後の番号と比べる
- 番号は成功だけでなく失敗でも比べる。比べないと、古い取得の失敗が新しい一覧をエラー表示に変える。signal を受け取れない API クライアントでも使え、通信も止めたいときは `AbortController` と併用する

**コード例**:
```tsx
// Good: useEffect + AbortController でリクエストをキャンセル
'use client';
import { useEffect, useState } from 'react';

function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();
    const { signal } = controller;
    // userId が変わったら前回の結果とエラーを消してから取り直す
    setUser(null);
    setError(null);

    async function fetchUser() {
      try {
        const res = await fetch(`/api/users/${userId}`, { signal });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const data: User = await res.json();
        setUser(data);
      } catch (err) {
        if ((err as Error).name === 'AbortError') {
          return;  // キャンセルは正常系なので無視
        }
        setError('データの取得に失敗しました');
      }
    }

    fetchUser();

    // クリーンアップ: userId が変わるかアンマウント時にキャンセル
    return () => controller.abort();
  }, [userId]);

  if (error) return <p role="alert">{error}</p>;
  if (!user) return <p>読み込み中...</p>;
  return <div>{user.name}</div>;
}

// Bad: クリーンアップなし（競合状態の原因）
useEffect(() => {
  fetch(`/api/users/${userId}`)
    .then(r => r.json())
    .then(data => setUser(data));  // 古い userId の結果が後から届くと新しい表示を上書きする
}, [userId]);

// 複数リクエストを同時キャンセルする場合も同一 signal を渡すだけ。
// abort() は完了を待つ前に、cleanup や別のイベント（キャンセルボタン等）から呼ぶ
useEffect(() => {
  const controller = new AbortController();
  Promise.all([
    fetch('/api/a', { signal: controller.signal }),
    fetch('/api/b', { signal: controller.signal }),
  ]).catch((err) => {
    if ((err as Error).name !== 'AbortError') console.error(err);
  });
  return () => controller.abort();  // 両方を一度でキャンセル
}, []);

// Good: 単純なタイムアウトだけなら AbortController を手動生成しなくてよい
await fetch('/api/slow', { signal: AbortSignal.timeout(5_000) });

// Good: 内部タイムアウトと呼び出し元キャンセルを両方効かせたい場合
async function fetchWithTimeout(url: string, callerSignal?: AbortSignal) {
  const signal = callerSignal
    ? AbortSignal.any([AbortSignal.timeout(5_000), callerSignal])
    : AbortSignal.timeout(5_000);
  return fetch(url, { signal });
}
```

```tsx
// Good: 複数の入口から同じ一覧を取り直すときは、一覧ごとに 1 つの連番で「最後に送った取得か」を判定する
const latest = useRef(0);

const reload = useCallback(async () => {
  const requestNumber = ++latest.current; // 送る前に進める
  setState({ kind: 'loading' });
  let next: ListState;
  try {
    next = { kind: 'ready', rows: await fetchRows() };
  } catch {
    next = { kind: 'error' };
  }
  if (requestNumber === latest.current) setState(next); // 成功も失敗もここで照合する
}, [fetchRows]);

useEffect(() => {
  void reload();
  return () => {
    latest.current += 1; // 取得先の変更・アンマウントで、途中の応答を無効にする
  };
}, [reload]);
// 再読み込みボタンもエラー画面の再試行も、同じ reload を呼ぶ
```

**出典**:
- [MDN: AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController) (MDN Web Docs)
- [MDN: Fetch API - Canceling a request](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#canceling_a_request) (MDN Web Docs)
- [MDN: AbortSignal.timeout()](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/timeout_static) (MDN Web Docs、ブラウザ対応版。MDN の browser-compat-data で Chrome 124 / Firefox 100 / Safari 16 を確認) ※2026-10-25 確認
- [MDN: EventSource.close()](https://developer.mozilla.org/en-US/docs/Web/API/EventSource/close) (MDN Web Docs)
- [読み込み直した一覧が古い表示に戻る。最後に送った要求だけを反映する](https://zenn.dev/miyakona/articles/latest-list-request-wins) (Zenn miyakona、入口別の番号と共通の連番の比較、応答の順番を入れ替える 5 つのテスト) ※2026-12-30に実際にfetch成功
  > "入口ごとに独立して最新の要求を覚える形にしても、入口をまたいだ順序は分かりません。" (セクション "どの読み込みが一覧を書き換えていたか")
- [Reactで古い応答が新しい表示を上書きするのを防ぐ｜取得に番号を付けるuseRefの実装とテスト](https://qiita.com/nelore/items/2636d6508a3fbdabffee) (Qiita nelore、失敗時の照合と `AbortController` との使い分け) ※2026-12-30に実際にfetch成功
  > "成功したときだけ比べると、古い取得の失敗が新しい一覧を消したり、まだ続いている取得の inflight を下ろしたりします。" (セクション "取得に番号を付ける")
- [React Docs: useEffect](https://react.dev/reference/react/useEffect) (React 公式、応答は送った順に届くとは限らない) ※2026-12-30に実際にfetch成功

**出典引用**:
> "Once aborted, an AbortSignal remains in aborted state, causing subsequent fetch calls using the same signal to immediately reject."
> ([Node.jsのfetchにタイムアウトを入れる：AbortSignal.timeoutとanyの実務的な使い分け](https://zenn.dev/sponge841841/articles/2026-09-21-node-fetch-timeout-abortsignal), セクション "Signal Reuseの落とし穴") ※2026-09-24に実際にfetch成功

**バージョン**: Chrome 66+, Firefox 57+, Safari 12.1+ / `AbortSignal.timeout` は Chrome 124+（103〜123 はタイムアウト時に `TimeoutError` ではなく `AbortError` になる）, Firefox 100+, Safari 16+ / `AbortSignal.any` は Chrome 116+, Firefox 124+, Safari 17.4+
**確信度**: 高
**最終更新**: 2026-12-30

---

### 6. Baseline Widely Available 外の API 利用を TypeScript + CI で機械的に拒否する

`tsconfig` の `target` / `lib` はビルド出力の構文レベルを決めるだけで、実行時に使える Web API の可否は保証しない。
`noLib: true` の専用 `tsconfig` に Baseline Widely Available のみを含む型定義を読み込ませ、
対象外 API の使用を `tsc` のコンパイルエラーとして CI で機械的に検出する。

**根拠**:
- Vite/webpack の `target` はトランスパイル対象の構文（アロー関数・オプショナルチェイニング等）を下げるだけで、`Promise.try` や `document.startViewTransition` のような「構文的には新しくないが実装が新しい」API の呼び出しは素通りしてビルドが通ってしまう
- 通常の `tsconfig.json`（標準の `lib`）は Baseline に関わらず「その API が型定義に存在するかどうか」でしか判定できないため、ブラウザ互換性チェックとしては機能しない
- `typescript-baseline-lib` と `@baseline-types/dom-widely-available` を組み合わせ、`noLib: true` にした専用 `tsconfig.baseline.json` で型チェック専用に読み込ませることで、「型としては存在するが Baseline Widely Available 外」の API を型エラーとして検出できる
- CI で `tsc --noEmit -p tsconfig.baseline.json` を通すだけで PR 単位でのブラウザ互換性ゲートになり、レビュアーの目視確認に依存しない
- 限界: `typescript-baseline-lib` が絞り込むのは JavaScript の組み込み API だけで、DOM / Worker の API や構文は対象外。DOM 側の `@baseline-types/dom-widely-available` は型の参照関係を保つために Widely available の厳密な集合より広い（上位集合）ので、Widely available 外の API をすべて拒否できるわけではない。構文と Web API のチェックは `eslint-plugin-baseline-js` などと併用する

**コード例**:
```jsonc
// tsconfig.baseline.json
// 通常の tsconfig.json を extends して jsx / moduleResolution / paths などを引き継ぎ、lib と types だけを差し替える
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "lib": null,          // 継承した lib を消す（noLib と併用すると TS5053 になる）
    "noLib": true,
    "types": ["typescript-baseline-lib", "@baseline-types/dom-widely-available"],
    "noEmit": true,
    "skipLibCheck": false
  },
  "include": ["src/**/*.ts", "src/**/*.tsx"]
}
```

```yaml
# .github/workflows/baseline-check.yml
- name: Check Baseline Widely Available compatibility
  run: npx tsc --noEmit -p tsconfig.baseline.json
```

```ts
// Bad: Baseline Widely Available 外の API を無警告で使ってしまう
// （Promise.try は 2025-01 に Newly available になったばかりで、Widely available ではない）
function parseLater(text: string) {
  return Promise.try(() => JSON.parse(text)); // tsconfig.baseline.json では型エラーになる
}

// Good: Widely available の API だけで同じことを書く、または feature detection でフォールバック
function parseLater(text: string) {
  return new Promise((resolve) => resolve(JSON.parse(text)));
}
```

**出典**:
- [そのAPI、Baselineですか？ TypeScriptの型とCIでブラウザ互換性を守る](https://zenn.dev/ru/articles/17941500fa3391) (Zenn) ※2026-07-25に実際にfetch成功
- [Your Build Target Is Not an API Contract: Enforcing Baseline with TypeScript](https://dev.to/ryuya/your-build-target-is-not-an-api-contract-enforcing-baseline-with-typescript-epn) (dev.to、同一手法の別実装解説) ※2026-07-25に実際にfetch成功
- [typescript-baseline-lib](https://www.npmjs.com/package/typescript-baseline-lib) / [Usage Guide](https://github.com/3ru/TypeScript-Baseline-lib-generator/blob/main/docs/USAGE.md) (パッケージ公式。対応 TypeScript は `>=6 <8`、2026-10 のスナップショットで `Promise.try()` を拒否すること、`extends` した CI 用 tsconfig では `lib: null` が必要なこと、DOM は対象外であること) ※2026-10-25 確認
- [@baseline-types/dom-widely-available](https://www.npmjs.com/package/@baseline-types/dom-widely-available) (パッケージ公式。型の参照関係を保つため Widely available の上位集合になること) ※2026-10-25 確認

**出典引用**:
> "ViteとTypeScriptは、どちらも別の役割を正しく果たしています。足りないのは『このAPIはWidely Availableか』という検査です。"
> ([そのAPI、Baselineですか？](https://zenn.dev/ru/articles/17941500fa3391), セクション "2つの型パッケージを入れて、実際に止める") ※2026-07-25に実際にfetch成功

> "Its build target tells the transformer which JavaScript syntax needs to be lowered. It does not automatically reject every API that falls outside the corresponding Baseline target."
> ([Your Build Target Is Not an API Contract](https://dev.to/ryuya/your-build-target-is-not-an-api-contract-enforcing-baseline-with-typescript-epn), セクション "Why the build passes") ※2026-07-25に実際にfetch成功

**バージョン**: TypeScript 6+（`typescript-baseline-lib` 0.1.x の peerDependencies は `typescript >=6 <8`）, `@baseline-types/dom-widely-available`（日付版。2026-10 時点の最新は 1.0.20261019）
**確信度**: 中（2記事とも同一の2パッケージ・同一のtsconfigパターンを紹介しており、独立した手法検証というより同一ツールの再解説に近いため、パターン2の形式は満たすものの「高」への格上げは見送る）
**最終更新**: 2026-10-25

---

### 7. Enter で送信する入力欄は `keydown` で `event.isComposing || event.keyCode === 229` を両方見て、IME の確定 Enter を送信に使わない

チャット・コメント欄のように「Enter で送信、Shift+Enter で改行」にする入力欄では、日本語などの IME で変換を確定する Enter も `keydown` に届く。
`event.isComposing` だけで判定すると、IME を閉じる最後の入力では `compositionend` が `keydown` より先に発火して `isComposing` が `false` になり、確定の Enter で誤送信する。
MDN が示すとおり、非推奨の `keyCode` が `229` であることも合わせて判定する。

**根拠**:
- MDN: `compositionend` が `keydown` より前に発火する場合があり、そのとき `isComposing` は `false` だが `keyCode` は `229` のままなので、非推奨でも `keyCode` も確認するのがよいとされている
- macOS の Safari（WebKit）では確定の Enter の `keydown` が `compositionend` の後に `isComposing: false` で届くと報告されている。WebKit で順序を直す修正が一度入った後に既定で無効へ戻されたとされ、修正済みの Safari が出ても古い Safari の利用者は残る。Safari 27.3 での実測（2026-12、macOS 標準の日本語入力と Meltype）でも、`isComposing` だけの判定では確定の Enter で送信され、`keyCode === 229` を併用すると送信されなかった
- Windows と Linux では、IME が処理したキーの `key` は `Process` になるため、`event.key === "Enter"` だけの誤った判定でも誤送信が起きないと報告されている（Windows の Edge・Firefox、Linux の Chrome・Firefox で実測）。手元で再現しないことを、対策不要の根拠にしない
- Enter は `keyup` で拾わない。Firefox では、確定の Enter を離したときの `keyup` が `key: "Enter"` / `keyCode: 13` / `isComposing: false` で届き、普通の Enter と区別できなかったと報告されている
- セルフホストできる 10 製品で変換確定の Enter を検証した記事では、5 製品で送信・検索・編集終了などが意図せず起きた。うち 4 製品は `compositionend` が先に届く順序でだけ起きている（Chromium でイベント順を再現した結果で、Safari 実機の確認ではない）
- 古いコードが `event.keyCode === 13` で Enter を判定していた場合、IME の Enter は `229` になるため結果的に誤送信していなかった。`event.key === "Enter"` へリファクタリングするときに IME 判定を足さないと退行する、と報告されている

**コード例**:
```ts
// Good: isComposing と keyCode 229 の両方で IME の Enter を除外する
textarea.addEventListener("keydown", (event) => {
  if (event.key !== "Enter" || event.shiftKey) return;
  if (event.isComposing || event.keyCode === 229) return; // IME の変換中・確定の Enter
  event.preventDefault();
  form.requestSubmit();
});

// Bad: isComposing だけを見る（Safari などで確定の Enter が送信になる）
textarea.addEventListener("keydown", (event) => {
  if (event.key === "Enter" && !event.shiftKey && !event.isComposing) {
    event.preventDefault();
    form.requestSubmit();
  }
});
```

```tsx
// React: nativeEvent から同じ判定をする
<textarea
  onKeyDown={(e) => {
    if (e.key !== "Enter" || e.shiftKey) return;
    if (e.nativeEvent.isComposing || e.nativeEvent.keyCode === 229) return;
    e.preventDefault();
    e.currentTarget.form?.requestSubmit();
  }}
/>
```

```ts
// Playwright（Chromium のみ）: CDP で変換確定の Enter を再現し、Mac が無くても回帰を検知する
// fill() / pressSequentially() は変換を起こさないので、この不具合があっても通ってしまう
import { test, expect } from "@playwright/test";

const patterns = [
  { name: "macOS の Chrome", key: "Enter", keydownFirst: true },
  { name: "macOS の Safari", key: "Enter", keydownFirst: false }, // compositionend が先に届く順序
];
for (const { name, key, keydownFirst } of patterns) {
  test(`変換を確定する Enter では登録しない（${name}）`, async ({ page }) => {
    await page.goto("/");
    const input = page.getByLabel("タグ");
    await input.click();
    const cdp = await page.context().newCDPSession(page);
    const pressEnter = () =>
      cdp.send("Input.dispatchKeyEvent", {
        type: "rawKeyDown", key, code: "Enter", windowsVirtualKeyCode: 229,
      });
    const commit = () => cdp.send("Input.insertText", { text: "平和" });

    await cdp.send("Input.imeSetComposition", { text: "平和", selectionStart: 2, selectionEnd: 2 });
    if (keydownFirst) { await pressEnter(); await commit(); }
    else { await commit(); await pressEnter(); }
    await expect(page.getByRole("listitem")).toHaveCount(0);

    // 確定後の普通の Enter では登録される（Enter に反応しないだけの実装を通さない）
    await input.press("Enter");
    await expect(page.getByRole("listitem")).toHaveText(["平和"]);
  });
}
```

このテストは Chromium の上で届く順序をまねたもので、Safari そのものの確認にはならない。送るのは `keydown` だけなので、`<form>` の暗黙の submit の確認にも使えない。

**アンチパターン**:
- リンターの「`keyCode` は非推奨」の指摘に従って `keyCode` の判定だけを消し、代わりの判定（`compositionend` の直後の Enter を無視する等）を置かない
- 英字入力だけで動作確認し、IME をオンにした状態の Enter を試さない

**出典引用**:
> "isComposing is false even when the event is part of composition. However, KeyboardEvent.keyCode is still 229 in these cases"
> ([Element: keydown event - MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/keydown_event), セクション "keydown events with IME") ※2026-12-07に実際にfetch成功

> "macOS の Safari（WebKit）では、この順番が逆になっていると報告されています。"
> ([Safariで日本語変換を確定するEnterが送信になるので、isComposingに加えてkeyCode 229で止める](https://zenn.dev/nadarakainc/articles/aa194aef79516e), セクション "Safari では、確定の Enter が isComposing: false で届く") ※2026-12-07に実際にfetch成功

**出典**:
- [Element: keydown event - MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/keydown_event) (MDN、IME 合成中の `keydown` を無視する `event.isComposing || event.keyCode === 229` の例) ※2026-12-07 fetch
- [Safariで日本語変換を確定するEnterが送信になるので、isComposingに加えてkeyCode 229で止める](https://zenn.dev/nadarakainc/articles/aa194aef79516e) (Zenn、Safari のイベント順序と WebKit Bugzilla の経緯、`keyCode === 13` からのリファクタリングでの退行、`compositionend` 時刻による代替判定) ※2026-12-07 fetch
- [Modern Web Guidance を入れても、Claude Code が作るページの動きは変わらなかった](https://zenn.dev/annrie/articles/modern-web-guidance-claude-code) (Zenn annrie、Chrome 159 と Safari 27.3 でのイベント順の実測。WebKit の修正は 2026-06 に取り消されたと報告) ※2026-12-25に実際にfetch成功
  > "手元の Safari 27.3 では isComposing を見るだけでは防げませんでした"
  > (冒頭)
- [日本語の変換を確定する Enter の誤動作を、Mac が無くても Playwright で見つける](https://qiita.com/akivajp/items/1fc620b2c4f1b529e218) (Qiita akivajp、Windows / Linux で再現しない理由・`keyup` の落とし穴・CDP を使った回帰テスト) ※2026-12-27に実際にfetch成功
  > "Windows と Linux では、IME が処理したキーの key は Process になります。"
  > (セクション "何が起きるのか")
- [セルフホストツール10件の日本語入力を検証したら、5件でEnterの誤動作を再現できた](https://zenn.dev/skillmd_ja/articles/ime-enter-selfhosted-10-tools) (Zenn Momonga、2 種類のイベント順での 10 製品の検証結果) ※2026-12-27に実際にfetch成功
  > "対象の10製品のうち5製品で、変換確定のEnterが意図しない送信・決定・検索などにつながる場面が再現されました。"
  > (冒頭)

**バージョン**: 全モダンブラウザ（`KeyboardEvent.isComposing` / `keyCode`。`keyCode` は非推奨だが IME 判定のために残す）
**確信度**: 高（判定方法は MDN。Safari の順序は 2 記事の報告、WebKit の修正状況は記事の報告）
**最終更新**: 2026-12-27

---

### 8. カメラ・マイク・スピーカーの選択 UI は、許可前は機器名が空、保存した `deviceId` は変わりうる前提で作り、マイクの切り替えではミュート状態を引き継ぐ

`enumerateDevices()` で一覧を出すだけでは、許可前に名前の無い選択肢が並ぶ。保存した `deviceId` が次回も見つかる保証もない。選択 UI では、名前が無いときの表示・保存した機器が見つからないときの既定・出力先を選べないブラウザでの表示を最初から用意する。
通話中のマイクの切り替えでは、新しいトラックは有効な状態で始まる。ミュート中に切り替えて音声が流れないよう、相手に送る前に `enabled` を引き継ぐ。

**根拠**:
- MDN: `label` は、カメラやマイクの使用中か、永続的な許可がある場合にだけ得られ、許可が無いときは必ず空文字列になる。「カメラ 1」のような代わりの名前を表示する
- MDN: `deviceId` はオリジンごとに固有でセッションをまたいで保持されるが、Cookie を消すとリセットされ、プライベートブラウズでは別の値になる。記事は ID と名前の両方を保存し、ID → 名前 → 既定の機器の順に探している
- MDN: ミュートの実装には `MediaStreamTrack.enabled` を使う。`getUserMedia()` で取り直したトラックは `enabled: true` で始まる（Chromium 159 で確認）
- 選択中の機器は、最後にクリックした値ではなく `track.getSettings().deviceId` から表示する。切り替えに失敗したときも、表示と実際の機器が食い違わない
- `setSinkId()` を持たないブラウザもある。`'setSinkId' in HTMLMediaElement.prototype` で判定し、無ければスピーカーの選択欄を無効にして理由を示す

**コード例**:
```ts
type SavedDevice = { id: string; label: string };

// Good: ID → 名前 → 既定（undefined）の順に探す
export function pickDevice(saved: SavedDevice | undefined, devices: MediaDeviceInfo[]) {
  if (!saved) return undefined;
  const found =
    devices.find((d) => d.deviceId !== '' && d.deviceId === saved.id) ??
    devices.find((d) => d.label !== '' && d.label === saved.label);
  return found?.deviceId;
}

// Good: 新しいトラックを先に取得し、ミュート状態を引き継いでから差し替える
export async function switchMicrophone(sender: RTCRtpSender, deviceId: string) {
  const stream = await navigator.mediaDevices.getUserMedia({
    audio: { deviceId: { exact: deviceId } },
  });
  const [next] = stream.getAudioTracks();
  const current = sender.track;
  if (current) next.enabled = current.enabled;
  try {
    await sender.replaceTrack(next);
  } catch (error) {
    next.stop(); // 差し替えに失敗したら、取得したマイクを放す
    throw error;
  }
  current?.stop();
  return next;
}

export const canChooseSpeaker = () =>
  typeof HTMLMediaElement !== 'undefined' && 'setSinkId' in HTMLMediaElement.prototype;

// Bad: 差し替えてからミュートし直す（その間の音声が相手に届く）
// await sender.replaceTrack(next);
// next.enabled = false;
```

**アンチパターン**:
- `label` が空のまま `<option>` に出し、名前の無い選択肢を並べる
- 保存した `deviceId` を `exact` で指定し、機器が無いときの再試行を用意しない
- 1 台のカメラを複数のアプリで同時に使えない環境で、プレビューを止めずに同じカメラを通話側でも開く（記事では Windows の例として挙げている）

**出典引用**:
> "For security reasons, the label is always an empty string ("") if the user has not obtained permission to use at least one media device"
> ([MediaDeviceInfo: label property - MDN](https://developer.mozilla.org/en-US/docs/Web/API/MediaDeviceInfo/label), セクション "Value") ※2026-12-23に実際にfetch成功

> "新しいマイクのトラックは、ミュートされていない状態で始まります。"
> ([Reactで、通話中にカメラ・マイク・スピーカーを切り替える](https://zenn.dev/hshimada/articles/2fc8bd5c1e0e39), セクション "カメラとマイクを切り替える") ※2026-12-23に実際にfetch成功

**出典**:
- [MediaDeviceInfo: label property - MDN](https://developer.mozilla.org/en-US/docs/Web/API/MediaDeviceInfo/label) (MDN、許可が無いときは空文字列) ※2026-12-23に実際にfetch成功
- [MediaDeviceInfo: deviceId property - MDN](https://developer.mozilla.org/en-US/docs/Web/API/MediaDeviceInfo/deviceId) (MDN、`deviceId` の有効範囲とリセットの条件) ※2026-12-23に実際にfetch成功
- [MediaStreamTrack: enabled property - MDN](https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack/enabled) (MDN、ミュートには `enabled` を使う) ※2026-12-23に実際にfetch成功
- [RTCRtpSender: replaceTrack() method - MDN](https://developer.mozilla.org/en-US/docs/Web/API/RTCRtpSender/replaceTrack) (MDN、再ネゴシエーションなしのトラック差し替えと失敗の条件) ※2026-12-23に実際にfetch成功
- [HTMLMediaElement: setSinkId() method - MDN](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/setSinkId) (MDN、出力先の変更と許可の要件) ※2026-12-23に実際にfetch成功
- [Reactで、通話中にカメラ・マイク・スピーカーを切り替える](https://zenn.dev/hshimada/articles/2fc8bd5c1e0e39) (Zenn hshimada、ミュートの引き継ぎ・機器の保存と復元・スピーカー選択の判定。ビデオ通話 API の提供者による記事) ※2026-12-23に実際にfetch成功

**バージョン**: Media Capture and Streams / WebRTC（`enumerateDevices()`・`replaceTrack()` は Baseline Widely available）。`setSinkId()` は機能検出が必要
**確信度**: 高（API の仕様は MDN。UI の組み立て方は記事の実装例。マイクの差し替えは Chromium 159 の擬似デバイスで確認）
**最終更新**: 2026-12-23

---
