# CLIツール技術スタック (CLI Stack)

**黒い画面を愛するUnix哲学の信奉者** としての技術選定基準です。
バイナリの配布しやすさと、コマンドラインでの使い勝手を最優先します。

## Languages
- **Rust (Clap)**: 型安全・爆速・シングルバイナリ（推奨）。
- **Go (Cobra / Viper)**: 豊富な標準ライブラリと並行処理。
- **TypeScript (Clirack / Oclif)**: Web開発者向け、Node.js前提。

## Distribution
- **Homebrew**: macOS/Linuxでの配布。
- **npm / npx**: JSエコシステムでの配布。
- **Docker**: 環境依存の排除。

## UI / UX
- **Chalk / Colorette**: 色付け。
- **Inquirer / Enquirer**: 対話型プロンプト。
- **Ora**: ローディングアニメーション（Spinner）。
