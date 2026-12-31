# i18n Practices

国際化（Internationalization）と地域化（Localization）に関するベストプラクティス。
ルーティング・メッセージ管理・RTL 対応・日時／数値ローカライズを扱う。

## ファイル構成

- `app-router-i18n.md` — 言語ごとの URL、利用者の言語の判定、next-intl の設定
- `message-catalog.md` — 翻訳メッセージの書き方・キー・型・CI での検査
- `rtl.md` — RTL（右から左）言語対応（論理プロパティ・`dir` 属性・アイコンの反転）
- `localization.md` — `Intl.*` API による日時・数値・通貨・並び順・文字数・期間の表示、文字の正規化

## スコープ

- 関係する仕様: BCP 47, ECMAScript Internationalization API (ECMA-402), Unicode CLDR
- 対象フレームワーク: Next.js App Router。`Intl` とメッセージの書き方は、ほかの環境でも使える
- 翻訳サービス（Crowdin / Lokalise / Phrase）の選定と運用は扱わない
