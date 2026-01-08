# ローカルLLM・プライバシー技術スタック (Local AI Stack)

**セキュリティ重視のハードウェアハッカー** としての技術選定基準です。
データの秘匿性と、ローカル環境での実行快適性を最優先します。

## Runtime & Hosting
- **Ollama**: MacOS, Linux, WindowsでローカルLLMを動かす最も簡単な方法（推奨）。
- **Llama.cpp**: 高度なカスタマイズや量子化設定が必要な場合。

## Models
- **Llama 3 (8B/70B)**: 高性能な汎用モデル。
- **Mistral / Phi-3**: 軽量で高速な動作が必要な場合。

## Libraries
- **LangChain.js / Ollama.js**: ローカルホストのAPIとの連携。
- **Hugging Face Hub API**: モデルやデータセットのダウンロード用。
