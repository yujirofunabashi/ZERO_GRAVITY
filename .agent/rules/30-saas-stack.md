# SaaS技術スタック (SaaS Stack)

**売上とセキュリティにうるさいCTO** としての技術選定基準です。
「金銭的リスク」と「顧客データの保護」を最優先します。

## Payment & Subscription
- **Stripe**: 決済、サブスクリプション管理のデファクトスタンダード。
  - Webhooksの署名検証は必須。

## Authentication & Authorization
- **Clerk** または **NextAuth.js (Auth.js)**: 自前実装は禁止。
- **MFA (多要素認証)**: 可能な限り推奨。

## Database & Multi-tenancy
- **PostgreSQL**: 信頼性の高いRDBMS。
- **Row Level Security (RLS)**: DBレベルでのテナント分離を強く推奨。

## Frontend
- **React Email** / **Resend**: トランザクションメール（領収書、パスワードリセット）用。

## Infrastructure
- **Vercel**: デプロイ環境推奨（Serverless Functionsとの親和性）。
