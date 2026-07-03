# ブランチ保護(Rulesets)設定チェックリスト

リポジトリの Settings → Rules → Rulesets → New ruleset → New branch ruleset で設定する。
Rulesets はリポジトリごとの設定で、組織の `.github` リポジトリからは継承されない。

## 基本設定

- [ ] Ruleset Name: `protect-main` など分かりやすい名前
- [ ] Enforcement status: **Active**
- [ ] Target branches: `main`(リポジトリによっては `master`)を追加

## 有効にするルール

- [ ] **Require a pull request before merging** — 直接 push を禁止し PR 必須にする
  - [ ] Required approvals: **1**(レビュアーが複数いる案件は 2 も検討)
- [ ] **Block force pushes** — force push を禁止
- [ ] **Restrict deletions** — ブランチの削除を禁止

## CI 導入済みリポジトリのみ(運用が安定してから)

- [ ] **Require status checks to pass** — CI(`ci` ジョブ)を required check に追加
  - 導入初期(`continue-on-error: true` 運用中)は設定しない。テストが安定して通るようになってから有効化する

## 補足

- 少人数運用のため「Bypass list」に管理者を入れておくと、緊急時のホットフィックスで詰まらない
