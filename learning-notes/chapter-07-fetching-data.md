# 第7章: Fetching Data

## 学んだこと

### データ取得の2つのアプローチ
1. **API レイヤー経由** - 外部サービス、データベースの秘密情報を隠す
2. **データベース直接** - Next.jsのServer Componentsで直接クエリ（推奨）

### Server Components の利点
```tsx
export default async function Page() {
  const data = await fetchData();  // サーバーで実行
  return <div>{data}</div>;
}
```

- Promiseをネイティブサポート（async/await）
- データベースに直接アクセス可能
- クライアントへのJavaScript転送量が減る

### Request Waterfall 問題と解決

❌ **悪い例（順番に取得）**
```tsx
const revenue = await fetchRevenue();        // 1秒
const latestInvoices = await fetchLatestInvoices();  // 1秒
const cardData = await fetchCardData();      // 1秒
// 合計3秒
```

✅ **良い例（並列に取得）**
```tsx
const [revenue, latestInvoices, cardData] = await Promise.all([
  fetchRevenue(),
  fetchLatestInvoices(),
  fetchCardData(),
]);
// 最も遅いもので1秒
```

## 疑問・悩み

特になし

## 重要なポイント

- Server Componentsで `async/await` を使える
- `Promise.all()` で並列化してパフォーマンス向上
- このプロジェクトでは `postgres` ライブラリで直接SQL
- 依存関係のないデータ取得は必ず並列化する