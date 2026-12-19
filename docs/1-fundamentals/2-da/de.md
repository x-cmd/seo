---
x-title: Was ist DA? Moz Domain Authority (und Ahrefs DR) einfach erklärt
x-desc: >-
  DA (Domain Authority) ist der Vertrauenswert von Moz für Websites auf einer
  Skala von 0 bis 100. Der ähnliche Wert von Ahrefs heißt DR (Domain Rating).
  Diese Seite erklärt beide in einfachen Worten, beantwortet die häufigste
  Einsteigerfrage („Kommt DA von Google?“) und zeigt dir Schritt für Schritt,
  wie du ihn ohne Account abfragst.
x-sidebar: Was ist DA?
x-keywords: da, domain authority, moz da, dr, domain rating, ahrefs dr, linkautorität, seo-kennzahlen von drittanbietern, einsteigerleitfaden
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Was ist DA — Moz Domain Authority und Ahrefs DR erklärt'
      inLanguage: 'de'
      about: 'Domain Authority und Domain Rating einfach erklärt'
---

# Was ist DA? Moz Domain Authority (und Ahrefs DR) einfach erklärt

Fangen wir mit der Frage an, die du vermutlich in eine Suchmaschine getippt hast, um hier zu landen:

**„Kommt DA von Google?“**

Die Antwort lautet nein. DA ist **nicht** der Wert von Google. Es ist auch nicht der Wert von Bing, Baidu oder irgendeiner anderen Suchmaschine. DA stammt von einer Firma namens [Moz](https://moz.com/) und existiert seit Mitte der 2000er-Jahre. Ahrefs, ein anderes Unternehmen, bietet mit DR einen ähnlichen Wert an.

Wenn du wissen wolltest, wie Google die Autorität deiner Website einschätzt, ist das eine andere Frage — und Google veröffentlicht überhaupt keinen Autoritätswert. (Früher gab es von Google den [PageRank](https://en.wikipedia.org/wiki/PageRank), den Urahn all dieser Werte, aber die öffentliche PageRank-Anzeige wurde 2016 eingestellt.) Am nächsten kommt dem die **[Google Search Console](https://search.google.com/search-console)**: Sie zeigt dir, wie Google deine Website indexiert, welche Suchanfragen Traffic bringen und ob du manuelle Maßnahmen erhalten hast — eine „DA“-Zahl bekommst du dort aber nicht.

Wenn jemand also sagt „mein DA ist 35“, meint er die Zahl von Moz für seine Website, nicht die von Google. Behalte diese Unterscheidung im Kopf, dann fügt sich der Rest dieses Artikels von selbst.

## Die Kurzfassung in drei Sekunden

Wenn du nur einen Absatz liest, dann diesen.

**DA (Domain Authority) und DR (Domain Rating) sind Vertrauenswerte von Drittanbietern, die SEO-Tool-Hersteller berechnen.** Sie reichen von 0 bis 100, höher ist besser. Sie eignen sich, um eine Website innerhalb desselben Tools mit einer anderen zu vergleichen, sind aber keine direkten Rankingfaktoren — Google zieht weder DA noch DR heran, wenn es entscheidet, wo deine Seite rankt. Es sind grobe Näherungswerte, die aus dem Backlink-Profil der jeweiligen Website gebildet werden.

Mehr ist es nicht. Der Rest der Seite geht jedes Detail in einfachen Worten durch.

## Was DA eigentlich ist — in einfachen Worten

DA steht für **Domain Authority**. Es ist eine Zahl von 0 bis 100, die [Moz](https://moz.com/) jeder Website zuweist, die dem Unternehmen bekannt ist. Moz hatte die Idee um 2005, als die Firma noch „SEOmoz“ hieß. Es ist der ursprüngliche Linkautoritäts-Wert — die meisten anderen Werte in diesem Bereich stammen von ihm ab.

Bei der Berechnung deines DA schaut Moz vor allem auf zwei Dinge:

- **Wie viele verschiedene Websites auf deine verlinken.** Ein Link von `cnn.com` und ein Link von `mycousinsblog.com` zählen beide, aber als **zwei verschiedene verweisende Domains**, nicht als zwei Links. 100 Links von einer einzigen Website sind also weniger wert als 100 Links von 100 verschiedenen Websites.
- **Wie autoritativ die Websites sind, die auf dich verlinken.** Haben die verlinkenden Websites selbst einen hohen DA, hebt das deinen DA stärker als Links von Websites mit niedrigem DA. Ein einziger Link von der BBC ist tausend Links von beliebigen Blogs wert.

Moz berücksichtigt außerdem ein paar kleinere Signale — etwa wie natürlich dein Linkmuster wirkt und ob deine Website Spam-Signale aufweist —, aber der Großteil des DA ist schlicht „wie viele Websites verlinken auf dich, und wie gut sind sie“.

Die meisten echten Websites liegen zwischen DA 10 und DA 70. Neue Websites starten nahe 0. Etablierte Marken-Websites liegen meist im Bereich von 70 bis 90. Ein DA von 100 ist Websites wie google.com oder facebook.com vorbehalten — Websites, auf die im Grunde jede andere Website im Netz bereits verlinkt.

## Was DR ist und wie es sich zu DA verhält

DR steht für **Domain Rating**. [Ahrefs](https://ahrefs.com/) hat es einige Jahre nach DA eingeführt. Die Grundidee ist dieselbe — ein Wert von 0 bis 100, der sagt „wie stark ist das Backlink-Profil dieser Website“ —, nur mit einem anderen Rezept.

Der größte praktische Unterschied: **DR zählt nur Dofollow-Links.** Ein „Dofollow“-Link ist der Standardfall — wenn eine Website auf eine andere verlinkt und kein besonderes Markup hinzufügt, folgen Suchmaschinen dem Link als Empfehlung. Das Gegenstück ist der **Nofollow**-Link, der den Suchmaschinen sagt: „Zähle das nicht als Stimme.“ DR ignoriert Nofollow-Links vollständig. DA rechnet sie teilweise an.

DR betrachtet auch insgesamt weniger: nur wie viele Dofollow-verweisende Domains du hast und welchen DR diese haben. Traffic fließt nicht ein. Der Ankertext (die klickbaren Wörter im Link) ebenfalls nicht. Zusätzliche Signale werden nicht beigemischt. Damit ist DR eine „reinere“ Linkgraph-Kennzahl als DA.

In der Praxis liegen beide Werte für eine Website meist in derselben Größenordnung, stimmen aber nicht exakt überein. Eine Website, die schon lange besteht und Links von bekannten Quellen erhält, wird bei beiden vermutlich hoch abschneiden. Eine Website mit ungewöhnlichem Linkprofil — etwa überwiegend Forensignaturen oder überwiegend Nofollow-Erwähnungen in der Presse — kann in den beiden Tools sehr unterschiedlich bewertet werden.

## Wie die Skala von 0 bis 100 funktioniert

DA und DR verwenden beide eine **logarithmische** Skala. „Logarithmisch“ klingt nach Fachjargon, die praktische Bedeutung ist aber einfach: **Jede Stufe nach oben ist schwerer als die vorherige.**

Wenn du schon einmal von der Richterskala für Erdbeben gehört hast, kennst du eine logarithmische Skala bereits. Ein Erdbeben der Stärke 5 ist nicht 5-mal so stark wie eines der Stärke 1 — es ist etwa 100.000-mal so stark. Jede Stufe ist größer als die davor. Die Richterskala ist logarithmisch.

DA und DR funktionieren genauso:

- Von DA 10 auf DA 20 — mit normalem Linkaufbau in einigen Monaten machbar.
- Von DA 30 auf DA 40 — spürbar schwieriger.
- Von DA 50 auf DA 60 — noch schwieriger.
- Von DA 70 auf DA 80 — sehr schwierig.
- Von DA 80 auf DA 90 — Elite-Liga, das erreichen nur Websites mit dauerhaft massiver Berichterstattung.

Wenn jemand sagt „wir haben unseren DR in sechs Monaten von 12 auf 35 gebracht“, ist das ein echter Fortschritt — ein großer Sprung im unteren bis mittleren Bereich. Wenn jemand sagt „wir haben unseren DR in sechs Monaten von 78 auf 82 gebracht“, ist das in Wahrheit eine deutlich größere Leistung, obwohl sich die Zahl nur um 4 verändert hat. Das obere Ende der Skala bewegt sich in größeren Schritten als das untere.

## Warum die beiden Zahlen nicht übereinstimmen

Wenn du dieselbe Website bei Moz und bei Ahrefs prüfst, bekommst du wahrscheinlich zwei verschiedene Zahlen. Dafür gibt es zwei Gründe.

**Sie sehen unterschiedliche Teile des Webs.** Moz hat einen eigenen Crawler — die Datenbank heißt Mozscape, der Crawler selbst Rogerbot. Auch Ahrefs hat einen eigenen Crawler, den AhrefsBot. Zwei Crawler, zwei Sichtweisen. Eine Website, die der eine Crawler gesehen hat und der andere nicht, taucht nur in einem der Tools auf. Ein Link, den der eine Crawler gefunden hat und der andere nicht, zählt nur in einem der Tools.

**Sie verwenden unterschiedliche Formeln.** DA bezieht über die reinen Links hinaus weitere Signale ein — etwa die Autorität der gesamten Website und die Qualität des Linkmusters. DR bleibt näher an der reinen Linkzählung. Selbst wenn beide Tools exakt dieselben Links kennen würden, wären die Ergebnisse also nicht gleich, weil die Rechnung eine andere ist.

Die praktische Konsequenz ist einfach: **DA und DR taugen zum Vergleich von Websites innerhalb eines Tools, nicht zwischen Tools.** „Mein DR ist höher als der meines Mitbewerbers“ ist ein brauchbarer Vergleich. „Mein DA ist 35 und ihrer 50, also ranke ich schlechter“ ist kein zulässiger Schluss.

## So fragst du DA oder DR für jede Website ab

Das ist der praktische Teil. Es gibt vier Tools, die du kennen solltest — sortiert danach, wie einfach sie zu benutzen sind.

### Ahrefs Website Authority Checker — ohne Login, nur ein Menschen-Check

Der schnellste Weg zu einer DR-Zahl ohne Login ist der **[Ahrefs Website Authority Checker](https://ahrefs.com/zh/website-authority-checker/)**. Er liefert nur DR (Ahrefs bietet DR an, nicht DA), ist aber die schnellste Abfrage und kostet nichts.

So gehst du vor:

1. Öffne [ahrefs.com/zh/website-authority-checker](https://ahrefs.com/zh/website-authority-checker/) in deinem Browser.
2. Die Seite verlangt eine „Menschen-Verifizierung“ — das übliche Kontrollkästchen „Ich bin kein Roboter“. Klicke dich durch.
3. Gib eine Domain wie `example.com` in das Eingabefeld ein.
4. Drücke Enter.
5. Du siehst den DR-Wert der Domain sowie ein paar verwandte Kennzahlen — wie viele Websites auf sie verlinken, wie sich die Linkzahl im Zeitverlauf entwickelt hat, aus welchen Ländern die meisten Links kommen und so weiter.

Kein Account. Keine Kreditkarte. Keine E-Mail-Adresse. Der Teil `/zh/` in der URL liefert eine chinesischsprachige Oberfläche, die für chinesischsprachige Nutzer angenehmer sein kann. Bevorzugst du Englisch, entferne einfach `/zh/` und rufe die Seite über die Root-URL auf.

Das ist die empfohlene erste Anlaufstelle für fast alle — es dauert etwa eine Minute und liefert eine brauchbare Zahl.

### Moz Domain Analysis — Login erforderlich, liefert DA

Moz, der Erfinder von DA, bietet keine kostenlose anonyme Abfrage. Um DA zu sehen, brauchst du einen Moz-Account.

Die richtige Seite ist **[Moz Domain Analysis](https://moz.com/domain-analysis)**. Kostenlose Moz-Accounts bekommen eine kleine Zahl an Abfragen pro Monat (nach unserem letzten Stand etwa 10 pro Monat). Bezahlte Moz-Pro-Accounts bekommen unbegrenzte Abfragen und vollen Zugriff auf die Backlink-Datenbank von Moz.

Wenn du bereits einen Moz-Account hast — kostenlos oder bezahlt —, melde dich an und prüfe dort. Hast du keinen und willst nur die Zahl, liefert dir der Ahrefs-Checker oben kostenlos den DR. DA und DR sind sich ähnlich genug, dass DR allein für die meisten Zwecke ausreicht.

### Semrush Authority Score — Login erforderlich, dritter Anbieter

Wenn du ohnehin für Semrush zahlst, ist deren Konkurrenzwert der **[Semrush Authority Score](https://www.semrush.com/analytics/overview/)**, ebenfalls 0 bis 100, gebildet aus Backlinks plus einigen zusätzlichen Signalen. Auch Semrush bietet keine anonymen Abfragen — du brauchst eine kostenlose Testversion oder einen bezahlten Account. Wenn du Semrush ohnehin bezahlst, lohnt es sich, den Authority Score als zweite Meinung neben Moz und Ahrefs zu nutzen.

### Majestic Trust Flow und Citation Flow — teilweise kostenlos

[Majestic](https://majestic.com/) ist älter als Moz und Ahrefs. Die beiden Werte heißen **Trust Flow** (Linkqualität) und **Citation Flow** (Linkmenge), jeweils 0 bis 100. Sie sind um Jahre älter als DA und DR. Majestic bietet einen [kostenlosen öffentlichen Site Explorer](https://majestic.com/reports/site-explorer), allerdings mit begrenzter Tiefe — vollständige Abfragen erfordern ein Login.

## Was der Wert tatsächlich bedeutet (und was nicht)

Diesen Teil überspringen die meisten Anleitungen, dabei ist er der wichtigste.

DA und DR taugen für den **relativen Vergleich**, nicht als absolutes Urteil. Hier ein paar Beispiele für sinnvolle und sinnlose Deutungen.

### Sinnvolle Deutungen

- „Mein DR ist in sechs Monaten von 12 auf 35 gestiegen.“ Das bedeutet, dass dein Backlink-Profil deutlich gewachsen ist. Ein gutes Signal.
- „Mein Mitbewerber hat DR 65, ich DR 30.“ Du hast eine spürbare Linklücke zu schließen, bevor du bei linkgraph-getriebenen Suchbegriffen mithalten kannst. Plane entsprechend.
- „Mein DR ist 70.“ Ein vernünftiger Filter für Backlink-Marktplätze — die meisten Anbieter von „DR 50+“-Links bieten Websites in genau dieser Größenordnung an.

### Sinnlose Deutungen

- „Mein DA ist 35, also ranken meine Seiten hoch.“ Nein. DA sagt nichts darüber, ob deine Seite die Suchanfrage beantwortet, wie schnell sie lädt, ob sie mobilfreundlich ist oder ob Google sie für vertrauenswürdig hält. DA ist ein Faktor unter vielen.
- „Ich sollte billige Backlinks kaufen, um meinen DR zu steigern.“ Minderwertige Links zu kaufen, um den DR zu manipulieren, ist meist kontraproduktiv. Google straft offensichtlichen Linkkauf ab. Und selbst wenn es funktioniert, bewegt es die Zahl nicht so stark, wie du hoffst — DR gewichtet Links mit hohem DR deutlich stärker als solche mit niedrigem.
- „DA 30 plus DR 50 ist dasselbe wie DA 50 plus DR 30.“ Ist es nicht. Jedes Tool misst etwas leicht anderes, und die Differenz sagt etwas über den Linkgraphen aus, nicht über das Ranking.

## Häufige Verwechslungen

Ein paar Dinge, über die Leute stolpern. Keines davon ist ein Ausschlusskriterium — gut zu wissen sind sie trotzdem.

**Dein Wert kann sich bewegen, ohne dass du etwas tust.** Moz und Ahrefs aktualisieren ihre Link-Indizes fortlaufend. Eine Website kann innerhalb einer Woche um 2 bis 5 DR-Punkte nach oben oder unten schwanken, ohne dass jemand einen einzigen Link aufgebaut oder verloren hat. Lass dich von kleinen Schwankungen nicht verunsichern.

**Zwischengespeicherte Werte lügen.** Manche Websites binden auf der Startseite ein „DR / DA“-Badge ein, das seit Monaten nicht aktualisiert wurde. Prüfe immer den Zeitstempel der zugrunde liegenden Kennzahl oder frage den Wert einfach frisch ab.

**Der Spam Score ist eine eigene Moz-Kennzahl.** Moz weist neben dem DA einen [Spam Score](https://moz.com/learn/seo/spam-score) aus — ein eigener Wert von 0 bis 100, der schätzt, ob eine Domain spammig wirkt. Ein hoher DA zusammen mit einem hohen Spam Score ist ein Warnsignal — meist wurde der DA durch minderwertige Links aufgebläht. Nutze ihn, wenn du eine Domain beurteilst, nicht erst hinterher.

**Nofollow gegen Dofollow spielt eine Rolle.** DR ignoriert Nofollow-Links vollständig. DA rechnet sie teilweise an. Besteht dein Backlink-Profil überwiegend aus Nofollow-Links (zum Beispiel viele Links aus Forenprofilen), wirkt der DR schwach, während der DA gesund aussehen kann. Beide Sichtweisen sind nützlich.

**Bewertet wird die Root-Domain, nicht die Subdomain.** DA und DR bewerten Root-Domains. Ein starker Blog auf `blog.example.com` zahlt auf den Wert von `example.com` ein, nicht auf einen eigenen Wert von `blog.example.com`. Liegen Inhalte auf einer Subdomain, geht die Anrechnung an die übergeordnete Domain.

**Der Index von Moz ist nicht immer aktuell.** Der Crawler von Moz ist langsamer als der von Ahrefs. Hat Moz deine Links länger nicht gecrawlt, kann dein DA der Wirklichkeit um Wochen hinterherhinken. Der DR (von Ahrefs) ist tendenziell aktueller.

## Beispiel: eine Website prüfen

Angenommen, du willst den DR von `wikipedia.org` abfragen. So würdest du konkret vorgehen.

**Schritt 1.** Öffne [ahrefs.com/zh/website-authority-checker](https://ahrefs.com/zh/website-authority-checker/) in deinem Browser.

**Schritt 2.** Klicke auf das Kontrollkästchen „Ich bin kein Roboter“, um die Menschen-Verifizierung zu bestehen. Das ist meist ein einziger Klick.

**Schritt 3.** Gib `wikipedia.org` in das Eingabefeld ein und drücke Enter.

**Schritt 4.** Du siehst den DR von Wikipedia — irgendwo in den 90ern, denn Wikipedia gehört zu den am häufigsten verlinkten Websites im Internet — sowie ein paar verwandte Zahlen: wie viele Websites darauf verlinken, wie sich die Linkzahl entwickelt hat, aus welchen Ländern die meisten Links kommen und so weiter.

**Schritt 5.** Das ist dein DR. In unter einer Minute erledigt, ohne Account.

Willst du zusätzlich speziell den DA, rufst du anschließend [Moz Domain Analysis](https://moz.com/domain-analysis) auf, meldest dich mit einem Moz-Account an, gibst dieselbe Domain ein und siehst den DA von Wikipedia. Auch der ist sehr hoch (90 plus), weicht aber vermutlich leicht vom DR ab — wegen der oben beschriebenen Unterschiede bei Index und Formel.

Das ist die ganze Abfrage. Für die meisten Zwecke genügt der DR allein. Der DA liefert zusätzliche Informationen, wenn du ohnehin ein Moz-Abo hast.

## Vergleich auf einen Blick

| Tool | Kennzahl | Wertebereich | Login? | Wo prüfen |
| --- | --- | --- | --- | --- |
| Moz | DA (Domain Authority) | 0–100 | Ja — kostenloser oder bezahlter Account | [Moz Domain Analysis](https://moz.com/domain-analysis) |
| Ahrefs | DR (Domain Rating) | 0–100 | **Nein** — nur ein Menschen-Check | [Ahrefs Website Authority Checker](https://ahrefs.com/zh/website-authority-checker/) |
| Semrush | Authority Score | 0–100 | Ja — kostenlose Testversion oder bezahlt | [Semrush Analytics Overview](https://www.semrush.com/analytics/overview/) |
| Majestic | Trust Flow / Citation Flow | jeweils 0–100 | Teilweise — begrenzte kostenlose Stufe | [Majestic Site Explorer](https://majestic.com/reports/site-explorer) |

## Wie es weitergeht

DA und DR sind ein schneller Anhaltspunkt für die Autorität einer Website — sie sind nicht das Ziel selbst. Die eigentliche Ranking-Arbeit findet auf Ebene der Suchmaschine statt. Wenn du für Google optimierst (mit Abstand die größte Suchmaschine), solltest du als Nächstes [google-seo](https://x-cmd.com/seo/google-seo) lesen. Weitere Suchmaschinen kommen dazu, je nachdem, was deine Zielgruppe erfordert.

Die offiziellen Definitionen findest du auf diesen Quellseiten:

- [Moz: Erklärung zu DA](https://moz.com/learn/seo/domain-authority)
- [Ahrefs: Erklärung zu DR](https://ahrefs.com/blog/domain-rating/)
- [Moz: Erklärung zum Spam Score](https://moz.com/learn/seo/spam-score)

Auch der Wikipedia-Artikel zu [PageRank](https://en.wikipedia.org/wiki/PageRank) lohnt sich — PageRank war der ursprüngliche linkbasierte Wert von Google aus den späten 1990ern, und DA, DR und jede andere Autoritätskennzahl in diesem Bereich sind ideelle Nachfahren davon.
