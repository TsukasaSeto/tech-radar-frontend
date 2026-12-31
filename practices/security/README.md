# Security Practices

フロントエンドセキュリティに関するベストプラクティス。
CSP・XSS・認証トークン管理・シークレット管理・依存セキュリティ・マイクロフロントエンドの信頼境界を扱う。

## ファイル構成

- `csp.md` — Content Security Policy（CSP）の設計、段階導入、Next.js での nonce
- `xss.md` — クロスサイトスクリプティング対策（DOMPurify / URL の検証 / JSON 埋め込み / Trusted Types）
- `auth-token-storage.md` — トークン保存（HttpOnly Cookie / Refresh Rotation / CSRF / DPoP / JWT の失効 / PKCE / パスワード再設定）
- `secret-management.md` — 環境変数・保管場所・Secret Manager・成果物の走査・CI の秘密
- `dependency-security.md` — 監査・自動更新・インストール時の守り・SBOM・外部スクリプト・エージェントスキル
- `micro-frontend.md` — マイクロフロントエンドの実行時の信頼境界（合成方式 / リモートコード制御 / postMessage・認可）

## スコープ

フロントエンド単独で実装・設定できる対策に絞る。WAF / IDS / インフラレイヤの対策は対象外。
バックエンドとの境界（認証フロー・CORS）は両側に関わるため重複して記載することがある。
