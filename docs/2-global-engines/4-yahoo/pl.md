---
x-title: Yahoo Search — własne crawlery i produkty, indeks z Binga
x-desc: >-
  Yahoo Search działa na indeksie Bing od 2009 roku, ale Yahoo prowadzi własny
  potok SEO (Yahoo Site Explorer / crawlery Slurp), własny ekosystem produktów
  i historycznie miało własne sygnały rankingowe. Jak optymalizować pod Yahoo
  w 2026 roku.
x-sidebar: Yahoo Search
x-keywords: yahoo search, yahoo seo, slurp, yahoo site explorer, yahoo answers
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Yahoo Search'
      inLanguage: 'pl'
      about: 'Optymalizacja pod wyszukiwarkę Yahoo'
---

# Yahoo Search — własne crawlery i produkty, indeks z Binga

**Yahoo Search** to wyszukiwarka firmy Yahoo Inc. Od 2009 roku wyniki wyszukiwania internetowego Yahoo opierają się na **Microsoft Bing** na mocy 10-letniej umowy, przedłużonej w 2015 roku. Yahoo prowadzi jednak **własne crawlery**, **własny ekosystem produktów** (Yahoo Mail, News, Finance, Sports, Answers) i historycznie miało **własne sygnały rankingowe**.

Ten artykuł dotyczy SEO specyficznego dla Yahoo: jak optymalizować pod Yahoo, co Yahoo dodaje do Binga i jakie produkty powinni znać specjaliści SEO pracujący z Yahoo.

> **TL;DR.** Wyniki Yahoo z sieci = Bing. Yahoo dokłada jednak własne crawlery (Slurp / Yahoo!), własne integracje produktowe (Yahoo News, Yahoo Answers, Yahoo Finance) i historycznie miało własne sygnały rankingowe. Najpierw optymalizuj pod Bing; Yahoo News i integracje produktowe Yahoo dostrajaj osobno.

## Dlaczego Yahoo?

- **~1,5% globalnego rynku wyszukiwania** (StatCounter, II kw. 2026).
- **~2,5% rynku wyszukiwania na komputerach stacjonarnych w USA** (w USA więcej).
- **Marka ważna historycznie** — starsi użytkownicy, branże takie jak finanse i wiadomości.
- **Yahoo News / Finance / Sports / Mail** — duża widownia.
- **Yahoo Answers** — historyczny serwis Q&A, nadal indeksowany dla zapytań z intencją „yahoo answers”.

Wyniki Yahoo z sieci pochodzą z zaplecza Bing, ale ekosystem produktów Yahoo (News, Finance, Mail) jest własny. Yahoo News możesz optymalizować jako osobny vertical.

## Yahoo + Bing — historia zaplecza

W **2009 roku** Yahoo i Microsoft podpisały 10-letnią umowę: wyszukiwanie internetowe Yahoo korzysta z indeksu Bing, a Microsoft zyskuje dłuższą wyłączność na reklamę w wyszukiwarce Yahoo. Umowa została **przedłużona w 2015 roku** o kolejne 10 lat; Yahoo nadal korzysta z indeksu Bing w ogólnym wyszukiwaniu internetowym.

Co Yahoo prowadzi niezależnie:

- **Yahoo News** — własna redakcja + własny ranking.
- **Yahoo Finance** — własne dane + własny ranking.
- **Yahoo Sports** — własne treści + własny ranking.
- **Yahoo Mail** — własny produkt.
- **Yahoo Answers** — historyczna platforma Q&A; mniej aktywna od lat 2020.
- **Crawler Yahoo** (Yahoo! Slurp / `Y!J-ASR` / crawler Yahoo! Pipes) — Yahoo crawluje część adresów URL niezależnie od Bingbota.

## Jak optymalizować pod wyszukiwanie internetowe Yahoo

Jeśli masz już za sobą optymalizację pod Bing (zob. `bing-indexnow.en.md`), do wyszukiwania internetowego Yahoo brakuje ci tylko 10%.

### Wspólne 90%

Wyszukiwanie internetowe Yahoo korzysta z indeksu Bing. Czynniki rankingowe się pokrywają. Linki zwrotne, jakość treści, sygnały zbliżone do E-E-A-T, HTTPS, przyjazność dla urządzeń mobilnych, dane strukturalne, szybkość strony — wszystko to wspólne z Bingiem.

Zoptymalizuj te elementy, a będziesz rankować w obu.

### Specyfika Yahoo — 10%

Co się różni:

- **Wiek domeny** — dawny algorytm Yahoo przykładał do wieku domeny większą wagę niż Bing czy Google. Starsze domeny nadal mają niewielką przewagę.
- **Domeny `.com` / `.net`** — Yahoo historycznie faworyzowało niektóre domeny najwyższego poziomu. To nadal drobny czynnik.
- **Dokładne dopasowanie title + URL** — Bing już uwzględnia dokładne dopasowanie; Yahoo przykłada do niego większą wagę.
- **Integracje produktowe Yahoo** — cytowanie w Yahoo News lub Yahoo Finance zwiększa widoczność w wyszukiwaniu internetowym Yahoo.
- **Crawler Yahoo Slurp** — część crawlowania Yahoo odbywa się przez własnego agenta `Y!J-ASR`. Nie blokuj go w `robots.txt`.

### SEO dla Yahoo News

Yahoo News to osobny produkt z własnym potokiem redakcyjnym i rankingowym.

Aby się tam znaleźć:

- **Zgłoś się do Yahoo News** przez Yahoo News Publisher ([Yahoo News Publisher](https://partner.yahoo.com/)).
- **Oryginalne wiadomości / komunikaty prasowe** — Yahoo News woli oryginalne źródła, nie agregatory.
- **Podpis autora** — Yahoo News przykłada dużą wagę do podpisów autorów.
- **Aktualność** — liczy się świeżość wiadomości; starsze wpisy tracą na wartości.
- **Autorytet marki** — uznane źródła wiadomości dostają większą widoczność.

### SEO dla Yahoo Finance

Yahoo Finance działa podobnie:

- **Pokrycie symboli giełdowych (tickerów)** — jeśli twoja treść dotyczy spółki publicznej, Yahoo Finance może do ciebie linkować.
- **Oryginalne analizy finansowe** — Yahoo Finance cytuje analityków.
- **Komunikaty prasowe** — Yahoo Finance to jedna z największych sieci dystrybucji PR.

### SEO dla Yahoo Answers (historyczne)

Yahoo Answers było platformą Q&A o wysokim autorytecie domeny. Zostało zamknięte w 2021 roku (zachowano archiwum tylko do odczytu). Adresy URL nadal rankują dla niektórych dawnych zapytań, a zapytania z intencją „yahoo answers” mogą być wartościowe w niszowych tematach.

Pod kątem SEO Yahoo Answers nie ma następcy.

## Crawlery Yahoo

Yahoo używa jako crawlera **Yahoo! Slurp** (znanego też jako `Y!J-ASR` / `Mozilla/5.0 (compatible; Yahoo! Slurp;`). Część crawlowania Yahoo jest niezależna od Bingbota, a część wspólna.

### User agent Yahoo! Slurp

```
Mozilla/5.0 (compatible; Yahoo! Slurp; http://help.yahoo.com/help/us/ysearch/slurp)
```

Zezwól w `robots.txt`:

```txt
User-agent: Yahoo! Slurp
Allow: /
```

Nie blokuj Yahoo Slurp, bo niezależny crawler Yahoo może pominąć twoje strony (choć crawler Bing może je nadal znaleźć).

## IndexNow a Yahoo

IndexNow jest obsługiwany przez Bing. Wyszukiwanie internetowe Yahoo działa na indeksie Bing, więc **zgłoszenia IndexNow są automatycznie przejmowane przez Yahoo** — osobne zgłaszanie nie jest potrzebne.

W przypadku Yahoo News / Finance / Sports (własnych produktów Yahoo) IndexNow nie pomaga bezpośrednio. Zgłaszaj treści przez odpowiedni panel Yahoo Publisher.

## Yahoo Webmaster Tools — historia

Yahoo miało narzędzie dla webmasterów **Yahoo Site Explorer**, zamknięte w 2011 roku, gdy weszła w życie umowa z Microsoft Bing. Obecnie nie ma narzędzia dla webmasterów przeznaczonego wyłącznie dla Yahoo.

Dla wyszukiwania internetowego Yahoo (opartego na Bingu) używaj **Bing Webmaster Tools** (zob. `bing-indexnow.en.md`). Do Yahoo News zgłaszaj się przez Yahoo News Publisher.

## Krótka lista kontrolna dla Yahoo

- [ ] Optymalizuj pod Bing (BWT + IndexNow + czynniki rankingowe Bing). Wyszukiwanie internetowe Yahoo pójdzie za tym.
- [ ] Zezwól na Yahoo! Slurp w `robots.txt`.
- [ ] Aby być widocznym w Yahoo News, zgłoś się do Yahoo News Publisher.
- [ ] Aby być widocznym w Yahoo Finance, dystrybuuj komunikaty prasowe zatwierdzonymi kanałami PR Yahoo Finance.
- [ ] Śledź ruch z Yahoo w narzędziach analitycznych — ruch z wyszukiwarki Yahoo jest niewielki, ale wartościowy.

## Yahoo vs Bing vs Google — w skrócie

| Wymiar | Yahoo | Bing | Google |
| --- | --- | --- | --- |
| Indeks | Bing (od 2009) | Bing | Google |
| Crawler | Yahoo! Slurp + Bingbot | Bingbot | Googlebot |
| Narzędzie dla webmasterów | brak (użyj BWT) | Bing Webmaster Tools | Google Search Console |
| Obsługa IndexNow | ✅ (przez Bing) | ✅ | ❌ |
| Wiadomości | Yahoo News (własne) | Microsoft News | Google News |
| Finanse | Yahoo Finance (własne) | MSN Money | Google Finance (wycofane) |
| Waga wieku domeny | Wyższa | Średnia | Średnia |
| Udział w rynku (II kw. 2026) | ~1,5% globalnie | ~3,5% | ~91% |

## Co dalej

Yahoo Search działa na indeksie Bing, dlatego zobacz też: [Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow), [DuckDuckGo](https://x-cmd.com/seo/duckduckgo), [Yandex](https://x-cmd.com/seo/yandex), [Baidu](https://x-cmd.com/seo/baidu), [Shenma](https://x-cmd.com/seo/shenma) i [Sogou](https://x-cmd.com/seo/sogou).

## Źródła i oficjalne zasoby

- **[Yahoo Search](https://search.yahoo.com/)**
- **[Yahoo Help — Slurp](https://help.yahoo.com/kb/SLN22600.html)**
- **[Yahoo News Publisher](https://partner.yahoo.com/)**
- **[Bing Webmaster Tools (dla wyszukiwania internetowego Yahoo)](https://www.bing.com/webmasters)**
- **[Partnerstwo Bing + Yahoo (Wikipedia)](https://en.wikipedia.org/wiki/Yahoo!_Search#Microsoft_partnership)**
