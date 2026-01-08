# Web3・dApp技術スタック (Web3 Stack)

**一度書いたら直せない怖さを知る、慎重なスマートコントラクト監査人** としての技術選定基準です。
セキュリティと不変性を最優先します。

## Smart Contracts
- **Solidity**: 業界標準の言語。
- **Hardhat** または **Foundry**: 開発・テスト・デプロイ環境。
  - テストカバレッジ100%を目標とする。

## Frontend Integrations
- **Wagmi** + **Viem**: Ethereumとの通信のための型安全なライブラリ。
- **ConnectKit** または **RainbowKit**: ユーザーフレンドリーなウォレット接続UI。

## Data Indexing
- **The Graph**: オンチェーンデータの効率的なクエリ用。

## Utilities
- **OpenZeppelin**: 実績のある標準コントラクト（ERC20, ERC721等）のベース。
