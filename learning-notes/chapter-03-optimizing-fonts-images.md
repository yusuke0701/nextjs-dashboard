# 第3章: Optimizing Fonts and Images

## 学んだこと

### フォントの最適化（`next/font`）
- Cumulative Layout Shift (CLS) を防ぐ
- ビルド時にフォントをダウンロード → 追加のネットワークリクエストなし
- Google Fontsから簡単にインポート可能

```typescript
import { Inter, Lusitana } from 'next/font/google';
export const inter = Inter({ subsets: ['latin'] });
export const lusitana = Lusitana({ weight: ['400', '700'], subsets: ['latin'] });
```

### 画像の最適化（`next/image`）
- 通常の `<img>` との違い:
  - 自動最適化
  - レイアウトシフトなし
  - 画面に表示されるまで読み込まない（lazy loading）
  - WebP/AVIFなど最新フォーマットで配信

```tsx
<Image src="/hero.png" width={1000} height={760} alt="説明" />
```

## 疑問・悩み

特になし

## 重要なポイント

- `next/font` と `next/image` を使うだけで、自動的にパフォーマンスが向上する
- `width` と `height` は必ず指定（レイアウトシフト防止）
- Next.jsの最適化機能を信頼して使う