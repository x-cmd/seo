---
x-title: 西ヨーロッパの検索エンジン — Google、Bing、そしてプライバシー系エンジン群
x-desc: >-
  2026年のドイツ・フランス・オランダの検索事情 — Googleの優位、デスクトップに
  おけるBingの強さ、そして実在はするものの最適化の対象にするには小さすぎる
  プライバシー重視エンジン群（Ecosia、Startpage、Qwant、MetaGer）。
x-sidebar: 西ヨーロッパの検索エンジン
x-keywords: ドイツ 検索エンジン, ecosia, startpage, qwant, metager, ドイツ bing, フランス 検索, オランダ 検索, プライバシー 検索
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: '西ヨーロッパの検索エンジン — Google、Bing、そしてプライバシー系エンジン群'
      inLanguage: 'ja'
      about: 'ドイツ・フランス・オランダにおける検索エンジンのシェア'
---

# 西ヨーロッパの検索エンジン — Google、Bing、そしてプライバシー系エンジン群

ドイツ、フランス、オランダは、有力な2番手を従えたGoogle市場に見えます。ただ、その2番手が地元のエンジンだと思い込む前に、数字を確認してください。ドイツの2位は6%超のBingで、親しまれている地元のプライバシー系エンジン（Ecosia、Startpage、Qwant、MetaGer）を合わせても1〜2%にとどまります。このページでは、数字が実際に何を示しているか、プライバシー系エンジン群をどう捉えるか、そしてそれによって実務がどれだけ（わずかに）変わるかを説明します。

> **TL;DR.** 2025年のリファラル — ドイツ：Google 86.6%、Bing 6.4%、Yahoo! 1.6%、DuckDuckGo 1.5%、Ecosia 1.1%。フランス：Google 88.0%、Bing 5.4%、Ecosia 1.2%、Qwant 0.9%。オランダ：Google 88.5%、Bing 4.9%。**デスクトップ**ではBingがはるかに大きく、ドイツでは2025年平均で15.8%、2026年を通じておおよそ13%〜18%です。地元のプライバシー系エンジンは、他のエンジンがすでにカバーしているインデックスの上で動いています。EcosiaはBingのインデックスを使い、StartpageはGoogleの結果をプロキシしています。

## 実際の市場はどうなっているのか

3市場の2025年のシェア（全デバイス）です。[StatCounter](https://gs.statcounter.com/search-engine-market-share/all/germany)の月間平均に基づいています。

[![2025年の検索シェア（ドイツ・フランス・オランダ）](https://x-cmd.com/draw?type=hbar&t=opendata&unit=%25&title=Search%20share%202025%20%20DE%20vs%20FR%20vs%20NL&labels=Germany%20Google,France%20Google,Netherlands%20Google,Germany%20Bing,France%20Bing,Netherlands%20Bing,Germany%20Yahoo!,France%20Ecosia,Germany%20DuckDuckGo,Germany%20Ecosia,France%20Qwant&values=86.6,88.0,88.5,6.4,5.4,4.9,1.6,1.2,1.5,1.1,0.9)](https://x-cmd.com/draw/explore?type=hbar&t=opendata&unit=%25&title=Search%20share%202025%20%20DE%20vs%20FR%20vs%20NL&labels=Germany%20Google,France%20Google,Netherlands%20Google,Germany%20Bing,France%20Bing,Netherlands%20Bing,Germany%20Yahoo!,France%20Ecosia,Germany%20DuckDuckGo,Germany%20Ecosia,France%20Qwant&values=86.6,88.0,88.5,6.4,5.4,4.9,1.6,1.2,1.5,1.1,0.9)

3か国とも見出しは同じで、Googleが約90%です。違いは下位に現れ、本当の話はそこにあります。

## Bingの本当の規模はデスクトップにある

[![ドイツ — モバイルとデスクトップ](https://x-cmd.com/draw?type=bar&unit=%25&title=Germany%20-%20mobile%20vs%20desktop&labels=Google,Bing,Yahoo!,DuckDuckGo,Ecosia&series=Mobile:93.4,0.8,0.3,1.1,1.1&series=Desktop:74.8,15.8,3.7,2.2,1.1)](https://x-cmd.com/draw/explore?type=bar&unit=%25&title=Germany%20-%20mobile%20vs%20desktop&labels=Google,Bing,Yahoo!,DuckDuckGo,Ecosia&series=Mobile:93.4,0.8,0.3,1.1,1.1&series=Desktop:74.8,15.8,3.7,2.2,1.1)

ドイツのデスクトップでは、Bingのシェアは15.8%（2025年平均）です。2026年にかけては一定の幅で推移しました。年初は約18%、8月にかけて約13%まで下がり、その後9月と10月に20%近くまで跳ね上がっています。この最後の跳ね上がりは疑ってかかるべきです。ちょうどこの2か月にStatCounterのパネルが世界規模で変わっており（同じ断絶がどの国の系列にも現れます）、2026年後半の数値はそれ以前と比較できません。スマートフォンでは、Bingは終始1%未満です。曲線全体の背景にあるのはWindows/Edgeの初期設定で、同じパターンがフランスとオランダでも繰り返されます。

デスクトップの数字が実務で意味すること：会社のノートPCの前に座るオーディエンス（B2Bソフトウェア、SaaS、オフィス向けに売られるものすべて）にとって、Bingは全デバイスの見出し値である6%よりずっと大きな割合を占めます。スマートフォン中心のオーディエンスにはほとんど存在しません。カバーするには、[Bing Webmaster Tools](https://www.bing.com/webmasters)のアカウントと[IndexNow](https://www.indexnow.org/)があれば足ります。設定は[Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow)で説明したものと同じです。

## プライバシー系エンジン群 — その正体と価値

この3か国には、プライバシーや価値観を打ち出した地元発のエンジンがいくつかあります。*ブランド*としては本当に人気がありますが、*市場シェア*としては微々たるものです。

| エンジン | 国 | 検索の仕組み | 2025年シェア |
| --- | --- | --- | ---: |
| **[Ecosia](https://www.ecosia.org/)** | ドイツ（ベルリン） | Bingのインデックスで動作。広告収入は植樹に使われる | DE 約1.1%、FR 1.2% |
| **[Startpage](https://www.startpage.com/)** | オランダ | EU内のサーバーからGoogleの結果をプロキシ | NL <1% |
| **[Qwant](https://www.qwant.com/)** | フランス | EU内でホスト。Bingから離れたあと独自のインデックスを構築 | FR 約0.9% |
| **[MetaGer](https://metager.org/)** | ドイツ（ハノーファー） | メタ検索 — 複数のエンジンの結果を統合 | DE <0.5% |

規模が小さいのに無視できない理由：

**4つのうち2つは、すでにカバーしているインデックスに乗っています。** EcosiaはBingのインデックスを、StartpageはGoogleのインデックスを提供しています。これらへの最適化は別個の作業ではなく、他社のインデックスで順位付けされるだけの、文字どおり同じページです。QwantとMetaGerは例外で、Qwantは独自のインデックスを持ち、MetaGerはメタ検索ですが、どちらも1%未満なので、専用の戦略を立てても見返りはほぼゼロです。

**風見鶏になります。** シェアは小さくても、そこに表れている*選好*は本物です。選択が簡単なら、ドイツ・フランス・オランダのユーザーのうち一定の割合がプライバシー優先のエンジンを選びます。EUのページにどんなトラッキングや同意表示を置くかを決めるときに知っておく価値がありますし、Googleのプライバシーに関する話題が注目されるたびにEcosiaのシェアが跳ね上がるなど、ときどき急上昇します。

## Googleの低下は何かを変えるべきか

ドイツでのGoogleのシェアが~90%から~60%へ急落した、という話を目にすることがあります。繰り返す前に、出典とデバイスを確認してください。2025年の全デバイスのリファラル系列では、ドイツのGoogleは平均86.6%、デスクトップで~74.8%、モバイルで~93.4%でした。出回っている低い数字は、たいてい特定の月のデスクトップだけを切り出したもので、BingのWindows初期設定が最も効く部分です。1つのデバイス区分における現実の傾向であって、暴落ではありません。

正確な言い方はもっと限定的です。**ドイツのデスクトップのBingは、全デバイスの見出し値を10ポイント以上上回っています**（2025年は15.8%に対して6.4%）。この差は、Bingのカバレッジをきちんと保つ現実的な理由になります。ただし、Bingが別のインデックスであるかのようにドイツ向けのBing戦略を立てる理由にはなりません。作業は同じで、サイトマップの送信先が1つ増えるだけです。

## 実務での意味

1. **Googleは現地の言語で。** Search Console、サイトマップ、構造化データ、Core Web Vitals — ドイツ/オーストリア/スイスにはドイツ語、フランスにはフランス語、オランダにはオランダ語。3つすべてに対応する場合は、de-DE / de-AT / de-CH の間で `hreflang` を設定します。
2. **Bing Webmaster Tools + IndexNow。** 1回の設定でBingをカバーでき、Bingのインデックスを通じてDuckDuckGo、Yahoo!、Ecosiaもカバーされます。
3. **プライバシー系エンジンのための別作業は不要。** BingとGoogleにページがあれば、EcosiaとStartpageはすでにそのページを提供しています。QwantとMetaGerは戦略を正当化するには小さすぎます。Qwantへの送信は、フランスのトラフィックが優先事項で、コストがフォーム1枚で済む場合に限ってください。
4. **方言と語彙への配慮。** ドイツ語はドイツ、オーストリア、スイスでかなり異なります（Kartoffel と Erdapfel が定番の例ですが、商用の語彙も異なります）。同じページが3か国すべてで順位を得ることはありますが、オーディエンスがいる地域では言葉がネイティブらしく読めるようにしてください。
5. **アナリティクスでデスクトップとモバイルを見比べる。** B2Bサイトでは6%より大きなBingの割合が見られ、コンシューマー向けモバイルアプリではまったく見られません。Bingにどれだけ注力する価値があるかは、自社のデータで判断してください。

## 次に読むもの

このページは、この章で「特に見るべきものはない」ケースです。対照的で役に立つのは、地元のエンジンが*実際に*独自のインデックスを持つ市場です：[韓国](https://x-cmd.com/seo/korea)、[チェコ](https://x-cmd.com/seo/czech)、[ベトナム](https://x-cmd.com/seo/vietnam)。計測上の注意点は[地域別の概要](https://x-cmd.com/seo/overview)に、Bingの仕組みは[Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow)にあります。

## 出典と公式リソース

- **[StatCounter — ドイツ](https://gs.statcounter.com/search-engine-market-share/all/germany)**、**[フランス](https://gs.statcounter.com/search-engine-market-share/all/france)**、**[オランダ](https://gs.statcounter.com/search-engine-market-share/all/netherlands)** — リファラルベースの数値。
- **[Ecosia](https://www.ecosia.org/)** — ベルリン発の植樹エンジン。Bingのインデックスで動作。
- **[Startpage](https://www.startpage.com/)** — オランダのGoogleプロキシ。
- **[Qwant](https://www.qwant.com/)** — EU内でホストされるフランスのエンジン。
- **[MetaGer](https://metager.org/)** — ドイツのメタ検索。
- **[Bing Webmaster Tools](https://www.bing.com/webmasters)** — Bingとその関連エンジンをカバーする唯一のアカウント。
- **[IndexNow](https://www.indexnow.org/)** — 即時送信。
- **[Google Search Console](https://search.google.com/search-console)** — 重要なエンジンのためのツール。
