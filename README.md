# 📚 Receptive Ring - 革新的な書店ウェブサイト

> 本との出会いを、ここに。

**Receptive Ring**は、Astro + TailwindCSSで構築された現代的な書店ウェブサイトです。美しいUIデザインと優れたユーザーエクスペリエンスを提供し、読書愛好家のための特別な空間を創造します。

## ✨ 特徴

- 🎨 **革新的なデザイン** - ガラスモーフィズムとグラデーションを活用した洗練されたUI
- 🌊 **スムーズなアニメーション** - ユーザーエンゲージメントを向上させる流れるようなアニメーション
- 📱 **完全レスポンシブ** - あらゆるデバイスで最適な表示を実現
- ⚡ **高速パフォーマンス** - Astroの静的サイト生成による高速ローディング
- 🎯 **アクセシブル** - WCAG準拠のアクセシビリティ対応
- 🌐 **日本語最適化** - 美しい日本語タイポグラフィとレイアウト

## 🛠 技術スタック

- **フレームワーク**: [Astro 5.x](https://astro.build/)
- **スタイリング**: [TailwindCSS 3.x](https://tailwindcss.com/)
- **フォント**: Noto Sans JP / Noto Serif JP
- **パッケージマネージャー**: pnpm

## 🚀 プロジェクト構成

```text
receptive-ring/
├── public/                 # 静的ファイル
│   ├── favicon.svg
│   └── images/            # 画像ファイル
├── src/
│   ├── components/        # UIコンポーネント
│   │   ├── Header.astro   # ヘッダー（ナビゲーション）
│   │   ├── Hero.astro     # ヒーローセクション
│   │   ├── FeaturedBooks.astro # 注目の書籍
│   │   ├── StoreInfo.astro # 店舗情報
│   │   └── Footer.astro   # フッター
│   ├── layouts/
│   │   └── Layout.astro   # ベースレイアウト
│   ├── pages/
│   │   └── index.astro    # メインページ
│   ├── styles/
│   │   └── global.css     # グローバルスタイル
├── tailwind.config.mjs    # TailwindCSS設定
└── astro.config.mjs       # Astro設定
```

## 🎨 デザインシステム

### カラーパレット
- **Deep Navy** (`#1B2951`) - メインカラー、テキスト
- **Book Brown** (`#8B4513`) - アクセントカラー
- **Warm Cream** (`#FDF6E3`) - 背景色
- **Gold Accent** (`#D4AF37`) - 強調色
- **Sage Green** (`#9CAF88`) - 補助色

### コンポーネント
- `.btn-primary` - メインボタン
- `.btn-secondary` - セカンダリボタン
- `.glass-morphism` - ガラス効果
- `.gradient-text` - グラデーションテキスト
- `.card-hover` - ホバーエフェクトカード

## 🧞 開発コマンド

すべてのコマンドはプロジェクトルートから実行してください：

| コマンド | アクション |
| :--- | :--- |
| `pnpm install` | 依存関係をインストール |
| `pnpm run dev` | 開発サーバーを起動 (`localhost:4321`) |
| `pnpm run build` | 本番用ビルド (`./dist/`) |
| `pnpm run preview` | ビルド結果をプレビュー |
| `pnpm run astro ...` | Astro CLIコマンド実行 |

## 🚀 開発環境のセットアップ

1. **リポジトリのクローン**
```bash
git clone <repository-url>
cd receptive-ring
```

2. **依存関係のインストール**
```bash
pnpm install
```

3. **開発サーバーの起動**
```bash
pnpm run dev
```

4. ブラウザで `http://localhost:4321` を開く

## 📦 本番デプロイ

1. **ビルド**
```bash
pnpm run build
```

2. **プレビュー**
```bash
pnpm run preview
```

3. `dist/` フォルダを任意のホスティングサービスにデプロイ

## 🌟 主要コンポーネント

### Header
- 固定ヘッダーでガラスモーフィズム効果
- レスポンシブナビゲーション
- アニメーション付きロゴ

### Hero
- フルスクリーンヒーローセクション
- 段階的アニメーション
- 統計情報とCTAボタン

### Featured Books
- 書籍カードのグリッドレイアウト
- ホバーエフェクトとインタラクション
- 評価システム

### Store Info
- 店舗情報の視覚的表示
- アクセス情報
- 地図とイメージプレースホルダー

### Footer
- 包括的なサイトマップ
- ソーシャルリンク
- ニュースレター登録

## 🎯 今後の機能拡張予定

- [ ] 書籍検索機能
- [ ] ユーザー認証システム
- [ ] ショッピングカート
- [ ] レビューシステム
- [ ] 多言語対応
- [ ] ダークモード対応

## 📄 ライセンス

このプロジェクトはMITライセンスの下で公開されています。

## 🤝 コントリビューション

プロジェクトの改善にご協力いただける場合は、以下の手順でお願いします：

1. フォークする
2. 機能ブランチを作成 (`git checkout -b feature/amazing-feature`)
3. 変更をコミット (`git commit -m 'Add some amazing feature'`)
4. ブランチにプッシュ (`git push origin feature/amazing-feature`)
5. プルリクエストを開く

## 📞 サポート

質問や問題がありましたら、以下の方法でお気軽にお問い合わせください：

- 📧 Email: info@receptive-ring.com
- 🐦 Twitter: [@receptive_ring](https://twitter.com/receptive_ring)
- 💬 Discord: [サーバーに参加](https://discord.gg/receptive-ring)

---

**Receptive Ring** - あなたの次の一冊との出会いを、ここに。