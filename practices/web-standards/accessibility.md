# アクセシビリティのベストプラクティス

## ルール

### 1. ネイティブ要素を先に使い、足りない状態だけを ARIA で伝える

`<button>` や `<dialog>` などで表現できるなら、それを使う。ネイティブ要素だけでは伝わらない状態（開閉、選択中など）に限って ARIA 属性を足す。

**根拠**:
- ARIA は読み上げの内容を変えるだけで、キーボード操作やフォーカスの動きは付かない
- 誤った ARIA は、付けない場合より使いにくくなる（No ARIA is better than bad ARIA）
- フォームの中の `<button>` は、`type` を省略すると送信ボタンになる。開閉などのボタンには `type="button"` を書く
- アコーディオンは、ボタンを見出しで包む。パネルの `role="region"` は任意で、付けるなら名前も付ける

**コード例**:
```tsx
import { useId, useState } from 'react';

// Good: 見出し + ボタン。開閉の状態だけを ARIA で伝える
export function AccordionItem({ title, children }: { title: string; children: React.ReactNode }) {
  const [isOpen, setIsOpen] = useState(false);
  const panelId = useId();

  return (
    <div>
      <h3>
        <button
          type="button"
          aria-expanded={isOpen}
          aria-controls={panelId}
          onClick={() => setIsOpen((v) => !v)}
        >
          {title}
        </button>
      </h3>
      <div id={panelId} hidden={!isOpen}>
        {children}
      </div>
    </div>
  );
}

// Bad: 役割だけを足す。フォーカスも Enter / Space も効かない
// <div role="button" onClick={toggle}>{title}</div>
```

単純な開閉なら、先に `<details>` を検討する（[`html.md`](./html.md) #10）。ほかの部品の作り方は [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) を参照。

**出典**:
- [APG: Accordion Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/accordion/) (W3C WAI、パネルの `region` は任意で、付けるならボタンを `aria-labelledby` で参照する。同時に開けるパネルが 6 個程度を超えるならランドマークの乱立を避けて `region` を使わない) ※2026-10-25 確認
- [ARIA](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA) (MDN、ネイティブ要素を優先する原則) ※2026-12-29 確認
- [<button>](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/button) (MDN、`type` の既定値は `submit`) ※2026-12-29 確認

**バージョン**: ARIA 1.2
**確信度**: 高
**最終更新**: 2026-12-29

---

### 2. すべての操作をキーボードでできるようにする

クリックで動くものは `<button>` か `<a href>` で作る。Tab で移動でき、Enter や Space で操作できることを確かめる。

**根拠**:
- キーボードやスイッチで操作する人と、スクリーンリーダーの利用者が使えるようになる（WCAG 2.1.1）
- `tabIndex={0}` は Tab の順番に加えるだけで、Enter や Space での起動は付かない
- `tabIndex={-1}` は Tab の順番から外す指定。JavaScript の `focus()` とクリックではフォーカスできる
- 1 以上の `tabIndex` は、画面の並びと Tab の順番がずれるので使わない

**コード例**:
```tsx
// Good: フォーカスと Enter / Space がはじめから付いている
<button type="button" onClick={openDetail}>詳細を見る</button>

// Good: ページの移動はリンク
<a href="/products/42">リネンシャツ</a>

// Bad: Tab で到達できず、キーでも動かない
<div onClick={openDetail}>詳細を見る</div>

// Bad: 到達はできるが、Enter / Space では動かない
<div tabIndex={0} onClick={openDetail}>詳細を見る</div>
```

モーダルのフォーカスは [`html.md`](./html.md) #3 を参照。

**出典**:
- [WCAG 2.1: Keyboard Accessible](https://www.w3.org/TR/WCAG21/#keyboard-accessible) (W3C WCAG)
- [tabindex](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/tabindex) (MDN、負の値と 0 の意味) ※2026-12-29 確認

**バージョン**: WCAG 2.1
**確信度**: 高
**最終更新**: 2026-12-29

---

### 3. 色だけで情報を伝えず、文字と背景のコントラスト比を確保する

エラーや状態は、色に加えて文字やアイコンでも示す。コントラスト比は、通常の文字で 4.5:1 以上、大きな文字（約 24px 以上、または太字で約 18.7px 以上）で 3:1 以上にする。

**根拠**:
- 色の見分けにくい人には、色だけの違いが伝わらない（WCAG 1.4.1）
- 合否は、丸める前の値で判定する。4.499:1 は不合格
- 背景色と、その上に載せる文字色を組にして定義すると、画面ごとに選び直さずに済む（[`css.md`](./css.md) #1）
- 背景色が実行時に決まるなら、CSS の `contrast-color()` で文字色を選べる。返るのは白か黒だけで、中間の明るさの背景では、数値を満たしても読みにくいことがある
- `contrast-color()` に `var()` を渡すと、未対応のブラウザで直前に書いた色へ戻らない。`@supports` で分ける（[`css.md`](./css.md) #8）
- 数値を満たしても、細い書体や小さい文字は読みにくいことがある。実際の画面でも確かめる

**コード例**:
```tsx
// Good: 色 + アイコン + 文字。入力欄にはラベルと、エラー文への参照を付ける
<div>
  <label htmlFor="email">メールアドレス</label>
  <input id="email" type="email" aria-invalid="true" aria-describedby="email-error" className="border-red-600" />
  <p id="email-error" className="text-red-700">
    <ExclamationIcon aria-hidden="true" />
    有効なメールアドレスを入力してください
  </p>
</div>

// Bad: 枠の色だけでエラーを示す
<input className="border-red-600" />
```

```ts
// Good: 判定は丸める前の値、表示は切り捨て
const passesAA = ratio >= 4.5;
const label = `${(Math.floor(ratio * 100) / 100).toFixed(2)}:1`;

// Bad: 4.4998 が 4.50 になり、合格と判定される
// const passesAA = Number(ratio.toFixed(2)) >= 4.5;
```

```css
/* Good: 未対応のブラウザでは、背景と組で決めた文字色を使う */
.tag {
  background-color: var(--tag-color);
  color: var(--tag-text, #000);
}
@supports (color: contrast-color(white)) {
  .tag {
    color: contrast-color(var(--tag-color));
  }
}
```

**出典**:
- [WCAG 2.1: Use of Color](https://www.w3.org/TR/WCAG21/#use-of-color) (W3C WCAG)
- [Understanding Success Criterion 1.4.3: Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) (W3C WAI 公式、閾値判定で計算値を丸めない) ※2026-11-13に実際にfetch成功（AllOrigins raw 経由）
- [contrast-color()](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/contrast-color) (MDN、返る色と中間色での注意) ※2026-12-29 確認

**バージョン**: WCAG 2.2（`contrast-color()` は Chrome 147+ / Firefox 146+ / Safari 26+）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 4. 画面の一部だけが変わったら、ライブリージョンで知らせる

検索の件数や保存の結果など、フォーカスの外で変わった内容は、自動では読み上げられない。`role="status"` の空の領域を先に置き、あとから文字を入れる。

**根拠**:
- 急がない通知は `role="status"`、すぐ伝えるべき警告は `role="alert"` を使う。`alert` は読み上げに割り込むので、多用しない
- `role="alert"` に `aria-live="assertive"` を重ねない。iOS の VoiceOver で二重に読まれる
- 領域を、文字が入った状態で追加すると読まれないことがある。空で置いてから更新する
- 文字が変わらなければ再び読まれない。検索のたびに知らせるなら、件数だけでなく検索語も含める
- 生成 AI の応答のように少しずつ増える文は、途中では知らせず、完了時に 1 回だけ伝える
- 失敗は、消える通知だけで済ませない。画面の中にも残す
- 絞り込みのボタンは、描き直す一覧の外に置く。押すと消えるボタンでは、残る要素へフォーカスを移してから消す

**コード例**:
```tsx
import { useState } from 'react';

// Good: 空の領域を常に置き、結果が出たら文字を入れる
export function SearchPage() {
  const [message, setMessage] = useState('');

  return (
    <>
      <p role="status" className="sr-only">{message}</p>
      <SearchForm
        onComplete={(query, count) => setMessage(`「${query}」の検索結果は ${count} 件です`)}
      />
    </>
  );
}

// Bad: 文字の入った領域を、あとから追加する
{message && <div role="status">{message}</div>}

// Bad: 役割と aria-live を重ねる
<p role="alert" aria-live="assertive">{error}</p>
```

**アンチパターン**:
- `ariaNotify()` だけに頼る。画面の要素を変えずに読み上げを起こせるが、Permissions Policy で禁止されていると、エラーも出さずに失敗する。複数の通知が順に読まれる保証もない

**出典**:
- [ARIA live regions](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Guides/Live_regions) (MDN、空の領域を先に置くこと、`role="alert"` と `aria-live` の併記による二重読み) ※2026-12-29 確認
- [Document: ariaNotify()](https://developer.mozilla.org/en-US/docs/Web/API/Document/ariaNotify) (MDN、読み上げの保証がない条件) ※2026-12-29 確認
- [WCAG 2.1 SC 4.1.3: Status Messages](https://www.w3.org/TR/WCAG21/#status-messages) (W3C WCAG)
- [Focus Management After Filtering: Announcing Results Without Losing the User's Place](https://dev.to/jadeitenotes/focus-management-after-filtering-announcing-results-without-losing-the-users-place-3gp8) (dev.to Ryan Harvey、絞り込み後の件数通知とフォーカスの扱い) ※2026-12-24に実際にfetch成功
- [Nuxt UI の toast.promise() で、保存の失敗に気づけない 3 つの場合と直し方](https://zenn.dev/annrie/articles/nuxt-ui-toast-promise) (Zenn annrie、進行中の通知を書き換える方式で失敗が伝わらない条件と VoiceOver での確認) ※2026-12-26に実際にfetch成功

**バージョン**: ARIA 1.2（`ariaNotify()` は Chrome 141+ / Firefox 150+ / Safari 27+）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 5. フォーカスの枠を消さず、`:focus-visible` で見た目を決める

`outline: none` で枠を消さない。見た目を変えたいときは、`:focus-visible` に枠を定義する。

**根拠**:
- 枠がないと、キーボードで操作する人が今の位置を見失う（WCAG 2.4.7）
- `:focus-visible` は、キーボードでの移動では一致し、マウスでボタンを押したときは通常一致しない。クリック時の枠を消す目的で `:focus` を触る必要はない
- 文字の入力欄は、マウスで選んだときも一致する
- 枠と背景の色が近いと見えない。明るい背景と暗い背景の両方で確かめる

**コード例**:
```css
/* Good */
:focus-visible {
  outline: 2px solid var(--color-focus);
  outline-offset: 2px;
}

/* Bad: キーボードの利用者からも枠が消える */
:focus {
  outline: none;
}
```

モーダルやドロワーのフォーカスは、`<dialog>` に任せる（[`html.md`](./html.md) #3）。固定ヘッダーに隠れる問題は [`css.md`](./css.md) #15 を参照。

**出典**:
- [MDN: :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible) (MDN Web Docs)
- [WCAG 2.1 SC 2.4.7: Focus Visible](https://www.w3.org/TR/WCAG21/#focus-visible) (W3C WCAG)

**バージョン**: Chrome 86+, Firefox 85+, Safari 15.4+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 6. ページの先頭に、本文へ移動するリンクを置く

最初にフォーカスが当たる要素を「本文へスキップ」のリンクにする。ふだんは隠し、フォーカスされたときに表示する。

**根拠**:
- キーボードの利用者が、ページを開くたびにナビゲーションのリンクをすべて通らずに済む（WCAG 2.4.1）
- ランドマークで移動できるのは、主にスクリーンリーダーの利用者。画面を見ながらキーボードを使う人には、このリンクが要る
- `display: none` や `hidden` で隠すと、Tab でも到達できない

**コード例**:
```tsx
// Good: body の最初に置き、フォーカスされたら表示する
<body>
  <a href="#main-content" className="sr-only focus:not-sr-only focus:fixed focus:left-2 focus:top-2 focus:z-50">
    本文へスキップ
  </a>
  <header>{/* ナビゲーション */}</header>
  <main id="main-content" tabIndex={-1}>
    {children}
  </main>
</body>

// Bad: 常に隠れていて、フォーカスも当たらない
<a href="#main-content" className="hidden">本文へスキップ</a>
```

**出典**:
- [WCAG 2.1 SC 2.4.1: Bypass Blocks](https://www.w3.org/TR/WCAG21/#bypass-blocks) (W3C WCAG)
- [WebAIM: "Skip Navigation" Links](https://webaim.org/techniques/skipnav/) (WebAIM)

**バージョン**: WCAG 2.1
**確信度**: 高
**最終更新**: 2026-12-29

---

### 7. 押せる範囲を 24×24px 以上、できれば 44×44px にする

ボタンやリンクの押せる範囲は、24×24 CSS px 以上（WCAG 2.2 の AA）にする。主な操作やタッチ画面では、44×44 CSS px（AAA）を目安にする。

**根拠**:
- 小さいと、指の太さや手の震えで隣を押してしまう
- アイコンは小さくてよい。余白で押せる範囲だけを広げる
- 24px 未満でも、中心に置いた直径 24px の円が隣の範囲と重ならなければ、AA を満たす。文中のリンクなども例外
- 疑似要素で範囲を広げるときは、隣のボタンに重ならないか確かめる。重なると、別のボタンが押される

**コード例**:
```tsx
// Good: アイコンは 16px、押せる範囲は 44px
<button type="button" aria-label="閉じる" className="inline-flex size-11 items-center justify-center">
  <CloseIcon className="size-4" aria-hidden="true" />
</button>

// Bad: 押せる範囲が 16px しかなく、名前もない
<button type="button" className="size-4">
  <CloseIcon className="size-4" />
</button>
```

**出典**:
- [WCAG 2.2 SC 2.5.8: Target Size (Minimum)](https://www.w3.org/TR/WCAG22/#target-size-minimum) (W3C WCAG、24px 未満のターゲットにだけかかる Spacing の例外) ※2026-10-25 確認
- [WCAG 2.1 SC 2.5.5: Target Size (Enhanced)](https://www.w3.org/TR/WCAG21/#target-size-enhanced) (W3C WCAG)

**バージョン**: WCAG 2.2
**確信度**: 高
**最終更新**: 2026-12-29

---

### 8. 動きを減らす設定の利用者には、大きな動きを止める

`prefers-reduced-motion: reduce` のときは、視差効果、拡大・縮小、大きな移動を止める。色や濃さの変化は残してよい。

**根拠**:
- 大きな動きは、めまいや吐き気の原因になる
- 動きがない状態を基本にして、`no-preference` のときだけ動きを足すと、止め忘れが起きない
- 全要素の `animation-duration` を短くするだけでは足りない。スクロールに連動する動きや、JavaScript が直接動かす座標、自動再生の動画は止まらない
- `<img>` で読み込んだ SVG の中の動きには、ページの CSS が届かない。`<picture>` で静止画に切り替える
- 自動で始まり 5 秒を超えて続く動きを、ほかの内容と並べて出すなら、止める手段も付ける（WCAG 2.2.2）
- 動きを止める分岐は見落としやすい。両方の設定で表示を試す

**コード例**:
```css
/* Good: 動きは、許可されているときだけ足す */
.card {
  opacity: 1;
}
@media (prefers-reduced-motion: no-preference) {
  .card {
    transition: transform 0.3s ease-out;
  }
  .card:hover {
    transform: scale(1.03);
  }
}

/* Bad: 設定に関係なく、大きく動かす */
.hero {
  animation: zoom 1s ease-out;
}
```

```html
<!-- Good: 動きを減らす設定では、静止画を読み込む -->
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="/badge-static.svg">
  <img src="/badge-animated.svg" alt="新着" width="80" height="24">
</picture>
```

```ts
// Good: JavaScript で動かすときも、始める前に設定を見る
const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
element.scrollIntoView({ behavior: reduce ? 'auto' : 'smooth' });
```

**出典**:
- [MDN: prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) (MDN Web Docs)
- [Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html) (W3C WAI、WCAG 2.2.2 の条件) ※2026-12-29 確認
- [アニメーション SVG は img タグで動くのか](https://qiita.com/pixnelo/items/d90bcc70d32ae7782cbe) (Qiita pixnelo、`<img>` とインラインの SVG の違い) ※2027-01-01 確認

**バージョン**: Chrome 74+, Firefox 63+, Safari 10.1+
**確信度**: 高
**最終更新**: 2027-01-01

---

### 9. 表のデータは `<table>` で組む

行と列に意味があるデータは、`<table>` と `<th scope>` で書く。`div` を CSS Grid で並べて、表に見せない。

**根拠**:
- `<th scope>` があると、スクリーンリーダーがセルと一緒に見出しを読み、行や列に沿って移動できる
- `div` に `role="table"` などを付ける方法もあるが、行・見出し・セルの役割をすべて自分で保つ必要がある
- ARIA を見ない変換（HTML からテキストや Markdown への変換）では、`div` の表は行と列の対応を失う
- `role="grid"` は、矢印キーでセルを移動する部品のためのもの。読むだけの表には使わない
- 配置のためだけに `<table>` を使わない

**コード例**:
```html
<!-- Good -->
<table>
  <caption>料金プラン</caption>
  <thead>
    <tr><th scope="col">プラン</th><th scope="col">月額</th><th scope="col">容量</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">Pro</th><td>1,200円</td><td>100GB</td></tr>
  </tbody>
</table>

<!-- Bad: 見た目だけの表。値と見出しの対応が伝わらない -->
<div class="grid grid-cols-3">
  <div>プラン</div><div>月額</div><div>容量</div>
  <div>Pro</div><div>1,200円</div><div>100GB</div>
</div>
```

**出典**:
- [Table Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/table/) (W3C WAI、ネイティブの表を優先すること) ※2026-12-29 確認
- [What a div grid quietly loses: measuring the a11y tree and text extraction on the same table](https://dev.to/jangwook_kim_e31e7291ad98/what-a-div-grid-quietly-loses-measuring-the-a11y-tree-and-text-extraction-on-the-same-table-46f) (dev.to jangwook_kim、div+ARIA grid vs 実table のテキスト抽出比較データ 7/7 vs 0/7) ※2026-07-29に実際にfetch成功

**バージョン**: HTML Living Standard
**確信度**: 高
**最終更新**: 2026-12-29

---

### 10. `alt` は画像の役割で決める

画像がリンクやボタンの中身なら、操作の目的を書く。内容を伝える画像なら、周りの文章に足りない情報を書く。装飾や重複なら `alt=""` にする。

**根拠**:
- 次の順に判断する。先に「装飾か」を考えると、リンクの中の唯一の画像を空にして、リンクの名前を失うことがある
  1. リンクやボタンの中で、ほかに名前になる文字がない → 操作の目的を書く
  2. 周りの文章にない情報を伝えている → その情報を書く
  3. 飾り、または隣に同じ内容の文章がある → `alt=""`
- `alt` を省略すると、ファイル名などが読まれることがある。飾りの画像でも `alt=""` を書く
- 自動検査は、`alt` があるかどうかしか分からない。ファイル名、`TODO`、`image` のような値は、文字列の検査で候補として拾い、人が確かめる

**コード例**:
```html
<!-- Good: リンクの中の唯一の画像 → 行き先 -->
<a href="/"><img src="/logo.svg" alt="ホームへ戻る"></a>

<!-- Good: 情報を伝える画像 → 内容 -->
<img src="/sales.png" alt="売上は 4 月の 120 万円から 6 月の 180 万円へ増えた">

<!-- Good: 隣に同じ名前がある → 空 -->
<a href="/users/1"><img src="/u1.png" alt="">山田さん</a>

<!-- Bad: リンクに名前がない -->
<a href="/"><img src="/logo.svg" alt=""></a>

<!-- Bad: 内容が伝わらない -->
<img src="/sales.png" alt="sales.png">
```

**出典**:
- [An alt Decision Tree](https://www.w3.org/WAI/tutorials/images/decision-tree/) (W3C WAI、役割ごとの書き分け) ※2026-12-29 確認
- [Functional Images](https://www.w3.org/WAI/tutorials/images/functional/) (W3C WAI、リンクやボタンの中の画像) ※2026-12-29 確認
- [Your alt text passes automated checks. That doesn't mean it's any good.](https://github.blog/engineering/user-experience/your-alt-text-passes-automated-checks-that-doesnt-mean-its-any-good/) (GitHub Engineering Blog 公式) ※2026-08-24 fetch

**バージョン**: HTML Living Standard
**確信度**: 高
**最終更新**: 2026-12-29

---

### 11. Lighthouse の点数だけでなく、操作後の画面のアクセシビリティツリーも確かめる

Lighthouse のアクセシビリティの点数が高くても、支援技術で目的の操作を終えられるとは限らない。購入や送信など大事な操作は、役割・名前・状態が正しく出ているかを個別に確かめる。

**根拠**:
- Lighthouse の通常の検査は、読み込み直後の画面が対象。メニューやモーダルなど、操作して現れる部分は検査されない
- `div` で作ったボタンは、見た目が正しくても、ツリーにはボタンとして出ない
- axe などの自動検査は CI の必須チェックにし、違反があればマージを止める。開いたモーダルや入力エラーなど、操作した後の状態も検査する
- axe のタグは、WCAG の版ごとに分かれている。`wcag22aa` だけでは、2.2 で増えた項目しか検査されない
- ARIA スナップショットで分かるのは、役割・名前・状態の変化まで。読み上げの順番や通知、キーボードでの完了は別に確かめる
- 受け入れ条件は「自動テストの合格」「WCAG への適合」「主な作業の完了」に分けて書く。W3C も、自動テストと人による評価の両方が必要としている

**コード例**:
```ts
// Good: 操作して現れる部分を開いてから、役割と名前を固定する
await page.getByRole('button', { name: 'カートを見る' }).click();
await expect(page.getByRole('dialog', { name: 'カート' })).toMatchAriaSnapshot(`
  - button "購入を確定する"
`);

// Good: 開いた状態を axe で検査する（import AxeBuilder from '@axe-core/playwright'）
const { violations } = await new AxeBuilder({ page })
  .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'])
  .analyze();
expect(violations).toEqual([]);

// Bad: 見た目はボタンでも、ツリーには役割が出ない
// <div onClick={handleSubmit}>購入を確定する</div>
```

**出典**:
- [Audit the accessibility tree, not only the Lighthouse a11y score](https://dev.to/apogeewatcher/audit-the-accessibility-tree-not-only-the-lighthouse-a11y-score-76e) ※2026-09-13に実際にfetch成功
- [ARIA snapshots](https://playwright.dev/docs/aria-snapshots) (Playwright公式) ※2026-12-29 確認
- [Understanding Conformance](https://github.com/w3c/wcag/blob/main/understanding/conformance.html) (W3C、WCAG 2 Understanding。w3.org に接続できないため公式リポジトリの原稿を取得) ※2026-12-23に実際にfetch成功
- [Playwright: Accessibility testing](https://playwright.dev/docs/accessibility-testing) (Playwright公式、axe と `withTags` の使い方) ※2026-12-30 確認
- [axe-core API: tags](https://github.com/dequelabs/axe-core/blob/develop/doc/API.md#axe-core-tags) (Deque公式、WCAG の版ごとのタグ) ※2026-12-30 確認

**バージョン**: Playwright 1.49+ / @axe-core/playwright 4
**確信度**: 中
**最終更新**: 2026-12-30

---

### 12. OS の文字サイズ設定に追従させるなら `text-scale` を指定し、拡大しても切れないようにする

モバイルのブラウザは、OS の文字サイズ設定を既定ではページに反映しない。`<meta name="text-scale" content="scale">` を置くと、`rem` の基準がその設定に合わせて変わる。

**根拠**:
- ルートの `font-size` を `16px` のように固定すると、設定が `rem` に届かない
- 高さを固定した箱では、大きくなった文字が切れる。`min-height` にして伸びるようにする
- モバイルの拡大率は 200〜300% を超えることがある。指定したら、最大と最小の両方で表示を確かめる
- `env(preferred-text-scale)` と一緒に使うと、拡大が二重にかかる
- 対応しているのは Chrome だけで、ほかのブラウザは無視する

**コード例**:
```html
<!-- Good -->
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="text-scale" content="scale">
<style>
  body { font-size: 1rem; }
  .card { min-height: 10rem; }
</style>

<!-- Bad: 設定が届かず、拡大した文字も切れる -->
<meta name="text-scale" content="scale">
<style>
  :root { font-size: 16px; }
  .card { height: 160px; overflow: hidden; }
</style>
```

**出典**:
- [MDN: `<meta name="text-scale">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/text-scale) (MDN Web Docs、`scale` / `legacy` の意味・推奨手順・`env(preferred-text-scale)` との併用禁止) ※2026-12-19 fetch

**バージョン**: Chrome 146+（Firefox / Safari は未対応）
**確信度**: 高
**最終更新**: 2026-12-29

---

### 13. 見える文字がある要素に、別の内容の `aria-label` を付けない

`aria-label` は説明の追加ではなく、名前の置き換えになる。リンクやボタンに付けると、中の文字は読まれない。見える文字がない、アイコンだけのボタンなどに限って使う。

**根拠**:
- 商品カード全体をリンクにして `aria-label` に商品名を書くと、価格や割引が伝わらない
- 音声で操作する人は、画面に見える文字を読み上げて選ぶ。名前に見える文字が含まれないと反応しない（WCAG 2.5.3）
- 画面に出ないので、文言の変更や翻訳から漏れやすい
- 補足を足したいときは `aria-describedby` を使う
- 役割のない `<div>` や `<span>` に付けても、読まれるとは限らない

**コード例**:
```html
<!-- Good: 見える文字が、そのまま名前になる -->
<article>
  <h3><a href="/products/42">リネンシャツ</a></h3>
  <p>4,980円（5% オフ）</p>
</article>

<!-- Good: 見える文字がないボタンにだけ付ける -->
<button type="button" aria-label="閉じる"><svg aria-hidden="true"></svg></button>

<!-- Bad: 価格と割引が読まれない -->
<a href="/products/42" aria-label="リネンシャツ">
  <h3>リネンシャツ</h3>
  <p>4,980円（5% オフ）</p>
</a>

<!-- Bad: 画面は「氏名」なのに、名前は「お名前」になる -->
<label for="name">氏名</label>
<input id="name" aria-label="お名前">
```

**出典**:
- [Providing Accessible Names and Descriptions](https://github.com/w3c/aria-practices/blob/main/content/practices/names-and-descriptions/names-and-descriptions-practice.html) (W3C WAI APG の原稿、`aria-label` が子孫の内容を隠すこと) ※2026-12-25に実際にfetch成功
- [aria-label - MDN](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) (MDN、使ってよい要素と名前を付けられないロール) ※2026-12-25に実際にfetch成功
- [Understanding Label in Name](https://github.com/w3c/wcag/blob/main/understanding/21/label-in-name.html) (W3C、WCAG 2.5.3 の解説の原稿) ※2026-12-25に実際にfetch成功

**バージョン**: WAI-ARIA 1.2 / WCAG 2.1+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 14. 入力欄を包むカスタム要素には `delegatesFocus: true` を指定する

Shadow DOM の中に入力欄が 1 つある部品では、`attachShadow()` に `delegatesFocus: true` を渡す。`focus()` の上書きで代用しない。

**根拠**:
- 上書きした `focus()` は、ページの JavaScript が呼んだときにしか動かない。`<label>` のクリックや `autofocus` では、内側の入力欄へ移らない
- 移る先は、最初のフォーカスできる要素。複数ある部品では、移したい要素に `autofocus` を付ける
- これで解決するのはフォーカスだけ。入力欄の名前、フォームで送る値、検証は別に実装する。フォーム部品にするなら `ElementInternals` を使う

**コード例**:
```js
// Good: ブラウザが、内側の入力欄へフォーカスを移す
class SearchBox extends HTMLElement {
  constructor() {
    super();
    const root = this.attachShadow({ mode: 'open', delegatesFocus: true });
    root.innerHTML = '<label>検索 <input type="search"></label>';
  }
}
customElements.define('search-box', SearchBox);

// Bad: JavaScript から呼んだときだけ効く
// focus() { this.shadowRoot.querySelector('input').focus(); }
```

**出典**:
- [Element: attachShadow() method](https://developer.mozilla.org/en-US/docs/Web/API/Element/attachShadow) (MDN、`delegatesFocus` の説明) ※2026-12-28に実際にfetch成功
- [ElementInternals: setFormValue()](https://developer.mozilla.org/en-US/docs/Web/API/ElementInternals/setFormValue) (MDN、フォームで送る値の登録) ※2026-12-29 確認
- [Playwright でカスタム要素にフォーカスが当たらない??](https://qiita.com/jsakamoto/items/59194dd707234a04e8e7) (Qiita jsakamoto、3 ブラウザでの比較と Playwright 側の原因・回避策) ※2026-12-28に実際にfetch成功

**バージョン**: Chrome 53+, Firefox 94+, Safari 15+
**確信度**: 高
**最終更新**: 2026-12-29

---

### 15. Shadow DOM の入力欄には、同じ shadow root の中にラベルを置く

入力欄を包むカスタム要素は、ラベルの文字を属性で受け取り、`<label>` も中で描画する。ページ側のラベルを使う必要があるときだけ、`ariaLabelledByElements` で結び付ける。

**根拠**:
- `id` による参照は、同じ shadow root の中しか探さない。中の入力欄の `aria-labelledby` に外のラベルの `id` を書いても、名前は空になる。見た目では気づけない
- `ariaLabelledByElements` には要素そのものを渡す。指せるのは、同じ範囲か外側にある要素だけ。外側から shadow root の中の要素は指せない
- `ariaLabelledByElements` で付くのは名前だけ。外のラベルをクリックしても、入力欄にフォーカスは移らない
- 名前が付いたかは、ブラウザの開発者ツールのアクセシビリティ欄で確かめる。Playwright 1.63 の `getByRole` は、`ariaLabelledByElements` で付けた名前を見つけられない

**コード例**:
```html
<!-- Good: 部品がラベルも持つ -->
<text-field label="氏名"></text-field>

<script>
  class TextField extends HTMLElement {
    connectedCallback() {
      if (this.shadowRoot) return;
      const root = this.attachShadow({ mode: 'open', delegatesFocus: true });
      root.innerHTML = '<label for="field"></label> <input id="field" type="text">';
      root.querySelector('label').textContent = this.getAttribute('label');
    }
  }
  customElements.define('text-field', TextField);
</script>
```

```html
<!-- Good: ページ側のラベルを使うなら、要素を渡す -->
<span id="name-label">氏名</span>
<labelled-field labelledby="name-label"></labelled-field>

<script>
  class LabelledField extends HTMLElement {
    connectedCallback() {
      if (this.shadowRoot) return;
      const root = this.attachShadow({ mode: 'open', delegatesFocus: true });
      root.innerHTML = '<input type="text">';
      const label = this.getRootNode().getElementById(this.getAttribute('labelledby'));
      root.querySelector('input').ariaLabelledByElements = label ? [label] : [];
    }
  }
  customElements.define('labelled-field', LabelledField);
</script>
```

```html
<!-- Bad: 外の id は shadow root の中から見つからず、名前が空になる -->
<span id="email-label">メールアドレス</span>
<broken-field></broken-field>

<script>
  class BrokenField extends HTMLElement {
    connectedCallback() {
      if (this.shadowRoot) return;
      const root = this.attachShadow({ mode: 'open' });
      root.innerHTML = '<input type="email" aria-labelledby="email-label">';
    }
  }
  customElements.define('broken-field', BrokenField);
</script>
```

**出典**:
- [Reflected attributes](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Reflected_attributes) (MDN、`id` の参照と要素の参照で届く範囲の違い) ※2027-01-02 確認
- [Cross-Root ARIA: Accessible Labels in Web Components](https://dev.to/saan1984/cross-root-aria-accessible-labels-in-web-components-2k1h) (dev.to saan1984、直し方の比較) ※2027-01-02 確認

**バージョン**: Chrome 135+、Firefox 136+、Safari 16.4+（`ariaLabelledByElements`）
**確信度**: 高
**最終更新**: 2027-01-02

---
