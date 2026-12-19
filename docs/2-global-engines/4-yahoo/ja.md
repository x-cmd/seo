---
x-title: Yahoo Search — Bing のインデックスを使いつつ、独自のクローラーとプロダクトを持つ
x-desc: >-
  Yahoo Search は 2009 年から Bing のインデックスで動いていますが、Yahoo は
  独自の SEO パイプライン（Yahoo Site Explorer / Slurp クローラー）、独自の
  プロダクト群を運営し、歴史的には独自のランキングシグナルも持っていました。
  2026 年に Yahoo 向けの最適化をどう行うか。
x-sidebar: Yahoo Search
x-keywords: yahoo search, yahoo seo, slurp, yahoo site explorer, yahoo answers
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Yahoo Search'
      inLanguage: 'ja'
      about: 'Yahoo 検索エンジン最適化'
---

# Yahoo Search — Bing のインデックスを使いつつ、独自のクローラーとプロダクトを持つ

**Yahoo Search** は Yahoo Inc. の検索エンジンです。2009 年以降、Yahoo のウェブ検索結果は 10 年契約（2015 年に延長）のもと **Microsoft Bing を基盤**としています。一方で Yahoo は**独自のクローラー**、**独自のプロダクト群**（Yahoo Mail、News、Finance、Sports、Answers）を運営しており、歴史的には**独自のランキングシグナル**も持っていました。

この記事では Yahoo 固有の SEO を扱います。Yahoo 向けにどう最適化するか、Yahoo が Bing に上乗せしているもの、Yahoo の SEO 担当者が押さえておくべきプロダクトです。

> **TL;DR.** Yahoo のウェブ検索結果 = Bing。ただし Yahoo は独自のクローラー（Slurp / Yahoo!）、独自のプロダクト連携（Yahoo News、Yahoo Answers、Yahoo Finance）を加え、歴史的には独自のランキングシグナルも持っていました。まず Bing 向けに最適化し、Yahoo News と Yahoo のプロダクト連携は別途調整します。

## なぜ Yahoo なのか

- **世界の検索市場の約 1.5%**（StatCounter 2026 年第 2 四半期）。
- **米国デスクトップ検索市場の約 2.5%**（米国ではより高い）。
- **歴史的に重要なブランド** — 年齢層の高いユーザー、Finance や News といった分野。
- **Yahoo News / Finance / Sports / Mail** — 大きな読者層。
- **Yahoo Answers** — 過去の Q&A サイト。「yahoo answers」を意図したクエリでは今もインデックスされています。

Yahoo のウェブ検索結果は Bing のバックエンドによるものですが、プロダクト群（News、Finance、Mail）は Yahoo 独自です。Yahoo News は別の垂直領域として最適化できます。

## Yahoo と Bing — バックエンドの経緯

**2009 年**、Yahoo と Microsoft は 10 年契約を結びました。Yahoo のウェブ検索は Bing のインデックスを使い、Microsoft は Yahoo の検索広告事業について長期の独占権を得ます。この契約は **2015 年にさらに 10 年延長**され、Yahoo は一般的なウェブ検索で引き続き Bing のインデックスを使っています。

Yahoo が独自に運営しているもの:

- **Yahoo News** — 独自の編集チーム + 独自のランキング。
- **Yahoo Finance** — 独自のデータ + 独自のランキング。
- **Yahoo Sports** — 独自のコンテンツ + 独自のランキング。
- **Yahoo Mail** — 独自のプロダクト。
- **Yahoo Answers** — 過去の Q&A。2020 年代以降は活発さが低下。
- **Yahoo のクローラー**（Yahoo! Slurp / `Y!J-ASR` / Yahoo! Pipes クローラー）— Yahoo は一部の URL を Bingbot とは別に独自でクロールします。

## Yahoo ウェブ検索向けの最適化方法

すでに Bing 向けの最適化（`bing-indexnow.en.md` 参照）を済ませているなら、Yahoo ウェブ検索への対応は 9 割終わっています。

### 共通の 9 割

Yahoo のウェブ検索は Bing のインデックスを使うため、ランキング要因は重なります。被リンク、コンテンツの品質、E-E-A-T 的なシグナル、HTTPS、モバイル対応、構造化データ、ページ速度 — すべて Bing と共通です。

これらを最適化すれば、両方で順位が付きます。

### Yahoo 固有の 1 割

異なる点:

- **ドメインの年齢** — Yahoo の旧アルゴリズムは Bing や Google よりドメインの年齢を重視していました。古いドメインにはいまもわずかな優位があります。
- **`.com` / `.net` ドメイン** — Yahoo は歴史的にトップレベルドメインを優遇していました。今も小さな要因です。
- **タイトル + URL の完全一致** — Bing もすでに完全一致を評価しますが、Yahoo はそれ以上に重視します。
- **Yahoo のプロダクト連携** — Yahoo News や Yahoo Finance で引用されると、Yahoo ウェブ検索での露出が高まります。
- **Yahoo Slurp クローラー** — Yahoo のクロールの一部は独自のエージェント `Y!J-ASR` で行われます。`robots.txt` でブロックしないでください。

### Yahoo News の SEO

Yahoo News は、独自の編集・ランキングパイプラインを持つ別プロダクトです。

掲載されるには:

- Yahoo News Publisher 経由で **Yahoo News に申請**する（[Yahoo News Publisher](https://partner.yahoo.com/)）。
- **オリジナルのニュース / プレスリリース** — Yahoo News はアグリゲーターではなく一次情報源を好みます。
- **著者のバイライン** — Yahoo News は著者のバイラインを非常に重視します。
- **鮮度** — ニュースの新しさが重要で、古い記事は評価が下がります。
- **ブランドの権威性** — 実績のあるニュースソースほど露出が増えます。

### Yahoo Finance の SEO

Yahoo Finance も同様です:

- **ティッカーシンボルのカバー** — コンテンツが上場企業を扱っていれば、Yahoo Finance からリンクされる可能性があります。
- **オリジナルの財務分析** — Yahoo Finance はアナリストを引用します。
- **プレスリリース** — Yahoo Finance は最大級の PR 配信ネットワークの 1 つです。

### Yahoo Answers の SEO（過去の話）

Yahoo Answers はドメインの権威性が高い Q&A プラットフォームでした。2021 年に終了しました（閲覧専用のアーカイブは保存されています）。その URL は今も一部の過去のクエリで上位に出ますし、「yahoo answers」を意図したクエリはニッチなテーマでは価値が出ることがあります。

SEO の観点では、Yahoo Answers の後継サービスはありません。

## Yahoo のクローラー

Yahoo は **Yahoo! Slurp**（`Y!J-ASR` / `Mozilla/5.0 (compatible; Yahoo! Slurp;` とも呼ばれる）をクローラーとして使っています。Yahoo のクロールには Bingbot から独立したものと、共有しているものがあります。

### Yahoo! Slurp のユーザーエージェント

```
Mozilla/5.0 (compatible; Yahoo! Slurp; http://help.yahoo.com/help/us/ysearch/slurp)
```

`robots.txt` で許可します:

```txt
User-agent: Yahoo! Slurp
Allow: /
```

Yahoo Slurp をブロックしないでください。ブロックすると、Yahoo の独自クローラーがページを見逃す可能性があります（Bing のクローラーが拾う場合もあります）。

## IndexNow と Yahoo

IndexNow は Bing が対応しています。Yahoo のウェブ検索は Bing のインデックスで動いているため、**IndexNow での送信は Yahoo にも自動的に反映されます** — 個別の送信は不要です。

Yahoo News / Finance / Sports（Yahoo 独自のプロダクト）には、IndexNow は直接は効きません。該当する Yahoo の Publisher 向け窓口から送信してください。

## Yahoo ウェブマスターツール — 過去の話

Yahoo にはウェブマスター向けツール **Yahoo Site Explorer** がありましたが、Microsoft Bing との提携が始まった 2011 年に終了しました。現在、Yahoo 専用のウェブマスターツールはありません。

Yahoo ウェブ検索（Bing 基盤）には **Bing ウェブマスターツール**（`bing-indexnow.en.md` 参照）を使います。Yahoo News へは Yahoo News Publisher から申請します。

## Yahoo クイックチェックリスト

- [ ] Bing 向けに最適化する（BWT + IndexNow + Bing のランキング要因）。Yahoo ウェブ検索はそれに付いてきます。
- [ ] `robots.txt` で Yahoo! Slurp を許可する。
- [ ] Yahoo News での露出には、Yahoo News Publisher に申請する。
- [ ] Yahoo Finance での露出には、Yahoo Finance が承認した PR チャネルでプレスリリースを配信する。
- [ ] アナリティクスで Yahoo からのトラフィックを計測する — Yahoo 検索のトラフィックは少ないものの価値があります。

## Yahoo・Bing・Google の比較

| 項目 | Yahoo | Bing | Google |
| --- | --- | --- | --- |
| インデックス | Bing のもの（2009 年以降） | Bing のもの | Google のもの |
| クローラー | Yahoo! Slurp + Bingbot | Bingbot | Googlebot |
| ウェブマスターツール | なし（BWT を使う） | Bing ウェブマスターツール | Google Search Console |
| IndexNow 対応 | ✅（Bing 経由） | ✅ | ❌ |
| ニュース | Yahoo News（独自） | Microsoft News | Google ニュース |
| ファイナンス | Yahoo Finance（独自） | MSN Money | Google Finance（非推奨） |
| ドメイン年齢の比重 | 高い | 中程度 | 中程度 |
| 市場シェア（2026 年第 2 四半期） | 世界で約 1.5% | 約 3.5% | 約 91% |

## 次に読むもの

Yahoo Search は Bing のインデックスで動いているので、[Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow)、[DuckDuckGo](https://x-cmd.com/seo/duckduckgo)、[Yandex](https://x-cmd.com/seo/yandex)、[Baidu](https://x-cmd.com/seo/baidu)、[Shenma](https://x-cmd.com/seo/shenma)、[Sogou](https://x-cmd.com/seo/sogou) もあわせてご覧ください。

## 出典と公式リソース

- **[Yahoo Search](https://search.yahoo.com/)**
- **[Yahoo Help — Slurp](https://help.yahoo.com/kb/SLN22600.html)**
- **[Yahoo News Publisher](https://partner.yahoo.com/)**
- **[Bing ウェブマスターツール（Yahoo ウェブ検索向け）](https://www.bing.com/webmasters)**
- **[Bing と Yahoo の提携（Wikipedia）](https://en.wikipedia.org/wiki/Yahoo!_Search#Microsoft_partnership)**
