# 暇人技術部 公式ホームページ Wiki

Himazin Technical Department の公式ホームページ（<https://himazin-technical-department.github.io>）の編集に関するドキュメントです。

## ページ一覧

| ページ | 内容 |
|-------|------|
| [[セットアップ手順]] | Git / Node.js のインストール、リポジトリのクローン |
| [[コンテンツの追加・編集]] | 記事・お知らせ・プロダクト・メンバーの追加方法 |
| [[Git の使い方]] | コマンド操作、VS Code UI、プルリクエスト運用 |
| [[GitHub Actions の仕組み]] | CI/CD の流れ、ビルドエラーの読み方 |
| [[推奨ソフトウェア]] | エディタ・Git GUI・画像編集ツール |

## クイックスタート（初めての方）

```
Step 1: ソフトウェアをインストール  ─→  [[セットアップ手順]]
Step 2: リポジトリをダウンロード   ─→  git clone + npm install
Step 3: 記事を書く                 ─→  [[コンテンツの追加・編集]]
Step 4: プレビューで確認           ─→  npm run build
Step 5: 公開する                   ─→  git push（自動デプロイ）
```

1. [[セットアップ手順]] に従って Git と Node.js をインストール
2. リポジトリをクローン: `git clone https://github.com/Himazin-Technical-Department/Himazin-Technical-Department.github.io.git`
3. `cd Himazin-Technical-Department.github.io && npm install`
4. [[コンテンツの追加・編集]] を参考に記事やプロダクトを追加
5. `npm run build` でビルドを確認（エラーが出たら [[GitHub Actions の仕組み|エラーの読み方]] を参照）
6. `git push` で公開（自動デプロイ）

> より詳しいステップバイステップの手順は、リポジトリの **README.md** の「完全初心者向けガイド：はじめての記事公開まで」を参照してください（Windows の PowerShell 設定なども含めて説明しています）。

### 不明な点があれば

- 用語の意味がわからない → そのまま進めてみてください。実際に操作しながら覚えていきましょう
- エラーが出て進めない → エラーメッセージをコピーして部の Slack/Discord で質問してください
- それでもわからない → **遠慮なく部のメンバーに聞いてください！**
