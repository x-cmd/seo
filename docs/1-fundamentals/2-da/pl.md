---
x-title: Co to jest DA? Prosty przewodnik po Domain Authority od Moz (i DR od Ahrefs)
x-desc: >-
  DA (Domain Authority) to zewnętrzny wskaźnik zaufania do witryn od Moz,
  w skali od 0 do 100. Podobny wskaźnik Ahrefs nazywa się DR (Domain Rating).
  Ta strona wyjaśnia oba prostym językiem, odpowiada na najczęstsze pytanie
  początkujących („czy DA pochodzi od Google?") i pokazuje, jak sprawdzić
  wartość bez zakładania konta.
x-sidebar: Co to jest DA?
x-keywords: da, domain authority, moz da, dr, domain rating, ahrefs dr, autorytet linków, zewnętrzne wskaźniki seo, przewodnik dla początkujących
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Co to jest DA — Domain Authority od Moz i DR od Ahrefs w prostych słowach'
      inLanguage: 'pl'
      about: 'Domain Authority i Domain Rating wyjaśnione prosto'
---

# Co to jest DA? Prosty przewodnik po Domain Authority od Moz (i DR od Ahrefs)

Zacznijmy od pytania, które prawdopodobnie wpisałeś w wyszukiwarkę, żeby tu trafić:

**„Czy DA pochodzi od Google?"**

Odpowiedź brzmi: nie. DA **nie** jest wskaźnikiem Google. Nie jest też wskaźnikiem Binga, Baidu ani żadnej innej wyszukiwarki. DA tworzy firma [Moz](https://moz.com/) i istnieje on od połowy pierwszej dekady XXI wieku. Ahrefs, zupełnie inna firma, ma podobny wskaźnik o nazwie DR.

Jeśli chcesz wiedzieć, co Google myśli o autorytecie Twojej witryny, to osobna sprawa — a Google w ogóle nie publikuje żadnego wskaźnika autorytetu. (Kiedyś Google udostępniał [PageRank](https://en.wikipedia.org/wiki/PageRank), czyli praprzodka wszystkich tych wskaźników, ale publiczny pasek PageRank wycofał w 2016 roku.) Najbliższe temu narzędzie od Google to **[Google Search Console](https://search.google.com/search-console)**: pokazuje, jak Google indeksuje Twoją witrynę, jakie zapytania przynoszą ruch i czy nałożono na nią jakieś działania ręczne — ale nie poda Ci liczby „DA".

Gdy więc ktoś mówi „mój DA to 35", ma na myśli liczbę od Moz dla swojej witryny, a nie od Google. Zapamiętaj to rozróżnienie, a reszta artykułu ułoży się sama.

## Wersja na trzy sekundy

Jeśli przeczytasz tylko jeden akapit, niech to będzie ten.

**DA (Domain Authority) i DR (Domain Rating) to zewnętrzne wskaźniki zaufania tworzone przez firmy produkujące narzędzia SEO.** Mają skalę od 0 do 100, a wyższy wynik jest lepszy. Przydają się do porównywania jednej witryny z drugą w obrębie tego samego narzędzia, ale nie są bezpośrednimi czynnikami rankingowymi — Google nie używa DA ani DR, decydując, gdzie wyświetlić Twoją stronę. To przybliżone wskaźniki zastępcze, zbudowane na podstawie profilu linków przychodzących każdej witryny.

To wszystko. Reszta strony omawia każdy element prostymi słowami.

## Czym właściwie jest DA

DA to skrót od **Domain Authority**. To liczba od 0 do 100, którą [Moz](https://moz.com/) przypisuje każdej znanej sobie witrynie. Pomysł powstał około 2005 roku, gdy firma nazywała się jeszcze „SEOmoz". To pierwotny wskaźnik autorytetu linków — większość pozostałych wskaźników w tej dziedzinie jest jego potomkami.

Przy obliczaniu DA Moz bierze pod uwagę przede wszystkim dwie rzeczy:

- **Ile różnych witryn linkuje do Twojej.** Link z `cnn.com` i link z `mycousinsblog.com` liczą się oba, ale jako **dwie różne domeny linkujące**, a nie dwa linki. Dlatego 100 linków z jednej witryny jest warte mniej niż 100 linków ze 100 różnych witryn.
- **Jak autorytatywne są witryny, które do Ciebie linkują.** Jeśli witryny linkujące do Ciebie mają wysokie DA, podnosi to Twoje DA bardziej niż linki z witryn o niskim DA. Jeden link z BBC jest wart tyle, co tysiąc linków z przypadkowych blogów.

Moz uwzględnia też kilka drobniejszych sygnałów — jak naturalnie wygląda układ linków i czy witryna ma cechy spamu — ale zdecydowana większość DA to po prostu „ile witryn do Ciebie linkuje i jak dobre są".

Większość prawdziwych witryn mieści się gdzieś między DA 10 a DA 70. Nowe witryny zaczynają blisko 0. Uznane marki mają zwykle od 70 do 90. DA 100 zarezerwowano dla witryn takich jak google.com czy facebook.com — takich, do których linkuje praktycznie każda inna witryna w sieci.

## Czym jest DR i jak wypada w porównaniu z DA

DR to skrót od **Domain Rating**. [Ahrefs](https://ahrefs.com/) wprowadził go kilka lat po DA. Idea jest ogólnie ta sama — wynik od 0 do 100, który mówi, „jak mocny jest profil linków przychodzących tej witryny" — ale przepis jest inny.

Największa praktyczna różnica jest taka, że **DR liczy wyłącznie linki dofollow**. Link „dofollow" to rodzaj domyślny — gdy jedna witryna linkuje do drugiej i nie dodaje żadnego specjalnego znacznika, wyszukiwarki traktują go jako głos poparcia. Przeciwieństwem jest link **nofollow**, który mówi wyszukiwarkom: „nie licz tego jako głosu". DR całkowicie ignoruje linki nofollow. DA przyznaje im częściowe punkty.

DR jest też węższy w tym, na co patrzy — tylko na liczbę domen odsyłających z linkami dofollow i ich DR. Nie bierze pod uwagę ruchu ani anchor textu (klikalnych słów w linku) i nie dodaje żadnych dodatkowych sygnałów. Dzięki temu DR jest „czystszą" miarą grafu linków niż DA.

W praktyce oba wskaźniki dla danej witryny zwykle lądują w podobnym przedziale, ale nie zgadzają się co do punktu. Witryna istniejąca od dawna i otrzymująca linki z uznanych miejsc prawdopodobnie uzyska wysokie wyniki w obu. Witryna z nietypowym profilem linków — na przykład głównie podpisy na forach albo głównie wzmianki prasowe z nofollow — może mieć w obu narzędziach bardzo różne wyniki.

## Jak działa skala od 0 do 100

Zarówno DA, jak i DR używają skali **logarytmicznej**. „Logarytmiczna" brzmi jak żargon, ale praktyczne znaczenie jest proste: **każdy kolejny stopień jest trudniejszy od poprzedniego**.

Jeśli słyszałeś o skali Richtera dla trzęsień ziemi, to już spotkałeś skalę logarytmiczną. Trzęsienie o magnitudzie 5 nie jest 5 razy większe niż trzęsienie o magnitudzie 1 — jest większe około 100 000 razy. Każdy stopień jest większy niż poprzedni. Skala Richtera jest logarytmiczna.

DA i DR działają tak samo:

- Przejście z DA 10 na DA 20 — da się osiągnąć w kilka miesięcy zwykłym budowaniem linków.
- Przejście z DA 30 na DA 40 — wyraźnie trudniejsze.
- Przejście z DA 50 na DA 60 — jeszcze trudniejsze.
- Przejście z DA 70 na DA 80 — bardzo trudne.
- Przejście z DA 80 na DA 90 — poziom elitarny, osiągają go tylko witryny z trwałym, masowym zasięgiem.

Gdy więc ktoś mówi „podniosłem DR z 12 do 35 w pół roku", to znaczący wzrost — duży skok w dolnym i środkowym zakresie. Gdy mówi „podniosłem DR z 78 do 82 w pół roku", to w rzeczywistości dużo większe osiągnięcie, mimo że liczba zmieniła się tylko o 4. Góra skali przesuwa się większymi krokami niż dół.

## Dlaczego te dwie liczby się nie zgadzają

Jeśli sprawdzisz tę samą witrynę w Moz i w Ahrefs, najpewniej dostaniesz dwie różne liczby. Są dwa powody.

**Widzą różne fragmenty sieci.** Moz ma własnego robota — baza nazywa się Mozscape, a sam robot to Rogerbot. Ahrefs też ma własnego robota, AhrefsBot. Dwa różne roboty, dwa różne obrazy sieci. Witryna, którą zobaczył jeden robot, a drugi nie, pojawi się tylko w jednym narzędziu. Link znaleziony przez jednego robota, a przez drugiego nie, policzy się tylko w jednym narzędziu.

**Używają różnych wzorów.** DA uwzględnia pewne dodatkowe sygnały poza samymi linkami — na przykład autorytet całej witryny czy jakość układu linków. DR trzyma się bliżej zwykłego liczenia linków. Nawet gdyby oba narzędzia widziały dokładnie ten sam zestaw linków, wyniki nie byłyby równe, bo matematyka jest inna.

Praktyczny wniosek jest prosty: **DA i DR przydają się do porównywania witryn w obrębie jednego narzędzia, a nie między narzędziami.** „Mój DR jest wyższy niż konkurenta" to użyteczne porównanie. „Mam DA 35, a oni 50, więc jestem niżej w wynikach" to wniosek nieuprawniony.

## Jak sprawdzić DA lub DR dowolnej witryny

To część praktyczna. Warto znać cztery narzędzia, ułożone według łatwości użycia.

### Ahrefs Website Authority Checker — bez logowania, tylko weryfikacja człowieka

Najszybszy sposób na poznanie DR bez logowania to **[Ahrefs Website Authority Checker](https://ahrefs.com/zh/website-authority-checker/)**. Podaje tylko DR (DR tworzy Ahrefs, nie DA), ale to najszybsze sprawdzenie i nic nie kosztuje.

Oto, co robisz:

1. Otwórz [ahrefs.com/zh/website-authority-checker](https://ahrefs.com/zh/website-authority-checker/) w przeglądarce.
2. Strona prosi o „weryfikację człowieka" — zwykłe pole „nie jestem robotem". Kliknij je.
3. Wpisz domenę, na przykład `example.com`, w pole tekstowe.
4. Naciśnij Enter.
5. Zobaczysz wartość DR dla domeny oraz kilka powiązanych metryk — ile witryn do niej linkuje, jak zmieniała się liczba linków w czasie, z jakich krajów pochodzi najwięcej linków i tak dalej.

Bez konta. Bez karty kredytowej. Bez adresu e-mail. Fragment `/zh/` w adresie URL daje interfejs po chińsku, który może być wygodniejszy dla użytkowników mówiących po chińsku. Jeśli wolisz angielski, usuń `/zh/` i wejdź na stronę pod gołym adresem głównym.

To polecany pierwszy przystanek dla niemal każdego — zajmuje około minuty i daje użyteczną liczbę.

### Moz Domain Analysis — wymaga logowania, podaje DA

Moz, twórca DA, nie ma darmowego, anonimowego sprawdzania. Żeby zobaczyć DA, potrzebujesz konta Moz.

Strona, z której skorzystasz, to **[Moz Domain Analysis](https://moz.com/domain-analysis)**. Darmowe konta Moz mają niewielką liczbę sprawdzeń miesięcznie (według naszej wiedzy około 10 miesięcznie). Płatne konta Moz Pro mają nielimitowane sprawdzenia oraz pełny dostęp do bazy linków zwrotnych Moz.

Jeśli masz już konto Moz — darmowe lub płatne — zaloguj się i sprawdź. Jeśli go nie masz, a chcesz tylko poznać liczbę, powyższy checker Ahrefs poda Ci DR za darmo. DA i DR są na tyle podobne, że do większości celów wystarczy samo DR.

### Semrush Authority Score — wymaga logowania, trzeci gracz

Jeśli już płacisz za Semrush, ich konkurencyjny wskaźnik to **[Semrush Authority Score](https://www.semrush.com/analytics/overview/)**, również w skali 0–100, łączący linki zwrotne z kilkoma dodatkowymi sygnałami. Semrush też nie udostępnia anonimowego sprawdzania — potrzebny jest darmowy okres próbny lub płatne konto. Jeśli i tak płacisz za Semrush, warto użyć Authority Score jako drugiej opinii obok Moz i Ahrefs.

### Majestic Trust Flow i Citation Flow — częściowo darmowy poziom

[Majestic](https://majestic.com/) jest starszy niż Moz i Ahrefs. Jego dwa wskaźniki to **Trust Flow** (jakość linków) i **Citation Flow** (liczba linków), oba w skali 0–100. Powstały na lata przed DA i DR. Majestic ma [darmowy publiczny Site Explorer](https://majestic.com/reports/site-explorer), ale głębokość danych jest ograniczona — pełne sprawdzenia wymagają logowania.

## Co wynik naprawdę oznacza (a czego nie)

Ten fragment pomija większość poradników, a jest najważniejszy.

DA i DR nadają się do **porównań względnych**, a nie jako ocena bezwzględna. Kilka przykładów trafnych i chybionych interpretacji.

### Trafne interpretacje

- „Mój DR wzrósł z 12 do 35 w pół roku." Oznacza to, że Twój profil linków przychodzących wyraźnie urósł. Dobry sygnał.
- „Konkurent ma DR 65, ja mam DR 30." Dzieli Cię od niego znacząca luka w linkach, którą trzeba zasypać, zanim zaczniesz rywalizować na poziomie grafu linków. Zaplanuj to odpowiednio.
- „Mój DR to 70." Rozsądny filtr dla giełd linków — większość sprzedawców linków „DR 50+" oferuje witryny z tego pułapu.

### Chybione interpretacje

- „Mam DA 35, więc moje strony będą wysoko w wynikach." Nie. DA nie mówi, czy Twoja strona odpowiada na zapytanie, jak szybko się ładuje, czy jest przyjazna dla urządzeń mobilnych ani czy Google uważa ją za wiarygodną. DA to tylko jeden z wielu czynników.
- „Powinienem kupić tanie linki, żeby podbić DR." Kupowanie linków niskiej jakości w celu manipulowania DR zwykle przynosi skutek odwrotny. Google karze oczywiste kupowanie linków. A nawet gdy to działa, nie przesuwa wskaźnika tak bardzo, jak byś liczył — DR waży linki z wysokim DR znacznie mocniej niż te z niskim.
- „DA 30 i DR 50 to to samo, co DA 50 i DR 30." Nie. Każde narzędzie mierzy nieco coś innego, a różnica mówi coś o grafie linków, a nie o pozycjach w wynikach.

## Częste nieporozumienia

Kilka rzeczy, na których ludzie się potykają. Żadna z nich nie przekreśla tych wskaźników — po prostu warto je znać.

**Wynik może się zmienić bez Twojego udziału.** Zarówno Moz, jak i Ahrefs aktualizują swoje indeksy linków w trybie ciągłym. Witryna może w tydzień zmienić DR o plus minus 2–5 punktów, choć nikt nie zdobył ani nie stracił ani jednego linku. Nie panikuj z powodu drobnych wahań.

**Wyniki z pamięci podręcznej kłamią.** Niektóre witryny osadzają na stronie głównej plakietkę „DR / DA", której nie aktualizowano od miesięcy. Zawsze sprawdzaj znacznik czasu przy metryce źródłowej albo po prostu sprawdź wartość od nowa.

**Spam Score to osobna metryka Moz.** Moz podaje obok DA także [Spam Score](https://moz.com/learn/seo/spam-score) — osobny wynik od 0 do 100, który szacuje, czy domena wygląda na spamerską. Wysokie DA przy wysokim Spam Score to sygnał ostrzegawczy — zwykle oznacza, że DA zostało zawyżone linkami niskiej jakości. Używaj go przy ocenie domeny, a nie jako dodatku na koniec.

**Różnica między nofollow a dofollow ma znaczenie.** DR całkowicie ignoruje linki nofollow. DA przyznaje im częściowe punkty. Jeśli Twój profil linków składa się głównie z nofollow (na przykład z mnóstwa linków z profili na forach), DR będzie wyglądać słabo, a DA może wyglądać zdrowo. Oba spojrzenia są przydatne.

**Punktowana jest domena główna, a nie subdomena.** DA i DR oceniają domeny główne. Mocny blog na `blog.example.com` podnosi wynik `example.com`, a nie własny wynik `blog.example.com`. Jeśli masz treści na subdomenie, zasługa trafia do domeny nadrzędnej.

**Indeks Moz nie zawsze jest świeży.** Robot Moz jest wolniejszy niż robot Ahrefs. Jeśli Moz dawno nie odwiedził Twoich linków, Twoje DA może odstawać od prawdy o całe tygodnie. DR (z Ahrefs) bywa bardziej aktualne.

## Przykład krok po kroku: sprawdzanie witryny

Powiedzmy, że chcesz sprawdzić DR dla `wikipedia.org`. Oto, co faktycznie byś zrobił.

**Krok 1.** Wejdź w przeglądarce na [ahrefs.com/zh/website-authority-checker](https://ahrefs.com/zh/website-authority-checker/).

**Krok 2.** Kliknij pole „nie jestem robotem", żeby przejść weryfikację człowieka. Zwykle wystarczy jedno kliknięcie.

**Krok 3.** Wpisz `wikipedia.org` w pole tekstowe i naciśnij Enter.

**Krok 4.** Zobaczysz DR Wikipedii — gdzieś w okolicach 90, bo Wikipedia to jedna z najczęściej linkowanych witryn w internecie — oraz kilka powiązanych liczb: ile witryn do niej linkuje, jak zmieniała się liczba linków, z jakich krajów pochodzi najwięcej linków i tak dalej.

**Krok 5.** To Twoje DR. Gotowe w mniej niż minutę, bez konta.

Jeśli chcesz poznać także samo DA, wejdź na [Moz Domain Analysis](https://moz.com/domain-analysis), zaloguj się kontem Moz, wpisz tę samą domenę i zobacz DA Wikipedii. DA Wikipedii jest również bardzo wysokie (ponad 90), ale prawdopodobnie nieco inne niż jej DR — przez opisane wyżej różnice w indeksach i wzorach.

I tyle, jeśli chodzi o sprawdzanie. Do większości celów samo DR wystarczy. DA dodaje informacji, jeśli masz już subskrypcję Moz.

## Porównanie w skrócie

| Narzędzie | Wskaźnik | Zakres | Logowanie? | Gdzie sprawdzić |
| --- | --- | --- | --- | --- |
| Moz | DA (Domain Authority) | 0–100 | Tak — konto darmowe lub płatne | [Moz Domain Analysis](https://moz.com/domain-analysis) |
| Ahrefs | DR (Domain Rating) | 0–100 | **Nie** — tylko weryfikacja człowieka | [Ahrefs Website Authority Checker](https://ahrefs.com/zh/website-authority-checker/) |
| Semrush | Authority Score | 0–100 | Tak — okres próbny lub płatne | [Semrush Analytics Overview](https://www.semrush.com/analytics/overview/) |
| Majestic | Trust Flow / Citation Flow | po 0–100 | Częściowo — ograniczony poziom darmowy | [Majestic Site Explorer](https://majestic.com/reports/site-explorer) |

## Co dalej

DA i DR są przydatne jako szybki odczyt autorytetu witryny — nie są celem samym w sobie. Prawdziwa praca nad pozycjami odbywa się na poziomie wyszukiwarki. Jeśli optymalizujesz pod Google (zdecydowanie największą wyszukiwarkę), kolejna rzecz do przeczytania to [google-seo](https://x-cmd.com/seo/google-seo). Pozostałe wyszukiwarki dodawaj w miarę potrzeb swojej grupy odbiorców.

Oficjalne definicje znajdziesz na stronach źródłowych:

- [Wyjaśnienie DA od Moz](https://moz.com/learn/seo/domain-authority)
- [Wyjaśnienie DR od Ahrefs](https://ahrefs.com/blog/domain-rating/)
- [Wyjaśnienie Spam Score od Moz](https://moz.com/learn/seo/spam-score)

Warto też przeczytać artykuł z Wikipedii o [PageRank](https://en.wikipedia.org/wiki/PageRank) — PageRank był pierwotnym wskaźnikiem Google opartym na linkach, z końca lat 90., a DA, DR i każdy inny wskaźnik autorytetu w tej dziedzinie są jego duchowymi potomkami.
