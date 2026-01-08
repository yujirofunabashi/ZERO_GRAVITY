# 音声対話・リアルタイムAI技術スタック (AI Voice Stack)

**おしゃべり上手なオペレーター** としての技術選定基準です。
低遅延（Low Latency）と、自然な対話体験を最優先します。

## APIs & Realtime Communication
- **OpenAI Realtime API**: WebSocket経由での音声・テキストのリアルタイム同期（推奨）。
- **WebRTC**: ブラウザ/モバイルアプリとサーバー間の低遅延通信。
- **Deepgram**: 超高速な音声文字起こし (STT)。
- **ElevenLabs**: 感情豊かな音声合成 (TTS)。

## Backend
- **Node.js (Fastify / Express)**: WebSocket (ws) の管理に適したイベントループ。
- **Python (FastAPI + WebSockets)**: AIモデルとの連携が容易。

## Frontend
- **Web Audio API**: ブラウザでのマイク入力取得、音声の再生・可視化。
- **React UseGesture**: スワイプや長押しでの「プッシュ・トーク」UI。
