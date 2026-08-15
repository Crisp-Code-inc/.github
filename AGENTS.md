# AGENTS.md

## Cursor Cloud specific instructions

このリポジトリは `Crisp-Code-inc` 組織の GitHub 共通設定リポジトリ（`.github` リポジトリ）です。
アプリケーションのソースコード・依存関係マニフェスト（`composer.json` / `package.json` 等）・
ビルド対象・起動するサービスは **一切ありません**。中身は次の 3 種類のみです。

- `.github/` … 組織共通の Issue / PR テンプレート、`profile/README.md`、および
  `workflow_call` で他リポジトリから参照される再利用可能ワークフロー
  `.github/workflows/reusable-laravel-ci.yml`
- `templates/` … 他リポジトリへコピペする CI / Dependabot / CODEOWNERS のひな形
- ルート直下の Markdown ドキュメント（`README.md`, `CONTRIBUTING.md`）

### サービス / 起動について

- 起動するローカルサービスもリッスンするポートもありません（`dev` サーバー等は存在しない）。
- 唯一の「実行」は、他リポジトリの PR で GitHub Actions 上で走る再利用可能ワークフローです。
  ここでは実行されません。

### Lint / テスト / ビルドの扱い（非自明なポイント）

- このリポジトリ専用の lint / test / build コマンドは定義されていません
  （`Makefile` / npm scripts / composer scripts のいずれも無し）。
- 変更を検証する実質的な手段は「YAML / GitHub Actions の妥当性チェック」です。
  - GitHub Actions の lint: `actionlint`（Go 製の単一バイナリ）。リポジトリの依存物では
    ないため、必要なときに個別に入れて使う: `go install github.com/rhysd/actionlint/cmd/actionlint@latest`
    （インストール先は `$HOME/go/bin/actionlint`）。実行例:
    `actionlint .github/workflows/reusable-laravel-ci.yml`
  - YAML 構文チェックは Python 標準の PyYAML で可能:
    `python3 -c "import yaml,sys; list(yaml.safe_load_all(open(sys.argv[1])))" <file>`
- 注意: GitHub Actions の YAML では `on:` キーが YAML 1.1 の仕様で真偽値 `True` に
  パースされます。PyYAML で `workflow_call` を読むときは、キーが文字列 `"on"` ではなく
  ブール `True` になり得る点に注意してください。

### 変更時の心構え

- `.github/workflows/reusable-laravel-ci.yml` の `workflow_call.inputs` を変更したら、
  呼び出し側ひな形 `templates/ci-laravel.yml` の `with:` が未定義入力を渡していないか
  合わせて確認すること（両者は「製品」として噛み合っている必要がある）。
- このリポジトリは **Public** です。クライアント名・案件コード・内部 URL を含めないこと。
