# 第5章: Navigating Between Pages

## 学んだこと

### `<Link>` コンポーネント
- 従来の `<a>` タグの問題: ページ全体がリロードされる
- `<Link>` のメリット:
  - クライアントサイドナビゲーション（リロードなし）
  - JavaScriptの状態が保持される
  - 高速なページ遷移

```tsx
import Link from 'next/link';
<Link href="/dashboard">Dashboard</Link>
```

### 自動コード分割とプリフェッチング
- 各ルートごとにコードを自動分割
- 本番環境では、`<Link>` が画面に表示されると自動的にそのページのコードを先読み
- 結果: クリックした瞬間にページが表示される

### アクティブリンクのハイライト
```tsx
'use client';
import { usePathname } from 'next/navigation';
import clsx from 'clsx';

export default function NavLinks() {
  const pathname = usePathname();  // 現在のパスを取得

  return (
    <Link
      href="/dashboard"
      className={clsx(
        'base-styles',
        { 'bg-sky-100 text-blue-600': pathname === '/dashboard' }
      )}
    >
      Dashboard
    </Link>
  );
}
```

## 疑問・悩み

特になし

## 重要なポイント

- `usePathname()` を使うには `'use client'` が必要（クライアントコンポーネント）
- プリフェッチングは本番環境でのみ動作
- Next.jsが自動的にパフォーマンスを最適化してくれる