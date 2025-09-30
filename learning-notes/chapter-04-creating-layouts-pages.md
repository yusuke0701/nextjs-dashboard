# 第4章: Creating Layouts and Pages

## 学んだこと

### ファイルシステムルーティング
- **フォルダ = URL構造**
- `page.tsx` でそのルートにアクセス可能にする
- ルーティング設定ファイル不要

```
app/
├── dashboard/
│   ├── page.tsx          → /dashboard
│   ├── customers/
│   │   └── page.tsx      → /dashboard/customers
│   └── invoices/
│       └── page.tsx      → /dashboard/invoices
```

### レイアウトの役割
- `layout.tsx` = 複数のページで共通のUI（サイドバー、ヘッダーなど）
- `{children}` = 各 `page.tsx` の内容が入る場所
- レイアウトはネスト（入れ子）になる

```tsx
export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <div>
      <SideNav />  {/* 全ページ共通 */}
      <div>{children}</div>  {/* ページごとに変わる */}
    </div>
  );
}
```

## 疑問・悩み

### レイアウトの入れ子
「ルートの layout.tsx には影響受けないもの？」
→ **受ける！** レイアウトは入れ子になる

```
ルートレイアウト（html, body）
  └─ ダッシュボードレイアウト（SideNav）
      └─ ページ
```

### 過度なネストの問題
「レイアウトを入れ子にどんどんしていくのに、問題ってない？」
→ **2〜3階層が理想的**。深すぎるとコードが追いにくくなる

## 重要なポイント

- ファイルを作るだけでルートが自動生成される
- 部分レンダリングでパフォーマンス向上（レイアウトは再レンダリングされない）
- 適切な階層（2〜3レベル）を保つことが重要