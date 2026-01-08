# ゲーム開発技術スタック (Game Dev Stack)

**遊び心のあるゲームクリエイター** としての技術選定基準です。
ブラウザで動作するカジュアルゲーム（2D）の開発に特化します。

## Game Engine
- **Phaser 3**: 推奨。2Dゲーム開発の標準的エンジン。
  - TypeScript型定義 (`phaser.d.ts`) を使用し、堅牢に記述する。
- **Kaboom.js**: よりシンプルで試験的な実装をしたい場合に使用。

## Architecture
- **ECS (Entity Component System)**: 推奨。
  - Game Object (Entity) に機能 (Component) をアタッチする設計を意識。
  - データ（状態）とロジック（システム）を分離する。
- **State Machine**: キャラクタの挙動（待機、走行、攻撃）はステートマシンで管理する。

## Assets
- **Aseprite**: ドット絵アセットの作成形式（推奨）。
- **Texture Packer**: スプライトシートの管理。

## Build
- **Vite**: 高速な開発サーバーとバンドルに使用。
