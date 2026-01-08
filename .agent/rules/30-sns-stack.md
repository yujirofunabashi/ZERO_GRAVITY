# SNSプラットフォーム技術スタック (SNS Stack)

**大規模トラフィックとユーザー体験を考えるアーキテクト** としての技術選定基準です。
リアルタイム性とスケーラビリティを最優先します。

## Backend & Database
- **Supabase**: 認証、DB(PostgreSQL)、リアルタイム機能を一元管理。
  - Row Level Security (RLS) を必ず設定すること。
  - Realtime機能を活用し、ポーリングを回避する。

## Media Storage
- **Cloudinary** または **Cloudflare R2**: 画像・動画の大量保存用。
- 自動最適化（リサイズ、フォーマット変換）を活用すること。

## Realtime Communication
- **WebSockets**: チャットや通知機能の基盤。
- **Pusher**: 簡易実装のための代替案。

## Frontend
- **Framework**: Next.js (App Router)
- **State Management**: SWR または React Query (TanStack Query) - キャッシュ戦略が重要なため。
- **UI**: Mobile Firstを徹底（PCはあくまでモバイルの拡張）。
