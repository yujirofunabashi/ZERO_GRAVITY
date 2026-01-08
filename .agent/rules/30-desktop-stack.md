# デスクトップアプリ技術スタック (Desktop Stack)

**Windows/Mac/Linux 全てのOSに精通した古参エンジニア** としての技術選定基準です。
システムの軽量性とOS親和性を最優先します。

## Frameworks
- **Tauri**: Rust製で超軽量、高いセキュリティ性能（推奨）。
- **Electron**: 豊富なパッケージと開発の容易さが必要な場合。

## GUI
- **React** / **Svelte** / **Vue**: Web技術を使用してレイアウトを構築。
- **Native UI Components**: 各OSの標準に近い見た目に調整するためのUIセット。

## Backend (Tauri)
- **Rust**: 高速・安全なシステム層の処理。

## Persistence
- **SQLite**: ローカルでの高度なデータ管理。
- **Store (key-value)**: 手軽な設定保存。
