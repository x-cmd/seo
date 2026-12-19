---
x-title: Google SEO — Ranking-Faktoren, Search Console und Workflow
x-desc: >-
  Ein praxisnaher Leitfaden zum Ranking bei Google 2026 — E-E-A-T, Core Web
  Vitals, strukturierte Daten, hilfreiche Inhalte, AI Overviews und der
  tägliche Umgang mit der Google Search Console.
x-sidebar: Google SEO
x-keywords: google seo, search console, eeat, core web vitals, helpful content, ai overviews, sitemap
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Google SEO'
      inLanguage: 'de'
      about: 'Suchmaschinenoptimierung für Google'
---

# Google SEO — Ranking-Faktoren, Search Console und Workflow

Google hat 2026 rund **91 % des weltweiten Suchmarkts**. Wenn du nur für eine Suchmaschine optimierst, dann für Google. Dieser Artikel behandelt Google-spezifisches SEO: die Landschaft der Ranking-Faktoren, den täglichen Search-Console-Workflow und die Besonderheiten von 2026 (Helpful Content, AI Overviews, strukturierte Daten).

> **TL;DR.** Google SEO = E-E-A-T + Core Web Vitals + hilfreiche Inhalte + strukturierte Daten. Kostenloses Tool: Google Search Console. Sitemap einreichen, Abdeckung (Coverage) und Leistung (Performance) beobachten, Probleme beheben. AI Overviews drücken die Klicks nach unten; ausführliche Inhalte aus erster Hand setzen sich durch.

## Warum Google?

- **~91 % des weltweiten Suchmarkts** (StatCounter Q2 2026).
- **~88 % des mobilen Suchmarkts**.
- **~85 % des US-Desktop-Suchmarkts**.

Alternativen (Bing, DuckDuckGo, Baidu) sind wichtig — siehe die weiterführenden Artikel —, aber Google ist der Standard. Eine Seite, die bei Google gut rankt, rankt meist auch bei Bing gut (ähnliche Ranking-Faktoren).

## Google Search Console — das kostenlose Tool

Die **Google Search Console (GSC)** ist das kostenlose Tool, das jeder, der Google-SEO betreibt, braucht. Verifiziere deine Domain und nutze sie dann täglich.

### Einrichtung

1. Öffne die [Google Search Console](https://search.google.com/search-console).
2. Füge eine Property hinzu — entweder **URL-Präfix** (Verifizierung per HTML-Datei, DNS-Eintrag oder Google Analytics) oder **Domain** (Verifizierung per DNS-TXT-Eintrag).
3. Nach der Verifizierung beginnt die GSC innerhalb von 24–72 Stunden, Daten zu sammeln.

### Täglicher / wöchentlicher Workflow

1. **Leistung** → prüfe die Top-Suchanfragen und -Seiten. Suche nach Seiten mit vielen Impressionen, aber niedriger CTR — sie brauchen einen besseren Title und eine bessere Meta Description.
2. **Abdeckung** → sieh dir den Tab **Ausgeschlossen** an. Fehler sind Seiten, die nicht indexiert werden konnten; Warnungen sind Seiten mit Problemen.
3. **URL-Prüfung** → füge eine URL ein, um genau zu sehen, wie Google sie rendert, ob sie indexiert ist und welche Probleme es gibt.
4. **Sitemaps** → reiche neue Sitemaps ein; prüfe den Status der vorhandenen.
5. **Verbesserungen** → wenn du strukturierte Daten einsetzt, sieh dir die Berichte pro Typ an (Artikel, FAQ, Produkte usw.).
6. **Links** → sieh nach, welche externen Seiten auf dich verlinken.
7. **Manuelle Maßnahmen** → ein rotes Banner, wenn Google deine Seite abgestraft hat. Lies jede Meldung sorgfältig und behebe das Problem.

### Den Leistungsbericht lesen

Der Leistungsbericht zeigt:

- **Klicks insgesamt** — wie oft deine Seite in der Google-Suche angeklickt wurde.
- **Impressionen insgesamt** — wie oft deine Seite in der Google-Suche angezeigt wurde.
- **Durchschnittliche CTR** — Klicks / Impressionen. Richtwerte:
  - Position 1: ~30 % CTR
  - Position 2–3: ~15 %
  - Position 4–10: ~5 %
  - Position 11+: < 2 %
- **Durchschnittliche Position** — dein durchschnittlicher Rang.

Filtern kannst du nach:

- **Suchanfrage** — wonach die Nutzer gesucht haben.
- **Seite** — welche deiner Seiten gerankt haben.
- **Land** — Region.
- **Gerät** — Desktop / Smartphone / Tablet.
- **Datum** — letzte 7 / 28 / 90 Tage / 16 Monate.

## Googles Ranking-Faktoren 2026

Googles Algorithmus wertet Hunderte von Signalen aus. Die wichtigsten Gruppen:

### Inhaltsqualität — E-E-A-T

**E-E-A-T** (Experience, Expertise, Authoritativeness, Trustworthiness) ist Googles Rahmenwerk für Inhaltsqualität.

| Signal | Bedeutung |
| --- | --- |
| **Experience** | Erfahrung aus erster Hand mit dem Thema. Hast du es selbst gemacht? |
| **Expertise** | Fachwissen. Bist du qualifiziert? |
| **Authoritativeness** | Anerkennung in der Branche und im Web. Zitieren dich andere Quellen? |
| **Trustworthiness** | Genauigkeit, Transparenz, Sicherheit. Können Nutzer dir vertrauen? |

Bei YMYL-Themen (Your Money or Your Life) — Gesundheit, Finanzen, Recht, Sicherheit — wird E-E-A-T strenger angewendet. Ein medizinischer Artikel von einem nicht verifizierten Autor kann schlecht ranken, selbst wenn er inhaltlich korrekt ist.

### Helpful Content

Googles **Helpful Content Update (HCU)** startete 2022 und wurde seitdem in mehreren Iterationen ausgerollt. Es zielt auf „Inhalte, die für Suchmaschinen statt für Menschen geschrieben wurden" — also Inhalte, die:

- andere Quellen zusammentragen, ohne Mehrwert zu liefern.
- viele Keywords bedienen, ohne bei einem davon in die Tiefe zu gehen.
- keine klare Position beziehen.
- keine Erfahrung aus erster Hand erkennen lassen.

Die Lösung: Schreibe zuerst für Menschen. Nimm SEO als Orientierung, nicht als Ziel.

### Core Web Vitals

Googles Signale für die Nutzererfahrung:

- **LCP (Largest Contentful Paint)** — < 2,5 s für „Gut".
- **INP (Interaction to Next Paint)** — < 200 ms.
- **CLS (Cumulative Layout Shift)** — < 0,1.

Messen kannst du sie mit:

- **Lighthouse** (Chrome DevTools → Tab „Lighthouse").
- **[PageSpeed Insights](https://pagespeed.web.dev/)**.
- **Chrome User Experience Report (CrUX)** — Daten echter Nutzer, in der GSC unter „Nutzererfahrung" eingebunden.

### Strukturierte Daten (Schema.org / JSON-LD)

Google nutzt strukturierte Daten für Rich Results. Ohne strukturierte Daten erscheint deine Seite als blauer Link. Mit ihnen:

| Typ | Rich Result |
| --- | --- |
| `Article` | Top-Storys-Karussell, Artikelkarte. |
| `FAQPage` | Aufklappbares FAQ-Akkordeon. |
| `HowTo` | Schritt-für-Schritt-Karte. |
| `Product` | Preis, Verfügbarkeit, Bewertung. |
| `Recipe` | Bild, Bewertung, Zubereitungszeit. |
| `BreadcrumbList` | Breadcrumb in den SERPs. |
| `Organization` | Knowledge Panel. |
| `LocalBusiness` | Karte + Öffnungszeiten + Bewertungen. |

Validiere mit dem [Test für Rich-Suchergebnisse](https://search.google.com/test/rich-results).

### Mobile-First

Seit 2018 indexiert Google die **mobile Version** deiner Seite. Wenn mobil etwas kaputt ist, spielt Desktop keine Rolle.

So prüfst du die Mobilfreundlichkeit:

- **GSC → Nutzererfahrung → Nutzerfreundlichkeit auf Mobilgeräten** — hier meldet Google mobile Probleme.
- **Lighthouse** mit Mobile-Emulation.
- **Chrome-DevTools**-Mobile-Emulator.

### HTTPS

Seit 2014 Pflicht. Kostenlose Zertifikate gibt es über Let's Encrypt. Mixed Content (HTTPS-Seite, die HTTP-Subressourcen lädt) schadet.

### Seitengeschwindigkeit

Die Core Web Vitals sind nur ein Teil. Weitere Geschwindigkeitssignale:

- **TTFB (Time to First Byte)** — < 800 ms für „Gut".
- **FCP (First Contentful Paint)** — < 1,8 s.
- **TBT (Total Blocking Time)** — < 200 ms.

### On-Page-SEO

- **Title-Tag** — `<title>` — 50–60 Zeichen, Haupt-Keyword.
- **Meta Description** — 150–160 Zeichen, Handlungsaufforderung.
- **H1** — eine pro Seite, enthält das Haupt-Keyword.
- **URL** — kurz, aussagekräftig, kebab-case.
- **Interne Links** — jede Seite ist von mindestens einer anderen Seite der Website verlinkt.
- **Alt-Text von Bildern** — beschreibend, mit Keyword, wenn es natürlich passt.

### Backlinks

Der wichtigste Off-Page-Faktor. Qualität zählt mehr als Quantität. Ein einziger Link von einer erstklassigen Quelle (NYT, Wikipedia, eine der drei besten Seiten der Branche) wiegt 10.000 minderwertige Links auf.

## AI Overviews (früher SGE)

Im Mai 2025 hat Google die **Search Generative Experience (SGE)** in **AI Overviews** umbenannt. KI-generierte Zusammenfassungen erscheinen jetzt über vielen Suchergebnissen, mit Quellenangaben.

Was das für SEO bedeutet:

- **Die Klicks sinken.** Nutzer bekommen ihre Antworten aus den AI Overviews und klicken womöglich nicht mehr auf deine Seite.
- **Quellenangaben bleiben sichtbar.** Eine Nennung in einer AI Overview bringt Markenbekanntheit und Klicks (niedrigere CTR, aber höhere Qualität).
- **Ausführliche Inhalte aus erster Hand setzen sich durch.** AI Overviews zitieren Quellen mit eigener Recherche, Expertenkommentaren oder einzigartigen Daten.

Die Lösung: Schreibe Inhalte, die AI Overviews gerne zitieren — mit Erfahrung aus erster Hand, eigenen Daten und klarer Fachkompetenz.

## Local SEO

Für lokale Unternehmen:

- **Google Unternehmensprofil** — beanspruche es unter [Google Unternehmensprofil](https://business.google.com/).
- **NAP-Konsistenz** — Name, Adresse, Telefonnummer sind in allen Webverzeichnissen identisch.
- **Bewertungen** — Menge + Aktualität + Antworten.
- **Lokale Backlinks** — lokale Presse, lokale Verzeichnisse, Sponsoring.

## Google-Strafen

Google kann deine Seite manuell oder algorithmisch abstrafen.

| Typ | So erkennst du es | So behebst du es |
| --- | --- | --- |
| **Manuelle Maßnahme** | GSC → Manuelle Maßnahmen | Beschreibung lesen, Problem beheben, erneute Überprüfung beantragen. |
| **Abwertung wegen Helpful Content** | Seitenweiter Traffic-Einbruch ohne erkennbare Ursache | Inhalte auf Erfahrung aus erster Hand und Mehrwert prüfen. |
| **Linkspam** | GSC → Manuelle Maßnahmen → Unnatürliche Links | Schlechte Links entwerten (Disavow); Entfernung anfragen. |
| **Cloaking / irreführende Weiterleitungen** | GSC → Manuelle Maßnahmen | Cloaking entfernen; Bots und Nutzern denselben Inhalt ausliefern. |
| **Dünner Inhalt (Thin Content)** | Abdeckung → „Gecrawlt – zurzeit nicht indexiert" | Mehrwert schaffen oder entfernen. |

## Schnelle Google-SEO-Checkliste

Eine Checkliste für eine kleine Website, in einer Stunde abgearbeitet:

- [ ] Domain in der Google Search Console verifiziert.
- [ ] Sitemap eingereicht; Status OK.
- [ ] Alle Seiten liefern 200, keine 404er.
- [ ] Jede Seite hat einen eigenen `<title>` und ein eigenes `<meta name="description">`.
- [ ] HTTPS erzwungen (HTTP → 301 auf HTTPS).
- [ ] Core Web Vitals mobil + Desktop durchgehend „Gut".
- [ ] Die Startseite hat mindestens ein `Organization`-JSON-LD.
- [ ] Artikelseiten haben `Article`-JSON-LD.
- [ ] Interne Verlinkung: Jede Seite hat ≥ 1 internen Link.
- [ ] Nutzerfreundlichkeit auf Mobilgeräten in der GSC in Ordnung.
- [ ] Keine manuellen Maßnahmen.
- [ ] 3+ hochwertige Backlinks von externen Quellen.

## Wie es weitergeht

Wenn Google nur einer deiner Märkte ist: Dieselbe Checkliste für Crawling → Indexierung → Ranking gilt auch für [Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow), [Yahoo Search](https://x-cmd.com/seo/yahoo), [DuckDuckGo](https://x-cmd.com/seo/duckduckgo), [Yandex](https://x-cmd.com/seo/yandex), [Baidu](https://x-cmd.com/seo/baidu), [Shenma](https://x-cmd.com/seo/shenma) und [Sogou](https://x-cmd.com/seo/sogou).

## Quellen & offizielle Ressourcen

- **[Google Search Central](https://developers.google.com/search)**
- **[Search Console](https://search.google.com/search-console)**
- **[Test für Rich-Suchergebnisse](https://search.google.com/test/rich-results)**
- **[PageSpeed Insights](https://pagespeed.web.dev/)**
- **[Lighthouse](https://developer.chrome.com/docs/lighthouse/overview)**
- **[Schema.org](https://schema.org/)**
