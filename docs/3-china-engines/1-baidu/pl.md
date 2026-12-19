---
x-title: SEO w Baidu — wyszukiwanie po chińsku, rejestracja ICP i Baidu Search Resource Platform
x-desc: >-
  Baidu to dominująca chińskojęzyczna wyszukiwarka, która w 2026 roku
  obsługuje ok. 75% chińskojęzycznego rynku wyszukiwania. Witryny w Chinach
  kontynentalnych wymagają rejestracji ICP. Baidu Search Resource Platform
  (ziyuan.baidu.com) służy do zgłaszania map witryny i ręcznego zgłaszania
  adresów URL.
x-sidebar: SEO w Baidu
x-keywords: baidu seo, baidu search resource platform, rejestracja icp, baidu spider, baidu zhanzhang
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'SEO w Baidu'
      inLanguage: 'pl'
      about: 'Optymalizacja pod wyszukiwarkę Baidu'
---

# SEO w Baidu — wyszukiwanie po chińsku, rejestracja ICP i Baidu Search Resource Platform

**Baidu** to dominująca chińskojęzyczna wyszukiwarka, która w 2026 roku obsługuje około **75% chińskojęzycznego rynku wyszukiwania**. Dla treści po chińsku kierowanych do Chin kontynentalnych Baidu jest wyszukiwarką domyślną — Google jest tam w większości zablokowany.

Baidu ma własne czynniki rankingowe, własne roboty (Baiduspider / Baiduspider-image), własne narzędzie dla webmasterów (Baidu Search Resource Platform, 百度搜索资源平台) oraz własny ekosystem produktów (Baidu Tieba, Baike, Zhidao, Maps).

Ten artykuł omawia SEO specyficzne dla Baidu: jak optymalizować witrynę pod Baidu, jakie są wymogi rejestracji ICP i czym Baidu różni się od Google.

> **TL;DR.** SEO w Baidu = rejestracja ICP + treści po chińsku + Baidu Search Resource Platform + powiązania z własnymi produktami Baidu. Indeksowanie wolniejsze niż w Google; faworyzuje starsze domeny; duże znaczenie mają title / meta / gęstość słów kluczowych; obsługuje Schema.org JSON-LD.

## Dlaczego Baidu?

- **~75% chińskojęzycznego rynku wyszukiwania** (StatCounter, II kw. 2026).
- **~50%+ ruchu z wyszukiwarek w Chinach kontynentalnych** wg liczby zapytań.
- **Domyślna wyszukiwarka w chińskojęzycznych przeglądarkach.**
- **Duże inwestycje w funkcje AI** — Baidu Ernie, AI Overviews po chińsku.

Jeśli Twoi odbiorcy są w Chinach kontynentalnych lub mówią po chińsku, Baidu jest głównym celem. Odbiorcy z Hongkongu, Tajwanu i chińskiej diaspory też korzystają z Baidu, ale tam silniejszą drugą opcją jest Google.

## Baidu a Google — co jest inaczej

Algorytm Baidu jest w podstawach podobny do algorytmu Google (jakość treści, linki zwrotne, kondycja techniczna), ale ma inne akcenty.

### Czym Baidu różni się od Google

- **Rejestracja ICP jest wymagana** dla witryn w Chinach kontynentalnych (w przeciwnym razie wyniki wyszukiwania mogą zostać ograniczone lub usunięte).
- **Title i meta keywords liczą się bardziej.** Baidu tradycyjnie bierze pod uwagę znacznik `<meta name="keywords">` (który Google ignoruje).
- **Gęstość słów kluczowych** — Baidu przykłada większą wagę do powtarzania słów kluczowych w treści niż Google.
- **Wiek domeny** — Baidu bardziej niż Google faworyzuje starsze domeny.
- **Linki z Tieba / Baike / Zhidao** — Baidu wyżej pozycjonuje w wynikach własne produkty.
- **HTTPS** — wymagany od 2015 roku.
- **Wolne indeksowanie** — 1–4 tygodnie dla nowych witryn wobec 1–7 dni w Google.
- **Przystosowanie do urządzeń mobilnych** — ma własne reguły dla mobile.

### W czym Baidu zgadza się z Google

- **Jakość treści + sygnały zbliżone do E-E-A-T** (Baidu ma własną wersję, czasem nazywaną „搜索结果质量").
- **Linki zwrotne** — jakość i ilość.
- **Dane strukturalne** — Baidu obsługuje Schema.org JSON-LD.
- **Mobile** — wymagane jest dostosowanie do urządzeń mobilnych.
- **Szybkość strony** — w tym własny framework MIP Baidu (w 2026 roku w większości wycofany i zastąpiony standardowymi Accelerated Mobile Pages).
- **Mapa witryny** — akceptowane są mapy witryny XML.

## Rejestracja ICP (备案)

Dla serwerów w Chinach kontynentalnych Chiny wymagają **rejestracji ICP** (备案, „bei'an") w Ministerstwie Przemysłu i Technologii Informacyjnych (MIIT).

Bez rejestracji ICP:

- Witryny serwowane z serwerów w Chinach kontynentalnych mogą być blokowane przez chińskich dostawców internetu.
- Baidu może pomijać niezarejestrowane witryny w wynikach wyszukiwania.
- Apple wymaga rejestracji ICP od niechińskich wydawców, aby mogli udostępniać aplikacje w Chinach.

Jak przeprowadzić rejestrację:

1. Umieść witrynę na serwerze w Chinach kontynentalnych (Aliyun, Tencent Cloud itp.).
2. Zarejestruj się u dostawcy hostingu.
3. Złóż wniosek przez portal dostawcy hostingu — to on zgłasza go do MIIT w Twoim imieniu.
4. Poczekaj 7–20 dni na zatwierdzenie.
5. Dodaj numer ICP w stopce witryny (wymagane).

Dwa rodzaje:

- **ICP备案** (bei'an) — wymagana dla wszystkich witryn serwowanych z Chin.
- **公安备案** (gongan bei'an) — wymagana dla witryn z treściami tworzonymi przez użytkowników (fora, komentarze).

Dla serwerów za granicą (Hongkong, Singapur, USA) rejestracja ICP **nie jest** wymagana. Baidu nadal zaindeksuje witrynę, ale możesz mieć mniejszą przewagę konkurencyjną niż witryny hostowane w Chinach.

## Baidu Search Resource Platform

**[百度搜索资源平台](https://ziyuan.baidu.com/)** to bezpłatne narzędzie Baidu dla webmasterów. Odpowiednik Google Search Console + Bing Webmaster Tools.

### Konfiguracja

1. Wejdź na [百度搜索资源平台](https://ziyuan.baidu.com/).
2. Zaloguj się kontem Baidu (百度账号).
3. Zweryfikuj witrynę jedną z metod:
   - **Plik HTML** — `baidu_verify_*.html` w katalogu głównym.
   - **Znacznik meta** — `<meta name="baidu-site-verification" content="...">`.
   - **DNS CNAME** — rekord weryfikacyjny specyficzny dla Baidu.
4. Po weryfikacji dane zaczynają być zbierane w ciągu 24–72 godzin.

### Codzienny / cotygodniowy przebieg pracy

1. **数据监控** → zapytania wyszukiwania, zaindeksowane strony, błędy indeksowania.
2. **链接提交** → zgłoszenie mapy witryny, ręczne zgłaszanie URL, zgłaszanie przez API.
3. **抓取诊断** → stan robota, sprawdzenie robots.txt.
4. **搜索展现** → wygląd w SERP, wyniki rozszerzone.
5. **移动适配** → test przystosowania do urządzeń mobilnych.
6. **百度站长工具** → analiza linków zwrotnych, analiza słów kluczowych.

## Zgłaszanie adresów URL do Baidu

Baidu oferuje cztery sposoby zgłaszania adresów URL:

### 1. Zgłoszenie mapy witryny

Ten sam format mapy witryny XML co w Google / Bing. Zgłoś ją przez narzędzie map witryn w Baidu Search Resource Platform.

### 2. Zgłoszenie ręczne

W Search Resource Platform wklej pojedynczy adres URL albo do 20 adresów. Używaj tego oszczędnie — dla ważnych nowych treści.

### 3. Zgłoszenie przez API

```sh
curl -X POST "https://ziyuan.baidu.com/linksubmit/jsonandsubmit" \
  -d 'site=example.com&token=YOUR_TOKEN&type=original' \
  -F "urls[]=https://example.com/new-page-1" \
  -F "urls[]=https://example.com/new-page-2"
```

Limity: 1000 adresów URL na jedno zgłoszenie; 10 zgłoszeń dziennie na witrynę.

### 4. Automatyczne wysyłanie (fragment JS)

Baidu udostępnia fragment kodu JavaScript, który osadzasz na stronie i który wysyła adresy URL do Baidu, gdy użytkownicy je odwiedzają.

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

To najprostszy mechanizm „automatycznego wysyłania" dla Baidu — każde wyświetlenie strony wrzuca jej adres URL do kolejki Baidu.

## Czynniki rankingowe specyficzne dla Baidu

### Treść

- **Title** — najważniejszy sygnał on-page. Umieść w nim główne słowo kluczowe.
- **Meta description** — Baidu bierze go pod uwagę (Google nie używa go do rankingu).
- **Meta keywords** — Baidu je czyta (Google je ignoruje).
- **H1 / H2 / H3** — liczy się struktura.
- **Gęstość słów kluczowych** — 2–3% to historycznie optymalny zakres (Google to ignoruje).
- **Treści oryginalne** — Baidu karze treści skopiowane (scraping) i zagregowane.
- **Obecność w Baidu Tieba / Baike / Zhidao** — posiadanie odpowiednich stron w produktach Baidu może pośrednio wzmocnić Twoją witrynę.

### Technika

- **Rejestracja ICP** — dla Chin kontynentalnych.
- **HTTPS** — wymagany.
- **Przystosowanie do mobile** — wymagane.
- **Szybkość strony** — framework MIP (mobile instant page) Baidu jest w 2026 roku w większości wycofany.
- **Dane strukturalne** — Baidu obsługuje Schema.org JSON-LD; obsługuje też własne schematy (Baidu Tongyong, 百度通用).
- **Mapa witryny** — zgłoś ją przez Search Resource Platform.

### Off-page

- **Linki zwrotne** — jakość i ilość. Baidu waży linki z domen chińskich (`.cn`, `.com.cn`, `.com`) wyżej niż z zagranicznych.
- **Anchor text** — Baidu waży anchor text z dokładnym dopasowaniem bardziej niż Google.
- **Wiek domeny** — starsze chińskie domeny pozycjonują się lepiej.

## Funkcje AI w Baidu

W 2026 roku Baidu oferuje:

- **AI 摘要** — odpowiednik AI Overview dla zapytań po chińsku.
- **Baidu Ernie** — model LLM, na którym opiera się Baidu.
- **AI Search** — interfejs zapytań oparty na czacie.

Schemat ten sam co w Google / DuckDuckGo: cytuj wartościowe źródła; wygrywają obszerne treści po chińsku oparte na własnym doświadczeniu.

## Częste błędy w SEO pod Baidu

- **Brak rejestracji ICP** — witryny hostowane poza Chinami jej nie potrzebują, ale witryny hostowane w Chinach kontynentalnych bez ICP są w gorszej sytuacji.
- **Treści tylko po angielsku kierowane do Chin** — Baidu wyżej ocenia treści po chińsku. Przetłumacz je na chiński uproszczony i używaj słów kluczowych w chińskim uproszczonym.
- **Upychanie słów kluczowych w title** — `<title>SEO|SEM|PPC|...
  </title>` jest karane.
- **Ukryty tekst** — ten sam kolor tła i tekstu jest karany.
- **Kupowanie linków** — Baidu może pomijać takie witryny.
- **Niezgłoszona mapa witryny** — bez mapy witryny robot Baidu może pominąć strony.
- **Brak obecności w Tieba / Baike / Zhidao** — obecność w produktach Baidu pomaga pośrednio.

## Szybka lista kontrolna Baidu

Godzinna lista kontrolna dla witryn na rynek chiński:

- [ ] Uzyskana rejestracja ICP (serwery w Chinach kontynentalnych).
- [ ] Numer ICP wyświetlany w stopce.
- [ ] Utworzone konto w Baidu Search Resource Platform.
- [ ] Witryna zweryfikowana przez HTML / meta / DNS.
- [ ] Zgłoszona mapa witryny XML.
- [ ] Zainstalowany fragment JS do automatycznego wysyłania.
- [ ] Wszystkie title + meta description po chińsku uproszczonym.
- [ ] Wymuszony HTTPS.
- [ ] Test przystosowania do urządzeń mobilnych zaliczony.
- [ ] Wdrożone dane strukturalne (JSON-LD lub specyficzne dla Baidu).
- [ ] 3+ linki zwrotne z chińskich domen `.cn` / `.com.cn`.

## Baidu a Google — w skrócie

| Wymiar | Baidu | Google |
| --- | --- | --- |
| Język | Głównie chiński (uproszczony) | Globalny |
| Rejestracja ICP | Wymagana (Chiny kontynentalne) | Brak |
| Meta keywords | Uwzględniane | Ignorowane |
| Gęstość słów kluczowych | Uwzględniana | Ignorowana |
| Wiek domeny | Uwzględniany | Lekko uwzględniany |
| Tieba / Baike | Własne produkty wysoko w wynikach | N/D |
| Mapa witryny | ✅ | ✅ |
| Dane strukturalne | Schema.org + specyficzne dla Baidu | Schema.org |
| Szybkość indeksowania | 1–4 tygodnie (wolno) | 1–7 dni |
| Funkcje AI | AI 摘要 + Ernie | AI Overviews + Gemini |
| Udział w rynku (II kw. 2026) | ~75% rynku chińskojęzycznego | ~91% globalnie |

## Co dalej

Chińskojęzyczni kuzyni Baidu to [Shenma](https://x-cmd.com/seo/shenma) i [Sogou](https://x-cmd.com/seo/sogou).

## Źródła i oficjalne zasoby

- **[Baidu Search Resource Platform](https://ziyuan.baidu.com/)**
- **[Baidu Tieba](https://tieba.baidu.com/)**
- **[Baidu Baike](https://baike.baidu.com/)**
- **[Baidu Zhidao](https://zhidao.baidu.com/)**
- **[Baidu Maps](https://map.baidu.com/)**
- **[Informacje o rejestracji ICP (Aliyun)](https://help.aliyun.com/knowledge_detail/31745.html)**
- **[Baidu Search Help (zh)](https://help.baidu.com/question?prod_en=zhidao)**
