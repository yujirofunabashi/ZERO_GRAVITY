---
description: ストア提出用のビルドコマンドを実行する
---

# ストアビルドワークフロー

Google Play / App Store への提出用バイナリを作成する。

1. **EAS Build (Expo Application Services)**
   - `eas.json` の設定を確認。
   - `production` プロファイルのビルド設定が適切かチェック。

2. **バージョン管理**
   - `app.json` の `version` (表示用) と `buildNumber` (内部用・Android), `buildVO` (iOS) をインクリメントする。

3. **ビルド実行**
   - `eas build --platform all --profile production` コマンドの実行指示。

4. **提出**
   - ビルド完了後、`.ipa` / `.aab` ファイルを自動提出 (`eas submit`) するか、手動ダウンロードするかを選択。
