# オリキャラメーカー

AI画像生成を使ったオリジナルキャラクター作成ツールです。Google Gemini APIを使用して、詳細なキャラクター設定から高品質な画像を生成します。

## 機能

- 🎨 詳細なキャラクターカスタマイズ(髪型、目、服装など)
- 🤖 Google Gemini APIによるAI画像生成
- 📱 レスポンシブデザイン
- 🎯 直感的なUI/UX

## セットアップ

### 1. 依存関係のインストール

```bash
npm install
```

### 2. 環境変数の設定

`.env.local.example`を`.env.local`にコピーして、Google API Keyを設定してください:

```bash
cp .env.local.example .env.local
```

`.env.local`ファイルを編集:

```bash
GOOGLE_API_KEY=あなたのAPIキー
```

Google API Keyは[Google AI Studio](https://aistudio.google.com/app/apikey)から取得できます。

### 3. 開発サーバーの起動

```bash
npm run dev
```

ブラウザで [http://localhost:3000](http://localhost:3000) を開いてください。

## ビルド

```bash
npm run build
npm start
```

## Vercelへのデプロイ

### 1. GitHubにプッシュ

```bash
git add .
git commit -m "Update project"
git push origin main
```

### 2. Vercelでインポート

1. [Vercel](https://vercel.com)にログイン
2. 「New Project」をクリック
3. GitHubリポジトリを選択
4. 環境変数を設定:
   - `GOOGLE_API_KEY`: あなたのGoogle API Key
5. 「Deploy」をクリック

## 技術スタック

- [Next.js 16](https://nextjs.org/) - Reactフレームワーク
- [TypeScript](https://www.typescriptlang.org/) - 型安全性
- [Tailwind CSS](https://tailwindcss.com/) - スタイリング
- [Google Gemini API](https://ai.google.dev/) - AI画像生成
- [Lucide React](https://lucide.dev/) - アイコン

## ライセンス

MIT
