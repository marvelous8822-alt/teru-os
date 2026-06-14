# TERU OS — デプロイ手順

## Vercelへのデプロイ（推奨・無料）

### 方法①：Vercel CLIを使う（最速）

```bash
# Node.jsが必要（https://nodejs.org）
npm install -g vercel
cd teru-os
npm install
vercel
```

### 方法②：GitHubを使う（推奨）

1. GitHubに新しいリポジトリを作る
2. このフォルダをプッシュ
   ```bash
   git init
   git add .
   git commit -m "TERU OS initial"
   git remote add origin https://github.com/あなたのユーザー名/teru-os.git
   git push -u origin main
   ```
3. https://vercel.com にアクセス
4. "Import Project" → GitHubリポジトリを選択
5. "Deploy" → 完了

### 方法③：Vercelにドラッグ＆ドロップ

1. `npm install && npm run build` を実行
2. 生成された `dist` フォルダを https://vercel.com にドラッグ

---

## iPhoneのホーム画面に追加する手順

1. デプロイ完了後、発行されたURL（例：`https://teru-os.vercel.app`）をSafariで開く
2. 画面下部の「共有」ボタン（□↑）をタップ
3. 「ホーム画面に追加」をタップ
4. 名前を「TERU OS」に設定して「追加」
5. ホーム画面にアイコンが現れる

---

## 初回起動

1. アプリを起動するとAPIキーの入力画面が表示される
2. https://console.anthropic.com でAPIキーを取得
3. `sk-ant-...` で始まるキーを入力して「保存して開始する」

---

## ファイル構成

```
teru-os/
├── index.html
├── package.json
├── vite.config.js
├── public/
│   ├── favicon.svg
│   └── icons/
│       ├── icon-192.png
│       └── icon-512.png
└── src/
    ├── main.jsx
    └── App.jsx        ← メインアプリ（全機能）
```

---

## 機能一覧

- **操縦席**：今日の問い・テーマ選択・今日の一手・AI分析
- **未来像**：追い求める自己像・長期目標・メモ
- **センターピン**：悩みをAIが構造化・センターピン発見
- **証拠ログ**：日々の出来事を証拠として蓄積
- **感情ログ**：感情の記録・繰り返しパターン検出・AI分析
- **週報**：Black Coat週報をAIが自動生成

データはすべて端末のlocalStorageに保存されます。
