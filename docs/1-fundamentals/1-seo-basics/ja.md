---
x-title: SEO 基礎 — SEO とは何か、小規模サイトをインデックスさせる方法
x-desc: >-
  SEO の実践的な入門ガイド。検索エンジンが求めるもの、クロール・インデックス・
  ランキングの流れ、そして小規模サイトがサイトマップ、robots.txt、構造化
  データ、被リンクで素早くインデックスされる方法を解説します。
x-sidebar: SEO 基礎
x-keywords: seo, 検索エンジン最適化, クロール, インデックス, ランキング, サイトマップ, robots.txt, 被リンク
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'SEO 基礎 — SEO とは何か、小規模サイトをインデックスさせる方法'
      inLanguage: 'ja'
      about: '小規模サイトのための SEO の基礎'
---

# SEO 基礎 — SEO とは何か、小規模サイトをインデックスさせる方法

**SEO（Search Engine Optimization：検索エンジン最適化）** とは、Web ページを発見されやすく、クロールしやすく、インデックスされやすくし、検索結果で競争力を持たせるための取り組みです。小規模サイトの場合、競争の激しいキーワードで 1 位を狙う前に、まず最初の 3 つ、つまり検索エンジンがページを**見つけ、読み取り、信頼できる**状態にすることに注力するのが一般的です。

このページは SEO トピックライブラリの最初の記事で、基礎を扱います。各検索エンジンごとのガイドは、続く記事（Google、Bing、Yahoo、DuckDuckGo、Baidu、Shenma）にあります。

> **要点。** SEO = **クロール → インデックス → ランキング**。インデックスさせるには、サイトマップを送信し、適切な `robots.txt` を書き、構造化データ（JSON-LD / Schema.org）を使い、質の高い被リンクをいくつか獲得して、待ちます。これを実践すれば、小規模サイトでも通常は数日から数週間でインデックスされます。

## SEO とは？

SEO は、オーガニック（非広告）検索結果でのページの可視性を高める取り組みです。次の 3 つの段階があります。

1. **クロール。** 検索エンジンのクローラー（Googlebot、Bingbot、Baiduspider など）がページを取得します。
2. **インデックス。** クローラーがページを処理し、エンティティとクエリを軸に整理されたエンジンのインデックスに保存します。
3. **ランキング。** ユーザーが検索すると、エンジンはインデックス済みのページを関連性 + 権威性 + 鮮度 + … で順位付けし、上位の結果を表示します。

SEO とは、この各段階に働きかけることです。クロール：ページに到達でき、かつ高速であること。インデックス：ページを解析でき、構造化データがあり、内部リンクでつながっていること。ランキング：被リンク、コンテンツの質、E-E-A-T のシグナルで権威性を築くこと。

## 検索エンジンのしくみ — パイプライン

```mermaid
flowchart LR
  A[Web ページ<br/>+ サイトマップ] --> B[クロール<br/>Googlebot / Bingbot / Baiduspider]
  B --> C[解析<br/>HTML, CSS, JS, 構造化データ]
  C --> D[インデックス<br/>エンティティ / クエリ単位で整理]
  D --> E[クエリ<br/>ユーザーの検索]
  E --> F[ランキング<br/>関連性 + 権威性 + 鮮度]
  F --> G[SERP<br/>検索結果ページ]
```

5 つの段階があり、SEO はそのすべてに作用します。

| 段階 | 何が起きるか | SEO の打ち手 |
| --- | --- | --- |
| **クロール** | クローラーがページを取得する。 | `robots.txt` で許可し、サーバーを高速に保ち、リンク切れをなくす。 |
| **解析** | HTML / CSS / JS / 画像が解析される。 | クリーンなマークアップ、画像の遅延読み込み、JS にはサーバーサイドレンダリング。 |
| **インデックス** | ページがインデックスに保存される。 | 構造化データ（JSON-LD / Schema.org）、メタタグ、サイトマップ。 |
| **ランキング** | クエリがインデックスと照合され、ランキングアルゴリズムがページを採点する。 | コンテンツの質、被リンク、E-E-A-T、Core Web Vitals。 |
| **配信** | 上位の結果がユーザーに表示される。 | title タグ、メタディスクリプション、リッチリザルトの対象になること。 |

## 小規模サイトを素早くインデックスさせる方法

小規模サイトで最もよくある SEO の悩みは、「新しいページが Google に出てこない」です。チェックリストを紹介します。

### 1. サイトマップを送信する

**サイトマップ**とは、インデックスさせたいすべての URL を列挙した XML ファイルです。ほとんどの検索エンジンは、それぞれのウェブマスターツールからサイトマップを受け付けています。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/</loc>
    <lastmod>2026-09-22</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://example.com/about</loc>
    <lastmod>2026-09-20</lastmod>
  </url>
</urlset>
```

送信先：

- **Google：** [Search Console](https://search.google.com/search-console) → サイトマップ。
- **Bing：** [Webmaster Tools](https://www.bing.com/webmasters) → サイトマップ。
- **Baidu：** [搜索资源平台](https://ziyuan.baidu.com/) → サイトマップの送信。

### 3. 適切な `robots.txt` を用意する

`robots.txt` はドメインのルートに置きます。クローラーが取得してよいものを伝えます。

```txt
# Allow everything by default
User-agent: *
Allow: /

# Block the admin panel
Disallow: /admin/

# Sitemap location
Sitemap: https://example.com/sitemap.xml
```

よくある間違い：

- **CSS / JS をブロックする。** 検索エンジンはページをレンダリングするためにこれらを必要とします。ブロックするとランキングに悪影響が出ます。
- **サイト全体をブロックする。** うっかりタイプミスで起こりがちです。
- **サイトマップを宣言していない。** `Sitemap:` 行を追加しましょう。

### 4. 構造化データ（JSON-LD / Schema.org）を使う

構造化データは、検索エンジンがページを理解する助けになります。多くの検索エンジンは、これを使ってリッチリザルト（FAQ のアコーディオン、記事カード、商品カード）を表示します。

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "SEO Basics — What It Is and How Small Sites Get Indexed",
  "author": {
    "@type": "Organization",
    "name": "x-cmd"
  },
  "datePublished": "2026-09-22",
  "dateModified": "2026-09-22",
  "publisher": {
    "@type": "Organization",
    "name": "x-cmd"
  }
}
</script>
```

主なタイプ：

| タイプ | 用途 |
| --- | --- |
| `Article` | ブログ記事、ニュース、編集記事。 |
| `Product` | EC の商品ページ。 |
| `FAQPage` | 複数の Q&A を載せた FAQ。 |
| `HowTo` | 手順を追った説明。 |
| `Organization` | 会社・プロジェクトのトップページ。 |
| `BreadcrumbList` | パンくずナビゲーション。 |
| `WebSite` + `SearchAction` | SERP に表示されるサイト内検索ボックス。 |

### 5. 被リンクを獲得する

被リンクとは、他のサイトから自サイトへのリンクです。Google と Bing にとって、最も重要なオフページのランキングシグナルです。

小規模サイトの場合：

- **ディレクトリに登録する。** Hacker News、Product Hunt、GitHub trending、関連するサブレディット、ニッチなディレクトリ。
- **ゲスト投稿。** 自分のジャンルの他のブログに記事を書き、自サイトへのリンクを載せてもらう。
- **独自の調査。** 他者が引用するデータや分析を公開する。
- **プレス / 言及。** ローンチを告知し、HARO / Qwoted で記者からの問い合わせに答える。

避けるべきこと：

- **リンクファーム。** Google はペナルティを科します。
- **有料リンク。** Google のガイドラインで禁止されており、手動による対策につながることがあります。

### 6. 待って、カバレッジを確認する

サイトマップを送信したあとの目安：

- **Google：** 小規模サイトで 1〜7 日。ページに内部リンクと外部リンクがあれば、より早くなります。
- **Bing：** 多くの場合 Google より早い（数時間〜数日）。
- **Baidu：** 最も遅く、新規サイトで 1〜4 週間。また、コンテンツの種類によっては ICP备案（中国の届出）も必要です。

カバレッジは各エンジンのウェブマスターツールで確認します。正確な URL は各検索エンジンの記事を参照してください。

## ランキング要因 — 本当に重要なもの

2026 年版のリスト（Google 中心。Bing と Baidu にも似た要因がありますが、同一ではありません）：

### コンテンツ

- **品質 + 独自性。** 長文で独自性のあるコンテンツが強い。
- **E-E-A-T。** Experience（経験）、Expertise（専門性）、Authoritativeness（権威性）、Trustworthiness（信頼性）。YMYL（Your Money or Your Life）のトピックでは特に重要です。
- **鮮度。** 時事性のあるクエリでは新しいほうが有利。
- **検索意図との一致。** ページはクエリに答えているか。

### 技術

- **Core Web Vitals。** LCP（Largest Contentful Paint）、INP（Interaction to Next Paint）、CLS（Cumulative Layout Shift）。競争するにはすべて「良好」が必要です。
- **モバイルフレンドリー。** 2018 年からモバイルファーストインデックス。
- **HTTPS。** 2014 年から必須。
- **構造化データ。** リッチリザルトの助けになる。

### オフページ

- **被リンク。** オフページ要因の第 1 位。
- **ブランドの言及。** リンクのない言及も数に入ります。
- **ドメインの権威性。** 長年かけて積み上がる。

### ユーザーシグナル

- **SERP からの CTR。** title とメタディスクリプションが重要。
- **滞在時間。** ユーザーがすぐ SERP に戻る（ポゴスティッキング）と、ページの順位は下がります。
- **直帰率。** 似たシグナル。

## 小規模サイトがやりがちな SEO のミス

- **内部リンクがない。** ページ同士が参照し合わず、クローラーに見落とされる。
- **JavaScript だけのレンダリング。** クローラーには空のページに見える。サーバーサイドレンダリングかプリレンダリングを使いましょう。
- **ページが遅い。** Core Web Vitals は重要。LCP が 2.5 秒超だと不利です。
- **重複コンテンツ。** 複数の URL が同じコンテンツを返す。canonical タグを使いましょう。
- **薄いコンテンツ。** 300 語未満のページが上位に来ることはまれです。
- **リンクを買う。** リスクが高く、手動による対策につながることがある。
- **キーワードの詰め込み。** 本来の内容が埋もれ、ペナルティの対象になる。
- **モバイルを忘れる。** モバイルファーストインデックスは現実です。
- **構造化データがない。** リッチリザルトを逃す。
- **インデックスが遅い。** サイトマップは送信したのに、IndexNow / Bing に通知していない。

## 小規模サイトの SEO に欠かせないツール

| ツール | 用途 | 費用 |
| --- | --- | --- |
| **Google Search Console** | インデックス状況、クエリ、手動による対策。 | 無料 |
| **Bing Webmaster Tools** | Bing 向けの同様のツール。 | 無料 |
| **Baidu Search Resource Platform** | Baidu 向けの同様のツール。 | 無料 |
| **IndexNow** | Bing、Yandex、Seznam などへの即時 URL 送信。 | 無料 |
| **Lighthouse** | Core Web Vitals + アクセシビリティ監査。 | 無料（Chrome に内蔵） |
| **PageSpeed Insights** | クラウド上の Lighthouse。 | 無料 |
| **Ahrefs / Semrush / Moz** | 被リンクとキーワードのリサーチ。 | 有料 |
| **Screaming Frog** | サイトをクロールし、リンク切れなどを見つける。 | フリーミアム |
| **schema.org validator** | 構造化データの検証。 | 無料 |

## クイックチェックリスト — 初回インデックス

まっさらなサイトをインデックスさせるための 30 分チェックリスト：

- [ ] ドメインを取得済みで、DNS が解決できる。
- [ ] サイトが HTTPS で配信されている。
- [ ] `robots.txt` がルートにあり、サイトをブロックしていない。
- [ ] `sitemap.xml` に重要なページがすべて載っている。
- [ ] すべてのページに固有の `<title>` と `<meta name="description">` がある。
- [ ] トップページに少なくとも 1 つの構造化データがある。
- [ ] Google Search Console：ドメインを確認し、サイトマップを送信する。
- [ ] Bing Webmaster Tools：確認し、サイトマップを送信する。
- [ ] Baidu Search Resource Platform：確認し、サイトマップを送信する。
- [ ] IndexNow：URL を送信する（Bing / Yandex / Seznam で即時インデックス）。
- [ ] Lighthouse：LCP < 2.5 秒、INP < 200 ms、CLS < 0.1。

## 次に読むもの

検索は施策のひとつにすぎません。「権威性」の指標面は、[DA / DR — Moz vs Ahrefs](https://x-cmd.com/seo/da)、[Google SEO + Search Console](https://x-cmd.com/seo/google-seo)、[Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow)、[Yahoo Search](https://x-cmd.com/seo/yahoo)、[DuckDuckGo](https://x-cmd.com/seo/duckduckgo)、[Yandex](https://x-cmd.com/seo/yandex)、[Baidu](https://x-cmd.com/seo/baidu)、[Shenma](https://x-cmd.com/seo/shenma)、[Sogou](https://x-cmd.com/seo/sogou) で扱っています。

## 情報源と公式リソース

- **[Google Search Central](https://developers.google.com/search)**
- **[Bing Webmaster Tools](https://www.bing.com/webmasters)**
- **[IndexNow](https://www.indexnow.org/)**
- **[Schema.org](https://schema.org/)**
- **[Webmasters Stack Exchange](https://webmasters.stackexchange.com/)**
- **[MDN — `robots.txt`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Robots-Tag)**
