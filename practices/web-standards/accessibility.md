# アクセシビリティのベストプラクティス

## ルール

### 1. インタラクティブ要素には適切な ARIA 属性を付与する

ネイティブ HTML 要素で表現できないインタラクションには ARIA 属性を使い、
スクリーンリーダーに意味を伝える。ただし「No ARIA is better than bad ARIA」。

**根拠**:
- スクリーンリーダーユーザーがUIの状態（展開/折りたたみ・選択中など）を知れる
- ARIA ロールと属性はアクセシビリティツリーを通じてユーザーに伝わる
- 誤った ARIA の使用はかえってアクセシビリティを損なう

**コード例**:
```tsx
// Accordion（折りたたみパネル）
function AccordionItem({ title, content }: { title: string; content: string }) {
  const [isOpen, setIsOpen] = useState(false);
  const buttonId = useId();
  const contentId = useId();

  return (
    <div>
      <button
        id={buttonId}
        aria-expanded={isOpen}     // 展開状態をスクリーンリーダーに伝える
        aria-controls={contentId}  // 制御する要素を指定
        onClick={() => setIsOpen(v => !v)}
      >
        {title}
      </button>
      {/* region にはアクセシブルネームが必須（名前のない region はランドマークとして扱われない）。
          見出しボタンを aria-labelledby で参照する。名前を付けないなら role="region" 自体を外す（region は任意） */}
      <div id={contentId} role="region" aria-labelledby={buttonId} hidden={!isOpen}>
        {content}
      </div>
    </div>
  );
}
```

他の典型パターン（StatusMessage / alert / aria-live）は [Rule #4](#4-aria-live-リージョンで動的コンテンツの変化をスクリーンリーダーに通知する) を、それ以外は [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) を参照。

**出典**:
- [MDN: ARIA](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA) (MDN Web Docs)
- [WAI-ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) (W3C WAI)
- [APG: Accordion Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/accordion/) (W3C WAI、パネルの `region` は任意で、付けるならボタンを `aria-labelledby` で参照する。同時に開けるパネルが 6 個程度を超えるならランドマークの乱立を避けて `region` を使わない) ※2026-10-25 確認

**バージョン**: ARIA 1.2
**確信度**: 高
**最終更新**: 2026-10-25

---

### 2. キーボードナビゲーションを保証する

すべてのインタラクティブ要素はキーボードで操作できる必要がある。
フォーカス管理と `tabIndex` を適切に使う。

**根拠**:
- キーボードのみで操作するユーザー（運動障害を持つ方など）が利用できる
- スクリーンリーダーはキーボードナビゲーションに依存している
- WCAG 2.1 の Success Criterion 2.1.1（Keyboard）で要求されている

**コード例**:
```tsx
// Bad: onClick のみでキーボード非対応
<div onClick={handleClick} className="card">クリックしてください</div>

// Good: button を使う（Enter/Space でフォーカス時に起動）
<button onClick={handleClick} className="card">クリックしてください</button>

// tabIndex={0}: タブ順序に追加（div を focusable にする最終手段）
// tabIndex={-1}: プログラム的なフォーカスのみ可能（タブ順序から除外）
```

モーダルのフォーカストラップ・Escape キー処理は `<dialog>` + `showModal()` でブラウザが自動的に提供する（[`web-standards/html.md` Rule #4](./html.md) 参照）。手書きの focus trap は `<dialog>` が使えない旧ブラウザ対応時のみ。

**出典**:
- [WCAG 2.1: Keyboard Accessible](https://www.w3.org/TR/WCAG21/#keyboard-accessible) (W3C WCAG)

**バージョン**: WCAG 2.1
**確信度**: 高
**最終更新**: 2026-05-05

---

### 3. 色のみで情報を伝えない。十分なコントラスト比を確保する

情報の伝達に色だけを使わず、テキスト・アイコン・パターンを組み合わせる。
テキストのコントラスト比は WCAG AA 基準（4.5:1）以上を維持する。

**根拠**:
- 色覚特性（色盲）があるユーザーは色の区別が困難な場合がある
- コントラスト比が低いと視力の弱いユーザーがテキストを読めない
- WCAG 2.1 Success Criterion 1.4.1（Use of Color）と 1.4.3（Contrast）で要求される
- コントラスト比の計算式（相対輝度から `(明るい方 + 0.05) / (暗い方 + 0.05)`）は外部ライブラリなしでも実装できる。デザイントークンの検証や lint スクリプトに組み込めば、色の組み合わせを機械的にチェックできる
- **例外**: WCAG のコントラスト比基準を数値上満たしていても、実際の可読性が確保されるとは限らない。ダークモードで明朝体（serif）の本文テキストは、①細い横画が小サイズで潰れる、②irradiation錯視で明るい文字が実際より太く見える、③ `-webkit-font-smoothing: antialiased` がダーク背景では逆に線を細く見せる、という3つの要因が重なり、コントラスト比の数値には出ない読みにくさが生じる。見出しは大きく分量も少ないため影響が小さいが、本文は影響を受けやすい。本文はシステムフォント（sans-serif）を使う、または `font-variation-settings` の `GRAD` 軸でダークモード時のウェイトを調整するなど、コントラスト比の担保とは別の対策が必要
- 実装後に測定すると手戻りが大きい。配色を決定した段階でコントラスト比を測定する運用にすれば、後戻りコストを避けられる。模様やイラスト等の装飾要素はテキストが乗らない位置に配置することも、可読性を優先するための設計判断として有効
- 合否判定は丸める前の比で行う。W3C の Understanding SC 1.4.3 は、計算した比を丸めずに閾値と比べるとしている（4.499:1 は 4.5:1 を満たさない）。`toFixed(2)` や `Math.round(x * 100) / 100` で丸めた値で判定すると 4.495〜4.4999 の色が合格扱いになり、逆に判定だけ生値で行うと「4.50 : 1 なのに FAIL」という表示になる。白背景でこの帯に入る色は 9,074 色あると報告されている（Qiita hashito の全色総当たり）。表示は境目で誤解しないよう切り捨てにする

**コード例**:
```tsx
// Bad: 色のみでエラーを示す
<input className="border-red-500" />  // 色盲のユーザーには分からない

// Good: 色 + アイコン + テキストを組み合わせる
<div>
  <input
    className="border-red-500"
    aria-invalid="true"
    aria-describedby="email-error"
  />
  <p id="email-error" className="text-red-600 flex items-center gap-1">
    <ExclamationIcon aria-hidden="true" />  {/* 装飾的なアイコンは aria-hidden */}
    <span>有効なメールアドレスを入力してください</span>
  </p>
</div>

// 白背景（#ffffff）に対する Tailwind カラーの目安（小数 2 桁で切り捨て）:
// gray-700 (#374151) → 10.30:1 ✓（通常テキストに使用可）
// gray-500 (#6b7280) → 4.83:1 ✓（通常テキストに使用可。ただし 4.5:1 の境界に近く、#f9fafb 等の淡い背景では 4.62:1 まで下がる）
// gray-400 (#9ca3af) → 2.53:1 ✗（装飾的用途のみ）
// blue-600 (#2563eb) → 5.16:1 ✓（リンクに使用可）

// コントラスト比は丸めずに返す（WCAG 2.2 の相対輝度の定義どおり）
const toLinear = (c: number) => {
  const v = c / 255;
  return v <= 0.04045 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4;
};
const luminance = (hex: string) => {
  const [r, g, b] = [1, 3, 5].map((i) => toLinear(parseInt(hex.slice(i, i + 2), 16)));
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
};
const contrastRatio = (fg: string, bg: string) => {
  const [hi, lo] = [luminance(fg), luminance(bg)].sort((x, y) => y - x);
  return (hi + 0.05) / (lo + 0.05);
};
const ratio = contrastRatio('#358282', '#ffffff'); // 4.4998…

// Bad: 丸めた値で判定する（4.50 として合格になる）
const passesAABad = Number(ratio.toFixed(2)) >= 4.5;
// Good: 判定は生の値、表示は切り捨て
const passesAA = ratio >= 4.5; // false
const label = `${(Math.floor(ratio * 100) / 100).toFixed(2)} : 1`; // "4.49 : 1"

// デザイントークンは「サーフェス色」と「その上に乗るテキスト色」をペアで定義し、
// 個別コンポーネントが自己判断でテキスト色を選ばないようにする
:root {
  --color-primary: #2563eb;
  --color-on-primary: #ffffff;    /* primary の上は常にこの色 → 4.5:1 を機械的に担保 */
  --color-danger: #dc2626;
  --color-on-danger: #ffffff;
  --color-disabled-bg: #e5e7eb;
  --color-disabled-text: #9ca3af; /* WCAG は無効化 UI のコントラスト例外を認めるが、乱用しない */
}
```

**出典**:
- [WCAG 2.1: Use of Color](https://www.w3.org/TR/WCAG21/#use-of-color) (W3C WCAG)
- [WCAG 2.1: Contrast (Minimum)](https://www.w3.org/TR/WCAG21/#contrast-minimum) (W3C WCAG)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) (WebAIM)
- [Why Good-Looking Colors Can Still Fail WCAG Contrast](https://dev.to/hasansarwer/why-good-looking-colors-can-still-fail-wcag-contrast-3kh7) (dev.to、`--color-X`/`--color-on-X` のペア型デザイントークンで無効化UIの例外も含めて機械的に担保する運用) ※2026-07-14に実際にfetch成功

> "WCAG 2.2 Success Criterion 1.4.3 requires text and images of text to have at least 4.5:1 contrast, with a lower 3:1 threshold for large-scale text."
> ([Why Good-Looking Colors Can Still Fail WCAG Contrast](https://dev.to/hasansarwer/why-good-looking-colors-can-still-fail-wcag-contrast-3kh7), dev.to, セクション "What contrast ratio means") ※2026-07-14に実際にfetch成功
- [HEX/RGB/HSL変換とWCAGコントラスト比をライブラリなしで実装する](https://zenn.dev/a1221/articles/color-utils-introduction) (Zenn、外部ライブラリなしでの相対輝度・コントラスト比の TypeScript 実装例) ※2026-07-27 fetch

> "const brightest = Math.max(lum1, lum2); const darkest = Math.min(lum1, lum2); return Math.round(((brightest + 0.05) / (darkest + 0.05)) * 100) / 100;"
> ([HEX/RGB/HSL変換とWCAGコントラスト比をライブラリなしで実装する](https://zenn.dev/a1221/articles/color-utils-introduction), Zenn, セクション "ステップ2：コントラスト比") ※2026-07-27に実際にfetch成功
>
> ※ この実装は比を小数 2 桁に丸めて返すため、戻り値をそのまま 4.5 / 3 と比べると境界の色を合格扱いにする。閾値判定には丸める前の値を使う（根拠の「合否判定は丸める前の比で行う」を参照。2026-11-13 追記）

> "見出しは大きいので細い線が保つし、量が少ないので滲みも問題にならない。本文は逆です。"
> ([ダークモードで明朝体の本文が読みにくくなる理由——コントラスト比には出ない](https://zenn.dev/matsutake_prgrm/articles/mincho-dark-mode-readability), Zenn, セクション本文) ※2026-08-19に実際にfetch成功

- [ダークモードで明朝体の本文が読みにくくなる理由——コントラスト比には出ない](https://zenn.dev/matsutake_prgrm/articles/mincho-dark-mode-readability) (Zenn、細線消失・irradiation錯視・font-smoothingの3要因とfont-variation-settings GRAD軸による対策) ※2026-08-19 fetch
- [空色のヘッダに白抜き文字を置いてはいけない — コントラスト比の計算](https://zenn.dev/kodomo_news/articles/56-header-contrast) (Zenn、配色決定時点での測定運用と装飾要素の配置による可読性確保) ※2026-09-05に実際にfetch成功
- [Understanding Success Criterion 1.4.3: Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) (W3C WAI 公式、閾値判定で計算値を丸めない) ※2026-11-13に実際にfetch成功（AllOrigins raw 経由）
  > "the computed values should not be rounded (e.g., 4.499:1 would not meet the 4.5:1 threshold)."
  > (セクション "Intent")
- [コントラスト比「4.50 : 1」なのに AA は FAIL だった。白背景で同じことが起きる色は 9,074 色ある](https://qiita.com/hashito/items/cc71501bb5371daf870e) (Qiita hashito、`toFixed(2)` 表示と生値判定のずれ・境界帯の色数) ※2026-11-13に実際にfetch成功
  > "でも判定は丸める前の値で 4.5 と比べているので FAIL です。"
  > (セクション "結論")

> "明るい背景に白を置くと、明度の差が小さくなります"
> ([空色のヘッダに白抜き文字を置いてはいけない — コントラスト比の計算](https://zenn.dev/kodomo_news/articles/56-header-contrast), Zenn, セクション "明るい色の上には暗い文字") ※2026-09-05に実際にfetch成功

**バージョン**: WCAG 2.1 / 2.2
**確信度**: 高
**最終更新**: 2026-11-13

---

### 4. `aria-live` リージョンで動的コンテンツの変化をスクリーンリーダーに通知する

Ajax通信結果・フォームバリデーション・進捗状況など、DOM が動的に更新される箇所には
`aria-live` リージョンを適切に配置し、視覚的変化をスクリーンリーダーに伝える。
DOM を変えずに読み上げだけ起こしたい通知には `ariaNotify()` も使えるが、未対応ブラウザ向けに常設リージョンへのフォールバックを残す。

**根拠**:
- スクリーンリーダーは、フォーカスの外で起きた動的な更新を自動では通知しない（ブラウズモードで後から読みに行けば読めるが、更新に気付けない）。WCAG 2.1 SC 4.1.3 Status Messages はこの種のプログラム的通知を要求する
- `aria-live="polite"` は現在の読み上げ完了後に通知し、`aria-live="assertive"` は即座に割り込む。`assertive` の過剰使用は読み上げ中断で体験を損なう
- `aria-atomic="true"` を設定するとリージョン全体を一括で読み上げ、部分更新の誤読を防ぐ
- ライブリージョンはページ初期読み込み時から DOM に存在させ、後から追加しない（追加されたリージョンは無視するブラウザがある）
- AIチャットのようなトークンストリーミングUIでは、生成中に逐次通知すると読み上げが連続で中断される。ストリーミング中は `aria-live` の通知を抑制し、生成完了時にまとめて1回だけ知らせる設計にする（`role="log"` も長い会話ログの継続的更新に有効）
- DOM を変えずに読み上げだけ起こしたい通知（保存完了など）は `Element.ariaNotify()` / `Document.ariaNotify()` を使える（2026-09-14 に Baseline Newly available。Chrome / Edge 141・Firefox 150・Safari 27）。`priority: 'high'` は `assertive`、既定の `'normal'` は `polite` に相当するが、`aria-live` の通知のほうが優先され、複数の通知が順に読まれる保証はなく、`aria-notify` Permissions Policy で止められると黙って失敗する。Baseline 以前のブラウザも対象なら機能検出して、常設のライブリージョンにフォールバックする
- 一覧の絞り込みでは、件数の通知とあわせてフォーカスの行き先も決める。絞り込みボタンを、差し替える一覧の外側に置けば、一覧を再描画してもフォーカスは `<body>` に落ちない。「条件をクリア」のように押すと消えるボタンは、消す前に残る要素へフォーカスを移す。操作していた要素が残るなら、結果の一覧へフォーカスを動かさず通知だけにする（続けて条件を変える人を操作の途中で連れ出してしまうため）
- 「保存中」のトーストを書き換えて結果を伝える方式は、書き換える通知がもう無いと失敗が伝わらない。Nuxt UI 4.13.3 の `toast.promise()` では、保存中の通知を閉じた場合と、6 件以上続けて保存して上限（5 件）で押し出された場合に、失敗しても何も表示されなかったと報告されている。同じ記事では、通知の中身を書き換えても VoiceOver で失敗が読まれず、Reka UI 2.12.0 に上げたうえで結果を新しい通知として出すと読まれた。結果は新しい通知で出し、失敗は自動で消さず、画面内（入力欄のそばなど）にも残す

**コード例**:
```tsx
// Good: ライブリージョンをレイアウト時から DOM に配置
function App() {
  const [announcement, setAnnouncement] = useState('');

  return (
    <>
      {/* 常に DOM に存在させる（後から追加すると読み上げられないことがある）。sr-only で視覚的には非表示 */}
      <div
        role="status"
        aria-live="polite"
        aria-atomic="true"
        className="sr-only"
      >
        {announcement}
      </div>
      <SearchPage onSearchComplete={(count) =>
        setAnnouncement(`${count}件の結果が見つかりました`)
      } />
    </>
  );
}

// 使い分けの指針
// aria-live="polite"    : 検索結果・保存完了・ページ遷移完了など（割り込み不要）
// aria-live="assertive" : エラー・タイムアウト警告など（即座の通知が必要）
// role="status"         : polite の省略形（aria-live="polite" + aria-atomic="true"）
// role="alert"          : assertive の省略形（aria-live="assertive" + aria-atomic="true"）

// Bad: setTimeout で強引に DOM に追加（初期配置されていないため読まれないことがある）
function BadToast({ message }: { message: string }) {
  return (
    <div aria-live="polite">  {/* 動的に追加されたリージョンは無視されるブラウザがある */}
      {message}
    </div>
  );
}

// DOM を変えない通知は ariaNotify()（未対応ブラウザは常設ライブリージョンへフォールバック）
// 型定義が古い lib.dom でも通るよう optional として扱う
type AriaNotifyDocument = Document & {
  ariaNotify?: (announcement: string, options?: { priority?: 'high' | 'normal' }) => void;
};

function announce(message: string, region: HTMLElement | null) {
  const doc = document as AriaNotifyDocument;
  if (typeof doc.ariaNotify === 'function') {
    doc.ariaNotify(message); // priority 省略時は 'normal'（polite 相当）
  } else if (region) {
    region.textContent = message; // 初期描画から DOM にある role="status" の要素
  }
}

// フォームバリデーションの例
function EmailField() {
  const [error, setError] = useState('');
  return (
    <div>
      <label htmlFor="email">メールアドレス</label>
      <input
        id="email"
        type="email"
        aria-describedby="email-error"
        aria-invalid={error ? 'true' : 'false'}
        onBlur={e => {
          setError(e.target.validity.valid ? '' : '有効なメールアドレスを入力してください');
        }}
      />
      {/* role="alert" で即座に読み上げ */}
      <p id="email-error" role="alert" aria-live="assertive">
        {error}
      </p>
    </div>
  );
}
```

**出典**:
- [MDN: ARIA live regions](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Live_Regions) (MDN Web Docs)
- [WCAG 2.1 SC 4.1.3: Status Messages](https://www.w3.org/TR/WCAG21/#status-messages) (W3C WCAG)
- [WAI-ARIA 1.2: aria-live](https://www.w3.org/TR/wai-aria-1.2/#aria-live) (W3C WAI)
- [Making AI Chatbots Accessible for Screen Reader Users: A Developer Guide](https://medium.com/@marketing_58999/making-ai-chatbots-accessible-for-screen-reader-users-a-developer-guide-8f77a92407d5) (Medium、`role="log"` ライブリージョン・ストリーミング中の通知抑制と完了時の一括通知・NVDA/JAWS/VoiceOverでの実機検証) ※2026-07-29に実際にfetch成功
- [Element: ariaNotify() method](https://developer.mozilla.org/en-US/docs/Web/API/Element/ariaNotify) (MDN、ライブリージョンとの違い・priority の対応・Baseline 2026-09-14・Permissions Policy) ※2026-11-11 fetch
- [Bye, live regions. Hello, ariaNotify()](https://dev.to/micaavigliano/bye-live-regions-hello-arianotify-3843) (DEV Community、ライブリージョンとの対応表と使い分け。ライブリージョンを置き換える段階ではないとの指摘) ※2026-11-11 fetch
- [Focus Management After Filtering: Announcing Results Without Losing the User's Place](https://dev.to/jadeitenotes/focus-management-after-filtering-announcing-results-without-losing-the-users-place-3gp8) (dev.to Ryan Harvey、絞り込み後の件数通知とフォーカスの扱い) ※2026-12-24に実際にfetch成功
  > "Move focus only when the control the user was operating is going away; otherwise leave it alone and use the live region."
  > (セクション "Do not steal focus on every update")
- [Nuxt UI の toast.promise() で、保存の失敗に気づけない 3 つの場合と直し方](https://zenn.dev/annrie/articles/nuxt-ui-toast-promise) (Zenn annrie、進行中の通知を書き換える方式で失敗が伝わらない条件と VoiceOver での確認) ※2026-12-26に実際にfetch成功
  > "書き換える通知がもう無ければ、失敗しても何も出ません。"
  > (セクション "はじめに")

> "An ARIA live region tells the browser to announce dynamic content changes to assistive technology."
> ([Making AI Chatbots Accessible for Screen Reader Users: A Developer Guide](https://medium.com/@marketing_58999/making-ai-chatbots-accessible-for-screen-reader-users-a-developer-guide-8f77a92407d5), セクション "ARIA Live Regions") ※2026-07-29に実際にfetch成功

> "Live regions can only make announcements following changes to the DOM, whereas an ariaNotify() announcement can be made at any time."
> ([Element: ariaNotify() method](https://developer.mozilla.org/en-US/docs/Web/API/Element/ariaNotify), セクション "Description") ※2026-11-11に実際にfetch成功

> "we are far from replacing live regions"
> ([Bye, live regions. Hello, ariaNotify()](https://dev.to/micaavigliano/bye-live-regions-hello-arianotify-3843), 冒頭) ※2026-11-11に実際にfetch成功

**バージョン**: ARIA 1.2 / すべてのモダンブラウザ（`ariaNotify()` は Baseline 2026: Chrome / Edge 141+, Firefox 150+, Safari 27+）
**確信度**: 高
**最終更新**: 2026-12-26

---

### 5. `focus-visible` と Focus Trap でフォーカス体験を最適化する

フォーカスリングは `:focus-visible` で定義し、ブラウザが「フォーカスを示すべき」と判断したときに見せる。
モーダル・ドロワーなどの重畳UIは `<dialog>` + `showModal()` で作り、フォーカスをダイアログ内に閉じ込める。

**根拠**:
- `:focus-visible` はブラウザのヒューリスティックで一致する。キーボード操作によるフォーカスでは一致し、マウスクリックによるボタンのフォーカスでは通常一致しない（テキスト入力欄はマウスでフォーカスしても一致する）
- Focus Trap がないモーダルではユーザーが Tab キーでモーダル外に出てしまい操作不能になる
- WCAG 2.1 SC 2.4.7（Focus Visible）はフォーカスインジケータの視認性を要求する
- モバイルファーストで開発し、タッチデバイスのみで確認していると `:hover` に相当する操作状態が存在しないため、実装漏れに永久に気づけない構造的盲点がある。PC での確認を開発フローに組み込む必要がある
- 独自に `outline: none` を指定する必要は本来ない: モダンブラウザは `:focus-visible` の仕様に沿って、マウスクリック等ポインタ操作によるフォーカスではアウトラインを表示しない挙動を標準で持つ。`:focus { outline: none; }` のようなリセットは `:focus-visible` 未対応環境向けの互換コードでない限り書かない（`:focus-visible` 側で outline を定義し直さないと、キーボードユーザーがフォーカス位置を見失う）
- `<dialog>` を `showModal()` で開くと、ダイアログ外の inert 化・Escape での close・閉じた後のフォーカスの復帰（開く前にフォーカスがあった要素へ戻す）をブラウザが行う。div で自作すると Tab の循環に加えてこれらをすべて実装する必要があり、漏れやすい

**コード例**:
```css
/* Good: :focus のリセットは書かず、:focus-visible のときの見た目だけを定義する */
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
  border-radius: 2px;
}

/* Bad: :focus で outline を消す（:focus-visible を定義し忘れるとキーボードでもリングが消える） */
:focus {
  outline: none;
}
```

```tsx
// Tailwind CSS: focus:outline-none は付けず、focus-visible: のときだけ見た目を変える
<button className="focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-500">
  送信
</button>
```

```tsx
// Good: ドロワーも <dialog> + showModal() で作る
'use client';
import { useEffect, useRef } from 'react';

type DrawerProps = {
  isOpen: boolean;
  onClose: () => void;
  children: React.ReactNode;
};

function Drawer({ isOpen, onClose, children }: DrawerProps) {
  const dialogRef = useRef<HTMLDialogElement>(null);

  useEffect(() => {
    const dialog = dialogRef.current;
    if (!dialog) return;
    // フォーカストラップ・背景の inert 化・Escape での close・フォーカス復帰はブラウザが行う
    if (isOpen && !dialog.open) dialog.showModal();
    if (!isOpen && dialog.open) dialog.close();
  }, [isOpen]);

  return (
    // close イベントは Escape で閉じたときも発火するので、親の状態をここで同期する
    <dialog ref={dialogRef} onClose={onClose} aria-label="メニュー" className="drawer">
      {children}
      <button type="button" onClick={onClose}>閉じる</button>
    </dialog>
  );
}
```

`<dialog>` を使えない事情で div ベースのモーダルを作る場合は、APG の Dialog (Modal) パターンの要件（Tab / Shift+Tab の循環、Escape で閉じる、閉じた後に呼び出し元へフォーカスを戻す、背景を `inert` にする）をすべて満たす必要がある。Tab の循環だけを自作するのではなく、`focus-trap` などの検証済みライブラリを使う。

**出典**:
- [MDN: :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible) (MDN Web Docs)
- [WCAG 2.1 SC 2.4.7: Focus Visible](https://www.w3.org/TR/WCAG21/#focus-visible) (W3C WCAG)
- [WAI-ARIA Authoring Practices: Managing Focus](https://www.w3.org/WAI/ARIA/apg/practices/managing-focus/) (W3C WAI)
- [MDN: `<dialog>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog) (MDN Web Docs、`showModal()` でダイアログ外が inert になり Esc で閉じられること) ※2026-10-25 確認
- [HTML Living Standard: The dialog element](https://html.spec.whatwg.org/multipage/interactive-elements.html#the-dialog-element) (WHATWG、閉じたときに開く前のフォーカス位置へ戻す処理) ※2026-10-25 確認
- [モバイルファーストで作ったらhoverが0件だった——PCで触るまで気づけない欠陥](https://zenn.dev/matsutake_prgrm/articles/mobile-first-hover-focus-blindspot) (Zenn、モバイルファースト開発の構造的盲点と outline:none の要否) ※2026-08-22に実際にfetch成功

**出典引用**:
> "マウスにしかない「押す前」という状態を、スマホで確認している限り、永久に思い出せない"
> ([モバイルファーストで作ったらhoverが0件だった——PCで触るまで気づけない欠陥](https://zenn.dev/matsutake_prgrm/articles/mobile-first-hover-focus-blindspot), セクション "見落としではなく、構造的に気づけない") ※2026-08-22に実際にfetch成功

> "ブラウザが「キーボードで到達した」と判断したときだけ効くので、マウスのクリックではもう出ません"
> ([モバイルファーストで作ったらhoverが0件だった——PCで触るまで気づけない欠陥](https://zenn.dev/matsutake_prgrm/articles/mobile-first-hover-focus-blindspot), セクション "outline-none はそもそも要らなかった") ※2026-08-22に実際にfetch成功

**バージョン**: Chrome 86+, Firefox 85+, Safari 15.4+（:focus-visible）
**確信度**: 高
**最終更新**: 2026-10-25

---

### 6. Skip Link でメインコンテンツへの直接ナビゲーションを提供する

ページ冒頭にメインコンテンツへジャンプする "Skip to main content" リンクを配置する。
通常は視覚的に隠し、Tab キーでフォーカスされた時のみ表示する。

**根拠**:
- キーボードユーザー・スクリーンリーダーユーザーは、ナビゲーションを毎回タブで通り抜けるとページ閲覧コストが極めて高い
- WCAG 2.1 SC 2.4.1（Bypass Blocks）は繰り返しコンテンツをスキップする手段の提供を要求する
- スクリーンリーダーには landmark navigation 機能があるが、すべてのユーザーが使えるわけではないため Skip Link との併用が推奨される
- 視覚的に常時表示する必要はなく、フォーカス時のみ表示することでデザインを損なわない

**コード例**:
```tsx
// app/layout.tsx (Next.js)
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ja">
      <body>
        {/* Skip Link はページ最上部の最初のフォーカス可能要素 */}
        <a
          href="#main-content"
          className="
            sr-only
            focus:not-sr-only
            focus:fixed focus:top-2 focus:left-2 focus:z-50
            focus:bg-white focus:text-black focus:px-4 focus:py-2
            focus:ring-2 focus:ring-blue-500 focus:rounded
          "
        >
          メインコンテンツへスキップ
        </a>

        <header>
          <nav aria-label="メインナビゲーション">
            {/* 多数のリンク */}
          </nav>
        </header>

        {/* tabIndex={-1} で プログラム的にフォーカスを移せるようにする */}
        <main id="main-content" tabIndex={-1}>
          {children}
        </main>
      </body>
    </html>
  );
}

// Tailwind の sr-only ユーティリティ相当（自前で書く場合）
/*
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
*/
```

**配置原則**:
- 最初のフォーカス可能要素として配置する（`<body>` 直下が望ましい）
- 複数の主要ランドマーク（メインコンテンツ・検索・主要ナビ）がある場合は Skip Link も複数置く
- ターゲット要素には `tabIndex={-1}` を付け、`#main-content` クリック後に確実にフォーカスを受けられるようにする

**出典**:
- [WCAG 2.1 SC 2.4.1: Bypass Blocks](https://www.w3.org/TR/WCAG21/#bypass-blocks) (W3C WCAG)
- [WebAIM: "Skip Navigation" Links](https://webaim.org/techniques/skipnav/) (WebAIM)
- [MDN: Keyboard accessibility - Skip links](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML#skip_links) (MDN Web Docs)

**バージョン**: WCAG 2.1
**確信度**: 高
**最終更新**: 2026-05-16

---

### 7. タッチターゲットの最小サイズ（24-44 CSS px）を確保する

ボタン・リンク等のインタラクティブ要素は最小 24×24 CSS px（WCAG 2.2 AA）、推奨 44×44 CSS px（WCAG 2.1 AAA / Apple HIG）を確保する。
視覚的なアイコン自体が小さくても、`padding` や `::before` 疑似要素でタップ領域を拡張する。

**根拠**:
- 小さいタップ領域はモバイル・運動機能に制限のあるユーザーが誤タップする原因になる
- WCAG 2.2 SC 2.5.8（Target Size, Minimum）は 24×24 CSS px の最低限を要求する
- WCAG 2.1 SC 2.5.5（Target Size, Enhanced AAA）と Apple HIG は 44×44 CSS px を推奨する
- 例外: 24×24 未満のターゲットでも、各ターゲットのバウンディングボックスの中心に直径 24px の円を置いたとき、その円が他のターゲットや他の小さいターゲットの円と重ならない間隔がある場合（Spacing）。ほかに、同じ機能を満たす別のコントロールがある場合、文中のインラインリンク、サイズを変えていないブラウザのネイティブコントロールなど

**コード例**:
```tsx
// Bad: アイコンボタンが 16×16 px しかなく押しづらい
<button className="size-4">
  <CloseIcon className="size-4" />
</button>

// Good: アイコンは小さくても size-11（44px × 44px）でタップ領域を確保
<button className="inline-flex items-center justify-center size-11 rounded hover:bg-gray-100">
  <CloseIcon className="size-4" aria-hidden="true" />
  <span className="sr-only">閉じる</span>
</button>

// 視覚的に小さくしたい場合は ::before で見えないタップ領域を拡張
// before:inset-[-10px] で上下左右に 10px 広げ、24px → 44px にする。
// アイコンだけのボタンなので aria-label で名前を付け、アイコンは aria-hidden にする
<button
  aria-label="閉じる"
  className="relative size-6 inline-flex items-center justify-center before:absolute before:inset-[-10px] before:content-['']"
>
  <CloseIcon className="size-6" aria-hidden="true" />
</button>

// リンク同士の最小間隔（8px 以上が望ましい）
<nav>
  <ul className="flex gap-2">  {/* gap-2 = 8px */}
    {items.map(item => (
      <li key={item.id}>
        <a href={item.href} className="block px-4 py-3">
          {item.label}
        </a>
      </li>
    ))}
  </ul>
</nav>
```

**配色・コントラストとは別の独立した要件**:
- ボタンが見やすいだけでは不十分。物理的に押せるサイズが必要
- フォーム送信ボタン・モバイル UI で特に重要
- 24×24 以上あれば SC 2.5.8 の間隔の要件はかからない。24px 未満のアイコンボタンにする場合は、中心に置いた直径 24px の円が隣のターゲット（やその円）と重ならない間隔を空ける

**出典**:
- [WCAG 2.2 SC 2.5.8: Target Size (Minimum)](https://www.w3.org/TR/WCAG22/#target-size-minimum) (W3C WCAG、24px 未満のターゲットにだけかかる Spacing の例外) ※2026-10-25 確認
- [WCAG 2.1 SC 2.5.5: Target Size (Enhanced)](https://www.w3.org/TR/WCAG21/#target-size-enhanced) (W3C WCAG)
- [Apple Human Interface Guidelines: Layout](https://developer.apple.com/design/human-interface-guidelines/layout) (Apple)
- [Material Design: Accessibility - Touch targets](https://m3.material.io/foundations/designing/structure#touch-targets) (Google)

**バージョン**: WCAG 2.2
**確信度**: 高
**最終更新**: 2026-10-25

---

### 8. `prefers-reduced-motion` を尊重しつつ、アプリ内で上書き可能なアニメーション設定を提供する

CSS の `@media (prefers-reduced-motion: reduce)` または JS の `matchMedia` でユーザーの「視覚効果を控えめに」設定を検知し、
パララックス・大きなトランジション・自動再生アニメーションを停止または最小化する。
さらに共有デバイスや「OS は通常、このアプリだけ減らしたい」というニーズに対応するため、
アプリ内で OS 設定を上書きできるアニメーション設定 UI を提供する。

**根拠**:
- 前庭障害（vestibular disorder）を持つユーザーは動きの大きいアニメーションで吐き気・めまいを誘発する
- WCAG 2.1 SC 2.3.3（Animation from Interactions）はインタラクション起因のアニメーションを無効化する手段を要求する
- WCAG 2.2 SC 2.2.2（Pause, Stop, Hide）も、自動的に動き続けるコンテンツに一時停止・停止・非表示の手段を要求する点で関連する
- macOS / iOS / Windows / Android すべてに OS レベルの reduce motion 設定が存在し、ブラウザに伝播する
- ホバーフィードバック等の小さなアニメーションは保持してよい。「動きの大きさ」と「持続時間」を抑える
- 共有デバイスでは OS 設定を変更できないケースがある。「OS は全体オフ、このアプリだけオン」または「OS は通常だがこのアプリだけオフ」という個別制御のニーズも存在する
- GSAP では、reduced motion 時に `duration` を `0` にして最後まで飛ばす書き方が公式の `gsap.matchMedia()` の例にもある。複数ステップのタイムラインで全トゥイーンを `0` にしても、中間の値は同じ tick 内で上書きされ、描画されるのは最終状態だけになる（GSAP 3.15.0 で、DOM を使わないオブジェクトの tween で確認）。ただし各トゥイーンの `onUpdate` / `onComplete` などのコールバックは同じ tick 内でまとめて走る。コールバックに副作用がある場合や最終状態だけが要る場合は、タイムラインを作らず `gsap.set()` で最終状態を書き込む方が意図が明確
- reduced motion は「動きの時間」だけでなく「描画の複雑さ」も削減対象に含めて検討する（例: 多層 `backdrop-filter` を1層に減らす等）。動きを止めても計算・描画コストの重い演出が残ると体感の改善が薄い
- reduced-motion 分岐の実装漏れ（早期 return によるデッドコード化等）は grep での「hook を呼んでいるか」チェックだけでは検出できない。`no-preference` / `reduce` 両方の状態をレンダリングするスナップショットテストでカバレッジを検証する

**コード例**:
```tsx
// CSS で全アニメーションを無効化
/* globals.css */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

// より細やかに：特定の演出のみ無効化
.parallax {
  transform: translateY(var(--scroll-y));
  transition: transform 0.6s ease-out;
}
@media (prefers-reduced-motion: reduce) {
  .parallax {
    transform: none;
    transition: none;
  }
}

// Tailwind v3+ の motion-safe / motion-reduce 修飾子
<div className="motion-safe:animate-bounce motion-reduce:animate-none">
  ...
</div>

<button className="
  motion-safe:transition-transform motion-safe:hover:scale-105
  motion-reduce:transition-none
">
  押す
</button>

// JS で検知して制御（Framer Motion 等）
'use client';
import { useReducedMotion, motion } from 'framer-motion';

function AnimatedHero() {
  const shouldReduceMotion = useReducedMotion();

  return (
    <motion.section
      initial={{ opacity: 0, y: shouldReduceMotion ? 0 : 40 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: shouldReduceMotion ? 0 : 0.6 }}
    >
      ...
    </motion.section>
  );
}

// matchMedia で同等処理
const mq = window.matchMedia('(prefers-reduced-motion: reduce)');
if (!mq.matches) {
  // 通常アニメーションを再生
}
mq.addEventListener('change', (e) => {
  // 設定変更時の再描画
});

// アプリ内ユーザー設定（OS 設定を上書き可能）
// "system" = OS 設定に従う / "reduce" = 強制抑制 / "none" = 強制有効
import { atomWithStorage } from 'jotai/utils';
import { useSyncExternalStore } from 'react';

const userMotionPrefAtom = atomWithStorage<'system' | 'reduce' | 'none'>(
  'motion-preference',
  'system', // デフォルトは OS 設定に従う
);

const useSystemReducedMotion = () => {
  return useSyncExternalStore(
    (callback) => {
      const mq = window.matchMedia('(prefers-reduced-motion: reduce)');
      mq.addEventListener('change', callback);
      return () => mq.removeEventListener('change', callback);
    },
    () => window.matchMedia('(prefers-reduced-motion: reduce)').matches,
    // getServerSnapshot: 省略すると SSR 時に例外になる。サーバーと初回 hydration で同じ値を返す
    () => false,
  );
};
```

```css
/* data-motion 属性によるアプリレベルの制御 */
:root[data-motion="true"] .animated {
  animation: none;
  transition: none;
}
```

```ts
import { gsap } from 'gsap';

// Good: 単純な演出なら、公式の gsap.matchMedia() の例と同じく duration を 0 にして最後まで飛ばしてよい
// （描画されるのは最終状態だけ。各トゥイーンのコールバックは同じ tick 内でまとめて走る）
function playCardFlip(el: HTMLElement, reduce: boolean) {
  gsap.timeline()
    .to(el, { rotateY: 90, duration: reduce ? 0 : 0.3 })
    .to(el, { rotateY: 180, duration: reduce ? 0 : 0.3 })
    .to(el, { scale: 1, opacity: 1, duration: reduce ? 0 : 0.3 });
}
```

```ts
import { gsap } from 'gsap';

// Good: コールバックに副作用がある場合や最終状態だけが要る場合は、タイムラインを作らず最終状態を直接書き込む
function playCardFlip(el: HTMLElement, reduce: boolean) {
  if (reduce) {
    gsap.set(el, { rotateY: 180, scale: 1, opacity: 1 }); // 最終状態のみ反映
    return;
  }
  gsap.timeline()
    .to(el, { rotateY: 90, duration: 0.3 })
    .to(el, { rotateY: 180, duration: 0.3 })
    .to(el, { scale: 1, opacity: 1, duration: 0.3 });
}
```

**判断基準（何を「動き」とみなすか）**:
- 大きな移動（>30 CSS px）、回転、スケール、パララックス → 抑制
- 不透明度のフェード（移動なし）、色相変化、3D 効果なしの小さなアイコン揺れ → 保持してよい
- 自動再生動画・GIF → コントロール（一時停止ボタン）を提供

**出典**:
- [MDN: prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) (MDN Web Docs)
- [WCAG 2.1 SC 2.3.3: Animation from Interactions (AAA)](https://www.w3.org/TR/WCAG21/#animation-from-interactions) (W3C WCAG)
- [WebAIM: Designing for Accessibility - Animations](https://webaim.org/articles/seizure/) (WebAIM)
- [web.dev: prefers-reduced-motion](https://web.dev/articles/prefers-reduced-motion) (web.dev)
- [OS設定（prefers-reduced-motion）に縛られないアニメーション制御](https://zenn.dev/10tera/articles/fa82f0617ecf1b) (Zenn、共有デバイス対応・アプリ内設定 UI・useSyncExternalStore + atomWithStorage 実装) ※2026-06-06 fetch
- [prefers-reduced-motion in React: 5 production patterns beyond duration: 0](https://dev.to/axyl1410/prefers-reduced-motion-in-react-5-production-patterns-beyond-duration-0-333m) (dev.to、Medium に同著者が同一内容をクロスポスト、単一ソース扱い。GSAP タイムラインの `gsap.set()` 最終状態パターン・描画複雑さの削減・両 preference 状態のスナップショットテスト。「duration 0 で中間状態が 1 フレームに重なる」はスクロール連動のカードスタックについての著者の推測で、再現は示されていない) ※2026-07-11 fetch
- [GSAP Docs: gsap.matchMedia()](https://gsap.com/docs/v3/GSAP/gsap.matchMedia()/) (GSAP 公式、`prefers-reduced-motion` で分岐する例と `duration: reduceMotion ? 0 : 2, // skip to the end if prefers-reduced-motion`) ※2026-10-25 確認
- [Your AI-generated UI probably breaks prefers-reduced-motion](https://dev.to/kevinfroeba/your-ai-generated-ui-probably-breaks-prefers-reduced-motion-1akh) (dev.to、WCAG 2.2.2 の追加言及。本文の技術的主張は既存出典と重複するため引用は WCAG 条項の追加に留める) ※2026-07-14に実際にfetch成功
- [React: useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore) (React 公式、`getServerSnapshot` を省くとサーバーでのレンダリングが例外になり、サーバーと hydration で同じ値を返す必要があること) ※2026-10-25 確認

> "Shared device usage where OS settings cannot be changed; wanting to disable animations only in one app without affecting the entire system"
> ([OS設定（prefers-reduced-motion）に縛られないアニメーション制御](https://zenn.dev/10tera/articles/fa82f0617ecf1b), セクション "OS設定だけでは足りない理由") ※2026-06-06に実際にfetch成功

> "Set every tween's duration to 0 there and you haven't disabled the animation, you've teleported the DOM through three overlapping states in one frame."
> ([prefers-reduced-motion in React: 5 production patterns beyond duration: 0](https://dev.to/axyl1410/prefers-reduced-motion-in-react-5-production-patterns-beyond-duration-0-333m), セクション "The one-line fix that's wrong more often than it's right") ※2026-07-11に実際にfetch成功

**バージョン**: Chrome 74+, Firefox 63+, Safari 10.1+
**確信度**: 高
**最終更新**: 2026-10-25

---

#### 追加根拠 (2026-05-06) — ルール1「インタラクティブ要素には適切な ARIA 属性を付与する」

新たに以下のドキュメントで「No ARIA is better than bad ARIA」の根拠が定量データで示された:
- [MDN Web Docs: ARIA index](https://raw.githubusercontent.com/mdn/content/main/files/en-us/web/accessibility/aria/index.md) (mdn/content / mainブランチ) ※2026-05-06に実際にfetch成功

WebAIM の調査データが MDN ARIA ページで引用: 「ARIA を使用しているページは ARIA を使用していないページと比較して、41% 多くのアクセシビリティエラーが検出された」。この統計は ARIA 誤用がアクセシビリティを損なうというルールの根拠を定量的に裏付けている。MDN も「まず可能な限りネイティブ HTML 要素を使用し、ARIA はネイティブで表現できないインタラクションのみに適用する」という同じ優先原則を明示している。

**確信度**: 既存（高）→ 高（WebAIM定量データで根拠強化）

---

#### 追加根拠 (2026-05-06) — ルール3「色のみで情報を伝えない。十分なコントラスト比を確保する」

新たに以下の記事でOSレベルのハイコントラスト設定への CSS 対応パターンが示された:
- [モダンCSSでWebの課題をスマートに解決！一歩進んだアクセシビリティ対応テクニック3選](https://zenn.dev/gemcook/articles/css-accessibility-tips3) (Zenn gemcook / 2026) ※2026-05-06に実際にfetch成功

`@media (prefers-contrast: more)` で OS のハイコントラストモードを検知し、テキストカラー・リンクカラー・プレースホルダーを強制的に高コントラスト値に上書きするパターン。`prefers-contrast: more` 対応は WCAG 最低基準（4.5:1）の達成後に行う補助的対応として位置づけられ、低視力ユーザーの OS 設定を尊重する実装になる。WCAG 最低基準を満たしたうえで、さらに高コントラストが必要なユーザー（弱視・老眼等）のために上乗せ対応できる。

**確信度**: 既存（高）→ 高（CSS実装パターン追加）

---

### 9. 比較表・データ一覧は div グリッドではなく `<table>` 要素で組む — ARIA ロールで補ってもテキスト抽出（AI/LLM）では構造が失われる

CSS Grid で div を並べただけの「見た目だけの表」は、視覚的なレイアウトとしては正しく見えても、行と列の対応関係という構造情報を HTML に持たない。`role="table"`・`role="row"`・`role="cell"` などの ARIA ロールを付ければアクセシビリティツリー上は表として扱われ、スクリーンリーダー向けには実表と同等になる（APG も div で組む ARIA の table / grid を正式なパターンとして扱っている）。しかし AI/LLM 検索エンジンなどが行う HTML→テキスト変換は ARIA ロールを見ないため、対応関係が再現できない。表形式のデータはネイティブの `<table>`（`<thead>`/`<tbody>`/`<th scope>`）で実装し、アクセシビリティツリーとテキスト抽出の両方に構造を渡す。

**根拠**:
- ARIA は「アクセシビリティツリー」という単一の消費者だけを対象にした補正であり、`<table>` 要素はそれに加えてテキスト抽出系のツールも含めた、より広い消費者に同時対応する
- div+ARIA grid と実 `<table>` を同一データで比較検証した結果、アクセシビリティツリー上のスコアは同等だった一方、`turndown`（GFM変換）・`html-to-text`（dataTable）等のテキスト抽出では実 `<table>` が 7/7 行を正しく復元できたのに対し、div+ARIA grid は 0/7 だった（英語圏の検証データ）
- 日本語圏の独立した検証でも、div グリッドの比較表を HTML→テキスト変換すると「どの値がどちらの列のものか」という対応関係の印が失われることが確認されている（Zenn 側の検証）
- AI 検索エンジン（LLM ベースの検索・要約）は DOM をそのまま解釈するのではなく、HTML→テキスト/Markdown 変換を経由してから処理するため、この構造欠落は AI/GEO（Generative Engine Optimization）対応に影響する。ARIA ロールすら付けていない div グリッドは、これに加えてアクセシビリティツリー上でも表として扱われない
- `table-fixed` と明示的な列幅指定を併用すると、レイアウトの自由度を保ちながら実表への置き換えが行いやすい

**コード例**:
```tsx
// Bad: 見た目だけの比較表（div + CSS Grid + ARIA ロール）
function ComparisonGrid() {
  return (
    <div className="grid grid-cols-3 gap-2" role="table">
      <div role="row" className="contents">
        <div role="columnheader">プラン</div>
        <div role="columnheader">価格</div>
        <div role="columnheader">ストレージ</div>
      </div>
      <div role="row" className="contents">
        <div role="cell">Pro</div>
        <div role="cell">¥1,200</div>
        <div role="cell">100GB</div>
      </div>
    </div>
  );
  // ARIA ロールによりアクセシビリティツリー上は表として扱われるが、
  // ARIA を見ない HTML→テキスト変換（AI 検索のコンテンツ取得など）では
  // 「Pro」「¥1,200」「100GB」が同じ行に属するという対応関係が再現できない
}

// Good: ネイティブ <table> で構造を保持する
function ComparisonTable() {
  return (
    <table className="table-fixed w-full">
      <thead>
        <tr>
          <th scope="col" className="w-1/3">プラン</th>
          <th scope="col" className="w-1/3">価格</th>
          <th scope="col" className="w-1/3">ストレージ</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row">Pro</th>
          <td>¥1,200</td>
          <td>100GB</td>
        </tr>
      </tbody>
    </table>
  );
  // スクリーンリーダーは th/td の対応関係を正しく読み上げ、
  // AI検索側の HTML→テキスト変換でも行・列の対応関係が失われない
}
```

**出典引用**:
> "消えるのは対応関係です。どの値がどちらの列のものかを示す印が、どこにもない"
> ([比較表を div グリッドで組むと AI 検索に読まれない](https://zenn.dev/nakagawarm/articles/mamepdf-comparison-table-semantics-geo), セクション "なぜ問題なのか：AI は HTML をそのまま読まない") ※2026-07-29に実際にfetch成功

> "ARIA is a corrective aimed at exactly one consumer, the accessibility tree. The table element serves that consumer plus a wider set at the same time."
> ([What a div grid quietly loses: measuring the a11y tree and text extraction on the same table](https://dev.to/jangwook_kim_e31e7291ad98/what-a-div-grid-quietly-loses-measuring-the-a11y-tree-and-text-extraction-on-the-same-table-46f), セクション "The layer role=\"table\" can't reach") ※2026-07-29に実際にfetch成功

**出典**:
- [比較表を div グリッドで組むと AI 検索に読まれない](https://zenn.dev/nakagawarm/articles/mamepdf-comparison-table-semantics-geo) (Zenn nakagawarm) ※2026-07-29に実際にfetch成功
- [What a div grid quietly loses: measuring the a11y tree and text extraction on the same table](https://dev.to/jangwook_kim_e31e7291ad98/what-a-div-grid-quietly-loses-measuring-the-a11y-tree-and-text-extraction-on-the-same-table-46f) (dev.to jangwook_kim、div+ARIA grid vs 実table のテキスト抽出比較データ 7/7 vs 0/7) ※2026-07-29に実際にfetch成功

**バージョン**: HTML Living Standard（`<table>` 要素） / WAI-ARIA 1.2
**確信度**: 高（異なる著者2名がそれぞれ独立の検証データで同じ知見を報告）
**最終更新**: 2026-10-25

---

### 10. alt 属性は「有無」だけでなく、ファイル名・プレースホルダー・汎用語・視覚的重複を機械的に検知し、画像の役割に応じて内容を書き分ける

自動チェックは alt 属性の有無しか検証できず、`alt="IMG_2847.png"` や `alt="image"` のような無意味な文字列も通過してしまう。文字列だけで判定できる決定的ルール（ファイル名・プレースホルダー・汎用語・重複）と、画像内容や周辺文脈（見出し・figcaption・周辺テキスト）を使う推測的な判定を分離し、後者はオプトインの「提案」として扱う設計が有効。重複判定は DOM 順ではなく画面上の視覚的近接性（bounding box）で行う。

**根拠**:
- Web の主要サイトで、画像の4枚に1枚以上が alt 欠落・曖昧・隣接画像からのコピーであるという実態調査がある
- 文字列のみで機械的に検出可能な5パターンを定義できる: 欠落（alt 属性なし）、ファイル名（`hero.png` 等）、プレースホルダー（`TODO`, `tbd`）、媒体名を述べただけの汎用語（`image`, `logo`, `chart`）、視覚的に近い画像間での同一 alt の繰り返し
- 重複検知は「レイアウトの問題であって DOM の問題ではない」。ドキュメント順で判定すると、たまたまコード上隣接しているだけの無関係な画像（例: ヘッダーとフッターのロゴ）を誤検知するため、画面上の視覚的近接性で判定すべき
- 画像内容を見るモデル判定は「decorative → redundant with caption → functional → informative」の順で最初に一致した段階で判定を止める手順にすると、既に十分な alt テキストに無限に改善提案を出し続けることを防げる
- モデル判定はデフォルト無効・オプトインとし、画像URL・リンク先の署名付きトークンやセッションIDの漏洩を防ぐためクエリ文字列とフラグメントを redact してから文脈情報として渡す
- 決定的ルールと推測的（モデル）ルールを明確に分離し、前者は「安く・予測可能・デフォルト有効」、後者は「オプトイン・提案として提示」という異なるデフォルトを与えるべき
- ツールの限界: `aria-label` は評価不可、認証必須の画像は検査不可、SVG/`role="img"`/CSS背景/canvas は非対応、最終的な alt 文言の提案はしない、静音（フラグが立たない）ことはカバレッジの証明にはならない
- 画像の alt とリンクのアクセシブルネームは別々にテストする。E2E で `page.getByRole('link', { name })` をページ全体で数えると、フッターに同じ名前のリンクがあればヘッダーの名前の無いアイコンリンクが残っていても通る。修正対象の領域（`page.locator('header').getByRole(...)`）に絞って検証する、と報告されている

**コード例**:
```
機械的（決定的）に検出できる悪い alt テキストのパターン:
alt 属性なし                        → 欠落
alt=""（空文字）                     → 装飾画像の正しい書き方。欠落とは数えず、
                                       役割判定で decorative にならない画像（リンクやボタン内の唯一の画像など）でだけ問題にする
alt="hero.png" / alt="IMG_2847.jpg" → ファイル名
alt="TODO" / alt="tbd"              → プレースホルダー
alt="image" / alt="logo" / alt="chart" → 媒体名のみ（内容を説明していない）
alt="3/5 stars"（星アイコン5個で同一文字列が繰り返される） → 視覚的に近接した重複

# Bad
alt="image"
# Good
alt="image of the login screen with the SSO button highlighted"
```

画像の役割判定の決定手順（上から順に最初に一致した段階で確定）:
```
1. decorative（装飾的）
2. redundant with a caption（キャプションと重複）
3. functional（機能的・操作対象）
4. informative（情報伝達）
```

**出典引用**:
> "Repetition is a layout problem, not a DOM problem."
> ([Your alt text passes automated checks. That doesn't mean it's any good.](https://github.blog/engineering/user-experience/your-alt-text-passes-automated-checks-that-doesnt-mean-its-any-good/), セクション "Repetition is a layout problem, not a DOM problem") ※2026-08-24に実際にfetch成功

> "The prompt walks four ordered steps, stops at the first that matches, and emits that step's verdict: decorative, redundant with a caption, functional, or informative."
> ([Your alt text passes automated checks. That doesn't mean it's any good.](https://github.blog/engineering/user-experience/your-alt-text-passes-automated-checks-that-doesnt-mean-its-any-good/), セクション "Getting a model to act like a reviewer, not a critic") ※2026-08-24に実際にfetch成功

> "Separate what you can prove from what you can only suspect, and give them different defaults."
> ([Your alt text passes automated checks. That doesn't mean it's any good.](https://github.blog/engineering/user-experience/your-alt-text-passes-automated-checks-that-doesnt-mean-its-any-good/), セクション "What we'd tell you if you're building something similar") ※2026-08-24に実際にfetch成功

**出典**:
- [Your alt text passes automated checks. That doesn't mean it's any good.](https://github.blog/engineering/user-experience/your-alt-text-passes-automated-checks-that-doesnt-mean-its-any-good/) (GitHub Engineering Blog 公式) ※2026-08-24 fetch
- [Your Playwright Test Passed. The Header Link Still Had No Name.](https://dev.to/brainvative/your-playwright-test-passed-the-header-link-still-had-no-name-568f) (dev.to Brainvative、ページ全体の `getByRole` が別の領域の同名リンクで偽陽性になる再現と、領域で絞ったテスト) ※2026-12-20に実際にfetch成功
  > "A URL identifies where a link goes. It doesn't identify which copy of the link a visitor is using."
  > (セクション "Two lists, one component")

**バージョン**: 一般原則（GitHub 公式ブログの alt テキスト自動レビュー設計事例）
**確信度**: 中（GitHub 公式ブログの 1 記事）
**最終更新**: 2026-12-20

---

### 11. Lighthouse の a11y スコアだけでなく、アクセシビリティツリーを直接監査する

Lighthouse の accessibility スコアが緑でも、スクリーンリーダーや AI エージェントが実際にタスクを完了できる保証にはならない。ロール・アクセシブルネーム・状態から成るアクセシビリティツリーはスコアとは別物であり、重要な操作導線（決済ボタン等）では個別に監査する必要がある。`div` で組んだクリック可能要素は見た目上は問題なくても、名前を持たずツリー上に存在しない・または匿名のコントロールとしてしか現れないことがある。

**根拠**:
- 色コントラストやラベル監査に合格していても、肝心の購入・送信ボタンが無名のコントロールのままというケースが起こりうる
- Lighthouse（navigation モード）は読み込み直後のページを監査するため、操作して初めて現れる UI（メニュー・モーダル・決済フローの後半など）は監査の対象にならない
- WCAG に適合していても、利用者が目的を達成できるとは限らない。W3C は、達成基準の確認には自動テストと人による評価の両方が要るとし、それとは別に、障害のある利用者を含むユーザビリティテストを勧めている。受け入れ条件は「自動テストの合格」「WCAG 適合」「主要タスクの完了」に分けて書く。たとえば 128 項目の登録フォームは、全項目にラベルがあって適合していても、入力量そのものが完了の障壁になりうる（記事の架空の事例）

**コード例**:
```ts
// Good: Playwright の ARIA スナップショットをCIのベースラインとして固定し、
// アクセシビリティツリーの意図しない変化を検知する
await expect(page.locator('#checkout-cta')).toMatchAriaSnapshot(`
  - button "Complete purchase"
`);

// Bad: クリックハンドラだけ付けた div をボタン代わりに使う
// <div onClick={handleSubmit}>Complete purchase</div>
// → 見た目のレビューは通るが、アクセシビリティツリー上では無名のまま
```

**出典引用**:
> "A pricing call to action built as a clickable div with no name may look perfect in a design review and still be absent or anonymous in the tree."
> ([Audit the accessibility tree, not only the Lighthouse a11y score](https://dev.to/apogeewatcher/audit-the-accessibility-tree-not-only-the-lighthouse-a11y-score-76e), セクション "Lighthouse score vs. tree") ※2026-09-13に実際にfetch成功

> "A page can pass colour-contrast and label audits while the primary checkout button remains a nameless control"
> ([Audit the accessibility tree, not only the Lighthouse a11y score](https://dev.to/apogeewatcher/audit-the-accessibility-tree-not-only-the-lighthouse-a11y-score-76e), セクション "Lighthouse score vs. tree") ※2026-09-13に実際にfetch成功

**出典**:
- [Understanding Conformance](https://github.com/w3c/wcag/blob/main/understanding/conformance.html) (W3C、WCAG 2 Understanding。w3.org に接続できないため公式リポジトリの原稿を取得) ※2026-12-23に実際にfetch成功
  > "Although content may satisfy all success criteria, the content may not always be usable by people with a wide variety of disabilities."
  > (セクション "Understanding Conformance")
- [WCAG 2.2 AAに適合した128項目のフォームは、アクセシブルなのか？](https://qiita.com/tomokusaba/items/d8cd301122cc7e046cb8) (Qiita tomokusaba、自動テスト・WCAG 適合・タスク達成を分けた検収の整理) ※2026-12-23に実際にfetch成功
  > "WCAG 適合は検収で外してよい要素ではありません。しかし、適合がサービスの目的を代替することはありません。"
  > (セクション "何を検収すべきだったのか？")

**バージョン**: Playwright（ARIA snapshots 機能）
**確信度**: 中（公式機能の検証記事、単独ソースのパターン1c採用）
**最終更新**: 2026-12-23

---

### 12. OS の文字サイズ設定に追従させるなら `<meta name="text-scale" content="scale">` で opt-in し、ルートの `font-size` を px で固定せず、最大・最小の文字サイズでレイアウトを検証する

`rem` で組んでいても、モバイルのブラウザは既定では OS の文字サイズ設定をルートの `font-size` に反映しない。`<meta name="text-scale" content="scale">` を `<head>` に置くと、`<html>` の初期 `font-size`（`rem` の基準）が OS / ブラウザの文字サイズ設定に比例して拡縮される。opt-in する前提として、`:root` の `font-size` を `16px` のような絶対値で上書きせず、文字まわりの寸法を `rem` / `em` / キーワードで指定し、拡大時に固定高さのコンテナからはみ出さないことを確かめる。

**根拠**:
- MDN: `content="scale"` はルート要素の初期 `font-size` を OS とブラウザの文字サイズ設定に比例させ、モバイルの text auto-sizing などブラウザ独自の補正を無効にする。`legacy`（既定）は meta を書かないのと同じで、OS の設定は無視される
- MDN: opt-in したら、対象プラットフォームの最大の文字拡大率まで表示が崩れないことを検証する必要がある（モバイルでは 200% から 300% 超）。拡大時ははみ出し・重なり・横スクロールが出やすい
- MDN: `env(preferred-text-scale)` より meta を推奨し、両方を併用すると拡縮が二重にかかるため一緒に使わない
- 2026-12 時点で MDN は Limited availability / Experimental と表示している。dev.to の記事（Kilian Valkhof の HTMHell Advent 記事の紹介）は、効くのはモバイルの Chromium 系だけで、Safari / Firefox は meta を無視し、デスクトップの Chromium も挙動を変えないと報告している。未対応ブラウザでは何も起きないので、効くブラウザで崩れないかが検証対象になる
- 同記事は Appt の調査として、iOS・Android ともに約 26% の利用者が既定の文字サイズを大きくし、約 10% が小さくしていると紹介している

**コード例**:
```html
<!-- Good: opt-in し、ルートの font-size はブラウザ既定（medium）のままにする -->
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="text-scale" content="scale" />
</head>
<style>
  /* :root { font-size: 16px; } は書かない */
  body { font-size: 1rem; }
  h2 { font-size: 1.5rem; }
  .card { min-height: 10rem; } /* height で固定せず、拡大時に伸びるようにする */
</style>

<!-- Bad: opt-in しながらルートを px で固定する → OS の設定が rem に届かない -->
<meta name="text-scale" content="scale" />
<style>
  :root { font-size: 16px; }
  .card { height: 160px; overflow: hidden; } /* 拡大した見出しが切れる */
</style>
```

**アンチパターン**:
- `<meta name="text-scale" content="scale">` と `env(preferred-text-scale)` を併用する（拡縮が二重にかかる）
- 検証せずに opt-in する。対応していないことを明示するなら `content="legacy"` を書き、対応作業の TODO として残す（同記事の紹介する Valkhof の提案）

**出典引用**:
> "This typically ranges from 200% to over 300% on mobile platforms, with some accessibility features enabling even larger text scaling."
> ([MDN: `<meta name="text-scale">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/text-scale), 冒頭の Warning) ※2026-12-19に実際にfetch成功

> "Avoid using both features together, as text scaling may be applied twice"
> ([MDN: `<meta name="text-scale">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/text-scale), セクション "<meta name="text-scale"> versus env(preferred-text-scale)") ※2026-12-19に実際にfetch成功

> "Safari and Firefox ignore the meta tag, and desktop Chromium doesn't change its behavior based on it."
> ([Your rems never followed the phone's text size. The text-scale meta tag is the opt-in](https://dev.to/leobaniak/your-rems-never-followed-the-phones-text-size-the-text-scale-meta-tag-is-the-opt-in-3l19), セクション "Who's listening today") ※2026-12-19に実際にfetch成功

**出典**:
- [MDN: `<meta name="text-scale">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/text-scale) (MDN Web Docs、`scale` / `legacy` の意味・推奨手順・`env(preferred-text-scale)` との併用禁止) ※2026-12-19 fetch
- [Your rems never followed the phone's text size. The text-scale meta tag is the opt-in](https://dev.to/leobaniak/your-rems-never-followed-the-phones-text-size-the-text-scale-meta-tag-is-the-opt-in-3l19) (dev.to Leo、対応ブラウザの現状と Android での検証手順) ※2026-12-19 fetch

**バージョン**: Chromium 系モバイルブラウザ（2026-12 時点。Safari / Firefox は未対応と報告、MDN は Experimental 表示）
**確信度**: 高
**最終更新**: 2026-12-19

---

### 13. 見えているテキストや `<label>` がある要素に `aria-label` を足さない — 足すのではなく置き換わり、中の価格などが読み上げから消える

`aria-label` は補足ではなく、アクセシブルネームの上書きになる。リンクやボタンのように中身から名前が決まる要素に付けると、中のテキストは支援技術に伝わらなくなる。
名前には見えているテキストを使い、`aria-label` はアイコンだけのボタンのように、参照できるテキストが画面に無い場合に限る。

**根拠**:
- W3C の APG は、中身から名前が決まるロールの要素に `aria-label` を付けると子孫の内容が支援技術の利用者から隠れるとし、まれな場合を除いて避けるよう強く勧めている
- MDN は、見えるテキストがあるなら `aria-labelledby` を使うよう案内し、`div` / `span` などの generic・段落・強調などを、名前を付けられないロールとして挙げている
- `<label>` のある入力欄に別の文言の `aria-label` を足すと、名前は `aria-label` の側になる。画面の文言を声に出して操作する利用者には反応せず、WCAG 2.5.3 Label in Name（レベル A）に反する
- 画面に出ない文字列なので、表示側の文言を変えたときに取り残される（記事が紹介する監査の実例: 壊れた変数、別の言語、古い文言）
- 商品カード全体を `<a>` で囲み、長すぎる名前を `aria-label` で短くすると、価格や割引が読まれなくなる。リンクの中身を商品名だけにし、クリック範囲は疑似要素で広げる

**コード例**:
```html
<!-- Good: 名前は見えているテキスト。クリック範囲は疑似要素でカード全体に広げる -->
<article class="card">
  <h3><a class="card-link" href="/products/42">リネンシャツ</a></h3>
  <p>4,980円 <span>5%オフ</span></p>
</article>

<!-- Good: 見えるテキストが無いボタンだけ aria-label で名前を付ける -->
<button type="button" aria-label="閉じる"><svg aria-hidden="true"><!-- ... --></svg></button>

<!-- Bad: リンクの名前が「リネンシャツ」だけになり、価格と割引が伝わらない -->
<a href="/products/42" aria-label="リネンシャツ">
  <h3>リネンシャツ</h3>
  <p>4,980円 <span>5%オフ</span></p>
</a>

<!-- Bad: 画面は「氏名」なのに、名前は「お名前」になる -->
<label for="name">氏名</label>
<input id="name" aria-label="お名前">
```

```css
.card { position: relative; }
.card-link::after { content: ""; position: absolute; inset: 0; }
```

**アンチパターン**:
- ロールの無い `<div>` / `<span>` に `aria-label` を付ける。開発者ツールのツリーに名前が出ても、読み上げられるとは限らない（記事の説明）

**出典引用**:
> "It is strongly recommended to avoid using aria-label to override content of one of these elements except in rare circumstances where hiding content from assistive technology users is beneficial."
> ([Providing Accessible Names and Descriptions](https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/), セクション "Naming with a String Attribute Via aria-label"。w3.org に接続できないため公式リポジトリの原稿を取得) ※2026-12-25に実際にfetch成功

> "If there is visible text that labels an element, use aria-labelledby instead."
> ([aria-label - MDN](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label), セクション "Description") ※2026-12-25に実際にfetch成功

**出典**:
- [Providing Accessible Names and Descriptions](https://github.com/w3c/aria-practices/blob/main/content/practices/names-and-descriptions/names-and-descriptions-practice.html) (W3C WAI APG の原稿、`aria-label` が子孫の内容を隠すこと) ※2026-12-25に実際にfetch成功
- [aria-label - MDN](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) (MDN、使ってよい要素と名前を付けられないロール) ※2026-12-25に実際にfetch成功
- [Understanding Label in Name](https://github.com/w3c/wcag/blob/main/understanding/21/label-in-name.html) (W3C、WCAG 2.5.3 の解説の原稿) ※2026-12-25に実際にfetch成功
- [aria-label doesn't add a label. It replaces the one you had](https://dev.to/leobaniak/aria-label-doesnt-add-a-label-it-replaces-the-one-you-had-20ef) (dev.to Leo、HTMHell Advent Calendar の Heather Migliorisi の記事の紹介。商品カードの例と監査で見つかった中身) ※2026-12-25に実際にfetch成功
  > "the label now overrides everything inside the link"
  > (セクション "The card that ate its own content")

**バージョン**: WAI-ARIA 1.2 / WCAG 2.1+
**確信度**: 高（W3C APG と MDN。上の入力欄とリンクの名前は Chromium 159 の ARIA スナップショットで確認。スクリーンリーダーでは試していない）
**最終更新**: 2026-12-25

---

### 14. 入力欄を 1 つ包むカスタム要素は `focus()` を上書きせず、`attachShadow()` に `delegatesFocus: true` を渡す

`focus()` の上書きは、ページの JavaScript が呼んだときにしか効かない。`<label>` のクリックや `autofocus` のようにブラウザ自身がフォーカスを移す処理では呼ばれず、内側の入力欄にフォーカスが届かない。`delegatesFocus: true` はブラウザ標準の仕組みなので、どの経路でも内側へ移る。
E2E テストの `focus` が効かないときも、テスト側の回避策より先にここを直す。

**根拠**:
- MDN は `delegatesFocus` を、カスタム要素のフォーカスの問題を緩和する指定と説明している。フォーカスできない部分をクリックすると、Shadow DOM 内の最初のフォーカス可能な要素に移る
- Chromium 159 で比べると、`focus()` を上書きした要素は `<label>` のクリックで入力欄に移らず、`delegatesFocus: true` の要素は移った（どちらも `formAssociated = true`）
- Playwright の `page.focus()` / `pressSequentially()` も、上書きした `focus()` を呼ばない。ページとは別の実行環境で標準の `focus()` を呼ぶため、エラーも出ずに入力が消える（Playwright のソースと、Playwright + Chromium 159 での再現で確認）
- 記事の検証では、`autofocus`・要素内の説明文のクリックでも同じ差が Chromium・Firefox・WebKit で出た

**コード例**:
```js
// Good: ブラウザがフォーカスを内側へ移す
class CustomInput extends HTMLElement {
  static formAssociated = true; // <label for> と関連付ける
  constructor() {
    super();
    this.attachShadow({ mode: 'open', delegatesFocus: true });
    this.shadowRoot.append(document.createElement('input'));
  }
}
customElements.define('custom-input', CustomInput);

// Bad: ページの JavaScript から呼んだときだけ効く
// focus() { this.input.focus(); }
```

```ts
// 要素側を直せないときのテスト側の回避策（Playwright）
await page.locator('#name input').focus(); // open な Shadow DOM なら内側を直接指定する
await page.locator('#name').evaluate((el: HTMLElement) => el.focus()); // 上書きした focus() を呼ぶ
```

**向かない場合**:
- 移る先は最初のフォーカス可能な要素。ラジオグループのように「選択中の項目」へ移したい部品では、移したい要素に `autofocus` を付ける
- リンクやボタンが複数あるカードでは、説明文のクリックでもフォーカスが動くので使わない

**出典引用**:
> "A boolean that, when set to true, specifies behavior that mitigates custom element issues around focusability."
> ([Element: attachShadow() method](https://developer.mozilla.org/en-US/docs/Web/API/Element/attachShadow), セクション "Parameters") ※2026-12-28に実際にfetch成功

> "上書きした focus() が呼ばれるのは、ページの JavaScript が focus() を呼んだときだけで、ブラウザ自身がフォーカスを移す処理では呼ばれないのです。"
> ([Playwright でカスタム要素にフォーカスが当たらない??](https://qiita.com/jsakamoto/items/59194dd707234a04e8e7), セクション "focus() の上書きだけだと困ること") ※2026-12-28に実際にfetch成功

**出典**:
- [Element: attachShadow() method](https://developer.mozilla.org/en-US/docs/Web/API/Element/attachShadow) (MDN、`delegatesFocus` の説明) ※2026-12-28に実際にfetch成功
- [Playwright でカスタム要素にフォーカスが当たらない??](https://qiita.com/jsakamoto/items/59194dd707234a04e8e7) (Qiita jsakamoto、3 ブラウザでの比較と Playwright 側の原因・回避策) ※2026-12-28に実際にfetch成功
- [microsoft/playwright `dom.ts`](https://github.com/microsoft/playwright/blob/main/packages/playwright-core/src/server/dom.ts) (Playwright のソース、`_focus` が別の実行環境で動く) ※2026-12-28に実際にfetch成功

**バージョン**: Shadow DOM v1（`delegatesFocus`）
**確信度**: 高（MDN と Chromium 159 での確認。Firefox・WebKit の結果は 1 記事の検証）
**最終更新**: 2026-12-28

---
