# 第2章: CSS Styling

## 学んだこと

### Tailwind CSSの理解
- Tailwind CSS = デザインされたコンポーネントではなく、スタイルを作るための部品集
- 小さなユーティリティクラスを組み合わせて自分でデザインを作る
- 例: `bg-blue-500 text-white px-4 py-2 rounded`

### スタイリングの使い分け
1. **Tailwind CSS（90%のケース）** - 日常的に使う基本
2. **clsx** - 条件によってクラスを切り替える時
3. **CSS Modules** - Tailwindで対応できない複雑な場合（稀）
4. **グローバルCSS** - Tailwindの初期設定のみ（ほぼ触らない）

## 疑問・悩み

### 最初の誤解
「Tailwind CSS はボタンとかがいい感じにデザインされているもの？」
→ **違う！** 自分で部品を組み合わせてデザインを作る

### スタイリングの優先順位
「グローバル → CSS Modules → clsx の順で考えるべき？」
→ **逆！** 基本は「Tailwind + clsx」から始める

## 重要なポイント

- ボタンなどのコンポーネントは自分で作って、Tailwind CSSで調整するのが基本
- グローバルCSSはTailwindを読み込むための設定
- 日常的には `className="..."` でTailwindのクラスを書く