---
x-title: SEO-Grundlagen — was es ist und wie kleine Websites in den Index kommen
x-desc: >-
  Eine praxisnahe Einführung in SEO: was Suchmaschinen wollen, die Pipeline
  aus Crawling, Indexierung und Ranking und wie kleine Websites mit Sitemaps,
  robots.txt, strukturierten Daten und Backlinks schnell indexiert werden.
x-sidebar: SEO-Grundlagen
x-keywords: seo, suchmaschinenoptimierung, crawling, indexierung, ranking, sitemap, robots.txt, backlinks
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'SEO-Grundlagen — was es ist und wie kleine Websites in den Index kommen'
      inLanguage: 'de'
      about: 'SEO-Grundlagen für kleine Websites'
---

# SEO-Grundlagen — was es ist und wie kleine Websites in den Index kommen

**SEO (Search Engine Optimization, Suchmaschinenoptimierung)** sorgt dafür, dass Webseiten auffindbar, crawlbar und indexierbar sind und in den Suchergebnissen konkurrenzfähig abschneiden. Bei kleinen Websites geht es meist zuerst um die ersten drei Punkte: Suchmaschinen müssen die Seite **finden, lesen und ihr vertrauen** können, bevor man sich um Platz 1 bei umkämpften Keywords kümmert.

Diese Seite ist der erste Artikel der SEO-Themenbibliothek und behandelt die Grundlagen. Die Hinweise zu einzelnen Suchmaschinen stehen in den folgenden Artikeln (Google, Bing, Yahoo, DuckDuckGo, Baidu, Shenma).

> **Kurzfassung.** SEO = **Crawlen → Indexieren → Ranken**. Für die Indexierung: Sitemap einreichen, eine sinnvolle `robots.txt` schreiben, strukturierte Daten (JSON-LD / Schema.org) einsetzen, ein paar hochwertige Backlinks aufbauen und abwarten. Kleine Websites werden damit meist innerhalb von Tagen bis Wochen indexiert.

## Was ist SEO?

SEO verbessert die Sichtbarkeit einer Seite in den organischen (nicht bezahlten) Suchergebnissen. Es gibt drei Phasen:

1. **Crawlen.** Der Crawler einer Suchmaschine (Googlebot, Bingbot, Baiduspider, …) ruft die Seite ab.
2. **Indexieren.** Der Crawler verarbeitet die Seite und speichert sie im Index der Suchmaschine, geordnet nach Entitäten und Suchanfragen.
3. **Ranken.** Sucht ein Nutzer, sortiert die Suchmaschine die indexierten Seiten nach Relevanz + Autorität + Aktualität + … und liefert die besten Treffer aus.

SEO beeinflusst jede dieser Phasen. Crawling: Die Seite muss erreichbar und schnell sein. Indexierung: Die Seite muss sich gut parsen lassen, strukturierte Daten enthalten und intern verlinkt sein. Ranking: Autorität entsteht durch Backlinks, Inhaltsqualität und E-E-A-T-Signale.

## So arbeiten Suchmaschinen — die Pipeline

```mermaid
flowchart LR
  A[Webseiten<br/>+ Sitemap] --> B[Crawlen<br/>Googlebot / Bingbot / Baiduspider]
  B --> C[Parsen<br/>HTML, CSS, JS, strukturierte Daten]
  C --> D[Indexieren<br/>nach Entität / Suchanfrage geordnet]
  D --> E[Suchanfrage<br/>Nutzersuche]
  E --> F[Ranken<br/>Relevanz + Autorität + Aktualität]
  F --> G[SERP<br/>Suchergebnisseite]
```

Fünf Phasen. SEO setzt bei jeder an:

| Phase | Was passiert | SEO-Hebel |
| --- | --- | --- |
| **Crawlen** | Der Crawler ruft die Seite ab. | `robots.txt` erlaubt den Zugriff, der Server ist schnell, keine defekten Links. |
| **Parsen** | HTML / CSS / JS / Bilder werden geparst. | Sauberes Markup, Lazy Loading für Bilder, Server-Side Rendering bei JS. |
| **Indexieren** | Die Seite wird im Index gespeichert. | Strukturierte Daten (JSON-LD / Schema.org), Meta-Tags, Sitemap. |
| **Ranken** | Die Suchanfrage trifft auf den Index; der Ranking-Algorithmus bewertet die Seiten. | Inhaltsqualität, Backlinks, E-E-A-T, Core Web Vitals. |
| **AUSSPIELEN** | Die besten Treffer werden dem Nutzer angezeigt. | Title-Tag, Meta Description, Eignung für Rich Results. |

## So werden kleine Websites schnell indexiert

Das häufigste SEO-Problem kleiner Websites lautet: „Meine neue Seite taucht bei Google nicht auf.“ Hier die Checkliste dazu.

### 1. Sitemap einreichen

Eine **Sitemap** ist eine XML-Datei, die alle URLs auflistet, die indexiert werden sollen. Die meisten Suchmaschinen nehmen Sitemaps über ihre jeweiligen Webmaster-Tools entgegen.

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

Wo du sie einreichst:

- **Google:** [Search Console](https://search.google.com/search-console) → Sitemaps.
- **Bing:** [Webmaster Tools](https://www.bing.com/webmasters) → Sitemaps.
- **Baidu:** [搜索资源平台](https://ziyuan.baidu.com/) → Sitemap einreichen.

### 3. Eine sinnvolle `robots.txt` verwenden

Die `robots.txt` liegt im Stammverzeichnis deiner Domain. Sie legt fest, was Crawler abrufen dürfen.

```txt
# Allow everything by default
User-agent: *
Allow: /

# Block the admin panel
Disallow: /admin/

# Sitemap location
Sitemap: https://example.com/sitemap.xml
```

Häufige Fehler:

- **CSS / JS blockieren.** Suchmaschinen brauchen sie, um die Seite zu rendern; Blockieren schadet dem Ranking.
- **Die ganze Website blockieren.** Ein Tippfehler reicht dafür schon.
- **Keine Sitemap angegeben.** Ergänze die Zeile `Sitemap:`.

### 4. Strukturierte Daten verwenden (JSON-LD / Schema.org)

Strukturierte Daten helfen Suchmaschinen, die Seite zu verstehen. Die meisten Suchmaschinen nutzen sie, um Rich Results zu erzeugen (FAQ-Akkordeon, Artikelkarte, Produktkarte).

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

Gängige Typen:

| Typ | Verwendung |
| --- | --- |
| `Article` | Blogbeitrag, Nachricht, redaktioneller Artikel. |
| `Product` | Produktseite im Onlineshop. |
| `FAQPage` | FAQ mit mehreren Fragen und Antworten. |
| `HowTo` | Schritt-für-Schritt-Anleitung. |
| `Organization` | Startseite eines Unternehmens oder Projekts. |
| `BreadcrumbList` | Breadcrumb-Navigation. |
| `WebSite` + `SearchAction` | Websiteweite Suchbox in den SERPs. |

### 5. Backlinks aufbauen

Backlinks sind Links anderer Websites auf deine. Für Google und Bing sind sie das wichtigste Off-Page-Rankingsignal.

Für kleine Websites:

- **In Verzeichnissen eintragen.** Hacker News, Product Hunt, GitHub Trending, passende Subreddits, Nischenverzeichnisse.
- **Gastbeiträge.** Schreibe für andere Blogs in deiner Nische und setze einen Link zurück auf dich.
- **Eigene Recherche.** Veröffentliche Daten oder Analysen, die andere zitieren.
- **Presse / Erwähnungen.** Kündige Launches an; beantworte Journalistenanfragen über HARO / Qwoted.

Vermeide:

- **Linkfarmen.** Google straft sie ab.
- **Bezahlte Links.** Googles Richtlinien verbieten sie; sie können zu einer manuellen Maßnahme führen.

### 6. Abwarten — und die Abdeckung prüfen

Nach dem Einreichen einer Sitemap kannst du mit Folgendem rechnen:

- **Google:** 1–7 Tage bei kleinen Websites. Schneller, wenn die Seite interne und externe Links hat.
- **Bing:** Oft schneller als Google (Stunden bis Tage).
- **Baidu:** Am langsamsten; 1–4 Wochen bei neuen Websites. Für manche Inhalte verlangt Baidu außerdem eine ICP备案 (chinesische Registrierung).

Prüfe die Abdeckung im Webmaster-Tool der jeweiligen Suchmaschine. Die genaue URL steht in den Artikeln zu den einzelnen Suchmaschinen.

## Rankingfaktoren — worauf es wirklich ankommt

Eine Liste für 2026 (Google-zentriert; Bing und Baidu haben ähnliche, aber nicht identische Faktoren):

### Inhalt

- **Qualität + Originalität.** Lange, originelle Inhalte gewinnen.
- **E-E-A-T.** Experience, Expertise, Authoritativeness, Trustworthiness (Erfahrung, Fachkompetenz, Autorität, Vertrauenswürdigkeit). Besonders wichtig bei YMYL-Themen (Your Money or Your Life).
- **Aktualität.** Neuer ist besser bei zeitkritischen Suchanfragen.
- **Passung zur Suchintention.** Beantwortet die Seite die Suchanfrage?

### Technik

- **Core Web Vitals.** LCP (Largest Contentful Paint), INP (Interaction to Next Paint), CLS (Cumulative Layout Shift). Um mitzuhalten, müssen alle „Gut“ sein.
- **Mobilfreundlich.** Mobile-First-Indexierung seit 2018.
- **HTTPS.** Seit 2014 Pflicht.
- **Strukturierte Daten.** Helfen bei Rich Results.

### Off-Page

- **Backlinks.** Der wichtigste Off-Page-Faktor.
- **Markenerwähnungen.** Auch Erwähnungen ohne Link zählen.
- **Domain-Autorität.** Über Jahre aufgebaut.

### Nutzersignale

- **CTR aus den SERPs.** Title und Meta Description zählen.
- **Verweildauer.** Springen Nutzer sofort zurück zur SERP (Pogo-Sticking), rankt die Seite schlechter.
- **Absprungrate.** Ein ähnliches Signal.

## Häufige SEO-Fehler kleiner Websites

- **Keine interne Verlinkung.** Seiten verweisen nicht aufeinander; Crawler übersehen sie.
- **Reines JavaScript-Rendering.** Crawler sehen eine leere Seite. Nutze Server-Side Rendering oder Pre-Rendering.
- **Langsame Seiten.** Core Web Vitals zählen; ein LCP von > 2,5 s verliert.
- **Duplicate Content.** Mehrere URLs liefern denselben Inhalt. Nutze Canonical-Tags.
- **Dünner Inhalt.** Seiten mit < 300 Wörtern ranken selten.
- **Links kaufen.** Riskant; kann zu einer manuellen Maßnahme führen.
- **Keyword-Stuffing.** Verdeckt den eigentlichen Inhalt; wird abgestraft.
- **Mobile vergessen.** Mobile-First-Indexierung ist Realität.
- **Keine strukturierten Daten.** Rich Results gehen verloren.
- **Langsame Indexierung.** Sitemap eingereicht, aber IndexNow / Bing nicht angepingt.

## Tools, die jede kleine Website braucht

| Tool | Zweck | Kosten |
| --- | --- | --- |
| **Google Search Console** | Indexierungsstatus, Suchanfragen, manuelle Maßnahmen. | Kostenlos |
| **Bing Webmaster Tools** | Dasselbe für Bing. | Kostenlos |
| **Baidu Search Resource Platform** | Dasselbe für Baidu. | Kostenlos |
| **IndexNow** | Sofortige URL-Übermittlung an Bing, Yandex, Seznam und weitere. | Kostenlos |
| **Lighthouse** | Core Web Vitals + Accessibility-Audit. | Kostenlos, in Chrome |
| **PageSpeed Insights** | Lighthouse in der Cloud. | Kostenlos |
| **Ahrefs / Semrush / Moz** | Backlink- und Keyword-Recherche. | Kostenpflichtig |
| **Screaming Frog** | Die eigene Website crawlen; defekte Links usw. finden. | Freemium |
| **schema.org validator** | Strukturierte Daten validieren. | Kostenlos |

## Schnell-Checkliste — erste Indexierung

Eine 30-Minuten-Checkliste, um eine brandneue Website in den Index zu bringen:

- [ ] Die Domain ist registriert und der DNS-Eintrag wird aufgelöst.
- [ ] Die Website wird per HTTPS ausgeliefert.
- [ ] Die `robots.txt` liegt im Stammverzeichnis und blockiert die Website nicht.
- [ ] Eine `sitemap.xml` listet jede wichtige Seite auf.
- [ ] Jede Seite hat einen eindeutigen `<title>` und eine eindeutige `<meta name="description">`.
- [ ] Mindestens ein strukturiertes Datenobjekt auf der Startseite.
- [ ] Google Search Console: Domain verifizieren, Sitemap einreichen.
- [ ] Bing Webmaster Tools: verifizieren, Sitemap einreichen.
- [ ] Baidu Search Resource Platform: verifizieren, Sitemap einreichen.
- [ ] IndexNow: URLs übermitteln (sofortige Indexierung bei Bing / Yandex / Seznam).
- [ ] Lighthouse: LCP < 2,5 s, INP < 200 ms, CLS < 0,1.

## Wie es weitergeht

Die Suche ist nur ein Hebel. Die Kennzahlen-Seite der „Autorität“ behandeln [DA / DR — Moz vs Ahrefs](https://x-cmd.com/seo/da), [Google SEO + Search Console](https://x-cmd.com/seo/google-seo), [Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow), [Yahoo Search](https://x-cmd.com/seo/yahoo), [DuckDuckGo](https://x-cmd.com/seo/duckduckgo), [Yandex](https://x-cmd.com/seo/yandex), [Baidu](https://x-cmd.com/seo/baidu), [Shenma](https://x-cmd.com/seo/shenma) und [Sogou](https://x-cmd.com/seo/sogou).

## Quellen & offizielle Ressourcen

- **[Google Search Central](https://developers.google.com/search)**
- **[Bing Webmaster Tools](https://www.bing.com/webmasters)**
- **[IndexNow](https://www.indexnow.org/)**
- **[Schema.org](https://schema.org/)**
- **[Webmasters Stack Exchange](https://webmasters.stackexchange.com/)**
- **[MDN — `robots.txt`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Robots-Tag)**
