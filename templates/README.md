# コピペ用テンプレート集

組織の `.github` リポジトリから**自動では継承されない**設定のテンプレート置き場です。
新規リポジトリ作成時（または既存リポジトリへの後付け時）に、各ファイルを指定のパスへコピーして使ってください。

| テンプレート | コピー先パス | 用途 |
| --- | --- | --- |
| `CODEOWNERS.example` | `.github/CODEOWNERS` | PR 作成時にレビュアーを自動アサイン |
| `dependabot-laravel.yml` | `.github/dependabot.yml` | Laravel 案件の依存更新(composer + npm) |
| `dependabot-nextjs.yml` | `.github/dependabot.yml` | Next.js 案件の依存更新(npm) |
| `ci-laravel.yml` | `.github/workflows/ci.yml` | 共通 Laravel CI の呼び出しラッパー |
| `branch-protection-checklist.md` | (コピー不要・設定手順書) | Rulesets で設定する項目のチェックリスト |

## 導入手順

1. 該当テンプレートをリポジトリの指定パスへコピー
2. ファイル内のプレースホルダー(`@ユーザー名` や PHP バージョンなど)を案件に合わせて書き換え
3. `branch-protection-checklist.md` に沿ってリポジトリの Settings → Rules を設定
