---
x-title: Baidu SEO — 中国語検索、ICP 届出、百度搜索资源平台（Baidu Search Resource Platform）
x-desc: >-
  Baidu は中国語圏で圧倒的なシェアを持つ検索エンジンで、2026 年の中国語検索市場の
  約 75% を占めます。中国本土のサイトには ICP 届出が必要です。Baidu Search Resource
  Platform（ziyuan.baidu.com）でサイトマップと手動での URL 送信ができます。
x-sidebar: Baidu SEO
x-keywords: baidu seo, baidu search resource platform, icp 届出, baidu spider, baidu zhanzhang
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Baidu SEO'
      inLanguage: 'ja'
      about: '検索エンジン Baidu 向けの SEO'
---

# Baidu SEO — 中国語検索、ICP 届出、百度搜索资源平台（Baidu Search Resource Platform）

**Baidu** は中国語圏で圧倒的なシェアを持つ検索エンジンで、2026 年の**中国語検索市場の約 75%** を占めています。中国本土向けの中国語コンテンツでは、Baidu が標準の検索エンジンです。Google はほとんどブロックされています。

Baidu には独自のランキング要因、独自のクローラー（Baiduspider / Baiduspider-image）、独自のウェブマスターツール（Baidu Search Resource Platform、百度搜索资源平台）、そして独自のプロダクト群（Baidu Tieba、Baike、Zhidao、Maps）があります。

この記事では Baidu 固有の SEO、つまり Baidu 向けの最適化方法、ICP 届出の要件、Baidu と Google の違いを扱います。

> **TL;DR.** Baidu SEO = ICP 届出 + 中国語コンテンツ + Baidu Search Resource Platform + Baidu 自社プロダクトとの結びつき。インデックスは Google より遅く、古いドメインが有利で、title・meta・キーワード密度が重く見られ、Schema.org JSON-LD に対応しています。

## なぜ Baidu なのか

- **中国語検索市場の約 75%**（StatCounter、2026 年第 2 四半期）。
- **クエリ数ベースで中国本土の検索トラフィックの約 50% 以上。**
- **中国語ブラウザーの既定の検索エンジン。**
- **AI 機能への積極投資** — Baidu Ernie、中国語の AI Overviews。

ターゲットが中国本土にいる、または中国語を話すなら、Baidu が主戦場です。香港・台湾・海外の中国語話者も Baidu を使いますが、そちらでは Google のほうが有力な第二の選択肢です。

## Baidu と Google の違い

Baidu のアルゴリズムは基本部分（コンテンツの質、被リンク、技術面の健全性）では Google に似ていますが、重視する点が異なります。

### Baidu が Google と異なる点

- **ICP 届出が必須**（中国本土のサイト）。未届出だと検索結果が制限されたり削除されたりすることがあります。
- **title と meta keywords の比重が大きい。** Baidu は従来から `<meta name="keywords">` タグを評価します（Google は無視します）。
- **キーワード密度** — Baidu は本文中のキーワードの繰り返しを Google より重く見ます。
- **ドメインの年齢** — Baidu は Google より古いドメインを優遇します。
- **Tieba / Baike / Zhidao からのリンク** — Baidu は検索結果で自社プロダクトを上位に表示します。
- **HTTPS** — 2015 年から必須。
- **インデックスが遅い** — 新規サイトで 1〜4 週間（Google は 1〜7 日）。
- **モバイル対応** — 独自のモバイル要件があります。

### Baidu が Google と共通する点

- **コンテンツの質と E-E-A-T に近いシグナル**（Baidu には独自版があり、「搜索结果质量」と呼ばれることもあります）。
- **被リンク** — 質と量。
- **構造化データ** — Baidu は Schema.org JSON-LD に対応しています。
- **モバイル** — モバイル対応は必須です。
- **ページ速度** — Baidu 独自の MIP フレームワークを含みます（2026 年時点でほぼ廃止され、標準の Accelerated Mobile Pages に置き換えられました）。
- **サイトマップ** — XML サイトマップを受け付けます。

## ICP 届出（备案）

中国本土のサーバーについては、中国では工業情報化部（MIIT）への **ICP 届出**（备案、「bei'an」）が必要です。

ICP 届出がない場合：

- 中国本土のサーバーから配信されるサイトは、中国の ISP にブロックされることがあります。
- Baidu が、未届出のサイトを検索結果で抑制することがあります。
- Apple は、中国国外のアプリ公開者が中国でアプリを配信するには ICP 届出を求めています。

届出の手順：

1. 中国本土のサーバー（Aliyun、Tencent Cloud など）にサイトをホストします。
2. ホスティング事業者に登録します。
3. ホスティング事業者のポータルから届出を提出します。事業者が MIIT への届出を代行します。
4. 承認まで 7〜20 日待ちます。
5. サイトのフッターに ICP 番号を記載します（必須）。

2 種類あります：

- **ICP备案**（bei'an）— 中国国内から配信するすべてのサイトに必要。
- **公安备案**（gongan bei'an）— ユーザー生成コンテンツ（フォーラム、コメント）のあるサイトに必要。

海外のサーバー（香港、シンガポール、米国）では、ICP 届出は**不要**です。Baidu はそれでもサイトをインデックスしますが、中国国内でホストされたサイトに比べて競争上の優位性は小さくなる場合があります。

## Baidu Search Resource Platform

**[百度搜索资源平台](https://ziyuan.baidu.com/)** は Baidu の無料ウェブマスターツールで、Google Search Console と Bing Webmaster Tools に相当します。

### セットアップ

1. [百度搜索资源平台](https://ziyuan.baidu.com/) にアクセスします。
2. Baidu アカウント（百度账号）でログインします。
3. 次のいずれかでサイトを確認（検証）します：
   - **HTML ファイル** — ルートに置く `baidu_verify_*.html`。
   - **meta タグ** — `<meta name="baidu-site-verification" content="...">`。
   - **DNS CNAME** — Baidu 専用の確認用レコード。
4. 確認後、24〜72 時間以内にデータの収集が始まります。

### 日次・週次のワークフロー

1. **数据监控** → 検索クエリ、インデックス済みページ、クロールエラー。
2. **链接提交** → サイトマップ送信、URL の手動送信、API 送信。
3. **抓取诊断** → クローラーの状態、robots.txt の確認。
4. **搜索展现** → SERP での見え方、リッチリザルト。
5. **移动适配** → モバイルフレンドリーテスト。
6. **百度站长工具** → 被リンク分析、キーワード分析。

## Baidu への URL 送信

Baidu には URL を送信する方法が 4 つあります：

### 1. サイトマップ送信

Google / Bing と同じ XML サイトマップ形式です。Baidu Search Resource Platform のサイトマップツールから送信します。

### 2. 手動送信

Search Resource Platform に URL を 1 件、または最大 20 件貼り付けます。重要な新規コンテンツに限って、控えめに使ってください。

### 3. API 送信

```sh
curl -X POST "https://ziyuan.baidu.com/linksubmit/jsonandsubmit" \
  -d 'site=example.com&token=YOUR_TOKEN&type=original' \
  -F "urls[]=https://example.com/new-page-1" \
  -F "urls[]=https://example.com/new-page-2"
```

上限：1 回の送信につき 1,000 URL、サイトごとに 1 日 10 回まで。

### 4. 自動プッシュ（JS スニペット）

Baidu は、ページに埋め込む JavaScript スニペットを提供しています。ユーザーがページを訪れるたびに、その URL が Baidu にプッシュされます。

```html
<script>
(function(){
    var bp = document.createElement('script');
    bp.src = '//push.zhanzhang.baidu.com/push.js';
    var s = document.getElementsByTagName("script")[0];
    s.parentNode.insertBefore(bp, s);
})();
</script>
```

これは Baidu でいちばん手軽な「自動プッシュ」の仕組みで、ページが表示されるたびに URL が Baidu のキューに送られます。

## Baidu 固有のランキング要因

### コンテンツ

- **title** — 最も重く見られるページ内シグナル。主要キーワードを入れます。
- **meta description** — Baidu は評価します（Google はランキングに使いません）。
- **meta keywords** — Baidu は読み取ります（Google は無視します）。
- **H1 / H2 / H3** — 構造が重要です。
- **キーワード密度** — 2〜3% が従来の目安です（Google は無視します）。
- **オリジナルコンテンツ** — Baidu はスクレイピングや寄せ集めのコンテンツにペナルティを与えます。
- **Baidu Tieba / Baike / Zhidao での存在感** — Baidu のプロダクト内に関連ページがあると、サイトを間接的に後押しできます。

### 技術

- **ICP 届出** — 中国本土向け。
- **HTTPS** — 必須。
- **モバイル対応** — 必須。
- **ページ速度** — Baidu の MIP（mobile instant page）フレームワークは 2026 年時点でほぼ廃止されています。
- **構造化データ** — Baidu は Schema.org JSON-LD に対応し、Baidu 独自のスキーマ（Baidu Tongyong、百度通用）にも対応しています。
- **サイトマップ** — Search Resource Platform から送信します。

### 外部要因

- **被リンク** — 質と量。Baidu は中国のドメイン（`.cn`、`.com.cn`、`.com`）からの被リンクを、海外ドメインより重く見ます。
- **アンカーテキスト** — Baidu は完全一致のアンカーテキストを Google より重く見ます。
- **ドメインの年齢** — 古い中国のドメインほど上位に表示されやすくなります。

## Baidu の AI 機能

2026 年、Baidu は次の機能を提供しています：

- **AI 摘要** — 中国語クエリ向けの AI Overview に相当する機能。
- **Baidu Ernie** — Baidu の基盤となる LLM。
- **AI Search** — チャット形式のクエリインターフェース。

Google / DuckDuckGo と同じ流れです。質の高い情報源を引用し、一次情報に基づく長文の中国語コンテンツが評価されます。

## Baidu SEO のよくある失敗

- **ICP 届出がない** — 中国国外でホストするサイトには不要ですが、中国本土でホストして ICP がないサイトは不利になります。
- **中国向けなのに英語のみのコンテンツ** — Baidu は中国語コンテンツを上位に表示します。簡体字中国語に翻訳し、簡体字中国語のキーワードを使ってください。
- **title のキーワード詰め込み** — `<title>SEO|SEM|PPC|...
  </title>` のような記述はペナルティの対象です。
- **隠しテキスト** — 背景と文字を同じ色にするとペナルティの対象です。
- **リンクの購入** — Baidu に抑制されることがあります。
- **サイトマップの未送信** — サイトマップがないと、Baidu のクローラーがページを見逃すことがあります。
- **Tieba / Baike / Zhidao での存在感がない** — Baidu 自社プロダクトに存在感があると、間接的に有利です。

## Baidu クイックチェックリスト

中国市場向けサイトの 1 時間チェックリストです：

- [ ] ICP 届出を取得済み（中国本土のサーバー）。
- [ ] フッターに ICP 番号を表示。
- [ ] Baidu Search Resource Platform のアカウントを作成済み。
- [ ] HTML / meta / DNS のいずれかでサイトを確認済み。
- [ ] XML サイトマップを送信済み。
- [ ] 自動プッシュの JS スニペットを設置済み。
- [ ] すべての title と meta description が簡体字中国語。
- [ ] HTTPS を強制。
- [ ] モバイルフレンドリーテストに合格。
- [ ] 構造化データを実装済み（JSON-LD または Baidu 独自）。
- [ ] 中国の `.cn` / `.com.cn` ドメインからの被リンクが 3 件以上。

## Baidu と Google の比較一覧

| 項目 | Baidu | Google |
| --- | --- | --- |
| 言語 | 中国語（簡体字）が中心 | グローバル |
| ICP 届出 | 必須（中国本土） | なし |
| meta keywords | 評価する | 無視 |
| キーワード密度 | 評価する | 無視 |
| ドメインの年齢 | 評価する | わずかに評価 |
| Tieba / Baike | 自社プロダクトが上位 | 該当なし |
| サイトマップ | ✅ | ✅ |
| 構造化データ | Schema.org + Baidu 独自 | Schema.org |
| インデックス速度 | 1〜4 週間（遅い） | 1〜7 日 |
| AI 機能 | AI 摘要 + Ernie | AI Overviews + Gemini |
| 市場シェア（2026 年第 2 四半期） | 中国語検索の約 75% | 世界の約 91% |

## 次に読む

Baidu と同じ中国語圏の検索エンジンには [Shenma](https://x-cmd.com/seo/shenma) と [Sogou](https://x-cmd.com/seo/sogou) があります。

## 出典と公式リソース

- **[Baidu Search Resource Platform](https://ziyuan.baidu.com/)**
- **[Baidu Tieba](https://tieba.baidu.com/)**
- **[Baidu Baike](https://baike.baidu.com/)**
- **[Baidu Zhidao](https://zhidao.baidu.com/)**
- **[Baidu Maps](https://map.baidu.com/)**
- **[ICP 届出の情報（Aliyun）](https://help.aliyun.com/knowledge_detail/31745.html)**
- **[Baidu Search Help (zh)](https://help.baidu.com/question?prod_en=zhidao)**
