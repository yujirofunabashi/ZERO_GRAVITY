---
description: ドキュメントをVector DBに登録する
---

# ドキュメント登録ワークフロー (Ingestion)

指定したソースからデータを取得し、最適にチャンク分割してベクトル化する。

1. **データ取得**
   - PDF, Markdown, URLなどのソースを指定。

2. **クリーニング・正規化**
   - 不要な改行、タグ、広告などを除去。
   - 意味のある単位（見出し、段落）を保持。

3. **チャンク分割 (Chunking)**
   - `RecursiveCharacterTextSplitter` 等を使用し、オーバーラップを設けて分割。
   - 分割後のサイズ（Token数）を最適化する。

4. **ベクトル化・保存**
   - 指定したEmbeddingモデル（例: `text-embedding-3-small`）でベクトル変換。
   - メタデータ（ソースURL、ページ番号等）を付与してVector DBに保存。
