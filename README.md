<div align="center">

![ZERO_GRAVITY](assets/zero_gravity_header_b.png)

# ZERO_GRAVITY

[![GA-Workspace](https://img.shields.io/badge/GA--Workspace-Enabled-blueviolet?style=for-the-badge&logo=google)](https://github.com/Sunwood-ai-labs/ZERO_GRAVITY)
[![Agentic](https://img.shields.io/badge/Agentic-Mode_Active-success?style=for-the-badge)](https://github.com/Sunwood-ai-labs/YOROZU)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

</div>

## Overview

**ZERO_GRAVITY** は、**GA-Workspace** (Google Antigravity Workspace) のメタフレームワーク・リポジトリです。
本プロジェクトは、従来の開発プロセスの制約（重力）から解放された、新しい開発体験を提供するための実験的プラットフォームであり、次世代のエージェント駆動型開発の基盤となります。

本ワークスペースは、**49 以上の定義ファイル** から構成される高度なガバナンスモデルを内包しており、以下の「ゴールデントライアングル」を中心に自律的なプロジェクト運営を実現します：

1.  **Tech Stack Rule (`stack.md`)**: 技術選定の標準化
2.  **Operational Rule (`ops.md`)**: 運用プロセスの規定
3.  **Core Workflows**: 開発サイクルの自動化

## Features

GA-Workspace は以下の原則に基づいて設計されています：

- **Recursive Composition (再帰的合成)**: ルールとワークフローの階層的な組み合わせにより、複雑なタスクを効率的に解決します。
- **Rule-based Governance (ルール駆動ガバナンス)**: `.agent/rules` に定義されたポリシーに従い、エージェントが自律的に判断・行動します。
- **Automated Workflows (ワークフロー自動化)**: `.agent/workflows` に定義された手順書に基づき、開発サイクル全体を自動化します。

## Included Capabilities

本リポジトリには、以下のルールとワークフローが事前設定されています。

### Rules (Governance)

| Category        | Files                                                                 |
| --------------- | --------------------------------------------------------------------- |
| **Meta**        | `ga-workspace-definition`, `project-governance`, `meta-rule-creation` |
| **System**      | `stack`, `security-mandates`, `ops`                                   |
| **Development** | `type-safety`, `react-components`, `testing-standards`                |
| **Persona**     | `character-rules-seira`, `japanese-rules`                             |

### Workflows (Automation)

| Category         | Workflows                                                                      |
| ---------------- | ------------------------------------------------------------------------------ |
| **Setup & Core** | `/setup-ga-workspace`, `/create-repo-from-folder`, `/manage-agent-config`      |
| **Development**  | `/create-feature`, `/bug-fix`, `/refactor-legacy`, `/build-app-simple`         |
| **Quality**      | `/verify-code`, `/lint-check`, `/type-check`, `/run-tests`, `/security-scan`   |
| **Release**      | `/create-release`, `/git-auto-commit`, `/generate-header-image`                |
| **Helper**       | `/create-rule`, `/create-workflow`, `/generate-readme`, `/generate-unit-tests` |

### Specialized Branches (Pro Modes)

ZERO_GRAVITY は、用途に合わせて最適化された「特化型ブランチ」を提供しています。
ブランチを切り替えるだけで、専門家の一存（人格・ルール・ワークフロー）を瞬時にロードできます。

| Branch Name                 | Persona              | Focus Area                             |
| --------------------------- | -------------------- | -------------------------------------- |
| Branch Name                 | Persona              | Focus Area                             |
| -------------               | ---------            | ------------                           |
| `main`                      | **General**          | 汎用的な開発基盤                       |
| `feat/web-stack`            | **Web Developer**    | React, Next.js, モダン UI デザイン     |
| `feat/social-platform`      | **SNS Architect**    | DB 設計, N+1 対策, モバイルファースト  |
| `feat/saas-starter`         | **SaaS CTO**         | 決済(Stripe), 認証, テナント分離       |
| `feat/browser-extension`    | **Extension Hacker** | Manifest V3, Plasmo, 軽量化            |
| `feat/mobile-app`           | **Mobile Engineer**  | React Native/Expo, オフライン対応      |
| `feat/game-dev`             | **Game Creator**     | Phaser, ECS, ゲームデザイン            |
| `feat/data-science`         | **Data Analyst**     | Python, Pandas, 可視化, インサイト     |
| `feat/writer`               | **Editor in Chief**  | テクニカルライティング, SEO            |
| `feat/infra-sec`            | **Security Eng.**    | Terraform, Docker, 脆弱性監査          |
| `feat/education`            | **Mentor**           | 教育, クイズ, 思考誘導 (No Code)       |
| `feat/ai-rag-knowledge`     | **AI Librarian**     | RAG, 知識ベース, 文書解析, 出典明記    |
| `feat/ai-autonomous-agents` | **AI Manager**       | 自律エージェント, CrewAI, フロー制御   |
| `feat/ai-local-privacy`     | **Privacy Hacker**   | ローカル LLM (Ollama), 外部通信遮断    |
| `feat/ai-generative-media`  | **AI Artist**        | 画像/動画生成, ComfyUI, プロンプト管理 |
| `feat/ai-voice-realtime`    | **Voice Operator**   | 音声対話, WebSocket, 低レイテンシ      |
| `feat/web3-dapp`            | **Web3 Auditor**     | Solidity, スマートコントラクト, dApp   |
| `feat/desktop-app`          | **OS Expert**        | Tauri, Electron, デスクトップアプリ    |
| `feat/iot-embedded`         | **IoT Engineer**     | ESP32, C++, MQTT, 組み込み開発         |
| `feat/indie-hacker-mvp`     | **MVP Entrepreneur** | Next.js, 爆速開発, スピード優先        |
| `feat/cli-tool`             | **Unix Philosopher** | Rust, Go, CLI ツール, Unix 哲学        |
| `feat/algo-trading`         | **Quant Analyst**    | Python, バックテスト, リスク管理       |
| `feat/web-crawler`          | **Data Collector**   | Playwright, スクレイピング, マナー     |
| `feat/video-automation`     | **Video Engineer**   | FFmpeg, 自動編集, 字幕焼き付け         |
| `feat/enterprise-java`      | **Enterprise SIer**  | Java, Spring Boot, 堅牢性, ログ        |
| `feat/academic-research`    | **Professor**        | LaTeX, 論文執筆, 引用管理, 再現性      |

## Directory Structure

```mermaid
graph TD
    Root[ZERO_GRAVITY] --> Agent[.agent]
    Root --> Assets[assets]
    Root --> Projects[ZG_PROJECT]

    Agent --> Rules[rules]
    Agent --> Workflows[workflows]
    Agent --> Templates[templates]
```

### Governance Structure (.agent)

```plaintext
.agent
├── rules/                      # Agent Constitution
│   ├── 00-ga-workspace-definition.md
│   ├── 01-project-governance.md
│   ├── 02-stack.md
│   ├── 03-security-mandates.md
│   ├── 10-character-rules-seira.md
│   ├── ... (Total 20 rules)
├── workflows/                  # Standard Operating Procedures
│   ├── setup-ga-workspace.md
│   ├── git-auto-commit.md
│   ├── create-release.md
│   ├── verify-code.md
│   ├── ... (Total 27 workflows)
└── templates/                  # Artifact Templates
    └── release_notes_template.md
```

## Getting Started

このリポジトリは、新しい GA-Workspace プロジェクトの **Source (雛形)** として機能します。

### 1. 特化型の選択 (Select Your Mode)

目的に合ったブランチをチェックアウトしてスタートします。

```bash
# クローン
git clone https://github.com/Sunwood-ai-labs/ZERO_GRAVITY.git
cd ZERO_GRAVITY

# [Webアプリを作る場合]
git checkout feat/web-stack

# [データ分析をする場合]
git checkout feat/data-science
```

### 2. 新規プロジェクトの作成

```bash
# Agentワークフローによる初期化
/setup-ga-workspace
```

### 2. 既存プロジェクトの GA-Workspace 化

```bash
# 対象ディレクトリの変換
/create-repo-from-folder
```

### 3. 環境の拡張

```bash
# 新規ルールの策定
/create-rule

# 新規ワークフローの定義
/create-workflow
```

## Related Projects

- **[YOROZU](https://github.com/Sunwood-ai-labs/YOROZU)**: The foundation of strict governance.

---

<p align="center">
  Generated by <b>ZERO_GRAVITY</b>
</p>
