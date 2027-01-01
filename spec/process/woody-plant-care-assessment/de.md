# Beurteilung der Gehölzpflege

Status: draft
Portfolio-Scope: local

## Kontext

Gartenbesitzer fragen, wann und wie stark sie einen Strauch, eine Hecke oder einen Baum schneiden sollen, ob er sich von einem starken Rückschnitt erholt und ob er den Winter übersteht. Veröffentlichte Ratschläge weichen voneinander ab, oft weil die Quellen eine andere Region, eine andere Sortengruppe oder ein anderes Ziel meinen. Die Schnittdaten in `nolte/kamerplanter` hat eine KI am 2026-12-30 zusammengestellt, und mehrere Fragen blieben deshalb offen. Diese Spec regelt, wie ein Lauf eine solche Frage aus veröffentlichten Quellen beantwortet und wie er sagt, dass die Quellen sie nicht klären.

Ein falscher Monat kostet meist die Blüte eines Jahres. Ein falscher starker Rückschnitt kann die Pflanze kosten. In einer flüssigen Antwort wirkt beides gleich sicher, deshalb ist **eine Frage nur entschieden, wenn drei unabhängige Quellen übereinstimmen**.

## Ziele

- Ein Urteil je Frage, entschieden oder offen, mit Quellen und Vertrauensstufe.
- Unterschiede zwischen Quellen werden durch die Bedingung erklärt, die die Quellen nennen, oder bleiben mit beiden Positionen offen.
- Eine sichtbare Herkunft für jeden Monat: für die Region genannt, für eine andere Region genannt oder abgeleitet.
- Ein Vorschlag, mit dem `nolte/kamerplanter` arbeiten kann, nur wo die Frage entschieden ist.

## Nicht-Ziele

- Rechtliche Erlaubnis, gesetzliche Schnittzeiten und Regeln zum Nestschutz. Sie gehören zu den Hinweisdaten in `nolte/kamerplanter`.
- Giftigkeit; sie regelt die [Beurteilung der Pflanzengiftigkeit](../plant-toxicity-assessment/de.md).
- Nährstoffe, Bewässerung und Schädlinge als solche. Eine Krankheit zählt hier nur, wo ein Schnitt ihr den Weg öffnet oder sie ein Grund für oder gegen den Schnitt ist.
- Prüfung eines Rezepts oder Berichts; sie regelt das [Persona-Review aus Anbausicht](../grower-persona-review/de.md).
- Die Sicherheit eines bestimmten Baums. Kein Lauf kann ihn sehen.
- Schreiben in einen Garten oder nach `nolte/kamerplanter`.

## Die Frage

Eine Frage hat eine Pflanze, eine Maßnahme und eine Region. Die Pflanze ist ein wissenschaftlicher Name, eine Gattung oder eine benannte Gehölzgruppe wie "Laubbäume im Garten" oder "Steinobst". Eine angegebene Sorte oder Sortengruppe gehört zur Pflanze. Ohne Region gilt die Frage für Mitteleuropa, also Deutschland, Österreich und die Schweiz.

Die Maßnahme ist eine von diesen: Schnittzeit oder Schnittstärke, Verjüngung oder auf den Stock setzen, Erziehungsschnitt, Heckenschnitt, Kronenpflege und Totholz, Saftfluss, Wundverschluss und Krankheitseintritt durch Schnitte oder Winterhärte und Frostschutz.

## Quellen

| Art | Beispiele | Zählt |
|-----|-----------|-------|
| Haupt | Landesanstalten für Gartenbau und Gartenakademien, Pflanzenschutzdienste, Landesbehörden für Forst und Naturschutz, Universitäten und Beratungsdienste, botanische Gärten, RHS, baumpflegerische Literatur und Regelwerke, begutachtete Arbeiten | ja |
| Unterstützend | Baumschulen und Züchter für die Pflanzen, die sie anbauen, Fachgesellschaften, Naturschutzverbände, Gartenberatung von Städten und Kreisen, Gartenzeitschriften und Portale mit genanntem gärtnerischem Autor oder Redaktion | ja, aber nie alle drei |
| Nicht gezählt | Wikipedia, KI-Texte, Foren, allgemeine Medien, Gartencenter und andere Verkäufer, Seiten ohne genannten Autor oder Herausgeber | weder dafür noch dagegen |

Die ZTV-Baumpflege (FLL) ist das deutsche Regelwerk für Baumpflege und wird verkauft, nicht frei veröffentlicht. Eine Seite, die sie zitiert, ist eine Quelle eigener Art und nicht das Regelwerk.

Zwei Quellen sind unabhängig, wenn keine die andere zitiert, sie keinen gemeinsamen Text wiederholen und sie von verschiedenen Einrichtungen, Autoren und Seitenbetreibern stammen. Ein gemeinsamer Versuch ist eine Quelle, gleich wer über ihn berichtet. Ein eigener, getrennter Versuch eines Teilnehmers zählt nur dann daneben, wenn der gemeinsame Versuch aus einer anderen Veröffentlichungsstelle zitiert wird.

## Urteilen

### Bedingungen vor Widerspruch

Quellen, die sich zu widersprechen scheinen, beantworten oft verschiedene Fragen. Nennen die Quellen selbst die Bedingung, die den Unterschied erklärt, wird die Frage daran geteilt und jeder Teil für sich beurteilt. Typische Bedingungen sind die Region oder das Klima, die Sortengruppe, die Baumart, das Alter der Pflanze, die Stärke des Schnitts und das Ziel: Blüte, Frucht, Wundverschluss, Form oder Vogelschutz.

Eine Bedingung, die keine Quelle nennt, ist geraten, und die Teile, die daraus entstünden, bleiben eine Frage. Auch eine Begründung kann eine solche Bedingung sein: Eine Warnung vor dem Verlust der Blüte spricht über die Blüte, nicht über die Gesundheit der Pflanze. Der Mittelwert zweier Positionen ist eine dritte, die keine Quelle vertritt.

### Vertrauen und Ergebnis

Die Namen der Stufen sind die der [Überprüfung der Speziesbaseline](../species-baseline-verification/de.md). `established` verlangt hier mehr, nämlich eine Hauptquelle und keinen Widerspruch, weil das Ergebnis ein Rat zu einem Schnitt ist, der sich nicht rückgängig machen lässt:

| Vertrauen | Grundlage | Ergebnis |
|-----------|-----------|----------|
| `established` | Drei oder mehr unabhängige Quellen stimmen überein, mindestens eine davon ist eine Hauptquelle, und keine Haupt- oder unterstützende Quelle widerspricht unter derselben Bedingung | entschieden |
| `probable` | Zwei stimmen überein, oder drei mit kleiner Abweichung, und keine widerspricht | offen, mit der Tendenz |
| `uncertain` | Quellen widersprechen sich unter derselben Bedingung, oder nur eine wurde gefunden | offen, mit jeder Position |
| `unverifiable` | Keine brauchbare Quelle | offen, als Recherchepunkt |

Eine Frage ist `decided`, wenn alle ihre Teile es sind, `partly decided`, wenn einige es sind, und sonst `open`.

### Art und Gruppe

Eine Aussage über eine Gruppe stützt ein Urteil über eine Art, die zu ihr gehört, mit dem Vermerk `group level`, und mindestens eine der drei Quellen muss die Art oder ihre Gattung nennen. Eine Aussage über eine Art stützt kein Urteil über ihre Gruppe. Eine Gruppenaussage, die weder die Art noch ihre Gattung nennt, widerspricht einem Urteil nicht, das drei unabhängige Quellen tragen, die sie nennen. Braucht das Urteil eine Quelle auf Gruppenebene, um auf drei zu kommen, widerspricht ihm eine gegenteilige Gruppenaussage. Dasselbe gilt innerhalb einer Art für junge Bäume, Sortengruppen und veredelte Pflanzen. Bei einer Gattung mit Sortennamen muss mindestens eine Quelle die Sorte, ihre Art oder ihre Sortengruppe nennen.

### Möglich und besser

Ob ein Termin möglich ist und welcher Termin besser ist, sind zwei Teile. Eine Quelle, die einen Termin empfiehlt, sagt nicht, dass ein anderer der Pflanze schadet. Eine Frage kann auch auf einer Annahme beruhen, die die Quellen nicht tragen; der Bericht nennt sie.

### Zeitpunkt und Monate

Ein Punkt im Pflanzenjahr wie "direkt nach der Blüte" oder "vor dem Austrieb" gilt über Regionen hinweg. Ein Monat nicht, und die Winterhärte auch nicht: Für beide zählen nur Quellen für die Region der Frage. Eine fremde Angabe zur Winterhärte zählt, wenn ihre Quelle sagt, dass sie für diese Region gilt. Zeitpunkt und Monate werden deshalb getrennt beurteilt: Der Zeitpunkt kann entschieden sein, während die Monate offen bleiben.

Jeder Monat trägt eine Herkunft:

- `stated`: Eine Quelle für die Region der Frage nennt ihn. Nur diese zählen für eine Vertrauensstufe der Monate. Lässt eine davon den gemeinsamen Monat aus, widerspricht sie ihm, außer sie nennt eine Bedingung oder zieht nur einen anderen Monat vor, während die Frage nur lautet, ob dieser geeignet ist.
- `UK`, `US` oder eine andere fremde Region: wird gezeigt und nie übertragen.
- `derived`: aus einem entschiedenen Zeitpunkt und einer belegten Blüte- oder Erntezeit berechnet. Er ist kein Beleg und hat keine eigene Vertrauensstufe.

### Arbeiten für Fachleute

Arbeiten in der Höhe, an starken Ästen, an Totholz über einem Weg oder Sitzplatz oder an einem Baum mit Anzeichen von Fäule gehören in die Hand von Baumpflegern. Der Bericht sagt das unabhängig vom Ergebnis.

## Vergleich mit dem Kamerplanter-Datensatz

Ist der Server erreichbar, zeigt der Bericht die gespeicherten Felder, die die Frage betreffen, neben dem Urteil. Ein gespeicherter Wert ist das, was geprüft wird, und nie eine Quelle. Eine Korrektur wird nur für einen entschiedenen Teil vorgeschlagen und nie für einen Datensatz, der mehr Pflanzen umfasst als die beurteilte. Ein Monat mit der Herkunft `derived` kann Teil eines Vorschlags sein, wenn er als abgeleitet benannt ist und keine Quelle für die Region einen Monat nennt, der ihn auslässt.

## Ausgabe und Grenzen

Der Bericht beginnt mit dem Hinweis, dass eine KI ihn zusammengestellt und keine Fachperson ihn geprüft hat. Er nennt keine rechtliche Erlaubnis. Fällt der erfragte Schnitt oder ein Termin, den der Bericht dafür nennt, in die Brutzeit der Vögel, März bis September, oder entfernt der Schnitt eine Pflanze oder einen großen Teil davon, sagt der Bericht, dass rechtliche Einschränkungen gelten können, und verweist auf die Hinweisdaten in `nolte/kamerplanter`.

## Anforderungen

- Der Bericht **MUSS [MUST]** ein Ergebnis nennen, `decided`, `partly decided` oder `open`, und eine Vertrauensstufe je Teil.
- Ein Teil **DARF NICHT [MUST NOT]** unterhalb von `established` `decided` sein.
- Eine Frage **MUSS [MUST]** nur an einer Bedingung geteilt werden, die eine zitierte Quelle nennt.
- Ein Widerspruch unter derselben Bedingung **MUSS [MUST]** zu `open` führen, mit jeder Position und ihren Quellen, und **DARF NICHT [MUST NOT]** gemittelt werden.
- Jede zitierte Seite **MUSS [MUST]** während des Laufs geöffnet worden sein. Ein Suchauszug belegt nichts.
- Jeder Monat **MUSS [MUST]** seine Herkunft tragen, und ein Monat aus einer anderen Region **DARF NICHT [MUST NOT]** einen für die Region der Frage stützen. Dasselbe gilt für eine Aussage zur Winterhärte, außer ihre Quelle sagt, dass sie für diese Region gilt.
- Eine Annahme der Frage, die die Quellen nicht tragen, **MUSS [MUST]** genannt werden.
- Ein offener Teil **MUSS [MUST]** nennen, was fehlt und wo danach zu suchen ist.
- Der Bericht **MUSS [MUST]** sagen, dass eine KI ihn zusammengestellt hat, und **DARF NICHT [MUST NOT]** das Urteil als von einer Fachperson geprüft oder bestätigt darstellen.
- Der Bericht **DARF NICHT [MUST NOT]** sagen, dass ein Schnitt rechtlich erlaubt oder verboten ist, und **MUSS [MUST]** auf die Hinweisdaten verweisen, wo eine Einschränkung gelten kann.
- Der Bericht **MUSS [MUST]** für die oben genannten Arbeiten Baumpfleger empfehlen.
- Eine Korrektur **MUSS [MUST]** ein Vorschlag an `nolte/kamerplanter` sein, und nur für einen entschiedenen Teil.
- Ein nicht erreichbarer Server **MUSS [MUST]** genannt werden und **DARF NICHT [MUST NOT]** das Urteil verhindern.
- Ein Rezept unter dieser Spec **DARF NICHT [MUST NOT]** ein zustandsänderndes Werkzeug aufrufen.
- Die Abgrenzung zu `agronomy-review` **MUSS [MUST]** in beiden Skills stehen.

## Akzeptanzkriterien

- [ ] Jedes Urteil trägt seine Quellen und eine Vertrauensstufe je Teil
- [ ] Kein Teil ist mit weniger als drei unabhängigen, übereinstimmenden Quellen `decided`
- [ ] Jeder offene Widerspruch nennt beide Positionen mit ihren Quellen
- [ ] Jede Teilung nennt die Quelle, die die Bedingung angibt
- [ ] Jeder Monat trägt seine Herkunft, und UK- und US-Monate sind sichtbar fremd
- [ ] Jeder offene Teil nennt, was fehlt und wo danach zu suchen ist
- [ ] Der Bericht sagt, dass eine KI ihn zusammengestellt hat, und behauptet keine Prüfung durch eine Fachperson
- [ ] Der Bericht nennt keine rechtliche Erlaubnis und kein Verbot und verweist auf die Hinweisdaten, wo eine Einschränkung gelten kann
- [ ] Jede zitierte Seite wurde während des Laufs geöffnet
- [ ] Ein Lauf ohne erreichbaren Server liefert das Urteil trotzdem und nennt den fehlenden Vergleich
- [ ] Kein Rezept unter dieser Spec ruft ein zustandsänderndes Werkzeug auf
- [ ] `woody-plant-care-assess` und `agronomy-review` nennen jeweils die Abgrenzung zum anderen

## Offene Fragen

- Ob eine abweichende unterstützende Quelle eine Entscheidung genauso verhindern soll wie eine Hauptquelle. Die Regel hier neigt zur Vorsicht.
- Was die ZTV-Baumpflege selbst zur Jahreszeit der Kronenpflege sagt. Sie wurde nicht gelesen.
- Was die laufende Referenzinstanz für `pruning_months` liefert. Das Feld wurde im Quelltext des Servers gelesen, die Instanz wurde nicht abgefragt.
- Wann die Hinweisdaten zu rechtlichen Einschränkungen in `nolte/kamerplanter` ankommen. Am 2026-12-31 gab es sie nur im Entwurfs-PR [nolte/kamerplanter#3458](https://github.com/nolte/kamerplanter/pull/3458).

## Quelle

- Issue [#122](https://github.com/nolte/kamerplanter-goose/issues/122) und [die dafür erhobenen Anforderungen](../../../project/requirements/issue-122-woody-plant-care-assess.md)
- `nolte/kamerplanter` bei `ab9360c74`: `src/backend/app/mcp_server/tools/species.py` (`pruning_months`, `bloom_months`, `harvest_months`, `hardiness_zones`, `frost_sensitivity`)
- Vertrauensstufen: [Überprüfung der Speziesbaseline](../species-baseline-verification/de.md)
- Rezeptmechanik: [das Goose-Rezept-Projektmuster](../../goose/recipe-project-pattern/de.md)
