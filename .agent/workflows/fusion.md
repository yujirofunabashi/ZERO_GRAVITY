---
description: 2つの特化型ブランチをマージし、新しい「配合ブランチ」を作成する
---

# 配合 (Fusion) ワークフロー

異なる専門分野を持つブランチを合体させ、シナジーを生み出す。

1.  **ターゲット選定**
    - ベースとなるブランチ（例: \`feat/social-platform\`）と、配合したいブランチ（例: \`feat/ai-rag-knowledge\`）を指定。

2.  **新ブランチ作成**
    - \`fusion/[base]-[target]\` という名前で新しいブランチを作成。

3.  **マージ実行**
    - \`git merge [target_branch] --allow-unrelated-histories\` を実行。

4.  **ルール衝突チェック**
    - \`.agent/rules/\` 内のファイル名や内容の重複をスキャン。
    - 矛盾がある場合、\`@05-fusion-priority.md\` に基づいて調整案を提示。

5.  **アイデンティティ更新**
    - 配合された新しい人格名や、主要なスタックを README に追記。
