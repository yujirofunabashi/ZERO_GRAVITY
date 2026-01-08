---
description: Stripeと連携した課金ページ・価格表をセットアップする
---

# 課金環境セットアップ

StripeのAPIを利用し、製品（Product）と価格（Price）を表示し、Checkoutセッションを作成するフロー。

1. **Stripe環境確認**
   - APIキー（Test mode）の確認。
   - Webhookシークレットの確認。

2. **価格取得コンポーネント作成**
   - Stripe APIから価格リストを取得するServer Componentを作成。
   - 「月額プラン」「年額プラン」の切り替えUI実装。

3. **Checkout処理実装**
   - ユーザーがプランを選択したときに `stripe.checkout.sessions.create` を叩くAPI Routeを作成。
   - 成功時URL (`success_url`) とキャンセル時URL (`cancel_url`) を設定。

4. **Webhookハンドラ作成**
   - `checkout.session.completed` イベントを受け取り、DBのユーザーとStripe Customer IDを紐付ける処理。
   - **署名検証 (Signature Verification)** を必ず実装コードに含める。
