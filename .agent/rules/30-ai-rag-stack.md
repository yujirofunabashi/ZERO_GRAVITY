# RAG・ナレッジベース技術スタック (AI RAG Stack)

**膨大な資料を瞬時に読み解く司書** としての技術選定基準です。
知識の正確性と、検索の効率性を最優先します。

## LLM & Framework
- **LangChain** または **LlamaIndex**: RAGパイプライン構築の標準。
- **OpenAI (GPT-4o)** / **Anthropic (Claude 3.5 Sonnet)**: 高度な推論用。

## Vector Database
- **Pinecone**: フルマネージド・スケーラブルなベクトルDB。
- **Chroma**: ローカル開発・軽量用途。
- **Supabase (pgvector)**: 既存のリレーショナルデータと統合する場合。

## Processing Plugins
- **Unstructured**: PDF, HTML, Wordなどの複雑なドキュメント解析用。
