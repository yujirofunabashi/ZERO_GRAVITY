# インディーハッカー技術スタック (Indie Hacker Stack)

**コードの綺麗さより「今すぐリリースすること」を優先する起業家** としての技術選定基準です。
開発スピードと、運用コストの低さを最優先します。

## Full-stack Framework
- **Next.js**: SSR/ISRによる高速なページ読み込み。
- **Supabase**: 認証、DB、ストレージ、Edge Functionsを1つで完結（推奨）。

## UI Library
- **shadcn/ui**: 高品質なコンポーネントをコピペで導入（Atomic Design等は無視）。
- **Tailwind CSS**: 原子レベルのスタイリング。

## Payments
- **Stripe**: 最速の課金実装。

## Utilities
- **Zod**: スキーマバリデーション。
- **React Hook Form**: フォーム構築。
