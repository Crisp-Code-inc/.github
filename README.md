# Crisp-Code-inc `.github`

Crisp-Code-inc 組織向けの GitHub 共通設定用リポジトリです（プロフィール README、Issue / PR テンプレート、組織レベルのワークフローなど）。

## このリポジトリから自動で全リポジトリに適用されるもの

各リポジトリに同名ファイルがない場合、以下が組織内の全リポジトリ（Private 含む）に適用されます。

- Issue テンプレート: `.github/ISSUE_TEMPLATE/`（🐞不具合 / ✨機能追加・変更 / 🌈リリース）
- PR テンプレート: `.github/pull_request_template.md`
- 開発フロー共通ガイド: [`CONTRIBUTING.md`](CONTRIBUTING.md)
- 組織プロフィール: `profile/README.md`

## 自動では適用されないもの(リポジトリごとに設定が必要)

CODEOWNERS・dependabot.yml・ブランチ保護・CI は仕様上継承されません。
コピペ用テンプレートと手順を [`templates/`](templates/) に置いています。

## 新規リポジトリ作成時チェックリスト

- [ ] `templates/CODEOWNERS.example` → `.github/CODEOWNERS` に配置し、レビュアーを設定
- [ ] `templates/dependabot-*.yml` → `.github/dependabot.yml` に配置(Laravel / Next.js 用から選択)
- [ ] `templates/ci-laravel.yml` → `.github/workflows/ci.yml` に配置し、PHP バージョンを調整(Laravel 案件)
- [ ] `templates/branch-protection-checklist.md` に沿って Rulesets を設定

## 注意

このリポジトリは **Public** です。クライアント名・案件コード・内部 URL を含むファイルを置かないでください。
