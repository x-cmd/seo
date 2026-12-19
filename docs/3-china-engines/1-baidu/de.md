---
x-title: Baidu SEO — chinesischsprachige Suche, ICP-Registrierung und die Baidu Search Resource Platform
x-desc: >-
  Baidu ist die dominierende chinesischsprachige Suchmaschine und hält 2026
  rund 75 % des chinesischsprachigen Suchmarkts. Für Websites in Festlandchina
  gilt die ICP-Registrierungspflicht. Die Baidu Search Resource Platform
  (ziyuan.baidu.com) dient für Sitemap und manuelle URL-Übermittlung.
x-sidebar: Baidu SEO
x-keywords: baidu seo, baidu search resource platform, icp-registrierung, baidu spider, baidu zhanzhang
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Baidu SEO'
      inLanguage: 'de'
      about: 'Suchmaschinenoptimierung für die Suchmaschine Baidu'
---

# Baidu SEO — chinesischsprachige Suche, ICP-Registrierung und die Baidu Search Resource Platform

**Baidu** ist die dominierende chinesischsprachige Suchmaschine und hält 2026 etwa **75 % des chinesischsprachigen Suchmarkts**. Für chinesischsprachige Inhalte, die sich an Festlandchina richten, ist Baidu die Standardsuchmaschine — Google ist dort größtenteils gesperrt.

Baidu hat eigene Rankingfaktoren, eigene Crawler (Baiduspider / Baiduspider-image), ein eigenes Webmaster-Tool (Baidu Search Resource Platform, 百度搜索资源平台) und ein eigenes Ökosystem aus Produkten (Baidu Tieba, Baike, Zhidao, Maps).

Dieser Artikel behandelt Baidu-spezifisches SEO: wie du für Baidu optimierst, welche ICP-Registrierungspflichten gelten und worin sich Baidu von Google unterscheidet.

> **TL;DR.** Baidu SEO = ICP-Registrierung + chinesischsprachige Inhalte + Baidu Search Resource Platform + Verbindungen zu Baidus eigenen Produkten. Langsamere Indexierung als bei Google; bevorzugt ältere Domains; Title, Meta-Tags und Keyword-Dichte haben großes Gewicht; unterstützt Schema.org JSON-LD.

## Warum Baidu?

- **~75 % des chinesischsprachigen Suchmarkts** (StatCounter, Q2 2026).
- **~50 %+ des Suchtraffics in Festlandchina** gemessen am Suchvolumen.
- **Standardsuchmaschine in chinesischsprachigen Browsern.**
- **Hohe Investitionen in KI-Funktionen** — Baidu Ernie, AI Overviews auf Chinesisch.

Wenn deine Zielgruppe in Festlandchina sitzt oder Chinesisch spricht, ist Baidu das Hauptziel. Auch Zielgruppen in Hongkong, Taiwan und im chinesischen Ausland nutzen Baidu, dort ist Google aber der stärkere Zweitkanal.

## Baidu vs. Google — was anders ist

Baidus Algorithmus ähnelt dem von Google im Kern (Inhaltsqualität, Backlinks, technische Gesundheit), setzt aber andere Schwerpunkte.

### Wo sich Baidu von Google unterscheidet

- **ICP-Registrierung erforderlich** für Websites in Festlandchina (sonst können Suchergebnisse eingeschränkt oder entfernt werden).
- **Title und Meta-Keywords zählen mehr.** Baidu gewichtet traditionell das Tag `<meta name="keywords">` (das Google ignoriert).
- **Keyword-Dichte** — Baidu gewichtet die Wiederholung von Keywords im Fließtext stärker als Google.
- **Domainalter** — Baidu bevorzugt ältere Domains stärker als Google.
- **Links von Tieba / Baike / Zhidao** — Baidu rankt die eigenen Produkte in den Suchergebnissen höher.
- **HTTPS** — seit 2015 Pflicht.
- **Langsame Indexierung** — 1–4 Wochen bei neuen Websites gegenüber 1–7 Tagen bei Google.
- **Mobilfreundlichkeit** — Baidu hat eigene Mobile-Regeln.

### Wo Baidu mit Google übereinstimmt

- **Inhaltsqualität + E-E-A-T-ähnliche Signale** (Baidu hat eine eigene Variante, manchmal „搜索结果质量" genannt).
- **Backlinks** — Qualität und Quantität.
- **Strukturierte Daten** — Baidu unterstützt Schema.org JSON-LD.
- **Mobil** — Mobilfreundlichkeit ist Pflicht.
- **Seitengeschwindigkeit** — einschließlich Baidus eigenem MIP-Framework (2026 weitgehend eingestellt, ersetzt durch Standard-Accelerated-Mobile-Pages).
- **Sitemap** — XML-Sitemaps werden akzeptiert.

## ICP-Registrierung (备案)

Für Server in Festlandchina verlangt China eine **ICP-Registrierung** (备案, „bei'an") beim Ministerium für Industrie und Informationstechnologie (MIIT).

Ohne ICP-Registrierung:

- Websites, die von Servern in Festlandchina ausgeliefert werden, können von chinesischen ISPs blockiert werden.
- Baidu kann nicht registrierte Websites in den Suchergebnissen unterdrücken.
- Apple verlangt die ICP-Registrierung, damit nichtchinesische App-Anbieter Apps in China ausliefern dürfen.

So registrierst du dich:

1. Hoste deine Website auf einem Server in Festlandchina (Aliyun, Tencent Cloud usw.).
2. Registriere dich beim Hosting-Anbieter.
3. Reiche die Registrierung über das Portal des Hosting-Anbieters ein — er meldet sie in deinem Namen beim MIIT an.
4. Warte 7–20 Tage auf die Genehmigung.
5. Füge die ICP-Nummer in den Footer deiner Website ein (Pflicht).

Zwei Arten:

- **ICP备案** (bei'an) — für alle Websites erforderlich, die aus China ausgeliefert werden.
- **公安备案** (gongan bei'an) — erforderlich für Websites mit nutzergenerierten Inhalten (Foren, Kommentare).

Für Server im Ausland (Hongkong, Singapur, USA) ist die ICP-Registrierung **nicht** erforderlich. Baidu indexiert deine Website trotzdem, aber du hast womöglich weniger Wettbewerbsvorteile als in China gehostete Websites.

## Baidu Search Resource Platform

**[百度搜索资源平台](https://ziyuan.baidu.com/)** ist Baidus kostenloses Webmaster-Tool. Es entspricht der Google Search Console + den Bing Webmaster Tools.

### Einrichtung

1. Öffne [百度搜索资源平台](https://ziyuan.baidu.com/).
2. Melde dich mit einem Baidu-Konto (百度账号) an.
3. Verifiziere deine Website per:
   - **HTML-Datei** — `baidu_verify_*.html` im Stammverzeichnis.
   - **Meta-Tag** — `<meta name="baidu-site-verification" content="...">`.
   - **DNS-CNAME** — Baidu-spezifischer Verifizierungseintrag.
4. Nach der Verifizierung beginnt die Datenerfassung innerhalb von 24–72 Stunden.

### Täglicher / wöchentlicher Ablauf

1. **数据监控** → Suchanfragen, indexierte Seiten, Crawling-Fehler.
2. **链接提交** → Sitemap übermitteln, manuelle URL-Übermittlung, API-Übermittlung.
3. **抓取诊断** → Crawler-Status, robots.txt-Prüfung.
4. **搜索展现** → Darstellung in den SERPs, Rich Results.
5. **移动适配** → Test auf Mobilfreundlichkeit.
6. **百度站长工具** → Backlink-Analyse, Keyword-Analyse.

## URLs bei Baidu einreichen

Baidu bietet vier Wege, URLs zu übermitteln:

### 1. Sitemap-Übermittlung

Dasselbe XML-Sitemap-Format wie bei Google / Bing. Übermittle sie über das Sitemap-Tool in der Baidu Search Resource Platform.

### 2. Manuelle Übermittlung

Füge in der Search Resource Platform eine einzelne URL oder bis zu 20 URLs ein. Nutze das sparsam — für wichtige neue Inhalte.

### 3. API-Übermittlung

```sh
curl -X POST "https://ziyuan.baidu.com/linksubmit/jsonandsubmit" \
  -d 'site=example.com&token=YOUR_TOKEN&type=original' \
  -F "urls[]=https://example.com/new-page-1" \
  -F "urls[]=https://example.com/new-page-2"
```

Limits: 1.000 URLs pro Übermittlung; 10 Übermittlungen pro Tag und Website.

### 4. Auto-Push (JS-Snippet)

Baidu stellt ein JavaScript-Snippet bereit, das du in deine Seite einbettest und das URLs an Baidu pusht, sobald Nutzer sie aufrufen.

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

Das ist der einfachste „Auto-Push"-Mechanismus für Baidu — jeder Seitenaufruf schiebt die URL in Baidus Warteschlange.

## Baidu-spezifische Rankingfaktoren

### Inhalt

- **Title** — wichtigstes Onpage-Signal. Nimm das Haupt-Keyword auf.
- **Meta Description** — Baidu gewichtet sie (Google nutzt sie nicht für das Ranking).
- **Meta Keywords** — Baidu liest sie (Google ignoriert sie).
- **H1 / H2 / H3** — die Struktur zählt.
- **Keyword-Dichte** — 2–3 % gelten historisch als Idealbereich (Google ignoriert das).
- **Originalinhalte** — Baidu straft gescrapte / aggregierte Inhalte ab.
- **Präsenz in Baidu Tieba / Baike / Zhidao** — relevante Seiten in Baidu-Produkten können deine Website indirekt stärken.

### Technik

- **ICP-Registrierung** — für Festlandchina.
- **HTTPS** — Pflicht.
- **Mobilfreundlich** — Pflicht.
- **Seitengeschwindigkeit** — Baidus MIP-Framework (Mobile Instant Page) ist 2026 weitgehend eingestellt.
- **Strukturierte Daten** — Baidu unterstützt Schema.org JSON-LD; außerdem eigene Baidu-spezifische Schemas (Baidu Tongyong, 百度通用).
- **Sitemap** — über die Search Resource Platform übermitteln.

### Offpage

- **Backlinks** — Qualität und Quantität. Baidu gewichtet Backlinks von chinesischen Domains (`.cn`, `.com.cn`, `.com`) stärker als von ausländischen.
- **Ankertext** — Baidu gewichtet Exact-Match-Ankertexte stärker als Google.
- **Domainalter** — ältere chinesische Domains ranken besser.

## KI-Funktionen von Baidu

2026 liefert Baidu:

- **AI 摘要** — Pendant zu AI Overview für chinesische Suchanfragen.
- **Baidu Ernie** — Baidus zugrunde liegendes LLM.
- **AI Search** — chatbasierte Suchoberfläche.

Es gilt dasselbe Muster wie bei Google / DuckDuckGo: hochwertige Quellen zitieren; ausführliche chinesische Inhalte aus erster Hand setzen sich durch.

## Häufige Baidu-SEO-Fehler

- **Keine ICP-Registrierung** — außerhalb Chinas gehostete Websites brauchen sie nicht, aber in Festlandchina gehostete Websites ohne ICP sind im Nachteil.
- **Rein englische Inhalte für China** — Baidu rankt chinesische Inhalte höher. Übersetze ins vereinfachte Chinesisch und nutze Keywords in vereinfachtem Chinesisch.
- **Keyword-Stuffing im Title** — `<title>SEO|SEM|PPC|...
  </title>` wird abgestraft.
- **Versteckter Text** — gleiche Farbe für Hintergrund und Text wird abgestraft.
- **Linkkauf** — Baidu kann solche Seiten unterdrücken.
- **Sitemap nicht übermittelt** — ohne Sitemap kann Baidus Crawler Seiten übersehen.
- **Keine Präsenz bei Tieba / Baike / Zhidao** — Präsenz in Baidus eigenen Produkten hilft indirekt.

## Kurze Baidu-Checkliste

Eine Checkliste für eine Stunde Arbeit, für Websites im chinesischen Markt:

- [ ] ICP-Registrierung erhalten (Server in Festlandchina).
- [ ] ICP-Nummer im Footer angezeigt.
- [ ] Konto bei der Baidu Search Resource Platform angelegt.
- [ ] Website per HTML / Meta / DNS verifiziert.
- [ ] XML-Sitemap übermittelt.
- [ ] Auto-Push-JS-Snippet installiert.
- [ ] Alle Titles + Meta Descriptions in vereinfachtem Chinesisch.
- [ ] HTTPS erzwungen.
- [ ] Test auf Mobilfreundlichkeit bestanden.
- [ ] Strukturierte Daten vorhanden (JSON-LD oder Baidu-spezifisch).
- [ ] 3+ Backlinks von chinesischen `.cn`- / `.com.cn`-Domains.

## Baidu vs. Google — im Überblick

| Dimension | Baidu | Google |
| --- | --- | --- |
| Sprache | Chinesisch (vereinfacht) primär | Global |
| ICP-Registrierung | Pflicht (Festlandchina) | Keine |
| Meta Keywords | Gewichtet | Ignoriert |
| Keyword-Dichte | Gewichtet | Ignoriert |
| Domainalter | Gewichtet | Leicht gewichtet |
| Tieba / Baike | Eigene Produkte ranken hoch | N/A |
| Sitemap | ✅ | ✅ |
| Strukturierte Daten | Schema.org + Baidu-spezifisch | Schema.org |
| Indexierungsgeschwindigkeit | 1–4 Wochen (langsam) | 1–7 Tage |
| KI-Funktionen | AI 摘要 + Ernie | AI Overviews + Gemini |
| Marktanteil (Q2 2026) | ~75 % chinesischsprachig | ~91 % global |

## Wie es weitergeht

Baidus chinesischsprachige Verwandte sind [Shenma](https://x-cmd.com/seo/shenma) und [Sogou](https://x-cmd.com/seo/sogou).

## Quellen & offizielle Ressourcen

- **[Baidu Search Resource Platform](https://ziyuan.baidu.com/)**
- **[Baidu Tieba](https://tieba.baidu.com/)**
- **[Baidu Baike](https://baike.baidu.com/)**
- **[Baidu Zhidao](https://zhidao.baidu.com/)**
- **[Baidu Maps](https://map.baidu.com/)**
- **[ICP-Registrierung (Aliyun)](https://help.aliyun.com/knowledge_detail/31745.html)**
- **[Baidu Search Help (zh)](https://help.baidu.com/question?prod_en=zhidao)**
