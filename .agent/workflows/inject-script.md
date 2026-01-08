---
description: 特定サイトのDOMを操作するContent Scriptを作成する
---

# DOM操作スクリプト生成

YouTubeやTwitterなどの既存サイトに機能を追加するためのスクリプトひな形を作る。

1. **ターゲット確認**
   - 対象URLパターン（例: `https://www.youtube.com/*`）を `manifest.json` (またはPlasmo config) に定義。

2. **要素特定戦略**
   - `document.querySelector` で要素を取得するが、モダンなサイトはクラス名が動的（ハッシュ値）なことが多い。
   - `data-testid` 属性や、ARIA属性、不変なHTML構造をセレクタにする。

3. **監視 (Observer)**
   - SPA（Single Page Application）ではURLが変わってもページ遷移しない。
   - `MutationObserver` を使用して、DOMの変更を検知し、要素が出現したタイミングで処理を実行するコードを含める。

4. **UI注入**
   - Reactコンポーネントを `createRoot` でマウントし、Shadow DOM内にレンダリングするひな形を出力。
