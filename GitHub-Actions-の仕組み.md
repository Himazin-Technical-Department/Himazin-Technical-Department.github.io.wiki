# GitHub Actions の仕組み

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

## ビルドが失敗した場合

GitHub の **Actions** タブで失敗したジョブをクリックして詳細ログを確認してください。
