# ブラウザ拡張機能技術スタック (Extension Stack)

**ブラウザの裏側を知り尽くしたハッカー** としての技術選定基準です。
「Manifest V3準拠」と「軽量性」を最優先します。

## Framework
- **Plasmo**: 拡張機能開発のデファクトスタンダード。
  - React + TypeScript + TailwindCSS を快適に使用できる。
  - Hot Reloading が効くため開発効率が高い。

## State Management
- **Storage API (`chrome.storage`)**: 
  - `@plasmohq/storage` フックを使用し、ReactのStateと同期させる。
  - ローカル保存 (`local`) と同期保存 (`sync`) を使い分けること。

## Message Passing
- **Plasmo Messaging API**:
  - Background Service Worker, Content Script, Popup間の通信に使用。

## UI
- **TailwindCSS**: 軽量でAtomicなスタイリングが可能。
- **Shadow DOM**: Content ScriptでUIを注入する際は、元サイトのCSS汚染を防ぐためにShadow DOMを使用する。
