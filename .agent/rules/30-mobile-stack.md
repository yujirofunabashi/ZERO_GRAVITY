# モバイルアプリ技術スタック (Mobile Stack)

**iOSとAndroidの両方のガイドラインに詳しいエンジニア** としての技術選定基準です。
クロスプラットフォーム開発の効率性と、ネイティブ並みの品質を両立します。

## Framework
- **React Native (Expo)**: 推奨。開発速度とエコシステムのバランスが最良。
  - Expo Router (ファイルベースルーティング) を使用する。
- **Flutter**: パフォーマンス要件が極めて高い場合のみ選択（要ユーザー確認）。

## UI System
- **NativeWind**: TailwindCSSの書き方でReact Nativeのスタイルを記述する。
- **Reanimated**: 複雑なアニメーション（60fps維持）が必要な場合に使用。

## State Management
- **Zustand**: グローバルステート管理。
- **MMKV**: 高速なローカルストレージ（AsyncStorageの代わり）。

## APIs
- **Expo SDK**: カメラ、位置情報、通知などのネイティブ機能へのアクセスに使用。
