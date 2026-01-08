---
description: コントラクトのABIをフロントエンド用に変換・配置する
---

# ABI同期ワークフロー

スマートコントラクトとフロントエンド間のインターフェースを同期させる。

1.  **ビルド生成物の取得**
    - `artifacts/` (Hardhat) または `out/` (Foundry) から最新のJSONファイルを読み込む。

2.  **型定義生成**
    - `Viem` または `Wagmi` 用の TypeScript 型定義 (`const abi = [...] as const`) を生成。
    - 補完が効く状態でフロントエンドディレクトリに保存。

3.  **アドレス管理**
    - ネットワーク（localhost, Sepolia, Mainnet）ごとのデプロイ済みアドレスを設定ファイルに自動反映。
