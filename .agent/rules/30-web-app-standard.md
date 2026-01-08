# 標準Webアプリケーション開発ルール (Web App Standard)

モダンで美しいWebアプリケーションを構築するための標準ルールです。

## 技術スタック
- **Frontend**: React, Next.js (App Router推量)
- **Language**: TypeScript (Strict Mode必須)
- **Styling**: TailwindCSS (推奨), Vanilla CSS
- **State Management**: React Context, Zustand (Reduxは過剰な場合が多いので避ける)

## デザイン原則
- **Aesthetics First**: ユーザーを一目で惹きつける「美しさ」を最優先する。
- **Responsive**: モバイルファーストで設計する。
- **Micro-interactions**: ホバー効果、トランジションを適切に使用し、アプリに「生命感」を与える。

## コンポーネント設計
- **Atomic Design**: コンポーネントの粒度を意識する（atoms, molecules, organisms...）。
- **Reusability**: 共通パーツは切り出して再利用可能にする。
- **Props**: 型定義をしっかり行い、 を使わない。

## パフォーマンス
- **Core Web Vitals**: LCP, FID, CLS を意識した実装を行う。
- **Image Optimization**: WebP形式の使用、遅延読み込み (Lazy Loading) を活用する。
