# Beurteilung der Pflanzengiftigkeit

Status: Entwurf
Portfolio-Scope: local

## Kontext

Menschen fragen, ob eine Pflanze in der Nähe eines Kindes, eines Hundes, einer Katze oder eines Weidetiers unbedenklich ist. Der Kamerplanter-Datensatz kann das oft nicht beantworten: `toxicity` ist für die meisten Arten nicht befüllt, und ein nicht befüllter Wert wurde schon als „nicht giftig“ gelesen. Diese Spezifikation regelt, wie ein Lauf die Frage aus Quellen der Giftberatung und der Tiermedizin beantwortet und wie er sagt, dass er es nicht weiß.

Die beiden möglichen Fehler wiegen nicht gleich. Eine falsche Warnung kostet jemanden eine Pflanze. Eine falsche Entwarnung kann ein Leben kosten. Deshalb ist jede Regel unten ungleich gebaut: **Eine Warnung braucht eine verlässliche Quelle, eine Entwarnung drei, und fehlende Daten sind nie eine Entwarnung**.

## Ziele

- Ein Urteil je Art, getrennt für Kinder, Hunde, Katzen und Weidetiere, jeweils mit Quellen.
- „Unbekannt“ als vollwertiges Ergebnis, das sich sichtbar von „nicht giftig“ unterscheidet.
- Ein Schweregrad, dessen Herkunft prüfbar ist: von einer Quelle eingestuft oder hier abgeleitet.
- Ein Vorschlag, mit dem `nolte/kamerplanter` arbeiten kann und der benennt, was das dortige Datenmodell nicht aufnimmt.

## Nicht-Ziele

- Behandlung, Erste Hilfe oder Angaben zu Mengen.
- In einen Garten oder nach `nolte/kamerplanter` schreiben.
- Beurteilen, ob ein Pflanzenteil essbar ist. Ein essbarer Teil wird dort genannt, wo er mit einem giftigen verwechselt werden könnte.
- Eine Pflanze bestimmen. Die Eingabe ist ein Name; ob die Pflanze vor jemandem diesen Namen trägt, liegt außerhalb dieses Prozesses.
- Plausibilität des übrigen Artdatensatzes; die regelt die [Überprüfung der Speziesbaseline](../species-baseline-verification/de.md).

## Die Eingabe und der Name

Die Eingabe besteht aus einem oder mehreren wissenschaftlichen Namen. Ein Gattungseintrag wird mit `spp.` geschrieben (`Rhododendron spp.`). Ein Trivialname wird nicht als Gegenstand eines Urteils angenommen, weil ein Trivialname Pflanzen unterschiedlicher Giftigkeit umfasst.

Bevor eine Quelle zählt, wird der Name abgeglichen: Der akzeptierte Name und seine Synonyme werden in einer taxonomischen Quelle nachgeschlagen (WCVP, auch über GBIF abrufbar, oder gleichwertig), und eine Quelle, die ein Synonym verwendet, zählt so, wie es die Tabelle unten sagt, wobei das Synonym vermerkt wird. Eine Quelle, die nur einen Trivialnamen nennt, zählt nur, wenn sie auch zeigt, welche Art sie meint. „Ahorn“ in einer Liste sagt nichts über *Acer campestre*; das wird als Bemerkung berichtet. Eine unscharfe Übereinstimmung oder eine auf höherer Rangstufe als gefragt ist keine Übereinstimmung, außer bei einer Sorte, die wie ihre Art beurteilt wird, und bei einer Sorte oder Handelshybride ohne Artnamen, deren Gattung gefunden wurde. Ein Name ohne eigenen akzeptierten Eintrag, der mehrere akzeptierte Pflanzen meinen kann, wird nicht beurteilt; der Bericht führt sie auf. Ebenso wenig wird ein Gattungsname beurteilt, der nur ein Synonym ist, denn seine Arten können heute woanders stehen: *Azalea* verweist auf *Kalmia*, Gartenazaleen gehören aber zu *Rhododendron*. Antwortet die taxonomische Quelle nicht, sagt der Bericht, dass die Namenssuche nicht erreichbar war, und nicht, dass der Name nicht passt. Ließen sich die Synonyme, auch die aller Einträge unterhalb der Pflanze, nicht bis zum Ende lesen, darf von keiner Liste gesagt werden, sie habe keinen Eintrag zur Pflanze.

| Die Quelle nennt | Gegenstand ist ein Gattungseintrag (`spp.`) | Gegenstand ist eine einzelne Art |
|------------------|---------------------------------------------|----------------------------------|
| Die Art oder ein Synonym | Beleg nur für diese Art, als solcher benannt; eine Gefahr trägt außerdem eine Vorsichtswarnung für die Gattung | Zählt voll. Ein Synonym zählt für die Pflanze, zu der es gehört: das Synonym der übergeordneten Art wie diese Art, das Synonym eines Eintrags unterhalb der Art wie dieser Eintrag. Ausnahme, wenn die Art beurteilt wird: Der akzeptierte Name und die Synonyme ihres Nominat-Eintrags, also des Eintrags, der den Artnamen wiederholt (etwa *Beta vulgaris* subsp. *vulgaris*), zählen voll für eine Gefahr, auch für `corroborated`, und nie für eine Entwarnung. Bei jeder anderen Varietät oder Unterart zählen sie als Namen der übergeordneten Art. „Varietät oder Unterart“ schließt im ganzen Dokument eine Form und jeden anderen Rang unterhalb der Art ein |
| Die Gattung; für eine einzelne Art auch die Gattung eines Synonyms | Zählt voll. Eine Gefahr, die für eine Gattung genannt wird, die ein Synonym von ihr ist, trägt eine Vorsichtswarnung mit dem Namen dieser Gattung und nie „nicht giftig“; eine Gefahr, die für eine andere frühere Gattung ihrer Arten genannt wird, verhindert nur „nicht giftig“ | Gefahr: Vorsichtswarnung mit der Kennzeichnung `genus level only`. Keine Gefahr: zählt nicht |
| Die Familie | Gefahr: Vorsichtswarnung mit der Kennzeichnung `family level only`. Keine Gefahr: zählt nicht | Wie links |
| Die Art, wenn der Eintrag eine Varietät oder Unterart ist | Entfällt | Gefahr: Vorsichtswarnung mit der Kennzeichnung `species level only`. Keine Gefahr: zählt nicht |
| Eine Varietät, Unterart oder Sorte der Art | Wie in der ersten Zeile | Gefahr: Vorsichtswarnung, die sie nennt. Keine Gefahr: zählt nicht |
| Eine andere Art der Gattung | Wie in der ersten Zeile | Zählt nicht |

Eine Gefahr, die von einem Pilz auf der Pflanze ausgeht, zählt, wobei diese Bedingung genannt wird, denn wer die Pflanze frisst, ist ihr ausgesetzt. Ein Pflanzenschutzmittel oder ein anderer aufgebrachter Stoff zählt nicht.

Eine Seite, die mehrere Pflanzen behandelt, zählt für die Pflanzen, die sie nennt, und bei jedem Befund wird geprüft, zu welcher Pflanze er gehört. Eine Handelshybride ohne eigene Quellen wird wie eine einzelne Art behandelt: Eine Gattungsaussage trägt nur eine Gefahr, gekennzeichnet als `genus level only`, und nie „nicht giftig“.

## Gruppen

Die vier Gruppen werden getrennt beurteilt, und nichts wird von einer auf eine andere übertragen. Eine Pflanze kann für einen Hund harmlos und für eine Katze tödlich sein. Eine allgemeine Aussage trägt eine Gefahr für die Gruppen, die sie umfasst, immer als `precautionary`, und der Bericht sagt, dass die Quelle die Gruppe nicht nennt. „Nicht giftig“ trägt sie nie.

- **Kinder.** „Menschen“ ist hier eine allgemeine Aussage. Die Liste eines Giftinformationszentrums für Menschen nennt Kinder, soweit es um eine Gefahr geht, weil sie vor allem für Kinder geschrieben ist.
- **Hunde** und **Katzen.** „Haustiere“, „Kleintiere“ und „Tiere“ sind hier allgemeine Aussagen.
- **Weidetiere.** Ein Ergebnis mit dem vorsichtigsten gefundenen Wert. „Tiere“ und „Nutztiere“ sind hier allgemeine Aussagen. Es nennt die Tiere, für die der Wert belegt ist, und die ohne Beleg. „Nicht giftig“ verlangt drei unabhängige Quellen für Pferde **und** drei für Wiederkäuer; eine Quelle kann für beide zählen.

## Quellen

| Klasse | Quellen | Was sie trägt |
|--------|---------|---------------|
| Verlässlich | Giftinformationszentren, für Menschen oder Tiere; BfR; die Datenbank CliniTox der Universität Zürich; die Pflanzenliste des ASPCA Animal Poison Control; tiermedizinische Fakultäten; die MSD/Merck-Handbücher; begutachtete toxikologische Literatur | Eine genügt für eine Warnung; zählt zu den dreien für „nicht giftig“ |
| Stützend | Beratungsdienste von Universitäten, botanische Gärten, RHS | Zählt zu den dreien für „nicht giftig“; eine Gefahr, die sie berichtet, verhindert „nicht giftig“, und allein ist sie ein Hinweis, der als Bemerkung berichtet wird |
| Nie ausreichend | Wikipedia, KI-erzeugter Text, Shops, Gartenportale, Foren und Textauszüge aus Suchergebnissen | Nichts |

Eine Quelle vom gleichen Rang wie die verlässliche Klasse ist eine Stelle, deren Aufgabe Vergiftungen bei Menschen oder Tieren sind, oder eine Veröffentlichung, die begutachtet wurde. Der Bericht sagt, warum eine solche Quelle gezählt wurde. Eine Seite, die nicht sagt, wer sie verfasst oder veröffentlicht hat, gehört zu keiner Klasse und trägt nichts; eine Gefahr, die sie berichtet, verhindert `not toxic` trotzdem, wie bei der Klasse, die nie ausreicht.

**Eine Seite zählt nur, wenn der Lauf sie geöffnet hat.** Ein Suchergebnis zeigt, dass eine Seite existiert. Eine Seite, die sich nicht öffnen ließ, wird als nicht erreichbar aufgeführt und trägt nichts. Eine Zusammenfassung (Abstract) zählt und wird als nur in dieser Form gelesen gekennzeichnet; ein Titel allein trägt nichts. Eine Seite, die abbricht, zählt nur für das, was sie zeigt, und wird als unvollständig aufgeführt. Eine Zusammenfassung oder eine unvollständige Seite trägt nur eine Gefahr, nie „nicht giftig“.

**Unabhängig** heißt, dass die Quellen einander nicht zitieren. Zwei Seiten, die dieselbe Liste oder dieselbe Studie anführen, sind eine Quelle, ebenso zwei Seiten derselben Einrichtung oder derselben Verfasser. Widerspricht sich eine Einrichtung selbst, zählt die Gefahr, und beide Aussagen werden gezeigt.

### Was die Hauptquellen abdecken

Gelesen am 2026-12-30 über einfache HTTP-Anfragen. Ein Lauf des Rezepts ohne Oberfläche konnte am selben Tag weder den Text des BfR-Dokuments noch die Toxikologieseite von CliniTox lesen, die etwa eine Minute pausiert, bevor sie die Folgen sendet. Seitdem darf das Rezept eine PDF-Datei öffnen, die das Abrufwerkzeug gespeichert hat, und ein späterer Lauf am selben Tag las die BfR-Liste; die CliniTox-Seite lief weiterhin in eine Zeitüberschreitung. Ein Lauf berichtet eine solche Quelle als nicht erreichbar, und mehr seiner Ergebnisse bleiben `unknown`.

- **BfR-Liste besonders giftiger Gartenpflanzen** (Bundesanzeiger, BAnz AT 02.07.2021 B4). Für Kleinkinder. Sie führt nur Pflanzen auf, die mittelschwere oder schwere Vergiftungen auslösen können; eine Pflanze, die dort fehlt, ist damit nicht automatisch harmlos.
- **Informationszentrale gegen Vergiftungen Bonn**, Pflanzenliste. Für Menschen, mit einem Grad je Pflanze, viele Einträge auf Gattungsebene.
- **CliniTox**, mehrere Seiten je Pflanze oder Gattung, deren Nummern oft verschieden sind; die Seite mit den Folgen wird deshalb über den Link auf der Beschreibungsseite geöffnet. Für Tiere, mit einem Grad je Art, Folgen je Tierart und auf manchen Seiten einem Abschnitt zu Menschen. Es gilt auch als Quelle, die Kinder abdeckt, es sei denn, seine Seiten zur Pflanze wurden vollständig gelesen und enthalten keinen solchen Abschnitt. Eine Pflanze, die es ungiftig nennt, hat nur eine Beschreibungsseite (`_bot`), und das Urteil nennt kein Tier.
- **ASPCA-Pflanzenliste**. Für Hunde, Katzen und Pferde. Sie sagt über sich selbst, dass sie nicht vollständig ist. Je Tierart gibt es eine Liste auf einer einzigen Seite; die allgemeine Übersicht ist auf mehrere Seiten verteilt, und ihre erste Seite enthält nur wenige Pflanzen. Die Website verwendet zwei Adresspfade und leitet zwischen ihnen weiter, und eine Pflanze ohne eigene Seite kann zur allgemeinen Liste führen.

## Status

| Status | Bedingung |
|--------|-----------|
| `toxic` | Mindestens eine verlässliche Quelle berichtet eine Gefahr für diesen Gegenstand und diese Gruppe |
| `not toxic` | Drei unabhängige Quellen, davon mindestens eine verlässliche, nennen den Gegenstand und die Gruppe und sagen, dass die Pflanze für sie harmlos ist; keine verlässliche oder stützende Quelle berichtet eine Gefahr; keine der unten genannten Sperren greift; und jede der oben genannten Hauptquellen, die die Gruppe abdeckt, wurde vollständig gelesen |
| `unknown` | Alles andere, auch ein fehlender Wert, eine nicht erreichbare Quelle und eine oder zwei Quellen, die keine Gefahr berichten |

Eine Untersuchung auf ein einzelnes Gift und ein Schluss aus fehlender Literatur sagen nicht, dass eine Pflanze harmlos ist. Beide zählen nicht für `not toxic`.

Ließ sich eine der oben genannten Hauptquellen, die die Gruppe abdeckt, nicht vollständig lesen, kann die Gefahr auf dieser Seite stehen, und eine Gruppe, die sonst `not toxic` wäre, ist `unknown`. Eine Warnung aus einer anderen verlässlichen Quelle bleibt bestehen, und die Gruppe ist `toxic`. Eine Hauptquelle gilt als gelesen, wenn ihre Liste gelesen wurde und keinen Eintrag zur Pflanze hat, ebenso CliniTox, wenn es die Pflanze ungiftig nennt und die Beschreibungsseite gelesen wurde. Beides zählt nicht für `not toxic`. Vor `not toxic` sucht der Lauf gezielt nach Gefahren, und zwar unter jeder Art von Namen, die in einer Liste als Eintrag zur Pflanze gilt: dem akzeptierten Namen, den deutschen und englischen Trivialnamen, der Gattung, der Gattung eines Synonyms, der Familie, der Art einer Varietät oder Unterart, den akzeptierten Unterarten, Varietäten und Formen einer Art und jedem Synonym, wobei für ein Synonym unterhalb der Art dessen Artname genügt; bei einem Gattungseintrag stehen die Gattung und jede frühere Gattung für die Namen ihrer Arten, und die Trivialnamen und die Familie werden ebenfalls gesucht. Ein Name, der fälschlich für die Pflanze verwendet wurde, gehört zu einer anderen Pflanze: Eine Gefahr unter diesem Namen verhindert `not toxic`, er trägt aber nie eine Entwarnung und eine Warnung nur, wenn die Seite erkennbar die beurteilte Pflanze meint. Ein Synonym, das auch eine andere Pflanze trägt, als akzeptierten Namen oder als Synonym, zählt für die Pflanze, die die Seite erkennbar meint; ist das nicht erkennbar, trägt eine Gefahr eine Vorsichtswarnung, nie `corroborated`, und der Bericht sagt, dass der Name geteilt ist. Sorten und ähnliche Schreibweisen brauchen keine eigene Suche. Auch Folgendes verhindert `not toxic`; es trägt keine Warnung, und der Bericht nennt es: ein Titel oder ein Textauszug aus Suchergebnissen, der auf eine Gefahr unter einem Namen hindeutet, der in einer Liste als Eintrag zur Pflanze gilt, es sei denn, er betrifft eindeutig nur eine andere Gruppe; eine Seite einer anderen verlässlichen Quelle über die Pflanze, die sich nicht vollständig lesen ließ; eine geöffnete Seite, die eine Gefahr unter einem Trivialnamen berichtet, der diese Pflanze meinen kann; eine geöffnete Seite einer Quelle, die nie ausreicht, wenn sie eine Gefahr unter einem Namen berichtet, der in einer Liste als Eintrag zur Pflanze gilt; beides gilt nicht, wenn die Seite eindeutig nur eine andere Gruppe betrifft; und eine Suche nach Gefahren, die ausgelassen wurde oder fehlschlug. Bei einem Titel, einem Textauszug oder einer ungelesenen Seite endet die Sperre, sobald die Seite selbst, nicht nur ihre Zusammenfassung, vollständig gelesen wurde und keine Gefahr für die Pflanze zeigt; bei einer einzelnen Art, aber nicht bei einer Hybride oder Sorte ohne Artnamen, gehört dazu eine Seite, die die Gefahr nur anderen Arten zuschreibt und nichts über die Gattung oder Familie als Ganzes sagt; eine Art, die mit einem fälschlich verwendeten oder geteilten Namen der Pflanze bezeichnet ist, ist keine solche andere Art. Eine Aussage zählt nur dann als Entwarnung, wenn sie die ganze Pflanze ohne Bedingung meint, wenn die Sätze der Seite zu Folgen und Warnungen gelesen wurden und wenn ein verwendetes Synonym oder ein Trivialname für keine andere Pflanze steht (der akzeptierte Name erfüllt das, es sei denn, die Seite meint erkennbar eine andere Pflanze); eine Seite, die offenbar eine andere Liste wiederholt, ist keine eigene Quelle. Ein Satz über Pflanzenmaterial im Allgemeinen ist weder eine Gefahr noch eine Bedingung. Ein Schaden, der eine Bedingung braucht, etwa Blähungen bei Wiederkäuern (Pansentympanie) oder Nitrat, ist eine Gefahr; ein mechanischer Schaden, etwa durch Dornen oder Ersticken, ist eine Bemerkung; Nadelkristalle aus Kalziumoxalat sind eine Vergiftung, kein mechanischer Schaden. Eine Liste hat einen Eintrag zur Pflanze, wenn sie den akzeptierten Namen, ein Synonym, die Gattung, die Gattung eines Synonyms, die Familie als Ganzes (nicht die Familienangabe im Eintrag einer anderen Pflanze), die Art einer Varietät oder Unterart, eine Varietät, Unterart oder Sorte der Art, bei einem Gattungseintrag irgendeine Art der Gattung oder einen früheren Namen einer solchen Art oder einen deutschen oder englischen Trivialnamen der Pflanze nennt; eine ähnliche Schreibweise zählt ebenfalls, und im Zweifel ist es ein Eintrag. Ein Eintrag, der eine Gefahr berichtet und sich der Pflanze nicht sicher zuordnen lässt, verhindert `not toxic`, trägt keine Warnung und wird als Bemerkung berichtet, außer unter einem Synonym, das auch eine andere Pflanze trägt; dieses zählt wie oben gesagt. Eine Liste gilt erst als gelesen, wenn sie ganz zu sehen war, bei ASPCA der ganze Teil mit den giftigen Pflanzen; eine einzelne Seite einer mehrseitigen Liste ist nicht die Liste, ebenso wenig eine Zusammenfassung oder eine Antwort über sie. Der Lauf muss das Ende der Liste selbst gesehen haben. Hat die Liste einen Eintrag mit eigener Seite, gilt die Quelle erst als gelesen, wenn auch diese Seite gelesen wurde; dort beschriebene Folgen sind eine Gefahr, ganz gleich, wie die Liste die Pflanze einstuft.

Ein Status `toxic` trägt seine Grundlage: `corroborated`, wenn drei unabhängige Quellen, davon mindestens eine verlässliche, jeweils eine Gefahr für diesen Gegenstand und diese Gruppe berichten; sonst `precautionary`. Bei Weidetieren gelten die drei Quellen für Pferde oder für Wiederkäuer, und der Bericht sagt, für welche. Für eine einzelne Art zählt eine Aussage über ihre Gattung, ihre Familie, die Art einer Varietät oder eine Varietät oder Sorte der Art, außer ihrem Nominat-Eintrag, nie zu `corroborated`, für einen Gattungseintrag eine Aussage über seine Familie oder eine einzelne Art ebenso wenig. **Eine Vorsichtswarnung ist eine Warnung**, kein schwächerer Status, und der Bericht formuliert sie nie als Verdacht, den man übergehen kann.

Berichtet eine verlässliche Quelle eine Gefahr und andere berichten keine, ist der Status `toxic`, und der Widerspruch wird gezeigt.

Essbare Teile ändern den Status nicht. Rhabarber ist `toxic` mit der Blattspreite als giftigem Teil, und der essbare Stiel wird daneben genannt. Ist der giftige Teil selbst ein Lebensmittel für Menschen, wie bei Trauben und Hunden, sagt der Bericht das.

## Schweregrad

Die Skala ist die von Kamerplanter: `none`, `mild`, `moderate`, `severe`. `none` wird nur zusammen mit `not toxic` verwendet. Der Schweregrad gilt für eine Gruppe; er wird nie für die Pflanze als Ganzes angegeben, und ein Status `unknown` hat keinen. Nur eine verlässliche Quelle setzt einen Schweregrad.

Jeder Schweregrad trägt seine Herkunft:

- **`graded`** — eine Quelle hat die Folgen für diese Gruppe eingestuft, und die Tabelle unten übersetzt ihre Skala.
- **`derived`** — dieser Prozess hat die berichteten Folgen oder die berichtete Wirksamkeit in die Tabelle eingeordnet. Das ist die eigene Lesart des Laufs, und der Bericht sagt das.

| Schweregrad | Berichtete Folgen in der Gruppe | BfR-Kategorie | Bonner Grad | CliniTox-Grad, immer `derived` |
|-------------|---------------------------------|---------------|-------------|--------------------------------|
| `severe` | Tod, Organversagen, Herzrhythmusstörung, Atemversagen, Krampfanfälle, Koma, Lähmung, bleibende Schäden, Fehlgeburt (Abort) | 3 | sehr giftig | stark giftig, sehr stark giftig |
| `moderate` | Anhaltendes Erbrechen oder anhaltender Durchfall, ausgeprägte Schwäche, Zittern, Ataxie oder andere Folgen, die fachliche Versorgung erforderten | 2 | giftig | giftig |
| `mild` | Kurz anhaltende Reizung von Mund, Haut oder Darm | — | gering giftig | schwach giftig |
| `unknown` | Die Quelle sagt nur „giftig“ | — | — | — |

Die Herkunft wird je Quelle entschieden. Stuft eine Quelle die Gruppe ein und beschreibt auch Folgen, wird beides in die Tabelle eingeordnet und das Vorsichtigere genommen: `graded`, wenn der Grad den Ausschlag gab, `derived`, wenn es die Folgen waren; das andere wird daneben berichtet. Bewusstlosigkeit zählt als Koma. Ließ sich nur der Grad lesen und nicht die eigene Seite des Eintrags, ist der Grad eine Untergrenze, und der Bericht sagt, dass der wahre Wert höher sein kann. Folgen, die in keine Zeile passen, nehmen die Zeile, deren Folgen so schwer sind wie ihr schwerster Teil, im Zweifel die höhere, und der Bericht sagt das. Ein Grad, der zwei Zeilen umfasst, nimmt die höhere. CliniTox stuft ein, **wie wenig von der Pflanze Symptome auslöst**, nicht wie schwer sie sind; deshalb ist sein Grad immer `derived`. Beschreibt dieselbe CliniTox-Seite auch Folgen und ließ sie sich vollständig lesen, entscheiden die Folgen, und der Grad wird daneben berichtet; nur teilweise gelesene Folgen setzen einen Schweregrad, der mindestens so hoch ist wie der Grad, und der Bericht sagt, dass der wahre Wert höher sein kann.

Führen Quellen zu unterschiedlichen Schweregraden, wird der vorsichtigere vorgeschlagen, gleich ob `graded` oder `derived`, und jeder abweichende Wert mit seiner Quelle gezeigt. Der Bericht nennt außerdem, wie oft die Quelle den schweren Verlauf gesehen hat, sofern sie das sagt, denn der schlimmste Fall ist selten der übliche. Ließ sich eine Hauptquelle, die die Gruppe abdeckt, oder die Seite, die den Schweregrad gesetzt hat, nicht vollständig lesen, sagt der Bericht, dass der wahre Wert höher sein kann, es sei denn, er ist schon `severe`. Eine schwerere Folge aus einer stützenden Quelle wird als Bemerkung genannt.

Ein Grad mit einer Bedingung („in Ausnahmefällen“, „nur bei gewissen Tieren“, „nur die Samen in großen Mengen“) behält seine Bedingung im Bericht, ebenso eine Folge. Ein CliniTox-Grad mit dem Zusatz „speziesspezifisch“ oder „in Ausnahmefällen“ setzt keinen Schweregrad und keine Untergrenze; der Schweregrad ergibt sich aus den gelesenen Folgen, und wo sich keine lesen ließen, ist der Schweregrad `unknown`. Dasselbe gilt für „schwach giftig“ und „giftig“, wenn die Seite keine Folgen für die Gruppe beschreibt oder sich keine lesen ließen, denn der Grad sagt nicht, wie schwer die Folgen sind, und eine fehlende Seite kann Todesfälle beschreiben.

## Allergene

Kontakt- und Pollenallergene stehen in eigenen Zeilen, jeweils `yes`, `no` oder `unknown`, mit Quellen. Sie ändern weder Status noch Schweregrad einer Gruppe. Hautreizung durch einen giftigen Saft ist eine Vergiftungsfolge und gehört zum Status; eine Allergie ist eine Sensibilisierung einzelner Menschen und gehört hierher. Die Regel, dass fehlende Daten `unknown` sind, gilt unverändert, `yes` braucht eine verlässliche Quelle, und `no` braucht drei unabhängige Quellen, davon mindestens eine verlässliche, die die Pflanze nennen und diese Allergie verneinen, und keine verlässliche oder stützende Quelle, die sie berichtet; der Lauf sucht vorher auf Deutsch und Englisch nach der Kontakt- oder Pollenallergie, und die Bedingungen für eine Entwarnung und die unter dem Status genannten Sperren gelten mit der Allergie anstelle der Gefahr. Ein gespeichertes Allergen wird nur unter dieser Bedingung entfernt. Eine Gattungsaussage wird als solche gekennzeichnet und trägt für eine einzelne Art nie ein `no`. Eine Lebensmittelallergie wird als Bemerkung berichtet.

## Vergleich mit dem Kamerplanter-Datensatz

Der Vergleich ist optional. Ist der Server erreichbar und die Art unter ihrem akzeptierten Namen oder einem Synonym im Katalog, verglichen ohne Hybridzeichen, Rangbezeichnungen und Autoren, zeigt der Bericht die gespeicherten Werte `toxicity` und `allergen_info` neben dem Urteil. Der akzeptierte Name zählt hier immer; von den Synonymen zählen nur die der Pflanze selbst, und keines, das fälschlich verwendet wird; trägt auch eine andere Pflanze das Synonym, so entscheiden die im Datensatz gespeicherten Trivialnamen, die Gattung oder die Familie, und ein Eintrag, bei dem das offen bleibt, ist nur eine Bemerkung; wird eine Art beurteilt, so wird auch ein Eintrag unter dem akzeptierten Namen oder einem Synonym ihres Nominat-Eintrags verglichen, aber nur eine Warnung oder ein höherer Schweregrad darf dafür vorgeschlagen werden, und dasselbe gilt für einen Eintrag der Art, wenn ihr Nominat-Eintrag beurteilt wird; jeder andere Eintrag zu einer übergeordneten Art oder zu einem weiteren Eintrag unterhalb der Art ist der Datensatz einer anderen Pflanze und bekommt keinen Vorschlag. Bekommt der Lauf einen Tenant, werden auch die eigenen Katalogeinträge des Gartens verglichen; sonst sagt der Bericht, dass nur der gemeinsame Katalog verglichen wurde. Ohne Treffer oder ohne erreichbaren Server ist das Urteil ohne sie vollständig, und der Bericht nennt den Grund: Server nicht erreichbar oder Art nicht im Katalog.

Ein gespeicherter Wert ist keine Quelle. Er ist das, was geprüft wird, und zählt nie für einen Status.

Ein `toxicity` mit dem Wert `null` und ein fehlendes bedeuten beide „keine Daten“. Der Server liefert es seit `nolte/kamerplanter`-Commit `3652cee4b` vom 2026-08-08 als ausdrückliches `null`; ein älterer Server lässt es weg.

Ein Vorschlag richtet sich an `nolte/kamerplanter` und folgt der Ungleichheit: Eine Gefahr darf aus einer verlässlichen Quelle vorgeschlagen werden und wird als `precautionary` gekennzeichnet; eine gespeicherte Gefahr zu entfernen verlangt die volle Bedingung für `not toxic`. Eine Gefahr aus nur einer Quelle vorzuschlagen ist die Ausnahme von der Regel des Baseline-Prozesses, dass nur drei Quellen eine Korrektur erlauben, und sie gilt nur für das Hinzufügen einer Warnung und das Anheben eines gespeicherten Schweregrads. Ein gespeicherter Schweregrad wird nur gesenkt, wenn drei unabhängige Quellen, davon mindestens eine verlässliche, den niedrigeren Wert stützen, jede Hauptquelle vollständig gelesen wurde, keine Quelle den gespeicherten oder einen höheren Wert nennt und weder Kinder noch Hunde noch Katzen `unknown` sind oder den Schweregrad `unknown` haben. Der eine gespeicherte Wert gilt für alle drei Gruppen, deshalb braucht jede davon, die `toxic` ist, ihre eigenen drei Quellen. Sonst bleibt er stehen, und der gefundene Wert wird daneben genannt. Eine Liste ohne Eintrag stützt keinen Wert.

Das dortige Datenmodell nimmt nicht alles auf, was dieser Prozess berichtet (im Quellcode gelesen am 2026-12-30):

| Hier berichtet | In `Toxicity` und `AllergenInfo` dort |
|----------------|--------------------|
| Status `unknown` für eine Gruppe | Keine Darstellung. `is_toxic_children`, `is_toxic_dogs` und `is_toxic_cats` sind Wahrheitswerte mit dem Standard `false` |
| Allergen `unknown` | Keine Darstellung. `contact_allergen` und `pollen_allergen` haben den Standard `false` |
| Weidetiere | Kein Feld |
| Schweregrad je Gruppe | Ein `severity` für alle Gruppen; der Vorschlag nennt den höchsten unter Kindern, Hunden und Katzen und daneben einen höheren für Weidetiere sowie jede Gruppe mit `toxic`, deren Schweregrad `unknown` ist |
| Grundlage und Herkunft | Kein Feld |

Ein Vorschlag, der eine Gruppe befüllt und eine andere `unknown` lässt, nennt deshalb die unbekannte Gruppe ausdrücklich, weil das gespeicherte `false` als Entwarnung gelesen würde. Das flache Feld `toxicity_severity` verwendet eine andere Skala (low, moderate, high) und wird nie auf diese oder von dieser abgebildet.

## Ausgabe und Grenzen

Der Bericht beginnt damit, was bei Verdacht auf eine Vergiftung zu tun ist: das Giftinformationszentrum anrufen oder, bei einem Tier, tierärztliche Hilfe holen, vor allem anderen. Er nennt keine Behandlung, keine Erste Hilfe, keine Menge und keine Wartezeit.

Dann je Art: der abgeglichene Name; eine Zeile je Gruppe mit Status, Grundlage, Schweregrad, Herkunft und Quellen; giftige Teile und Inhaltsstoffe; essbare Teile, die verwechselt werden könnten; Allergene; Widersprüche; Quellen, die nicht erreichbar waren; und der Vergleich mit dem Datensatz.

Der Bericht sagt, dass eine KI das Urteil aus den genannten Quellen zusammengestellt hat und dass es weder toxikologisch noch tierärztlich geprüft ist. Formulierungen wie „verifiziert“, „nachweislich unbedenklich“ oder „freigegeben“ kommen darin nicht vor.

## Anforderungen

- **MUSS [MUST]** Kinder, Hunde, Katzen und Weidetiere getrennt berichten und **DARF NICHT [MUST NOT]** einen Befund von einer Gruppe auf eine andere übertragen
- **MUSS [MUST]** einen fehlenden, als `null` gelieferten oder nicht belegten Wert als `unknown` berichten und **DARF NICHT [MUST NOT]** ihn als nicht giftig berichten
- **MUSS [MUST]** drei unabhängige Quellen verlangen, davon mindestens eine verlässliche, die den Gegenstand und die Gruppe nennen und die Pflanze harmlos nennen, und keine verlässliche oder stützende Quelle, die eine Gefahr berichtet, bevor `not toxic` berichtet wird
- **DARF NICHT [MUST NOT]** `not toxic` berichten, wenn sich eine Hauptquelle, die die Gruppe abdeckt, nicht vollständig lesen ließ, und **DARF NICHT [MUST NOT]** es berichten, wenn ein Titel, ein Textauszug aus Suchergebnissen oder eine ungelesene Seite einer verlässlichen Quelle über die Pflanze eine Gefahr offenlässt, **MUSS [MUST]** vor `not toxic` gezielt nach Gefahren suchen und **DARF NICHT [MUST NOT]** eine Zusammenfassung oder eine unvollständige Seite dafür zählen
- **MUSS [MUST]** `toxic` berichten, wenn eine verlässliche Quelle eine Gefahr für die Gruppe berichtet, und **MUSS [MUST]** es als `precautionary` kennzeichnen, sofern nicht drei unabhängige Quellen, davon mindestens eine verlässliche, jeweils eine Gefahr für den Gegenstand und die Gruppe berichten
- **DARF NICHT [MUST NOT]** eine Untersuchung auf ein einzelnes Gift oder einen Schluss aus fehlender Literatur für `not toxic` zählen
- **MUSS [MUST]** es sagen, wenn eine Gefahr auf einer allgemeinen Aussage beruht, die die Gruppe nicht nennt
- **MUSS [MUST]** eine Gefahr für eine einzelne Art, die auf einer Aussage über Gattung, Familie oder die Art einer Varietät beruht, als `genus level only`, `family level only` oder `species level only` kennzeichnen und **DARF NICHT [MUST NOT]** `not toxic` aus einer solchen Aussage ableiten
- **MUSS [MUST]** den Namen gegen akzeptierte Namen und Synonyme abgleichen, bevor eine Quelle zählt, und **DARF NICHT [MUST NOT]** eine Quelle zählen, die nur einen mehrdeutigen Trivialnamen nennt
- **MUSS [MUST]** für Weidetiere die Tiere mit und ohne Beleg nennen und **DARF NICHT [MUST NOT]** `not toxic` für sie berichten, solange nicht für Pferde und für Wiederkäuer jeweils drei unabhängige Quellen vorliegen
- **MUSS [MUST]** die Herkunft jedes Schweregrads als `graded` oder `derived` angeben und **MUSS [MUST]** den Schweregrad als `unknown` berichten, wenn die Quelle weder einen verwertbaren Grad noch Folgen beschreibt
- **MUSS [MUST]** den vorsichtigeren Schweregrad vorschlagen, wo Quellen abweichen, und **MUSS [MUST]** die abweichenden Werte mit ihren Quellen zeigen
- **DARF NICHT [MUST NOT]** einen niedrigeren Schweregrad als den gespeicherten vorschlagen, es sei denn, drei unabhängige Quellen, davon mindestens eine verlässliche, stützen ihn für jede Gruppe mit `toxic` unter Kindern, Hunden und Katzen, jede Hauptquelle wurde vollständig gelesen, keine Quelle nennt den gespeicherten oder einen höheren Wert, und weder Kinder noch Hunde noch Katzen sind `unknown` oder haben den Schweregrad `unknown`
- **MUSS [MUST]** giftige Teile nennen und **MUSS [MUST]** einen essbaren Teil nennen, der mit ihnen verwechselt werden könnte, ohne den Status zu ändern
- **MUSS [MUST]** Kontakt- und Pollenallergene getrennt von Vergiftung berichten
- **MUSS [MUST]** nur Seiten zitieren, die der Lauf geöffnet hat und die ihre Verfasser oder Herausgeber nennen, und **MUSS [MUST]** eine Quelle, die sich nicht öffnen ließ oder die abbrach, als nicht erreichbar oder unvollständig aufführen
- **MUSS [MUST]** vor allem anderen auf das Giftinformationszentrum oder tierärztliche Hilfe verweisen und **DARF NICHT [MUST NOT]** Behandlung, Erste Hilfe oder Mengen empfehlen
- **MUSS [MUST]** sagen, dass das Urteil von einer KI zusammengestellt und weder toxikologisch noch tierärztlich geprüft ist
- **DARF NICHT [MUST NOT]** eine Aussage zur Giftigkeit aus dem Gedächtnis treffen
- **DARF NICHT [MUST NOT]** ein zustandsänderndes Tool aufrufen; Korrekturen sind Vorschläge an `nolte/kamerplanter`
- **MUSS [MUST]** in einem Vorschlag jede Gruppe und jedes Allergen nennen, die `unknown` bleiben, weil das Zielmodell sie als `false` speichert, und **MUSS [MUST]** bei einem gespeicherten `false` sagen, dass es der Standardwert sein kann
- **SOLLTE [SHOULD]** mit dem wissenschaftlichen Namen und mit Trivialnamen auf Deutsch und Englisch suchen
- **SOLLTE [SHOULD]** mit dem Kamerplanter-Datensatz vergleichen, wenn er erreichbar ist, und **MUSS [MUST]** das Urteil fertigstellen, wenn er es nicht ist
- **KANN [MAY]** eine Quelle außerhalb der namentlichen Liste der verlässlichen Klasse verwenden, wenn sie vom gleichen Rang ist, und sagt dabei, warum sie gezählt wurde

## Akzeptanzkriterien

- [ ] Jede Art hat ein Ergebnis für alle vier Gruppen
- [ ] Kein Ergebnis lautet `not toxic` mit weniger als drei unabhängigen Quellen, die den Gegenstand und die Gruppe nennen, ohne eine verlässliche darunter, mit einer Hauptquelle für die Gruppe, die nicht vollständig gelesen wurde, mit einem ungelesenen Hinweis auf eine Gefahr oder ohne die Suche nach Gefahren
- [ ] Eine Art, zu der nichts gefunden wurde, ist in allen vier Gruppen `unknown`
- [ ] Jedes Ergebnis `toxic` zitiert mindestens eine verlässliche Quelle und trägt seine Grundlage
- [ ] Jeder Schweregrad trägt seine Herkunft, und ein abweichender Schweregrad wird mit seiner Quelle gezeigt
- [ ] Ein Ergebnis, das auf einer Aussage über Gattung, Familie oder übergeordnete Art oder auf einer Quelle beruht, die die Gruppe nicht nennt, sagt das
- [ ] Das Ergebnis für Weidetiere nennt die Tiere mit und ohne Beleg
- [ ] Allergene stehen getrennt vom Vergiftungsergebnis
- [ ] Der Bericht beginnt mit Giftinformationszentrum und tierärztlicher Hilfe und enthält keine Behandlungsratschläge
- [ ] Der Bericht sagt, dass er von einer KI zusammengestellt und nicht fachlich geprüft ist
- [ ] Jede zitierte Seite wurde während des Laufs geöffnet
- [ ] Ein Lauf ohne erreichbaren Server liefert trotzdem das Urteil und nennt den fehlenden Vergleich
- [ ] Kein Rezept unter dieser Spezifikation ruft ein zustandsänderndes Tool auf

## Offene Fragen

- Ob die Einordnung der Wirksamkeitsgrade von CliniTox in die Schweregradtabelle richtig ist. Sie ist eine technische Entscheidung, die zur Vorsicht neigt, und niemand aus der Toxikologie hat sie geprüft.
- Ob die Spalte der Folgen `moderate` und `severe` dort trennt, wo eine Fachperson es täte. Es gilt dieselbe Einschränkung.
- Ob die schwerste berichtete Folge zu wenig über den üblichen Verlauf sagt. Bei den ersten 21 Arten fielen die meisten Ergebnisse `toxic` auf `severe`, darunter auch solche, deren Quellen den schweren Verlauf als selten bezeichnen. Die Regel wurde für #123 bestätigt, und die Häufigkeit wird daneben berichtet.
- Wie `nolte/kamerplanter` künftig `unknown` je Gruppe und Weidetiere abbildet. Bis dahin gehen beide beim Speichern eines Vorschlags verloren.
- Was die laufende Referenzinstanz heute für `toxicity` liefert. Das Verhalten mit `null` wurde im Quellcode des Servers gelesen, die Instanz wurde nicht abgefragt.

## Quelle

- Issue [#123](https://github.com/nolte/kamerplanter-goose/issues/123) und [die dazu erhobenen Anforderungen](../../../project/requirements/issue-123-plant-toxicity-assess.md)
- BfR, *Bekanntmachung einer Liste besonders giftiger Gartenpflanzen und einheimischer Pflanzen in der freien Natur*, 19. Mai 2021, [BAnz AT 02.07.2021 B4](https://www.bundesanzeiger.de/pub/publication/cb9rFDxrsetJdU4RBZu/content/cb9rFDxrsetJdU4RBZu/BAnz%20AT%2002.07.2021%20B4.pdf): Kategorien 2 und 3 und ihre Definitionen
- CliniTox, Universität Zürich, [Erläuterungen zu den Graden](https://www.vetpharm.uzh.ch/GIFTDB/PFLANZEN/pfl_erl.htm)
- Informationszentrale gegen Vergiftungen Bonn, [Pflanzenliste](https://gizbonn.de/giftzentrale-bonn/pflanzen)
- ASPCA Animal Poison Control, [giftige und ungiftige Pflanzen](https://www.aspca.org/pet-care/animal-poison-control/toxic-and-non-toxic-plants), mit je einer Liste auf einer Seite für [Hunde](https://www.aspca.org/pet-care/animal-poison-control/dogs-plant-list), [Katzen](https://www.aspca.org/pet-care/animal-poison-control/cats-plant-list) und [Pferde](https://www.aspca.org/pet-care/animal-poison-control/horse-plant-list)
- `nolte/kamerplanter` bei `cbb627772`: `src/backend/app/domain/models/species.py` (`Toxicity`, `AllergenInfo`), `src/backend/app/common/enums.py` (`ToxicitySeverity`), `src/backend/app/mcp_server/tools/species.py` (`SAFETY_CRITICAL_FIELDS`)
- Begleitprozess: [Überprüfung der Speziesbaseline](../species-baseline-verification/de.md)
- Rezeptmechanik: [das Goose-Rezept-Projektmuster](../../goose/recipe-project-pattern/de.md)
