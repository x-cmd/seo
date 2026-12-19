---
x-title: Shenma SEO — 中国のモバイルユーザー向け、UC ブラウザのモバイル検索エンジン
x-desc: >-
  Shenma(神马)は UC Browser / Alibaba が運営する、モバイルに特化した中国の
  検索エンジンです。中国のモバイル端末で存在感があり、独自のランキング要因と
  AdRank 型の広告システムを持ちます。Shenma 向けの最適化方法を解説します。
x-sidebar: Shenma SEO
x-keywords: shenma seo, shenma 検索, uc browser, m.shenma, sm.cn, 中国 モバイル seo
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Shenma SEO'
      inLanguage: 'ja'
      about: '検索エンジン Shenma 向けの検索エンジン最適化'
---

# Shenma SEO — 中国のモバイルユーザー向け、UC ブラウザのモバイル検索エンジン

**Shenma(神马)** は、**UC Browser**(現在は Alibaba 傘下)が運営する、モバイルに特化した中国の検索エンジンです。2014 年に始まり、もともと UC Browser に標準で組み込まれていた検索バーから発展して、現在は中国のモバイル端末向けの独立した検索サービスになっています。

Shenma が重要なのは、**UC Browser が中国で最も普及しているモバイルブラウザの一つ**だからです。特にローエンドの Android 端末や、二線・三線都市で多く使われています。Shenma のモバイル検索結果は複数のソース(Alibaba 自身のエコシステムとサードパーティのインデックスを含む)から集約されています。

この記事では Shenma 固有の SEO を扱います。Shenma 向けの最適化方法、Baidu との違い、中国のモバイル検索で上位表示を狙うための具体的な手順を説明します。

> **要点。** Shenma SEO = 中国のユーザーに向けたモバイルファースト SEO。複数のソースから結果を集約し、モバイルフレンドリーなページを優遇し、Alibaba エコシステム(UC、Alipay)と連携しています。独自のウェブマスターツールはないため、Baidu Search Resource Platform と Google Search Console を使います(Shenma は Googlebot を参照します)。

## なぜ Shenma なのか

- **中国の主要なモバイル検索エンジンの一つ。** UC Browser は、中国の多くのローエンド〜ミドルレンジ Android 端末で標準ブラウザになっています。
- **Alibaba の後ろ盾。** UC Browser、Alipay、Taobao / Tmall、1688 など、Alibaba のエコシステムと深く統合されています。
- **集約された検索結果。** 複数のソース(Google に近いクロール、パートナー API)から取得します。
- **AI 機能。** 2024 年から AI 智能回答(AI による回答)を提供しています。

中国のモバイル層にとって、Shenma は無視できない存在です。デスクトップでは順位が下がり、海外在住の中国語ユーザーにとっては重要度が下がります。

## Shenma と Baidu の違い

Shenma のアルゴリズムとランキング要因は Baidu と重なる部分があります(どちらも中国語の検索エンジンで、利用者層も似ています)が、重視する点が異なります。

### Shenma が Baidu と異なる点

- **モバイルファースト。** Shenma はモバイル専用で、デスクトップの順位は関係ありません。
- **集約型インデックス。** Googlebot がクロールしたページ(Shenma は Google のインデックスを参照します)、Baidu Tieba / Baike、パートナー API から取得します。
- **Alibaba エコシステムの重み。** Taobao / Tmall / 1688 / Alipay からリンクされたページは上位に表示されやすくなります。
- **UC Browser との統合。** 標準の検索バーであり、UC Browser 向けのページが上位に出やすい傾向があります。
- **独自のウェブマスターツールがない。** Baidu の ziyuan.baidu.com と違い、Shenma は公開されたウェブマスターツールを提供していません。

### Shenma が Baidu と共通する点

- **モバイルフレンドリーであることが必須。**
- **HTTPS を推奨。**
- **構造化データ**(Schema.org JSON-LD)。
- **ICP 届出を推奨**(Shenma も中国国内で運営されており、ICP は順位に有利に働きます)。
- **Tieba / Baike / Zhidao との連携**(Shenma はこれらからコンテンツを取得します)。
- **タイトルとメタディスクリプション**が重く評価されます。

## Shenma 向けの最適化方法

### モバイルファーストのテクニカル SEO

Shenma はモバイル専用です。次の点を確認してください。

- **レスポンシブ/モバイルフレンドリーなデザイン。** m.example.com を別に用意せず、レスポンシブな単一テンプレートを使います。
- **AMP / モバイル高速化フレームワーク。** モバイルではページ速度がより重要です。
- **タップターゲットのサイズ。** 最低 48px。
- **邪魔なインタースティシャルを避ける。** コンテンツを覆うポップアップは順位を下げます。
- **HTTPS。** モバイルユーザーは HTTPS をより信頼します。

### モバイル向けコンテンツ

モバイルユーザーが求めるコンテンツは、デスクトップとは異なります。

- **短い段落。** 1 段落あたり 2〜3 文。
- **箇条書き。** ざっと読める一覧。
- **明確な CTA。** 電話番号、住所、ボタン。
- **ローカル情報。** モバイルユーザーは外出先にいることが多いため、営業時間、所在地、連絡先を載せます。
- **縦向きの画面。** モバイルファーストのデザイン。
- **Flash や重いアニメーションは使わない。** モバイルでの描画能力は限られています。

### Alibaba エコシステムとの連携

ビジネスが Alibaba のエコシステム内にある場合:

- **Taobao / Tmall に出店する。** Taobao / Tmall 内の検索結果が Shenma の結果にも表示されます。
- **卸売業者なら 1688 に掲載する。**
- **Alipay のビジネスアカウント。** 信頼性の裏付けになります。
- **UC Browser での互換性。** 自社サイトを UC Browser で確認します。

これらは Shenma の順位を間接的に押し上げます。

### 集約型インデックスの実情

Shenma は検索結果を集約しています。上位表示を狙うには:

- **Google 向けに最適化する(GSC)。** Shenma は Google のクロールを参照します。
- **Bing 向けに最適化する(BWT + IndexNow)。** Bing のインデックスはパートナーシップを通じて Shenma に流れ込みます。
- **Baidu 向けに最適化する。** Tieba / Baike / Zhidao での存在感は Shenma にも有効です。
- **(非公式の)パートナー API で Shenma に直接送信する** — 下記参照。

### Shenma への直接送信

Shenma には Baidu や Google のような公開ウェブマスターツールがありません。送信方法は次のとおりです。

- **サイトマップ送信。** 言うまでもなく、Shenma のクローラー(Shenma-Slurp)は、robots.txt からリンクされている XML サイトマップを読み込みます。
- **UC Browser PUSH JS。** Baidu の自動プッシュと同様に、URL を UC Browser のインデックスへ送る JS スニペットを埋め込みます。
- **API による直接送信**(招待制)。一部の大手パートナーが API を利用できます。
- **Alibaba のパートナーチャネル。** Taobao / Tmall / 1688 / Alipay のパートナーであれば、それらのチャネルを使います。

多くの SEO 担当者は、Shenma については Google / Baidu 向けの最適化とサイトマップによる発見に頼っています。

## Shenma 固有のランキング要因

### モバイルフレンドリー

Shenma の最大のフィルターは、ページがモバイルできちんと表示されることです。

- **レスポンシブデザイン。**
- **モバイルでの高速な読み込み。** 3G で LCP 3 秒未満。
- **モバイルでの横スクロールがない。**
- **ズームしなくても読める文字サイズ。**
- **タップターゲット ≥ 48px。**

### モバイルコンテンツの品質

- **簡潔な見出し。**
- **短い段落。**
- **マルチメディア。** モバイルユーザーは画像や動画を好みます。
- **地域への関連性。** モバイルユーザーは地域に絡めた検索をします。

### Alibaba エコシステム

- **Taobao / Tmall / 1688 への掲載。**
- **Alipay との連携。**
- **UC Browser 固有のマークアップ。**
- **Cainiao 物流**(EC の場合)。

### 集約されたシグナル

- **Googlebot のランキング** — Shenma は Googlebot がクロールしたページを参照します。
- **Bingbot のランキング** — Shenma は Bing がクロールしたページを参照します。
- **Baidu Tieba / Baike / Zhidao** — Shenma はこれらを集約します。

## Shenma の AI 機能

2024 年、Shenma は **AI 智能回答**(AI による回答)を導入しました。一部の検索で上部に表示される AI 生成の要約で、Google の AI Overviews や Baidu の AI 摘要に似ています。

パターンは同じです。質の高い情報源を引用し、一次情報に基づく長文の中国語コンテンツが評価されます。

## Shenma SEO のよくある間違い

- **デスクトップ専用のデザイン。** Shenma はモバイルユーザーに表示してくれません。
- **モバイルの読み込みが遅い。** 3G で LCP 3 秒超は順位を下げます。
- **Alibaba エコシステムでの存在感がない。** 中国向けのビジネスなら、Taobao / Tmall / Alipay にプレゼンスがあると間接的に有利です。
- **ICP 届出がない。** 中国本土でホスティングする場合、順位に有利です。
- **構造化データがない。** Shenma は Schema.org に対応しており、リッチリザルトに役立ちます。
- **英語のみのコンテンツ。** Baidu と同様に、Shenma も簡体字中国語のコンテンツを上位に評価します。

## Shenma クイックチェックリスト

1 時間で終わるチェックリストです。

- [ ] モバイル対応のレスポンシブデザイン(単一テンプレート、m. サブドメインなし)。
- [ ] モバイルの LCP が 3G で 3 秒未満。
- [ ] タップターゲット ≥ 48px。
- [ ] 邪魔なインタースティシャルがない。
- [ ] HTTPS を強制している。
- [ ] XML サイトマップを robots.txt からリンクしている。
- [ ] UC Browser PUSH JS スニペットを設置している。
- [ ] 中国本土でホスティングする場合:ICP 届出。
- [ ] 該当する場合は Alibaba エコシステム(Taobao / Tmall / 1688 / Alipay)での存在感。
- [ ] 構造化データ(JSON-LD)。
- [ ] 簡体字中国語のコンテンツ。
- [ ] ブランド名の検索に向けた Tieba / Baike / Zhidao での存在感。

## Shenma・Baidu・Google の比較一覧

| 項目 | Shenma | Baidu | Google |
| --- | --- | --- | --- |
| プラットフォーム | モバイル専用 | すべて | すべて |
| 言語 | 中国語(簡体字) | 中国語 | グローバル |
| 運営元 | Alibaba / UC Browser | Baidu Inc. | Alphabet |
| ウェブマスターツール | なし(非公式) | Search Resource Platform | Search Console |
| インデックス | 集約型(Google、Bing、パートナー) | Baidu 独自 | Google 独自 |
| モバイルフレンドリー | 必須 | 必須 | 必須 |
| AI 機能 | AI 智能回答 | AI 摘要 | AI Overviews |
| ICP 届出 | 推奨(本土ホスティングの場合) | 必須(本土ホスティングの場合) | 対象外 |
| 市場での位置 | 中国モバイルのトップ 3 | 中国で圧倒的 | 世界で圧倒的 |

## 次に読む記事

Shenma は数ある検索エンジンの一つにすぎません。基礎は [SEO の基本](https://x-cmd.com/seo/seo-basics)、[Google SEO + Search Console](https://x-cmd.com/seo/google-seo)、[Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow)、[Yahoo Search](https://x-cmd.com/seo/yahoo)、[DuckDuckGo](https://x-cmd.com/seo/duckduckgo)、[Yandex](https://x-cmd.com/seo/yandex)、[Baidu](https://x-cmd.com/seo/baidu)、[Sogou](https://x-cmd.com/seo/sogou) で解説しています。

## 出典と公式リソース

- **[Shenma Search](https://m.sm.cn/)**
- **[UC Browser](https://www.ucweb.com/)**
- **[Alibaba UC](https://www.alibabagroup.com/)**
- **[Shenma モバイル SEO ドキュメント](https://m.sm.cn/static/seo-help.html)**
- **[Baidu Search Resource Platform(Shenma にも利用可)](https://ziyuan.baidu.com/)**
