# Core Web Vitals のベストプラクティス

> 本番での計測と評価は [`observability/rum.md`](../observability/rum.md) を参照。

## ルール

### 1. LCP 画像は遅延読み込みにせず、優先度の指定は計測してから足す

LCP の目標は 2.5 秒以内。まず LCP 要素を DevTools の Performance パネルで特定し、それが画像なら遅延読み込みの対象から外す。

| `next/image` の指定 | 働き | 使う場面 |
|---|---|---|
| `loading="eager"` | 遅延読み込みをやめる | LCP 画像の基本 |
| `fetchPriority="high"` | 取得の優先度を上げる。これだけでは遅延読み込みは解除されない | 画像の取得がボトルネックだと計測で分かった場合に、`loading="eager"` に足す |
| `preload` | `<head>` に preload を入れ、早く発見させる | 画像の発見が遅いと計測で分かった場合。`loading` は不要。`fetchPriority` とは併用できる |
| `priority` | Next.js 16 で非推奨 | 使わない |

**根拠**:
- `next/image` の既定は `loading="lazy"` なので、何もしないと LCP 画像の取得が遅れる
- JavaScript の重いページで画像の優先度を上げると、スクリプトの取得が遅れて LCP が悪化することがある
- JavaScript の遅延読み込みライブラリや CMS のプラグインが `src` を `data-src` に書き換えていると、`loading` を変えても効かない。LCP 要素をプラグインの対象から除外する

**コード例**:
```tsx
import Image from 'next/image';

// Good
<Image src="/hero.jpg" alt="ヒーロー画像" width={1200} height={600} sizes="100vw" loading="eager" />

// Bad: 既定の lazy のまま
<Image src="/hero.jpg" alt="ヒーロー画像" width={1200} height={600} sizes="100vw" />
```

**出典**:
- [Image Component](https://nextjs.org/docs/app/api-reference/components/image) (Next.js公式、`loading` / `fetchPriority` / `preload` の違い、`priority` の非推奨) ※2026-12-29 確認
- [Optimize LCP](https://web.dev/articles/optimize-lcp) (web.dev)
- [Lighthouse のスコアを上げようとして、逆に下げてしまった 2 つの失敗](https://zenn.dev/kimsuho/articles/b678c3b084c6d1) (Zenn、優先度を上げて悪化した事例) ※2026-05-06 fetch
- [WordPressで最初の画像を遅延読み込みから外したら、LCPが3.8秒から1.9秒になった](https://zenn.dev/myajo/articles/ea12c9d5070034) (Zenn、`data-src` への書き換え) ※2026-11-16 fetch

**バージョン**: Next.js 16+（`preload`）。v15 以前は `priority`
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. 後から表示される要素の領域を先に確保して CLS を防ぐ

CLS の目標は 0.1 以下。画像・広告・埋め込み・非同期で表示する UI には、読み込み前から実際の大きさに合わせた領域を確保する。フォントの差し替えによるずれは [`font-loading.md`](./font-loading.md) #2 で扱う。

**根拠**:
- 領域がないと、表示された瞬間に下の内容がずれ、誤タップの原因になる
- 目次のように、サーバーにある本文から作れるものは、サーバーで作って最初の HTML に入れる。Effect はサーバーでは動かないので、Effect で作ると後から差し込まれて下がずれる
- スケルトンは、実際の内容と高さが違えばずれの原因になる
- スクロールバーが出たり消えたりすると、ページの幅が変わる。`html` に `scrollbar-gutter: stable` を書くと、その分の幅が残る。スクロールバーが内容に重なる環境では、もともと幅を取らないので何も変わらない
- `100vw` はスクロールバーの幅を含み、横にはみ出すことがある。幅いっぱいにするなら `100%` を使う
- クリックやキー入力などから 500ms 以内のずれは `hadRecentInput: true` になり、CLS から除かれる（スクロールやドラッグは対象外）。自動テストで CLS が 0 でも、`layout-shift` の `value` と `hadRecentInput` を両方記録して確かめ、最終判断は実ユーザーの計測（[`observability/rum.md`](../observability/rum.md) #1）で行う

**コード例**:
```tsx
// Good: 縦横比で領域を確保する
<div style={{ position: 'relative', aspectRatio: '16/9' }}>
  <Image src="/photo.jpg" alt="写真" fill sizes="100vw" style={{ objectFit: 'cover' }} />
</div>

// Good: スケルトンを実際のカードと同じ高さにする
<Suspense fallback={<div className="h-24 w-full animate-pulse rounded bg-gray-200" />}>
  <UserCardContent /> {/* 高さ h-24 */}
</Suspense>

// Bad: 大きさが決まらない
<img src="/photo.jpg" alt="写真" />
```

```css
/* Good: モーダルの表示中にスクロールを止めても、幅が変わらない */
html {
  scrollbar-gutter: stable;
}
```

**出典**:
- [Cumulative Layout Shift](https://web.dev/articles/cls) (web.dev、`hadRecentInput` と離散的な入力) ※2026-12-29 確認
- [scrollbar-gutter](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/scrollbar-gutter) (MDN) ※2026-12-29 確認
- [CLS が 0 なのはページが安定しているから？](https://qiita.com/myipscan/items/d7e56a9724b3e24d6942) (Qiita、自動計測で `hadRecentInput` が意図せず付く事例) ※2026-12-22 fetch
- [useEffect](https://react.dev/reference/react/useEffect) (React公式、Effect はブラウザだけで動く) ※2027-01-02 確認

**バージョン**: 全モダンブラウザ（`hadRecentInput` は Chromium 系、`scrollbar-gutter` は Chrome 94+ / Firefox 97+ / Safari 18.2+）
**確信度**: 高
**最終更新**: 2027-01-02

---

### 3. INP を悪化させる長いタスクは、分割するかメインスレッドの外に出す

INP の目標は 200ms 以内。操作の直後には画面の反映だけを行い、重い処理は後に回す。

| 重いもの | 対処 |
|---|---|
| React の再レンダリング | `useDeferredValue` / `startTransition`（[`react/rendering.md`](../react/rendering.md) #3, #4） |
| 1 回の長い計算 | Web Worker に移すか、タスクを分割する。Transition で包んでも計算自体は分割されない |
| サードパーティスクリプト | 必要なページだけで読み込む。「最初の操作まで遅延」は使わない |

**根拠**:
- INP は、ページ滞在中のクリック・タップ・キー入力のうち、ほぼ最も遅い応答で決まる（操作 50 回ごとに、最も遅い 1 件が除かれる）
- スクリプトの読み込みを最初の操作まで遅らせると、Lighthouse の TBT は良くなるが、処理が最初の操作の直後に走り、次の操作が待たされる
- 遅延読み込みを入れたら、ページを開いてすぐ 2 回続けて操作し、2 回目の遅れを測る

**計測の注意**:
- Playwright の `locator.click()` は、要素の位置が安定するまで待ってから押すため、メインスレッドが詰まっている間の遅れが計測に出ない。`page.mouse.click(x, y)` を使い、座標は重い処理の前に取っておく
- 入力の遅れは、Event Timing API の `processingStart - startTime` で測る。ハンドラーの中で記録した時刻には、待ち時間が含まれない

**コード例**:
```ts
// 入力の遅れを記録する
new PerformanceObserver((list) => {
  for (const entry of list.getEntries() as PerformanceEventTiming[]) {
    console.log(entry.name, 'input delay:', entry.processingStart - entry.startTime);
  }
}).observe({ type: 'event', durationThreshold: 16, buffered: true });
```

```tsx
// Bad: ハンドラーの中で重い計算をする
function handleClick() {
  setResult(processLargeDataset(hugeArray));
}

// Good: 計算は Worker に任せ、結果が届いたら反映する
function handleClick() {
  setIsPending(true);
  worker.postMessage(hugeArray); // worker.onmessage で setResult と setIsPending(false) を呼ぶ
}
```

**出典**:
- [Interaction to Next Paint](https://web.dev/articles/inp) (web.dev、INP の決まり方) ※2026-12-29 確認
- [Auto-waiting](https://playwright.dev/docs/actionability) (Playwright公式)
- [「最初の操作まで遅らせた」スクリプトは、2回目のタップを200ms待たせます](https://qiita.com/Rapls/items/57322dc34308938561ad) (Qiita、実測) ※2026-11-20 fetch
- [Playwright の locator.click() は、メインスレッドが空くまで押しません](https://qiita.com/Rapls/items/91dad1bd8b9d5ad81944) (Qiita、実測) ※2026-11-22 fetch

**バージョン**: 全モダンブラウザ
**確信度**: 高
**最終更新**: 2026-12-29

---
