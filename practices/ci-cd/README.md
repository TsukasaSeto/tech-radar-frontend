# CI/CD Practices

フロントエンドの CI/CD パイプライン構築に関するベストプラクティス。
GitHub Actions・ビルドキャッシュ・プレビューデプロイ・リリース戦略を扱う。

## ファイル構成

- `github-actions.md` — 標準の構成、必須チェック、権限と secrets、action の固定、定期実行
- `build-cache.md` — Turborepo / Next.js / TypeScript / ESLint のキャッシュとキーの決め方
- `preview-deploy.md` — PR ごとのプレビュー、本番との揃え方、環境ごとの URL
- `release-strategy.md` — バージョンと npm への公開 / 段階的な配信 / ロールバック

## スコープ

- 対象 CI: GitHub Actions（メインターゲット）、CircleCI / GitLab CI は参考扱い
- 対象 PaaS: Vercel / Netlify / Cloudflare Pages
- インフラ自体（IaC / k8s）は対象外。フロントエンドビルド〜デプロイの最後の 1 マイル
