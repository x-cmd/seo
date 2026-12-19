---
x-title: Bing SEO と IndexNow — ウェブマスターツール、即時インデックス、URL 送信
x-desc: >-
  2026 年の Bing SEO を実践的に解説します —— Bing ウェブマスターツール、URL を
  即時に送信できる IndexNow プロトコル、そして Bing と Google の違い。
x-sidebar: Bing SEO + IndexNow
x-keywords: bing seo, bing ウェブマスターツール, indexnow, bingbot, bing インデックス
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Bing SEO + IndexNow'
      inLanguage: 'ja'
      about: 'Bing 検索エンジン最適化'
---

# Bing SEO と IndexNow — ウェブマスターツール、即時インデックス、URL 送信

**Bing** は Microsoft の検索エンジンで、2026 年時点で**世界の検索市場の約 3.5%** を占めています。Bing は **DuckDuckGo**、**Ecosia**、**Yahoo**(2009 年以降)、そのほかいくつかの小規模な検索エンジンとバックエンドを共有しています。Bing 向けに最適化すれば、このファミリー全体をカバーできます。

SEO 担当者にとって最大の目玉は **IndexNow** です。Bing が共同開発したプロトコルで、URL を追加・更新・削除したときに、1 つのエンドポイントへ通知するだけで済みます。URL は数日ではなく、数分でクロール・インデックスされます。

> **TL;DR.** Bing SEO = ウェブマスターツール + IndexNow + Google に近いランキング要因。IndexNow で即時にインデックスされます。Bing は Yahoo などの小規模な検索エンジンと共有されているため、Bing を一度最適化すればファミリー全体に効きます。

## なぜ Bing なのか

- **世界の検索市場の約 3.5%**(StatCounter 2026 年第 2 四半期)。
- **米国のデスクトップ検索市場の約 6.5%**(米国では比率が高め)。
- **Yahoo、DuckDuckGo、Ecosia とバックエンドを共有** —— これらの大半は Bing のインデックスで動いています。
- **Microsoft エコシステムとの統合** —— Windows のスタート、Edge、Office、Copilot、MSN。
- **IndexNow** —— 即時インデックスのプロトコル。

## Bing ウェブマスターツール — 無料のツール

**Bing ウェブマスターツール(BWT)** は、Bing の SEO に欠かせない無料ツールです。Google Search Console に相当します。

### セットアップ

1. [Bing ウェブマスターツール](https://www.bing.com/webmasters)を開きます。
2. サイトを追加し、次のいずれかで所有権を確認します。
   - **Bingbot の XML ファイルをアップロード** —— ルートに `BingSiteAuth.xml` を置きます。
   - **メタタグ** —— `<meta name="msvalidate.01" content="...">`。
   - **DNS CNAME** —— `bing.com` の検証用レコード。
   - **Google Search Console からインポート** —— すでに Google で確認済みなら最も簡単です。
3. 確認が済むと、24〜72 時間以内に BWT がデータの収集を始めます。

### 毎日・毎週のワークフロー

1. **ダッシュボード** → 概要:クロールの問題、インデックス済みページ、トラフィック、手動によるアクション。
2. **レポート → SEO** → ページ内の問題、キーワード分析、被リンク分析。
3. **URL 検査** → URL の送信、クロール状況の確認、ブロック、再インデックス。
4. **サイトマップ** → XML サイトマップを送信。
5. **IndexNow** → URL を送信(最大の目玉機能。下記参照)。
6. **クロール制御** → ディレクトリごとにボットをブロック/許可。
7. **手動によるアクション** → Bing からペナルティを受けていないか確認。

## IndexNow — 即時インデックス

**IndexNow** は Microsoft Bing と Yandex が共同開発したプロトコルです(その後 Seznam、Naver、DuckDuckGo などが参加)。URL が追加・更新・削除されたらすぐに送信すると、検索エンジンが数分以内にクロールします。

### なぜ重要なのか

従来のインデックス:

- URL を公開 → 次のクロールサイクルを待つ(小規模サイトでは数日〜数週間)。
- サイトマップを送信 → Bing が処理するのを待つ(数時間)。

IndexNow を使うと:

- URL を公開 → IndexNow API に POST → 数分以内に URL が取得される。
- URL を更新 → もう一度 POST → 再クロールされる。
- URL を削除 → 削除を POST → インデックスから削除される。

### IndexNow のしくみ

```mermaid
flowchart LR
  A[自分のサイト<br/>URL の公開 / 更新 / 削除] --> B[POST 先<br/>api.indexnow.org]
  B --> C[IndexNow API<br/>URL をキューに登録]
  C --> D[Bing クローラー<br/>数分以内に取得]
  C --> E[Yandex / Seznam<br/>+ ほかの検索エンジン]
  C --> F[DuckDuckGo<br/>Bing のバックエンド経由]
  D --> G[Bing インデックス]
  E --> H[Yandex インデックス]
  F --> I[DuckDuckGo インデックス]
```

### API キーを生成する

1. [indexnow.org](https://www.indexnow.org/) を開き、**Get Started** をクリックします。
2. キーを生成します —— 8 文字以上の英小文字と数字。例:`a1b2c3d4e5f6g7h8`。
3. キーをテキストファイルとしてルートに置きます:`https://example.com/a1b2c3d4e5f6g7h8.txt`。ファイルの内容はキーそのものにします。
4. すべての URL で同じキーを使います。

### 1 件の URL を送信する

```sh
curl "https://api.indexnow.org/indexnow?url=https%3A%2F%2Fexample.com%2Fnew-page&key=a1b2c3d4e5f6g7h8"
```

### 複数の URL を送信する

```sh
# JSON でまとめて送信
curl -X POST "https://api.indexnow.org/indexnow" \
  -H "Content-Type: application/json" \
  -d '{
    "host": "example.com",
    "key": "a1b2c3d4e5f6g7h8",
    "keyLocation": "https://example.com/a1b2c3d4e5f6g7h8.txt",
    "urlList": [
      "https://example.com/new-page-1",
      "https://example.com/new-page-2",
      "https://example.com/new-page-3"
    ]
  }'
```

制限:

- 1 回の POST につき 10,000 URL まで。
- レート制限は 1 秒あたり 1 リクエスト。
- URL は絶対 URL で、パーセントエンコードされている必要があります。

### CMS から URL を送信する

ほとんどの CMS は IndexNow に標準で対応しています。

- **WordPress** —— Microsoft 製の *IndexNow Plugin* などのプラグイン。
- **Drupal** —— IndexNow モジュール。
- **Shopify** —— アプリ経由での部分的な対応。
- **独自 CMS** —— 公開ワークフローから API に POST します。

## 2026 年の Bing のランキング要因

Bing のランキング要因は Google とかなり重なりますが、重視する点には違いもあります。

### Google と共通する点

- **コンテンツの品質 + E-E-A-T に近いシグナル。**
- **被リンク** —— 質も量も重要です。
- **HTTPS。**
- **モバイル対応。**
- **ページ速度。**
- **構造化データ** —— Bing は Schema.org の JSON-LD を利用します。

### Google と異なる点

- **ソーシャルシグナルをより重視。** Bing は、ソーシャルでのシェア(Twitter、Facebook、Reddit など)を Google より重く見ていると公式に説明しています。
- **完全一致キーワード。** Bing はより文字どおりに解釈します —— タイトル、URL、本文に完全一致のキーワードがあることがより重要です。
- **ドメインの運用年数。** Bing は Google よりやや運用年数を重視します。
- **マルチメディア。** Bing は画像・動画・音声のあるページを評価し、Google 以上に評価することもあります。
- **Wikipedia や権威あるディレクトリへの掲載。** Bing は権威あるディレクトリ(DMOZ 系、Wikipedia)をより重く見ます。

### Bing 特有の技術的要因

- **ページネーションタグ** —— Bing は分割されたコンテンツに `<link rel="next">` / `<link rel="prev">` を使うことを好みます。
- **`robots.txt`** —— Bingbot を許可する必要があります。
- **XML サイトマップ** —— BWT に送信します。
- **クリーンな URL** —— 内容がわかり、パラメータが多すぎないもの。
- **多言語サイト** —— わかりやすくするために `hreflang` を使います。

## Bing のペナルティ

Bing は次のような場合にサイトへペナルティを科すことがあります。

| 種類 | 検出方法 | 対処方法 |
| --- | --- | --- |
| **クローキング** | BWT → 手動によるアクション | ボットにもユーザーにも同じコンテンツを見せる。 |
| **リンクスパム** | BWT → 手動によるアクション | 不正なリンクを否認(disavow)または削除する。 |
| **低品質コンテンツ(thin content)** | カバレッジレポート | 価値を加えるか、削除する。 |
| **キーワードの詰め込み** | SEO レポート | 人のために書く。 |
| **隠しテキスト** | 手動レビュー | 隠しテキストを使わない。 |

Google のペナルティの多くは、そのまま Bing には当てはまりません。Bing のスパムへの許容度は、緩いこともあれば厳しいこともあります。BWT を定期的に確認しましょう。

## Bing ウェブマスターツールと Google Search Console の比較

| 機能 | Bing ウェブマスターツール | Google Search Console |
| --- | --- | --- |
| インデックス状況 | ✅ | ✅ |
| URL の送信 | ✅(IndexNow —— 即時) | ✅(URL 検査 —— 手動) |
| サイトマップ | ✅ | ✅ |
| 被リンク | ✅(限定的) | ✅(リンクレポート) |
| キーワード / クエリ | ✅ | ✅ |
| Core Web Vitals | ⚠️(サードパーティ) | ✅(CrUX) |
| モバイル ユーザビリティ | ✅ | ✅ |
| 手動によるアクション | ✅ | ✅ |
| 構造化データ | ✅ | ✅(拡張) |
| IndexNow | ✅ | ❌ |

## Bing + IndexNow クイックチェックリスト

30 分でできるチェックリストです。

- [ ] Bing ウェブマスターツールでサイトの所有権を確認済み(可能なら GSC からインポート)。
- [ ] サイトマップを BWT に送信済み。
- [ ] `robots.txt` で `Bingbot` を許可している。
- [ ] IndexNow の API キーを生成済み。
- [ ] キーファイルを `https://example.com/<key>.txt` に設置済み。
- [ ] CMS が公開・更新・削除のたびに IndexNow へ POST するよう設定済み。
- [ ] 最も重要な URL 上位 10 件を IndexNow に手動で送信。
- [ ] 24 時間後に BWT を確認 —— 送信した URL がカバレッジに表示されているはずです。

## 次に読むもの

Bing のインデックスは、[Yahoo Search](https://x-cmd.com/seo/yahoo)、[DuckDuckGo](https://x-cmd.com/seo/duckduckgo)、[Yandex](https://x-cmd.com/seo/yandex)、[Baidu](https://x-cmd.com/seo/baidu)、[Shenma](https://x-cmd.com/seo/shenma)、[Sogou](https://x-cmd.com/seo/sogou) にも供給されています。

## 出典と公式リソース

- **[Bing ウェブマスターツール](https://www.bing.com/webmasters)**
- **[IndexNow](https://www.indexnow.org/)**
- **[Bing Webmaster ブログ](https://blogs.bing.com/webmaster/)**
- **[Bingbot のドキュメント](https://www.bing.com/webmasters/help/bergoly-crawler-faqs)**
