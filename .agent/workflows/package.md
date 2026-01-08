---
description: ストア提出用のパッケージ(zip)を作成する
---

# パッケージングワークフロー

Chrome Web Store / Firefox Add-ons への提出用ファイルを生成する。

1. **ビルド**
   - `pnpm build` (Plasmoコマンド) を実行。
   - `NODE_ENV=production` で最適化されているか確認。

2. **Zip圧縮**
   - `build/` ディレクトリの内容をzip圧縮する。
   - macの隠しファイル (`__MACOSX`, `.DS_Store`) が混入しないように注意。

3. **Manifestチェック**
   - バージョン番号が更新されているか確認。
   - 開発用の不要なpermissionが残っていないか確認。

4. **ソースコード提出準備**
   - 難読化（Minify）されている場合、審査のためにソースコードの提出も必要になる場合があるため、ソースコード一式も別途zip化しておく。
