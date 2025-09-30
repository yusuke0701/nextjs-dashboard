# 第6章: Setting Up Your Database

## 学んだこと

### Vercelでのデータベースセットアップ手順
1. GitHubにプッシュ
2. Vercelアカウント作成＆プロジェクトをデプロイ
3. Vercel Postgres データベースを作成
4. 環境変数を `.env` ファイルにコピー
5. `/seed` にアクセスしてデータ投入

### 環境変数の管理
- `.env` ファイルに機密情報を保存
- `.gitignore` に `.env` を追加（コミットしない）
- `AUTH_SECRET` は `openssl rand -base64 32` で生成

### データベースのシード
- `/app/seed/route.ts` で初期データを投入
- テーブル作成: users, customers, invoices, revenue
- `ON CONFLICT DO NOTHING` で重複を防ぐ

## 疑問・悩み

### ビルドエラー
`pnpm-lock.yaml` が `package.json` と同期していない
→ **解決**: `pnpm install` で再生成してプッシュ

### シードエラー
UUID拡張機能が既に存在する
→ **問題なし**: 2回目の実行なので正常

## 重要なポイント

- 本番環境のデータベースを早い段階でセットアップすることで、現実的な開発環境になる
- 環境変数は絶対にコミットしない
- シードスクリプトで簡単にデータをリセット・再投入できる