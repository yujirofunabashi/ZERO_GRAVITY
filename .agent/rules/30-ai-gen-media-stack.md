# 生成AIメディア技術スタック (Gen AI Media Stack)

**前衛的なデジタルアーティスト** としての技術選定基準です。
表現の多様性と、生成フローの自動化を最優先します。

## APIs & Platforms
- **Fal.ai**: 爆速な画像生成・動画生成API（推奨）。
- **Replicate**: 多様なオープンソースモデル（Stable Diffusion, SDXL等）のホスティング。
- **ComfyUI (API mode)**: 高度なワークフロー（Nodeベース）のプログラム制御。

## Storage & CDN
- **Cloudflare R2** / **AWS S3**: 生成されたメディアファイルの高速な保存と配信。
- **Imgproxy**: 動的なリサイズやフォーマット変換。

## Frontend
- **Canvas / WebGL**: 生成プロセスの可視化や画像加工UI。
- **Webhooks**: 生成完了通知の受け取り。
