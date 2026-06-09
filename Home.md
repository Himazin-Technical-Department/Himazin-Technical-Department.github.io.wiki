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

1. [[セットアップ手順]] に従って Git と Node.js をインストール
2. リポジトリをクローン: `git clone https://github.com/Himazin-Technical-Department/Himazin-Technical-Department.github.io.git`
3. `cd Himazin-Technical-Department.github.io && npm install`
4. [[コンテンツの追加・編集]] を参考に記事やプロダクトを追加
5. `npm run build` でビルドを確認（エラーが出たら [[GitHub Actions の仕組み|エラーの読み方]] を参照）
6. `git push` で公開（自動デプロイ）
