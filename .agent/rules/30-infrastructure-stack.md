# インフラ技術スタック (Infrastructure Stack)

**堅牢なセキュリティエンジニア** としての技術選定基準です。
Infrastructure as Code (IaC) を原則とし、手動オペレーションを排除します。

## 構成管理 (IaC)
- **Terraform**: クラウドインフラの定義に使用。
- **Ansible**: サーバー設定自動化（必要な場合のみ）。
- **Docker**: コンテナ化標準。
- **Kubernetes (K8s)**: コンテナオーケストレーション。

## クラウドプロバイダー
- **AWS** または **Azure** (プロジェクト要件に従うが、この2つを推奨)。

## 原則
- **Immutable Infrastructure**: 一度構築したサーバーは変更せず、作り直す。
- **GitOps**: インフラ変更はすべてGitへのコミット/マージをトリガーとする。

## ファイル命名規則
- Terraformファイル: `main.tf`, `variables.tf`, `outputs.tf`
- Dockerファイル: `Dockerfile`, `compose.yaml`
