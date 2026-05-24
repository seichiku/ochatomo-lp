# 砂町銘茶 秋山園 LP制作プロジェクト

## プロジェクトの目的

東京都江東区東砂の老舗茶舗「砂町銘茶 秋山園」の新しいランディングページ（LP）を制作する。既存サイト（http://www.ochatomo.co.jp/）は2001年製で古く、スマホ未対応・情報が埋もれているため、現代的でストーリーが伝わるLPに刷新する。

このプロジェクトは将来、他の地域店舗のLP制作にも転用することを前提とする。**店舗固有情報はすべて `site-config.json` に集約し、コード内にハードコードしない**。

---

## 重要な設計原則

1. **店舗固有情報は `site-config.json` に集約**（コード内にハードコードしない）
2. **デザイントークン（色・フォント）は CSS Variables で管理**
3. **単一HTMLファイル**（CSS埋め込み、JSは最小限）
4. **セクション単位で疎結合**に作る（将来の業種別テンプレ化に備える）
5. **セマンティックHTML**で構造化（section, article, header, nav, footer）

---

## ファイル構成

| ファイル | 役割 |
|---|---|
| `index.html` | 生成するLP本体（このプロジェクトの成果物） |
| `site-config.json` | 店舗情報・デザイン設定（参照元） |
| `assets/images/` | 画像格納 |
| `README.md` | プロジェクト概要・運用手順（人間向け） |
| `CLAUDE.md` | このファイル（Claude Code向け指示） |
| `hearing-template.md` | 店主ヒアリングシート |

---

## 使用技術

- HTML5 + CSS3
- バニラJavaScript（スムーズスクロール程度の最小限）
- Google Fonts (Noto Serif JP, Noto Sans JP)
- 構造化データ: Schema.org LocalBusiness

外部ライブラリ・フレームワークは使わない（保守性最優先）。

---

## LPの構成（9セクション・縦スクロール型）

### Section 1：ヒーロー

- `site-config.json` の `hero.mainCopy` をH1で大きく
- `hero.subCopy` をサブで
- 店舗ファサード写真をフルワイド背景
- CTA 2つ：`hero.ctaPrimary`（オンライン購入）、`hero.ctaSecondary`（店舗訪問）

### Section 2：三代の物語

- 創業年（`shop.founded`）からの歩み
- 闘茶会優勝のエピソード
- 「香甘苦渋」の哲学
- 三代目の写真と店主メッセージ（`ownerMessage`）

### Section 3：こだわりの製法

- `strengths` 配列から自家ブレンド（合組）、火入れ、7種類の茶葉などを抜粋
- 製法の工程を視覚的に（写真orイラスト）

### Section 4：看板商品

- `featuredProducts` 配列からカード形式で4つ表示
- 各カードには商品名、説明、リンクボタン

### Section 5：商品ラインナップ

- `productLineup` 配列を表形式で整理
- 各行に「カテゴリ」「価格帯」「BASEリンク」

### Section 6：毎月10日のお楽しみ

- `monthlySale.title` をH2
- `monthlySale.description` を説明
- 次回特売日のカレンダー表示（手動更新前提）

### Section 7：店舗情報・アクセス

- Googleマップ埋め込み（`shop.address.coordinates` を使用）
- 営業時間・電話・住所
- アクセス（最寄り駅から徒歩）

### Section 8：オンラインで購入

- `shop.onlineStore` への大きなCTAボタン
- `featuredProducts` から3点ピックアップ

### Section 9：フォロー＆お問い合わせ

- `shop.social` 配列のSNSアイコン
- メールアドレス
- 公式LINE友だち追加ボタン

### フッター

- `shop.affiliations` 配列で加盟団体表示
- コピーライト

---

## デザイン方針

### カラーパレット（CSS Variablesで定義）

```css
:root {
  --color-primary: #2d4a3e;    /* 深い茶葉緑 */
  --color-accent: #a0764e;     /* 銅金 */
  --color-base: #f8f5ec;       /* 和紙のオフホワイト */
  --color-emphasis: #1a1a1a;   /* 墨黒 */
  --color-sub: #c8b896;        /* 薄茶 */
}
```

※ `site-config.json` の `brandColors` から値を取って動的に注入する設計でも良い。

### フォント

```css
--font-heading: 'Noto Serif JP', serif;
--font-body: 'Noto Sans JP', sans-serif;
```

### デザイン原則

- **余白を贅沢にとる**（窮屈にしない）
- **写真は大きく見せる**（フルワイド or 大判）
- **動きは控えめ**（軽いフェードインのみ、過剰なアニメは厳禁）
- **細線で和の意匠**（0.5pxの罫線・区切り線を効果的に）
- **スマホファースト**でレイアウト

### レスポンシブのブレークポイント

| 端末 | 幅 |
|---|---|
| スマホ | 〜767px |
| タブレット | 768px〜1279px |
| デスクトップ | 1280px〜 |

---

## コーディング規約

- **セマンティックHTML**：`<section>`, `<article>`, `<header>`, `<nav>`, `<footer>` を適切に使う
- **アクセシビリティ**：`aria-label`、`alt` 属性を必ず付ける
- **CSS命名**：BEM記法（例：`.hero__title`, `.product-card--featured`）
- **インラインスタイル禁止**：すべてCSS Variablesで管理
- **コメント**：セクション境界に `<!-- SECTION 1: HERO -->` のようにコメントを入れる（将来の `.skill` 化のため）
- **画像最適化**：WebP優先、フォールバックでJPG／PNG

---

## SEO・メタデータ

`site-config.json` の `seo` セクションから以下を生成：

- `<title>` タグ
- `<meta name="description">`
- Open Graph タグ（`og:title`, `og:description`, `og:image`, `og:url`）
- Twitter Card タグ
- 構造化データ（Schema.org LocalBusiness）：店舗名、住所、座標、電話、営業時間、SNS

---

## デプロイ

### ローカルプレビュー

```bash
open index.html
```

### Vercel本番デプロイ

```bash
npm i -g vercel  # 初回のみ
vercel --prod
```

---

## 将来の `.skill` 化に向けた設計

このプロジェクトは、後で `.skill` 化することを前提に作る：

1. **セクションごとに `<!-- SECTION N: NAME -->` コメントを必ず入れる**
2. **業種共通部分（ヒーロー、店舗情報、アクセス、フッター）と業種固有部分（商品、ストーリー）を明確に分離**
3. **`site-config.json` のスキーマを将来汎用化できる構造にする**
4. **CSS は CSS Variables だけで色・フォントを切り替えられるようにする**

3〜5店舗作って共通パターンが見えたら、業種別 `.skill` 化する。

---

## 完成チェックリスト

実装完了時に以下を確認：

- [ ] スマホ（375px）で崩れていない
- [ ] タブレット（768px）で崩れていない
- [ ] デスクトップ（1280px）で崩れていない
- [ ] `site-config.json` の値がすべて反映されている
- [ ] すべての画像に `alt` 属性がある
- [ ] すべてのリンクが有効（リンク切れなし）
- [ ] Lighthouse スコア90以上（Performance, Accessibility, SEO）
- [ ] 構造化データが正しい（Google Rich Results Test）
- [ ] セクション境界にコメントが入っている
