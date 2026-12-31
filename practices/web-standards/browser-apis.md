# ブラウザ API のベストプラクティス

## ルール

### 1. 画面に入ったことの検出は `IntersectionObserver` で行う

無限スクロールの読み込みや、表示されたときの処理には、`scroll` イベントで位置を計算せず `IntersectionObserver` を使う。

**根拠**:
- `scroll` イベントは細かく発火し、毎回の位置計算が描画を妨げる。`IntersectionObserver` は、出入りしたときだけ呼ばれる
- 監視を始めた直後にも 1 回呼ばれる。監視を何度も登録し直すと、同じページを重ねて取得することがある。読み込み中は監視を外す
- スクロール量に合わせて動かす演出は対象外（[`css.md`](./css.md) #12）。画像の遅延読み込みは `loading="lazy"` を使う（[`html.md`](./html.md) #9）
- 交差しただけでは、利用者が読んだとは言えない。既読の判定では、見えている割合や時間も条件にする

**コード例**:
```tsx
'use client';
import { useEffect, useEffectEvent, useRef } from 'react';

type Props = {
  hasMore: boolean;
  isLoading: boolean;
  onLoadMore: () => void;
  children: React.ReactNode;
};

export function InfiniteList({ hasMore, isLoading, onLoadMore, children }: Props) {
  const sentinelRef = useRef<HTMLDivElement>(null);
  const loadMore = useEffectEvent(onLoadMore);

  useEffect(() => {
    const sentinel = sentinelRef.current;
    // Good: 読み込み中と、続きがないときは監視しない
    if (!sentinel || isLoading || !hasMore) return;
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (!entry?.isIntersecting) return;
        observer.disconnect(); // 1 回の監視で取得は 1 回だけ
        loadMore();
      },
      { rootMargin: '200px' },
    );
    observer.observe(sentinel);
    return () => observer.disconnect();
  }, [hasMore, isLoading]);

  return (
    <>
      {children}
      <div ref={sentinelRef} />
    </>
  );
}

// Bad: onLoadMore が変わるたびに登録し直し、そのたびに呼ばれうる
// useEffect(() => { ...observe(sentinel) }, [onLoadMore]);
```

**出典**:
- [MDN: Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) (MDN Web Docs)

**バージョン**: Chrome 51+, Firefox 55+, Safari 12.1+（例の `useEffectEvent` は React 19.2+）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. `ResizeObserver` でコンポーネントのサイズ変化を監視する

グラフの描画のように、JavaScript で要素の大きさが必要なときは、`window.resize` ではなく
`ResizeObserver` を使う。見た目を切り替えるだけなら Container Queries で足りる（[`css.md`](./css.md) #2）。

**根拠**:
- `window.resize` はウィンドウサイズ変化にしか反応しない（コンテナリサイズには非対応）
- `ResizeObserver` は要素単位でサイズ変化を監視できる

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
**最終更新**: 2026-12-29

---

### 3. 残す設定は `localStorage`、そのタブだけの値は `sessionStorage` に置き、保存できない場合に備える

表示の設定のように、次回も使う値は `localStorage` に置く。入力途中の下書きなど、そのタブだけで使う値は `sessionStorage` に置く。

**根拠**:
- どちらもページの JavaScript から読める。トークンなどの秘密は置かない（[`security/auth-token-storage.md`](../security/auth-token-storage.md) #1）
- 保存を禁止した環境や容量不足では例外になる。読み書きの両方で受け止める
- `storage` イベントは、書き込んだタブ自身には届かない
- サーバーでは読めない。最初の表示から設定を反映したいなら、Cookie に置いてサーバーで読む
- `sessionStorage` は、リンクなどで開いた新しいタブに複製されることがある。タブごとに必ず別の値になるとは考えない

**コード例**:
```ts
// Good: 使えない環境でも、既定の値で表示を続ける
type Theme = 'light' | 'dark';

export function readTheme(): Theme {
  try {
    return localStorage.getItem('theme') === 'dark' ? 'dark' : 'light';
  } catch {
    return 'light';
  }
}

export function saveTheme(theme: Theme) {
  try {
    localStorage.setItem('theme', theme);
  } catch {
    // 保存できなくても、今の画面の切り替えは続ける
  }
}

// Bad: 秘密の値を置く。保存できない環境では例外で止まる
// localStorage.setItem('accessToken', token);
```

React で読むときは `useSyncExternalStore` を使い、サーバー用の値（`getServerSnapshot`）も渡す。

**出典**:
- [Window: localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) (MDN、アクセスが `SecurityError` になる条件) ※2026-12-29 確認
- [Window: sessionStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage) (MDN、タブごとの分離と複製) ※2026-12-29 確認
- [Window: storage event](https://developer.mozilla.org/en-US/docs/Web/API/Window/storage_event) (MDN) ※2026-12-29 確認
- [React: useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore) (React 公式、`getServerSnapshot` はサーバーと hydration で同じ値を返す必要があること) ※2026-10-25 確認

**バージョン**: すべてのモダンブラウザ
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. 画面の切り替えの動きは View Transitions で付け、使えなくても更新は必ず行う

同じページ内の切り替えは `document.startViewTransition()`、ページ間の移動は `@view-transition` で動かす。React が描画する部分は `<ViewTransition>` を使う。

**根拠**:
- 未対応のブラウザで分岐なしに呼ぶと例外になり、更新そのものが行われない
- 動きを減らす設定の利用者には、遷移を使わず直接更新する。`old` と `new` のアニメーションを消すだけでは、位置と大きさの動きが残る
- ページ間の動きは、移動元と移動先の両方で指定したときだけ付く。同じオリジンの移動が対象
- 同じ `view-transition-name` が 2 つあると、遷移全体が飛ばされる。一覧では項目ごとに別の名前にする
- `element.startViewTransition()` は、動かす部分以外を操作できるまま残せる。対応は Chrome だけ
- React は内部で `startViewTransition()` を呼ぶ。自分でも呼ぶと、React が途中で打ち切る。動くのは `startTransition` や `<Suspense>` による更新で、通常の `setState` では動かない
- ページ間の指定は、HTML の `<style>` か、描画を待たせる通常のスタイルシートに書く。後から読み込む CSS に書くと、最初の描画に間に合わず動かない
- 画像だけつながらないときは、描画が早すぎることがある。`<head>` に `<link rel="expect" href="#hero" blocking="render">` を置くと、その要素を読み終えるまで描画を待つ。待つ間は何も出ないので、ページの上のほうの要素だけに使う

**コード例**:
```ts
// Good: 動きがなくても、更新は必ず行う（React が管理しない DOM 向け）
export function updateWithTransition(update: () => void) {
  const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  if (reduce || typeof document.startViewTransition !== 'function') {
    update();
    return;
  }
  document.startViewTransition(update);
}

// Bad: 未対応のブラウザでは、絞り込み自体が行われない
// document.startViewTransition(() => applyFilter(kind));
```

```css
/* Good: ページ間の移動。動きを減らす設定では付けない */
@media (prefers-reduced-motion: no-preference) {
  @view-transition {
    navigation: auto;
  }
}
```

```tsx
// Good: React 19.3+。読み込み中の表示から本文へ切り替える
import { Suspense, ViewTransition } from 'react';

<ViewTransition>
  <Suspense fallback={<ArticleSkeleton />}>
    <Article id={id} />
  </Suspense>
</ViewTransition>;
```

**出典**:
- [View Transitions API - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API) (MDN Web Docs)
- [@view-transition - MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/@view-transition) (MDN、遷移元・遷移先の両方で opt-in する・対象となるナビゲーションの条件) ※2026-12-08に実際にfetch成功
- [Element: startViewTransition() method](https://developer.mozilla.org/en-US/docs/Web/API/Element/startViewTransition) (MDN、要素単位の遷移と操作できなくなる範囲) ※2026-12-27に実際にfetch成功
- [<ViewTransition> – React](https://react.dev/reference/react/ViewTransition) (React 公式リファレンス、React が `startViewTransition` を内部で呼ぶので自分では呼ばない・別の View Transition を中断する) ※2026-12-11に実際にfetch成功
- [React 19.3](https://react.dev/blog/2026/09/09/react-19-3) (React 公式ブログ、Transition として扱われない更新はアニメーションしない) ※2026-12-11に実際にfetch成功
- [MDN: link の blocking](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/link#blocking) (`rel="expect"` の意味) ※2026-12-31 確認
- [ページをまたぐ View Transitions](https://zenn.dev/annrie/articles/cross-document-view-transitions) (CSS の読み込み方と、3 つのエンジンでの動作の比較) ※2026-12-31 確認

**バージョン**: 同じページ内は Chrome 111+ / Firefox 144+ / Safari 18+、ページ間は Chrome 126+ / Firefox 162+ / Safari 18.2+、要素単位は Chrome 147+。React は 19.3+
**確信度**: 高
**最終更新**: 2026-12-31

---

### 5. 対象ブラウザで使えない API を、CI の型検査で見つける

対応するブラウザの範囲を決め、範囲外の API を使ったら CI で気づけるようにする。型定義を Baseline の範囲に絞った、検査専用の `tsconfig` を使う。

**根拠**:
- `target` は、出力する構文を変える設定。`Promise.try` のような新しい API は、変換も補完もされずに残る
- 既定の `lib` には、対応の狭い API も含まれる。型が通っても、対象のブラウザで動くとは限らない
- 型の検査だけでは漏れがある。DOM の型定義は、型の参照を保つために対象より少し広い。CSS と HTML も対象外
- 範囲外の API も、機能を検出して代わりの動作を用意すれば使える。全面的に禁止せず、例外を見えるようにする

**コード例**:
```jsonc
// Good: tsconfig.baseline.json（検査専用。CI で tsc -p tsconfig.baseline.json を実行する）
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "lib": null, // 引き継いだ lib を消す。noLib とは併用できない
    "noLib": true,
    "types": ["typescript-baseline-lib", "@baseline-types/dom-widely-available"],
    "noEmit": true,
    "skipLibCheck": false
  },
  "include": ["src/**/*.ts", "src/**/*.tsx"]
}
```

```ts
// Bad: 出力の構文は下がるが、Promise.try がないブラウザでは例外になる
// const result = Promise.try(() => JSON.parse(text));
```

**出典**:
- [TSConfig: lib](https://www.typescriptlang.org/tsconfig/lib.html) (TypeScript公式、`target` との関係) ※2026-12-29 確認
- [typescript-baseline-lib](https://www.npmjs.com/package/typescript-baseline-lib) / [Usage Guide](https://github.com/3ru/TypeScript-Baseline-lib-generator/blob/main/docs/USAGE.md) (パッケージ公式。対応 TypeScript は `>=6 <8`、2026-10 のスナップショットで `Promise.try()` を拒否すること、`extends` した CI 用 tsconfig では `lib: null` が必要なこと、DOM は対象外であること) ※2026-10-25 確認
- [@baseline-types/dom-widely-available](https://www.npmjs.com/package/@baseline-types/dom-widely-available) (パッケージ公式。型の参照関係を保つため Widely available の上位集合になること) ※2026-10-25 確認

**バージョン**: TypeScript 6+
**確信度**: 中
**最終更新**: 2026-12-29

---

### 6. Enter で送信する入力欄では、変換を確定する Enter を除く

チャットなどで Enter を送信に使うときは、`event.isComposing` と `event.keyCode === 229` の両方を見て、日本語の変換を確定する Enter を無視する。

**根拠**:
- ブラウザによっては、変換の終了が `keydown` より先に届く。そのとき `isComposing` は `false` だが、`keyCode` は `229` のまま
- `keyCode` は非推奨だが、この判定のために MDN も併用を勧めている。リンターの指摘だけで消さない
- `keyup` では拾わない。Firefox では、確定の Enter と普通の Enter を区別できないという報告がある
- Windows や Linux では再現しないことがある。手元で起きなくても対策する
- `fill()` などのテスト操作では変換が起きない。macOS の Safari と日本語入力で、変換の確定と通常の送信の両方を試す

**コード例**:
```tsx
// Good
<textarea
  onKeyDown={(e) => {
    if (e.key !== 'Enter' || e.shiftKey) return;
    if (e.nativeEvent.isComposing || e.nativeEvent.keyCode === 229) return;
    e.preventDefault();
    e.currentTarget.form?.requestSubmit();
  }}
/>

// Bad: Safari などで、変換を確定した時点で送信される
<textarea
  onKeyDown={(e) => {
    if (e.key === 'Enter' && !e.nativeEvent.isComposing) e.currentTarget.form?.requestSubmit();
  }}
/>
```

**出典**:
- [Element: keydown event - MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/keydown_event) (MDN、IME 合成中の `keydown` を無視する `event.isComposing || event.keyCode === 229` の例) ※2026-12-07 fetch
- [Safariで日本語変換を確定するEnterが送信になるので、isComposingに加えてkeyCode 229で止める](https://zenn.dev/nadarakainc/articles/aa194aef79516e) (Zenn、Safari のイベント順序と WebKit Bugzilla の経緯、`keyCode === 13` からのリファクタリングでの退行、`compositionend` 時刻による代替判定) ※2026-12-07 fetch
- [日本語の変換を確定する Enter の誤動作を、Mac が無くても Playwright で見つける](https://qiita.com/akivajp/items/1fc620b2c4f1b529e218) (Qiita akivajp、Windows / Linux で再現しない理由・`keyup` の落とし穴・CDP を使った回帰テスト) ※2026-12-27に実際にfetch成功

**バージョン**: 全モダンブラウザ
**確信度**: 高
**最終更新**: 2026-12-29

---

### 7. マイクの切り替えでは、つなぐ前にミュート状態を反映する

新しく取得した音声は、ミュートされていない状態で始まる。アプリが持つ最新のミュート状態を反映してから、相手に送る。機器の一覧は、名前や ID がない場合にも備える。

**根拠**:
- `sender.track` は `null` のことがある。前の音声から引き継ぐだけでは、ミュート中に音が流れることがある。状態はアプリ側で持つ
- 許可を得る前の一覧では、機器の名前が空になる。「マイク 1」のような仮の名前を出す
- 保存した `deviceId` は、Cookie の削除などで変わる。見つからなければ既定の機器に戻し、選び直してもらう。名前が同じというだけで、別の機器を自動で選ばない
- 切り替え中は選択欄を無効にし、二重の切り替えを防ぐ。取得に成功して差し替えに失敗したら、新しい音声を止める
- `setSinkId()` がないブラウザでは、スピーカーの選択欄を出さない

**コード例**:
```ts
// Good: isMuted はアプリが持つ最新の状態を返す
export async function switchMicrophone(
  sender: RTCRtpSender,
  deviceId: string,
  isMuted: () => boolean,
) {
  const stream = await navigator.mediaDevices.getUserMedia({
    audio: { deviceId: { exact: deviceId } },
  });
  const [next] = stream.getAudioTracks();
  const previous = sender.track;
  next.enabled = !isMuted(); // つなぐ前に反映する
  try {
    await sender.replaceTrack(next);
  } catch (error) {
    next.stop();
    throw error;
  }
  next.enabled = !isMuted(); // 差し替えを待つ間の操作も反映する
  previous?.stop();
  return next;
}

export const canChooseSpeaker = () => 'setSinkId' in HTMLMediaElement.prototype;

// Bad: つないでからミュートする。その間の音声が相手に届く
// await sender.replaceTrack(next);
// next.enabled = false;
```

**出典**:
- [MediaDeviceInfo: label property - MDN](https://developer.mozilla.org/en-US/docs/Web/API/MediaDeviceInfo/label) (MDN、許可が無いときは空文字列) ※2026-12-23に実際にfetch成功
- [MediaDeviceInfo: deviceId property - MDN](https://developer.mozilla.org/en-US/docs/Web/API/MediaDeviceInfo/deviceId) (MDN、`deviceId` の有効範囲とリセットの条件) ※2026-12-23に実際にfetch成功
- [MediaStreamTrack: enabled property - MDN](https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack/enabled) (MDN、ミュートには `enabled` を使う) ※2026-12-23に実際にfetch成功
- [RTCRtpSender: replaceTrack() method - MDN](https://developer.mozilla.org/en-US/docs/Web/API/RTCRtpSender/replaceTrack) (MDN、再ネゴシエーションなしのトラック差し替えと失敗の条件) ※2026-12-23に実際にfetch成功
- [RTCRtpSender: track](https://developer.mozilla.org/en-US/docs/Web/API/RTCRtpSender/track) (MDN、`null` になる場合) ※2026-12-29 確認
- [HTMLMediaElement: setSinkId() method - MDN](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/setSinkId) (MDN、出力先の変更と許可の要件) ※2026-12-23に実際にfetch成功

**バージョン**: `setSinkId()` は Chrome 49+ / Firefox 116+ / Safari 18.4+（モバイルでは未対応のものがある）
**確信度**: 高
**最終更新**: 2026-12-29

---
