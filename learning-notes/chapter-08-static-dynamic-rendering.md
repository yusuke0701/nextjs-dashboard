# 第8章: Static and Dynamic Rendering

## 学んだこと

### Static Rendering（静的レンダリング）
- ビルド時にページを生成 → CDNにキャッシュ → 高速配信
- メリット: 高速、サーバー負荷が低い、SEOに有利
- 使うべき場合: データがない、または全ユーザーで共通のデータ

### Dynamic Rendering（動的レンダリング）
- リクエスト時にサーバーでページを生成
- メリット: リアルタイムデータ、ユーザー固有のコンテンツ
- 使うべき場合: 頻繁に更新されるデータ、ダッシュボード

### 動的レンダリングの問題点
⚠️ **「最も遅いデータ取得と同じ速度になる」**

```tsx
const [revenue, latestInvoices, cardData] = await Promise.all([
  fetchRevenue(),        // 3秒
  fetchLatestInvoices(), // 0.5秒
  fetchCardData(),       // 0.5秒
]);
// ページ全体が3秒かかる
```

## 疑問・悩み

特になし

## 重要なポイント

- ダッシュボードは動的レンダリング（データベースクエリがあるため自動的に）
- `Promise.all()` で並列化しても、全てのPromiseが完了するまで待つ
- この問題は次章の「Streaming」で解決する