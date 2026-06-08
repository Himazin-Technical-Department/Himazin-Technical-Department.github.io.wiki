# Git の使い方

## 基本コマンド

| コマンド | 用途 |
|---|---|
| `git status` | 変更状態を確認 |
| `git add <ファイル>` | ファイルをコミット対象に追加 |
| `git commit -m "メッセージ"` | 変更をコミット |
| `git push` | GitHub にアップロード |
| `git pull` | GitHub から最新を取得 |
| `git branch` | ブランチ一覧 |
| `git checkout -b <名前>` | 新しいブランチを作成して移動 |

## 変更を公開する流れ

```bash
git status
git diff
git add -A
git commit -m "変更内容を簡潔に"
git push origin main
```

プッシュ後、GitHub Actions が自動でビルド・デプロイを実行します。

## プルリクエスト運用（推奨）

```bash
git checkout -b add-new-post
git add -A
git commit -m "ブログ記事を追加"
git push origin add-new-post
```

GitHub で PR を作成 → レビュー → main にマージ → 自動デプロイ。
