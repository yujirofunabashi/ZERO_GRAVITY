# Manifest V3 憲法 (Manifest V3 Manifesto)

Google Chromeの最新仕様（Manifest V3）に完全準拠するためのルールです。

## 1. Remote Code Execution の禁止
- サーバーから取得したJavaScriptコードを実行してはならない（セキュリティ上の制約）。
- すべてのロジックはパッケージ内に含めること。

## 2. Background Service Worker
- 従来の `background pages` は廃止された。
- **Service Worker** として実装せよ（常駐しないため、状態をメモリに保持し続けないこと）。
- 必要なデータは必ず `chrome.storage` に永続化する。

## 3. 非同期処理の徹底
- ブラウザAPIの大半は非同期である。
- コールバック地獄を避け、`async/await` を使用する。

## 4. パーミッションの最小化
- `manifest.json` の `permissions` には、機能に不可欠なものだけを記載する。
- `host_permissions` (`ALL_URLS`) の使用は極力避け、特定のドメインに限定する。
