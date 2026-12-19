---
x-title: DuckDuckGo — プライバシー重視で Bing を基盤とし、DuckAssist と AI Chat を備えた検索エンジン
x-desc: >-
  DuckDuckGo はプライバシー重視の検索エンジンで、2026 年の世界シェアは
  約 0.7%。結果の大半は Bing 由来で、一部のバーティカル（Apple Maps、
  Wikipedia）には独自クローラーも使います。DuckDuckGo 向けの最適化方法を
  解説します。
x-sidebar: DuckDuckGo SEO
x-keywords: duckduckgo, duckduckgo seo, ddg, プライバシー検索, duckassist, ai chat
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'DuckDuckGo SEO'
      inLanguage: 'ja'
      about: 'DuckDuckGo 検索エンジン最適化'
---

# DuckDuckGo — プライバシー重視で Bing を基盤とし、DuckAssist と AI Chat を備えた検索エンジン

**DuckDuckGo（DDG）** は、2008 年に Gabriel Weinberg が創業したプライバシー重視の検索エンジンです。2026 年時点で**世界の検索市場の約 0.7%** を占めます。規模は小さいものの、プライバシー意識の高いユーザー、Linux／オープンソースのユーザー、開発者への影響力は、その数字以上に大きいのが特徴です。

DuckDuckGo は**主に Bing のインデックスに支えられています**（Bing、Yahoo、Apple の Maps、Wolfram Alpha、インスタントアンサー用の Wikipedia など、合計 100 以上のソース）。一部のバーティカルでは独自クローラー（DuckDuckBot）も運用し、独自の AI 機能（DuckAssist、AI Chat）も提供しています。

> **要点。** DuckDuckGo SEO ＝ Bing SEO。同じコンテンツが上位に表示されます。違いは付加要素にあります。`referer` ヘッダーが漏れないこと、AI の回答が出典を示すこと、プライバシー重視のブラウザが DDG を既定の検索エンジンにしていること。独自のウェブマスターツールはないため、Bing Webmaster Tools を使います。

## なぜ DuckDuckGo なのか

- **世界の検索市場の約 0.7%**（StatCounter 2026 年第 2 四半期）。
- **プライバシー意識の高い市場では高め**（ドイツ、オランダ、米国のプライバシー重視層）。
- **多くのブラウザで既定の検索エンジン：**
  - **Tor Browser** — 既定。
  - **Brave Browser** — プライベートウィンドウで既定。
  - **Vivaldi** — 既定として選択可能。
  - **DuckDuckGo Privacy Essentials** ブラウザ拡張機能。
- **直帰率が低い** — プライバシー意識の高いユーザーは、より吟味してクリックします。
- **AI 機能** — DuckAssist（AI Overview に相当）、AI Chat。

## DuckDuckGo の仕組み

DuckDuckGo は **100 を超えるバーティカル**から結果を集約しています：

- **ウェブ** — 主に Bing のインデックス。
- **画像** — Bing と一部の直接ソース。
- **動画** — Bing。
- **ニュース** — Bing News と選定されたソース。
- **マップ** — Apple Maps（DuckDuckGo 独自の契約）。
- **インスタントアンサー** — Wikipedia、Wolfram Alpha、Wikidata。
- **AI** — DuckAssist ＋ AI Chat。

DuckDuckGo は一部のバーティカル（主に Wikipedia とオープンデータセット）向けに、独自クローラーの **DuckDuckBot** を運用しています。一般的なウェブ検索の結果は Bing から取得されます。

### プライバシーという軸

- **`referer` ヘッダーなし。** ユーザーが結果をクリックすると、遷移先のサイトには検索クエリを含まない DuckDuckGo のリダイレクトが見えるだけです。
- **検索履歴を保存しない。** DDG はクエリを記録しません。
- **個人データなし。** Cookie も IP アドレスの記録もありません。
- **フィルターバブルなし。** 同じクエリなら誰にでも同じ結果が表示されます（個人化を行う Google とは異なります）。
- **1 訪問 1 ページの原則。** 1 回のクエリで 1 回のページ読み込み。無限スクロールはありません。

SEO への影響：

- **DuckDuckGo からの CTR は計測しにくい。** `referer` にクエリデータが渡らないため、DuckDuckGo のトラフィックは「検索」として見えるものの、キーワードは分かりません。
- **個人化によるバイアスがない。** ランキングはユーザー履歴ではなくクエリに基づくため、より「中立」なランキングに近くなります。
- **AI での引用が重要。** DuckAssist は Google の AI Overviews と同様に出典を示します。

## DuckDuckGo 向けの最適化方法

### 95% ルール

DuckDuckGo のウェブ検索は Bing のインデックスを使っており、ランキングも共通です。

Bing 向けに最適化すれば（`bing-indexnow.en.md` を参照）、DuckDuckGo でも上位に表示されます。コンテンツの品質も E-E-A-T 的なシグナルも、被リンクも、技術的な健全性も、構造化データも同じです。

### DuckDuckGo 固有の 5%

異なる点：

- **Wikipedia での存在感。** トピックに Wikipedia の記事があれば、DDG はインスタントアンサーとしてそれを表示しやすくなります。
- **オープンソース／プライバシーに配慮したサイト。** DDG のユーザー層はプライバシー意識が高く、プライバシーに配慮したコンテンツ（オープンソースツール、透明性レポート、明確なデータポリシー）はエンゲージメントがわずかに高まります。
- **DuckAssist の引用。** Google の AI Overviews と同様、DuckAssist は出典を示します。一次情報に基づく長文コンテンツが有利です。
- **Apple Maps** — DuckDuckGo Maps でのローカル SEO では、Google ビジネス プロフィールではなく Apple Maps（Apple Business Connect）向けの最適化が必要です。
- **DuckDuckBot クローラー** — 規模は小さく、主に Wikipedia とオープンデータセット向けです。DDG が Bing とは別にサイト全体をクロールすることは期待しないでください。

### AI 機能

DuckDuckGo の AI 機能：

- **DuckAssist** — 検索結果の上部に、出典付きで AI が生成した回答の要約を表示します。
- **AI Chat** — 追加の質問ができるチャットインターフェース。OpenAI、Anthropic、Mistral などのモデルを利用しています。
- **プライバシー保護** — DDG は、AI へのクエリをモデルの学習に使わないとしています。

引用の仕組みは Google の AI Overviews と同じです。質の高い情報源を引用し、一次情報に基づく長文コンテンツが有利です。

## DuckDuckGo のトラフィックを把握する

DuckDuckGo はアナリティクス上で識別しづらい存在です：

- **`referer` にキーワードなし** — DuckDuckGo のトラフィックは「検索」として見えますが、キーワード文字列は分かりません。
- **専用の UA 文字列なし** — DuckDuckGo のユーザーエージェントはブラウザのもの（macOS の Chrome、Firefox など）そのままです。
- **HTTPS リダイレクト** — クリックは `duckduckgo.com/l/` を経由してから遷移先へリダイレクトされます。

DuckDuckGo のトラフィックを推定するには：

1. **参照元／メディア別のアナリティクス。** `Source = duckduckgo.com` のセッションを確認します（アナリティクスツールが取得している場合）。
2. **サーバーログ。** 受信した IP／ユーザーエージェントを、既知の DDG クローラーの IP と照合します。
3. **ユーザーに直接聞く。** 「どうやって当サイトを知りましたか？」というアンケートを実施します。

実際には、DuckDuckGo のトラフィックは少ないものの質の高いものです。

## DuckDuckGo と Bing の関係

- **2014 年** — DuckDuckGo がウェブ検索結果に Bing のインデックスを使うことを公表。
- **2016 年** — DuckDuckGo Maps 向けに Apple Maps と契約。
- **2018 年** — ブラウザ拡張機能 DuckDuckGo Privacy Essentials を公開。
- **2022 年** — DuckAssist を一般提供。

DDG は Bing とパートナーシップを結んでいるわけではなく、Bing のデータに対価を支払っています。

## DuckDuckGo のクローラー

DuckDuckGo のクローラーは **DuckDuckBot** です。主に次の目的で動作します：

- Wikipedia の更新。
- オープンデータソース（OpenStreetMap、Wikidata）。
- 一部のリンク検証。

ユーザーエージェント：

```
Mozilla/5.0 (compatible; DuckDuckBot-Https/1.1; https://duckduckgo.com/duckduckbot.html)
```

`robots.txt` で許可する：

```txt
User-agent: DuckDuckBot
Allow: /
```

DuckDuckGo のウェブ結果の大半は、DuckDuckBot ではなく Bingbot のクロールによるものです。

## プライバシーに配慮した SEO の実践

オーディエンスが DuckDuckGo のユーザーと重なる場合は、サイト自体もプライバシーに配慮したものにしておくとよいでしょう：

- **プライバシーポリシー** — 明確で網羅的なもの。
- **Cookie 同意バナー** — GDPR／CCPA に準拠。
- **トラッキングなし** — 同意なしの Google アナリティクス、Facebook ピクセル、サードパーティのトラッカーは使わない。
- **HTTPS** — 必須。
- **メールアドレスの収集対策** — 表示されているメールアドレスはスクレイピングされる可能性があります。
- **透明性のあるデータの扱い** — どのデータを、なぜ収集し、どのくらいの期間保持するか。

これらが DuckDuckGo のランキングを直接押し上げるわけではありませんが、プライバシー意識の高いユーザーのエンゲージメントを高め、間接的に役立ちます。

## DuckDuckGo クイックチェックリスト

- [ ] Bing 向けに最適化する（BWT ＋ IndexNow ＋ Bing のランキング要因）。DDG のウェブ検索はそれに追随します。
- [ ] `robots.txt` で DuckDuckBot を許可する。
- [ ] Wikipedia に項目がある場合は、内容を再確認する。
- [ ] DuckDuckGo Maps（モバイル）向けに、Apple Maps／Apple Business Connect を最適化する。
- [ ] プライバシーに配慮する（HTTPS、明確なプライバシーポリシー、侵襲的なトラッキングをしない）。

## DuckDuckGo・Bing・Google 一覧比較

| 項目 | DuckDuckGo | Bing | Google |
| --- | --- | --- | --- |
| インデックス | Bing ＋ 100 以上のソース | Bing | Google |
| クローラー | DuckDuckBot（小規模） | Bingbot | Googlebot |
| プライバシー | 最優先 | 標準 | 標準 |
| AI 機能 | DuckAssist ＋ AI Chat | Copilot | AI Overviews |
| マップ | Apple Maps | Bing Maps | Google マップ |
| ウェブマスターツール | なし | Bing Webmaster Tools | Google Search Console |
| IndexNow 対応 | ✅（Bing 経由） | ✅ | ❌ |
| 市場シェア（2026 年第 2 四半期） | 約 0.7% | 約 3.5% | 約 91% |

## 次に読むもの

DuckDuckGo は Bing などのソースから結果を取得しています。[Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow)、[Yahoo Search](https://x-cmd.com/seo/yahoo)、[Yandex](https://x-cmd.com/seo/yandex)、[Baidu](https://x-cmd.com/seo/baidu)、[Shenma](https://x-cmd.com/seo/shenma)、[Sogou](https://x-cmd.com/seo/sogou) もあわせてお読みください。

## 出典と公式リソース

- **[DuckDuckGo](https://duckduckgo.com/)**
- **[DuckDuckBot](https://duckduckgo.com/duckduckbot)**
- **[DuckDuckGo Help](https://duckduckgo.com/duckduckgo-help-pages)**
- **[DuckDuckGo Privacy Policy](https://duckduckgo.com/privacy)**
- **[Bing Webmaster Tools (for DDG web)](https://www.bing.com/webmasters)**
