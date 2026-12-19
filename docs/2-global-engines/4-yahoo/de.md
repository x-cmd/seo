---
x-title: Yahoo Search — eigene Crawler und Produkte, Index von Bing
x-desc: >-
  Yahoo Search nutzt seit 2009 den Index von Bing, betreibt aber eine eigene
  SEO-Pipeline (Yahoo Site Explorer / Slurp-Crawler), ein eigenes
  Produkt-Ökosystem und hatte historisch eigene Ranking-Signale. So
  optimierst du 2026 für Yahoo.
x-sidebar: Yahoo Search
x-keywords: yahoo search, yahoo seo, slurp, yahoo site explorer, yahoo answers
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Yahoo Search'
      inLanguage: 'de'
      about: 'Suchmaschinenoptimierung für Yahoo'
---

# Yahoo Search — eigene Crawler und Produkte, Index von Bing

**Yahoo Search** ist die Suchmaschine von Yahoo Inc. Seit 2009 werden die Websuchergebnisse von Yahoo von **Microsoft Bing** geliefert, auf Basis eines 10-Jahres-Vertrags, der 2015 verlängert wurde. Yahoo betreibt aber **eigene Crawler**, ein **eigenes Produkt-Ökosystem** (Yahoo Mail, News, Finance, Sports, Answers) und hatte historisch **eigene Ranking-Signale**.

Dieser Artikel behandelt Yahoo-spezifisches SEO: wie du für Yahoo optimierst, was Yahoo zusätzlich zu Bing mitbringt und welche Produkte Yahoo-SEOs kennen sollten.

> **TL;DR.** Yahoo-Webergebnisse = Bing. Yahoo ergänzt aber eigene Crawler (Slurp / Yahoo!), eigene Produktintegrationen (Yahoo News, Yahoo Answers, Yahoo Finance) und hatte historisch eigene Ranking-Signale. Optimiere zuerst für Bing; stimme Yahoo News und die Yahoo-Produktintegrationen separat darauf ab.

## Warum Yahoo?

- **~1,5 % des weltweiten Suchmarkts** (StatCounter Q2 2026).
- **~2,5 % des US-Desktop-Suchmarkts** (in den USA höher).
- **Historisch bedeutende Marke** — ältere Nutzer, Verticals wie Finance und News.
- **Yahoo News / Finance / Sports / Mail** — große Reichweite.
- **Yahoo Answers** — historische Q&A-Seite, wird bei Suchanfragen mit der Intention „yahoo answers" weiterhin indexiert.

Yahoos Webergebnisse kommen aus dem Bing-Backend, aber das Produkt-Ökosystem (News, Finance, Mail) ist Yahoos eigenes. Du kannst Yahoo News als eigenes Vertical optimieren.

## Yahoo + Bing — die Backend-Story

**2009** schlossen Yahoo und Microsoft einen 10-Jahres-Vertrag: Die Yahoo-Websuche nutzt den Index von Bing, und Microsoft erhält im Gegenzug langfristige Exklusivität für Yahoos Suchmaschinenwerbung. Der Deal wurde **2015 um weitere 10 Jahre verlängert**; Yahoo nutzt für die allgemeine Websuche weiterhin den Index von Bing.

Was Yahoo eigenständig betreibt:

- **Yahoo News** — eigene Redaktion + eigenes Ranking.
- **Yahoo Finance** — eigene Daten + eigenes Ranking.
- **Yahoo Sports** — eigene Inhalte + eigenes Ranking.
- **Yahoo Mail** — eigenes Produkt.
- **Yahoo Answers** — historische Q&A-Plattform; seit den 2020ern weniger aktiv.
- **Yahoo-Crawler** (Yahoo! Slurp / `Y!J-ASR` / Yahoo!-Pipes-Crawler) — Yahoo crawlt einige URLs unabhängig vom Bingbot.

## So optimierst du für die Yahoo-Websuche

Wenn du bereits für Bing optimiert hast (siehe `bing-indexnow.en.md`), hast du 90 % der Yahoo-Websuche geschafft.

### Die gemeinsamen 90 %

Die Yahoo-Websuche nutzt den Index von Bing. Die Rankingfaktoren überschneiden sich. Backlinks, Content-Qualität, E-E-A-T-ähnliche Signale, HTTPS, Mobilfreundlichkeit, strukturierte Daten, Seitengeschwindigkeit — alles gilt für beide.

Optimiere darauf, und du rankst in beiden.

### Die Yahoo-spezifischen 10 %

Was sich unterscheidet:

- **Domain-Alter** — Yahoos alter Algorithmus gewichtete das Domain-Alter stärker als Bing oder Google. Ältere Domains haben weiterhin einen leichten Vorteil.
- **`.com`-/`.net`-Domains** — Yahoo bevorzugte historisch bestimmte Top-Level-Domains. Weiterhin ein kleiner Faktor.
- **Exact Match bei Title + URL** — Bing gewichtet Exact Match bereits; Yahoo gewichtet ihn stärker.
- **Yahoo-Produktintegrationen** — wer in Yahoo News oder Yahoo Finance zitiert wird, gewinnt Sichtbarkeit in der Yahoo-Websuche.
- **Yahoo-Slurp-Crawler** — ein Teil von Yahoos Crawling läuft über den eigenen Agenten `Y!J-ASR`. Blockiere ihn nicht in der `robots.txt`.

### Yahoo-News-SEO

Yahoo News ist ein eigenes Produkt mit eigener Redaktions- und Ranking-Pipeline.

So kommst du rein:

- **Bei Yahoo News einreichen** über den Yahoo News Publisher ([Yahoo News Publisher](https://partner.yahoo.com/)).
- **Originale Nachrichten / Pressemitteilungen** — Yahoo News bevorzugt Originalquellen, keine Aggregatoren.
- **Autoren-Byline** — Yahoo News gewichtet Autoren-Bylines stark.
- **Aktualität** — Frische zählt; ältere Beiträge verlieren an Gewicht.
- **Markenautorität** — etablierte Nachrichtenquellen erhalten mehr Sichtbarkeit.

### Yahoo-Finance-SEO

Bei Yahoo Finance läuft es ähnlich:

- **Abdeckung per Ticker-Symbol** — wenn dein Inhalt ein börsennotiertes Unternehmen behandelt, verlinkt Yahoo Finance möglicherweise auf dich.
- **Originäre Finanzanalysen** — Yahoo Finance zitiert Analysten.
- **Pressemitteilungen** — Yahoo Finance ist eines der größten PR-Verteilnetzwerke.

### Yahoo-Answers-SEO (historisch)

Yahoo Answers war eine Q&A-Plattform mit hoher Domain-Autorität. 2021 wurde sie abgeschaltet (ein schreibgeschütztes Archiv blieb erhalten). Die URLs ranken bei einigen Altbestands-Suchanfragen weiterhin — und Suchanfragen mit der Intention „yahoo answers" können bei Nischenthemen wertvoll sein.

Für SEO-Zwecke gibt es keinen Nachfolger von Yahoo Answers.

## Yahoos Crawler

Yahoo nutzt **Yahoo! Slurp** (auch bekannt als `Y!J-ASR` / `Mozilla/5.0 (compatible; Yahoo! Slurp;`) als Crawler. Ein Teil von Yahoos Crawling ist unabhängig vom Bingbot, ein Teil wird geteilt.

### User-Agent von Yahoo! Slurp

```
Mozilla/5.0 (compatible; Yahoo! Slurp; http://help.yahoo.com/help/us/ysearch/slurp)
```

In der `robots.txt` erlauben:

```txt
User-agent: Yahoo! Slurp
Allow: /
```

Blockiere Yahoo Slurp nicht, sonst übersieht Yahoos eigenständiger Crawler deine Seiten möglicherweise (auch wenn der Crawler von Bing sie eventuell trotzdem findet).

## IndexNow und Yahoo

IndexNow wird von Bing unterstützt. Die Yahoo-Websuche läuft auf dem Index von Bing, daher werden **IndexNow-Übermittlungen automatisch von Yahoo übernommen** — eine separate Übermittlung ist nicht nötig.

Für Yahoo News / Finance / Sports (Yahoos eigene Produkte) hilft IndexNow nicht direkt. Reiche über die jeweilige Yahoo-Publisher-Oberfläche ein.

## Yahoo Webmaster Tools — historisch

Yahoo hatte mit **Yahoo Site Explorer** ein eigenes Webmaster-Tool, das 2011 eingestellt wurde, als die Vereinbarung mit Microsoft Bing in Kraft trat. Ein aktuelles, reines Yahoo-Webmaster-Tool gibt es nicht.

Für die Yahoo-Websuche (von Bing betrieben) nutzt du die **Bing Webmaster Tools** (siehe `bing-indexnow.en.md`). Für Yahoo News reichst du über den Yahoo News Publisher ein.

## Yahoo-Kurz-Checkliste

- [ ] Für Bing optimieren (BWT + IndexNow + Bing-Rankingfaktoren). Yahoo-Web folgt.
- [ ] Yahoo! Slurp in der `robots.txt` erlauben.
- [ ] Für Sichtbarkeit in Yahoo News beim Yahoo News Publisher einreichen.
- [ ] Für Sichtbarkeit in Yahoo Finance Pressemitteilungen über die von Yahoo Finance zugelassenen PR-Kanäle verteilen.
- [ ] Yahoo-Traffic in den Analytics verfolgen — der Traffic aus der Yahoo-Suche ist klein, aber wertvoll.

## Yahoo vs. Bing vs. Google — im Überblick

| Dimension | Yahoo | Bing | Google |
| --- | --- | --- | --- |
| Index | der von Bing (seit 2009) | der von Bing | der von Google |
| Crawler | Yahoo! Slurp + Bingbot | Bingbot | Googlebot |
| Webmaster-Tool | keins (BWT nutzen) | Bing Webmaster Tools | Google Search Console |
| IndexNow-Unterstützung | ✅ (über Bing) | ✅ | ❌ |
| News | Yahoo News (eigene) | Microsoft News | Google News |
| Finance | Yahoo Finance (eigene) | MSN Money | Google Finance (eingestellt) |
| Gewichtung des Domain-Alters | Höher | Mittel | Mittel |
| Marktanteil (Q2 2026) | ~1,5 % weltweit | ~3,5 % | ~91 % |

## Wie es weitergeht

Yahoo Search läuft auf dem Index von Bing, daher: [Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow), [DuckDuckGo](https://x-cmd.com/seo/duckduckgo), [Yandex](https://x-cmd.com/seo/yandex), [Baidu](https://x-cmd.com/seo/baidu), [Shenma](https://x-cmd.com/seo/shenma) und [Sogou](https://x-cmd.com/seo/sogou).

## Quellen & offizielle Ressourcen

- **[Yahoo Search](https://search.yahoo.com/)**
- **[Yahoo Help — Slurp](https://help.yahoo.com/kb/SLN22600.html)**
- **[Yahoo News Publisher](https://partner.yahoo.com/)**
- **[Bing Webmaster Tools (für Yahoo-Web)](https://www.bing.com/webmasters)**
- **[Bing + Yahoo-Partnerschaft (Wikipedia)](https://en.wikipedia.org/wiki/Yahoo!_Search#Microsoft_partnership)**
