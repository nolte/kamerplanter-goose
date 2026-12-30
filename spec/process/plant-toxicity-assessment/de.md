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

Bevor eine Quelle zählt, wird der Name abgeglichen: Der akzeptierte Name und seine Synonyme werden in einer taxonomischen Quelle nachgeschlagen (POWO/WCVP oder gleichwertig), und eine Quelle, die ein Synonym verwendet, zählt für die Art, wobei das Synonym vermerkt wird. Eine Quelle, die nur einen Trivialnamen nennt, zählt nur, wenn sie auch zeigt, welche Art sie meint.

| Die Quelle nennt | Gegenstand ist ein Gattungseintrag (`spp.`) | Gegenstand ist eine einzelne Art |
|------------------|---------------------------------------------|----------------------------------|
| Die Art oder ein Synonym | Beleg nur für diese Art, als solcher benannt; eine Gefahr trägt außerdem eine Vorsichtswarnung für die Gattung | Zählt voll |
| Die Gattung | Zählt voll | Gefahr: Vorsichtswarnung mit der Kennzeichnung `genus level only`. Keine Gefahr: zählt nicht |
| Eine andere Art der Gattung | Wie in der ersten Zeile | Zählt nicht |

## Gruppen

Die vier Gruppen werden getrennt beurteilt, und nichts wird von einer auf eine andere übertragen. Eine Pflanze kann für einen Hund harmlos und für eine Katze tödlich sein.

- **Kinder.** Eine Aussage über Menschen allgemein trägt eine Gefahr für Kinder. Sie trägt „nicht giftig“ für Kinder nur, wenn die Quelle Kinder anspricht.
- **Hunde** und **Katzen.** Eine Aussage über „Haustiere“ trägt eine Gefahr für beide. Sie trägt „nicht giftig“ für keines von beiden.
- **Weidetiere.** Ein Ergebnis mit dem vorsichtigsten gefundenen Wert. Es nennt die Tiere, für die der Wert belegt ist, und die ohne Beleg. „Nicht giftig“ verlangt Belege für Pferde **und** Wiederkäuer.

## Quellen

| Klasse | Quellen | Was sie trägt |
|--------|---------|---------------|
| Verlässlich | Giftinformationszentren; BfR; die Datenbank CliniTox der Universität Zürich; die Pflanzenliste des ASPCA Animal Poison Control; tiermedizinische Fakultäten; die MSD/Merck-Handbücher; begutachtete toxikologische Literatur | Eine genügt für eine Warnung; zählt zu den dreien für „nicht giftig“ |
| Stützend | Beratungsdienste von Universitäten, botanische Gärten, RHS | Zählt zu den dreien für „nicht giftig“; allein ein Hinweis, der als Bemerkung berichtet wird |
| Nie ausreichend | Wikipedia, KI-erzeugter Text, Shops, Gartenportale, Foren und Textauszüge aus Suchergebnissen | Nichts |

Eine Quelle vom gleichen Rang wie die verlässliche Klasse ist eine Stelle, deren Aufgabe Vergiftungen bei Menschen oder Tieren sind, oder eine Veröffentlichung, die begutachtet wurde. Der Bericht sagt, warum eine solche Quelle gezählt wurde.

**Eine Seite zählt nur, wenn der Lauf sie geöffnet hat.** Ein Suchergebnis zeigt, dass eine Seite existiert. Eine Seite, die sich nicht öffnen ließ, wird als nicht erreichbar aufgeführt und trägt nichts.

**Unabhängig** heißt, dass die Quellen einander nicht zitieren. Zwei Seiten, die dieselbe Liste anführen, sind eine Quelle.

### Was die wichtigsten Quellen abdecken

Gelesen am 2026-12-30 über einfache HTTP-Anfragen:

- **BfR-Liste besonders giftiger Gartenpflanzen** (Bundesanzeiger, BAnz AT 02.07.2021 B4). Für Kleinkinder. Sie führt nur Pflanzen auf, die mittelschwere oder schwere Vergiftungen auslösen können; eine Pflanze, die dort fehlt, ist deshalb nicht harmlos.
- **Informationszentrale gegen Vergiftungen Bonn**, Pflanzenliste. Für Menschen, mit einem Grad je Pflanze, viele Einträge auf Gattungsebene.
- **CliniTox**, eine Seite je Pflanze oder Gattung. Für Tiere, mit einem Grad je Art und Anmerkungen zu einzelnen Tierarten.
- **ASPCA-Pflanzenliste**. Für Hunde, Katzen und Pferde. Sie sagt über sich selbst, dass sie nicht vollständig ist. Die Adressen sind nach `/pet-care/animal-poison-control/` umgezogen; ein älterer Pfad antwortete mit `404`.

## Status

| Status | Bedingung |
|--------|-----------|
| `toxic` | Mindestens eine verlässliche Quelle berichtet eine Gefahr für diesen Gegenstand und diese Gruppe |
| `not toxic` | Drei unabhängige Quellen nennen den Gegenstand und die Gruppe und berichten keine Gefahr, und keine verlässliche Quelle berichtet eine |
| `unknown` | Alles andere, auch ein fehlender Wert, eine nicht erreichbare Quelle und eine oder zwei Quellen, die keine Gefahr berichten |

Ein Status `toxic` trägt seine Grundlage: `corroborated`, wenn drei unabhängige Quellen die Gefahr berichten, sonst `precautionary`. **Eine Vorsichtswarnung ist eine Warnung**, kein schwächerer Status, und der Bericht formuliert sie nie als Verdacht, den man übergehen kann.

Berichtet eine verlässliche Quelle eine Gefahr und andere berichten keine, ist der Status `toxic`, und der Widerspruch wird gezeigt.

Essbare Teile ändern den Status nicht. Rhabarber ist `toxic` mit der Blattspreite als giftigem Teil, und der essbare Stiel wird daneben genannt.

## Schweregrad

Die Skala ist die von Kamerplanter: `none`, `mild`, `moderate`, `severe`. `none` wird nur zusammen mit `not toxic` verwendet. Der Schweregrad gilt für eine Gruppe; er wird nie für die Pflanze als Ganzes angegeben.

Jeder Schweregrad trägt seine Herkunft:

- **`graded`** — eine Quelle hat die Folgen für diese Gruppe eingestuft, und die Tabelle unten übersetzt ihre Skala.
- **`derived`** — eine solche Einstufung fehlt, und dieser Prozess hat die berichteten Folgen oder die berichtete Wirksamkeit in die Tabelle eingeordnet. Das ist die eigene Lesart des Laufs, und der Bericht sagt das.

| Schweregrad | Berichtete Folgen in der Gruppe | BfR-Kategorie | Bonner Grad | CliniTox-Grad, immer `derived` |
|-------------|---------------------------------|---------------|-------------|--------------------------------|
| `severe` | Tod, Organversagen, Herzrhythmusstörung, Atemversagen, Krampfanfälle, Koma | 3 | sehr giftig | stark giftig, sehr stark giftig |
| `moderate` | Anhaltendes Erbrechen oder anhaltender Durchfall, ausgeprägte Schwäche, Zittern, Ataxie oder andere Folgen, die fachliche Versorgung erforderten | 2 | giftig | giftig |
| `mild` | Kurz anhaltende Reizung von Mund, Haut oder Darm | — | gering giftig | schwach giftig |
| `unknown` | Die Quelle sagt nur „giftig“ | — | — | — |

Ein Grad, der zwei Zeilen umfasst, nimmt die höhere. CliniTox stuft ein, **wie wenig von der Pflanze Symptome auslöst**, nicht wie schwer sie sind; deshalb ist sein Grad immer `derived`. Beschreibt dieselbe Seite auch Folgen, entscheiden die Folgen, und der Grad wird daneben berichtet.

Führen Quellen zu unterschiedlichen Schweregraden, wird der vorsichtigere vorgeschlagen und jeder abweichende Wert mit seiner Quelle gezeigt.

Ein Grad mit einer Bedingung („in Ausnahmefällen“, „nur bei gewissen Tieren“, „nur die Samen in großen Mengen“) behält seine Bedingung im Bericht.

## Allergene

Kontakt- und Pollenallergene stehen in eigenen Zeilen, jeweils `yes`, `no` oder `unknown`, mit Quellen. Sie ändern weder Status noch Schweregrad einer Gruppe. Hautreizung durch einen giftigen Saft ist eine Vergiftungsfolge und gehört zum Status; eine Allergie ist eine Sensibilisierung einzelner Menschen und gehört hierher. Die Regel, dass fehlende Daten `unknown` sind, gilt unverändert, und `no` braucht dieselben drei Quellen wie `not toxic`.

## Vergleich mit dem Kamerplanter-Datensatz

Der Vergleich ist optional. Ist der Server erreichbar und die Art im Katalog, zeigt der Bericht die gespeicherten Werte `toxicity` und `allergen_info` neben dem Urteil. Andernfalls ist das Urteil ohne sie vollständig, und der Bericht nennt den Grund: Server nicht erreichbar oder Art nicht im Katalog.

Ein gespeicherter Wert ist keine Quelle. Er ist das, was geprüft wird, und zählt nie für einen Status.

Ein `toxicity` mit dem Wert `null` und ein fehlendes bedeuten beide „keine Daten“. Der Server liefert es seit `nolte/kamerplanter`-Commit `3652cee4b` vom 2026-08-08 als ausdrückliches `null`; ein älterer Server lässt es weg.

Ein Vorschlag richtet sich an `nolte/kamerplanter` und folgt der Ungleichheit: Eine Gefahr darf aus einer verlässlichen Quelle vorgeschlagen werden und wird als `precautionary` gekennzeichnet; eine gespeicherte Gefahr zu entfernen verlangt die volle Bedingung für `not toxic`. Das ist die Ausnahme von der Regel des Baseline-Prozesses, dass nur drei Quellen eine Korrektur erlauben, und sie gilt nur für das Hinzufügen einer Warnung.

Das dortige Datenmodell nimmt nicht alles auf, was dieser Prozess berichtet (im Quellcode gelesen am 2026-12-30):

| Hier berichtet | In `Toxicity` dort |
|----------------|--------------------|
| Status `unknown` für eine Gruppe | Keine Darstellung. `is_toxic_children`, `is_toxic_dogs` und `is_toxic_cats` sind Wahrheitswerte mit dem Standard `false` |
| Weidetiere | Kein Feld |
| Schweregrad je Gruppe | Ein `severity` für alle Gruppen; der Vorschlag nennt den höchsten |
| Grundlage und Herkunft | Kein Feld |

Ein Vorschlag, der eine Gruppe befüllt und eine andere `unknown` lässt, nennt deshalb die unbekannte Gruppe ausdrücklich, weil das gespeicherte `false` als Entwarnung gelesen würde. Das flache Feld `toxicity_severity` verwendet eine andere Skala (low, moderate, high) und wird nie auf diese oder von dieser abgebildet.

## Ausgabe und Grenzen

Der Bericht beginnt damit, was bei Verdacht auf eine Vergiftung zu tun ist: das Giftinformationszentrum anrufen oder, bei einem Tier, tierärztliche Hilfe holen, vor allem anderen. Er nennt keine Behandlung, keine Erste Hilfe, keine Menge und keine Wartezeit.

Dann je Art: der abgeglichene Name; eine Zeile je Gruppe mit Status, Grundlage, Schweregrad, Herkunft und Quellen; giftige Teile und Inhaltsstoffe; essbare Teile, die verwechselt werden könnten; Allergene; Widersprüche; Quellen, die nicht erreichbar waren; und der Vergleich mit dem Datensatz.

Der Bericht sagt, dass eine KI das Urteil aus den genannten Quellen zusammengestellt hat und dass es weder toxikologisch noch tierärztlich geprüft ist. Formulierungen wie „verifiziert“, „nachweislich unbedenklich“ oder „freigegeben“ kommen darin nicht vor.

## Anforderungen

- **MUSS [MUST]** Kinder, Hunde, Katzen und Weidetiere getrennt berichten und **DARF NICHT [MUST NOT]** einen Befund von einer Gruppe auf eine andere übertragen
- **MUSS [MUST]** einen fehlenden, mit `null` befüllten oder nicht belegten Wert als `unknown` berichten und **DARF NICHT [MUST NOT]** ihn als nicht giftig berichten
- **MUSS [MUST]** drei unabhängige Quellen verlangen, die den Gegenstand und die Gruppe nennen, und keine verlässliche Quelle, die eine Gefahr berichtet, bevor `not toxic` berichtet wird
- **MUSS [MUST]** `toxic` berichten, wenn eine verlässliche Quelle eine Gefahr für die Gruppe berichtet, und **MUSS [MUST]** es unterhalb von drei unabhängigen Quellen als `precautionary` kennzeichnen
- **MUSS [MUST]** eine Gefahr für eine einzelne Art, die auf einer Gattungsaussage beruht, als `genus level only` kennzeichnen und **DARF NICHT [MUST NOT]** `not toxic` für eine einzelne Art aus einer Gattungsaussage ableiten
- **MUSS [MUST]** den Namen gegen akzeptierte Namen und Synonyme abgleichen, bevor eine Quelle zählt, und **DARF NICHT [MUST NOT]** eine Quelle zählen, die nur einen mehrdeutigen Trivialnamen nennt
- **MUSS [MUST]** für Weidetiere die Tiere mit und ohne Beleg nennen und **DARF NICHT [MUST NOT]** `not toxic` für sie berichten, ohne Belege für Pferde und Wiederkäuer zu haben
- **MUSS [MUST]** die Herkunft jedes Schweregrads als `graded` oder `derived` angeben und **MUSS [MUST]** den Schweregrad als `unknown` berichten, wenn die Quelle weder einen Grad noch Folgen beschreibt
- **MUSS [MUST]** den vorsichtigeren Schweregrad vorschlagen, wo Quellen abweichen, und **MUSS [MUST]** die abweichenden Werte mit ihren Quellen zeigen
- **MUSS [MUST]** giftige Teile nennen und **MUSS [MUST]** einen essbaren Teil nennen, der mit ihnen verwechselt werden könnte, ohne den Status zu ändern
- **MUSS [MUST]** Kontakt- und Pollenallergene getrennt von Vergiftung berichten
- **MUSS [MUST]** nur Seiten zitieren, die der Lauf geöffnet hat, und **MUSS [MUST]** eine Quelle, die sich nicht öffnen ließ, als nicht erreichbar aufführen
- **MUSS [MUST]** vor allem anderen auf das Giftinformationszentrum oder tierärztliche Hilfe verweisen und **DARF NICHT [MUST NOT]** Behandlung, Erste Hilfe oder Mengen empfehlen
- **MUSS [MUST]** sagen, dass das Urteil von einer KI zusammengestellt und weder toxikologisch noch tierärztlich geprüft ist
- **DARF NICHT [MUST NOT]** eine Aussage zur Giftigkeit aus dem Gedächtnis treffen
- **DARF NICHT [MUST NOT]** ein zustandsänderndes Tool aufrufen; Korrekturen sind Vorschläge an `nolte/kamerplanter`
- **MUSS [MUST]** in einem Vorschlag jede Gruppe nennen, die `unknown` bleibt, weil das Zielmodell sie als `false` speichert
- **SOLLTE [SHOULD]** mit dem wissenschaftlichen Namen und mit Trivialnamen auf Deutsch und Englisch suchen
- **SOLLTE [SHOULD]** mit dem Kamerplanter-Datensatz vergleichen, wenn er erreichbar ist, und **MUSS [MUST]** das Urteil fertigstellen, wenn er es nicht ist
- **KANN [MAY]** eine Quelle außerhalb der namentlichen Liste der verlässlichen Klasse verwenden, wenn sie vom gleichen Rang ist, und sagt dabei, warum sie gezählt wurde

## Akzeptanzkriterien

- [ ] Jede Art hat ein Ergebnis für alle vier Gruppen
- [ ] Kein Ergebnis lautet `not toxic` mit weniger als drei unabhängigen Quellen, die den Gegenstand und die Gruppe nennen
- [ ] Eine Art, zu der nichts gefunden wurde, ist in allen vier Gruppen `unknown`
- [ ] Jedes Ergebnis `toxic` zitiert mindestens eine verlässliche Quelle und trägt seine Grundlage
- [ ] Jeder Schweregrad trägt seine Herkunft, und ein abweichender Schweregrad wird mit seiner Quelle gezeigt
- [ ] Ein Artergebnis, das auf einer Gattungsaussage beruht, sagt das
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
- Wie `nolte/kamerplanter` künftig `unknown` je Gruppe und Weidetiere abbildet. Bis dahin gehen beide beim Speichern eines Vorschlags verloren.
- Was die laufende Referenzinstanz heute für `toxicity` liefert. Das Verhalten mit `null` wurde im Quellcode des Servers gelesen, die Instanz wurde nicht abgefragt.

## Quelle

- Issue [#123](https://github.com/nolte/kamerplanter-goose/issues/123) und [die dazu erhobenen Anforderungen](../../../project/requirements/issue-123-plant-toxicity-assess.md)
- BfR, *Bekanntmachung einer Liste besonders giftiger Gartenpflanzen und einheimischer Pflanzen in der freien Natur*, 19. Mai 2021, [BAnz AT 02.07.2021 B4](https://www.bundesanzeiger.de/pub/publication/cb9rFDxrsetJdU4RBZu/content/cb9rFDxrsetJdU4RBZu/BAnz%20AT%2002.07.2021%20B4.pdf): Kategorien 2 und 3 und ihre Definitionen
- CliniTox, Universität Zürich, [Erläuterungen zu den Graden](https://www.vetpharm.uzh.ch/GIFTDB/PFLANZEN/pfl_erl.htm)
- Informationszentrale gegen Vergiftungen Bonn, [Pflanzenliste](https://gizbonn.de/giftzentrale-bonn/pflanzen)
- ASPCA Animal Poison Control, [giftige und ungiftige Pflanzen](https://www.aspca.org/pet-care/animal-poison-control/toxic-and-non-toxic-plants)
- `nolte/kamerplanter` bei `cbb627772`: `src/backend/app/domain/models/species.py` (`Toxicity`, `AllergenInfo`), `src/backend/app/common/enums.py` (`ToxicitySeverity`), `src/backend/app/mcp_server/tools/species.py` (`SAFETY_CRITICAL_FIELDS`)
- Begleitprozess: [Überprüfung der Speziesbaseline](../species-baseline-verification/de.md)
- Rezeptmechanik: [das Goose-Rezept-Projektmuster](../../goose/recipe-project-pattern/de.md)
