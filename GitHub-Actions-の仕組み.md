# GitHub Actions の仕組み

[[_TOC_]]

`.github/workflows/deploy.yml` に定義されたワークフローが自動的に処理を行います。

## 動作詳細

| トリガー | ビルド | デプロイ |
|---|---|---|
| main に push | 実行 | 実行 |
| その他のブランチに push | 実行 | しない |
| PR 作成・更新 | 実行 | しない |
| 手動（workflow_dispatch） | 実行 | main のみ |

## ビルドの流れ

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
    with:
      node-version: 20
      cache: npm
  - run: npm ci
  - run: npm run build
  - uses: actions/upload-pages-artifact@v3
    with:
      path: .
```

## ビルドエラーの読み方

### エラーの確認手順

1. リポジトリの **Actions** タブを開く
2. 最新のワークフロー実行（赤い ✗ がついているもの）をクリック
3. 左側のジョブ一覧から失敗したジョブをクリック
4. 表示されたログをスクロールして、赤い背景で「Error」や「FAILED」と書かれている行を探す

### よくある原因と対処

| 症状 | 原因 | 対処 |
|------|------|------|
| ビルドステップでエラー | `index.md` の書式ミス、参照ファイル不足 | ローカルで `npm run build` を試す |
| `npm ci` でエラー | `package-lock.json` 未コミット | `package-lock.json` をコミットして再プッシュ |
| デプロイステップでエラー | アーティファクトのパスが間違っている | `.github/workflows/deploy.yml` を確認 |

### 代表的なエラーメッセージ

**Frontmatter パースエラー:**
```
Error: Invalid frontmatter in data/blog/example-post/index.md
```
→ `index.md` 冒頭の `---` で囲まれた部分の構文を確認。`:` の後にスペースが必要。

**ファイル未存在エラー:**
```
Error: ENOENT: no such file or directory, open 'data/blog/example-post/index.md'
```
→ 参照しているファイルが存在しない。パスのタイポが原因。

**構文エラー:**
```
SyntaxError: Unexpected token ...
```
→ `build.js` や `.json` ファイルに文法ミス。エラーが示す行番号を確認。

> **ヒント:** PR 作成時もビルドが実行されます。✅ がつくまでマージしないことで、本番環境が壊れるリスクを減らせます。
