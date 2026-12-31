---
title: Giftigkeitsprüfung
audience: [plant-owner, maintainer]
content_mode: how-to
track: user-docs
last_updated: 2026-12-30
---

# Giftigkeitsprüfung

!!! danger "Bei Verdacht auf eine Vergiftung"

    Ruf jetzt dein Giftinformationszentrum an oder hole bei einem Tier tierärztliche Hilfe. Starte nicht zuerst diesen Lauf.

`plant-toxicity-check` schlägt eine oder mehrere Pflanzenarten in Quellen der Giftberatung und der Tiermedizin nach. Je Art sagt der Lauf, ob die Pflanze für Kinder, Hunde, Katzen und Weidetiere giftig ist, wie stark, und welche Quelle das sagt.

Eine KI stellt das Ergebnis zusammen. Niemand aus der Toxikologie oder Tiermedizin prüft es. Es enthält keine Behandlungsratschläge.

Dieser Lauf **liest nur**. Eine vorgeschlagene Korrektur richtet sich an [nolte/kamerplanter](https://github.com/nolte/kamerplanter), damit ein Mensch sie umsetzt.

## Bevor du startest

- **Starte den Lauf aus diesem Repository-Checkout.** Das Rezept lädt den Projekt-Skill `plant-toxicity-assess` aus `.claude/skills/`, und die Skill-Auffindung erfolgt relativ zum Arbeitsverzeichnis des Goose-Prozesses. Fehlt der Skill, soll der Lauf mit `TOXICITY: skill not available` anhalten.
- **Verwende wissenschaftliche Namen.** Ein Trivialname kann Pflanzen unterschiedlicher Giftigkeit umfassen.
- **Du brauchst keinen erreichbaren Kamerplanter-Server.** Mit Server zeigt der Bericht zusätzlich den gespeicherten Wert neben dem Urteil.

## Ausführen

```sh
goose run --recipe plant-toxicity-check \
  --params species="Helleborus niger, Vitis vinifera" \
  --params report_language=German
```

| Parameter | Pflicht | Wirkung, wenn weggelassen |
|-----------|:-------:|---------------------------|
| `species` | ja | — |
| `tenant` | nein | nur der gemeinsame Katalog wird verglichen, nicht die Arten, die dein Garten selbst angelegt hat |
| `report_language` | nein | der Bericht erscheint auf Englisch |

Schreibe einen Gattungseintrag mit `spp.`, zum Beispiel `Rhododendron spp.`.

## Das Ergebnis lesen

| Status | Bedeutung |
|--------|-----------|
| `toxic` | Mindestens eine verlässliche Quelle berichtet eine Gefahr für diese Gruppe. `corroborated` heißt, dass drei unabhängige Quellen, davon mindestens eine verlässliche, jeweils eine Gefahr für diese Pflanze und diese Gruppe berichten; bei Weidetieren braucht es drei für Pferde oder drei für Wiederkäuer, und der Bericht sagt, für welche. Alles andere ist `precautionary`. Beides sind Warnungen |
| `not toxic` | Drei unabhängige Quellen, davon mindestens eine verlässliche, nennen diese Pflanze und diese Gruppe und bezeichnen sie als harmlos, keine verlässliche oder stützende Quelle berichtet eine Gefahr, eine gezielte Suche nach Gefahren ließ keine offen, und der Lauf konnte jede Hauptquelle für die Gruppe vollständig lesen |
| `unknown` | Alles andere. **Lies es als „niemand hat gezeigt, dass sie unbedenklich ist“** |

Rechne mit vielen Ergebnissen `unknown`. In den gemessenen Läufen ließ sich die CliniTox-Seite mit den Folgen je Tierart nicht lesen; der Bericht führt eine solche Quelle auf. Solange eine Hauptquelle für eine Pflanze nicht lesbar ist, kann der Lauf diese Pflanze für die Gruppen, die die Quelle abdeckt, nicht als `not toxic` einstufen. Eine Pflanze, die in einer Liste giftiger Pflanzen fehlt, ist damit nicht automatisch harmlos; der Lauf zählt das nicht als Beleg.

Der Schweregrad ist `mild`, `moderate`, `severe` oder `unknown`. `unknown` neben `toxic` heißt, dass die Quelle nichts Näheres sagt, nicht, dass die Folge gering ist. Weichen Quellen ab, nimmt der Bericht den vorsichtigsten Wert; `severe` beschreibt deshalb oft den schlimmsten berichteten Fall und nicht den üblichen. `graded` heißt, dass eine Quelle ihn eingestuft hat. `derived` heißt, dass der Lauf die berichteten Folgen oder einen CliniTox-Grad in eine feste Tabelle eingeordnet hat; das ist seine eigene Lesart.

Weidetiere bekommen ein Ergebnis mit dem vorsichtigsten Wert. Die Zeile unter der Tabelle nennt die Tiere, für die er belegt ist, und die ohne Beleg. `not toxic` braucht drei Quellen für Pferde und drei für Wiederkäuer.

Die letzten Zeilen sind für ein Skript gedacht, eine je Art:

```text
TOXICITY: <name> | children=<status> dogs=<status> cats=<status> grazing=<status>
```

In dieser Zeile steht `not-toxic` für `not toxic`, und `<name>` ist der Name, wie du ihn eingegeben hast. Hat die Pflanze einen anderen akzeptierten Namen, endet die Zeile mit ` | judged-as=<akzeptierter Name>`.

Ein Name, der zu keinem akzeptierten Pflanzennamen passt, endet mit `not matched` und bekommt kein Urteil. Das gilt auch für einen alten Namen, der mehrere Pflanzen meinen kann, etwa `Prunus dulcis`; der Bericht führt sie auf, und du startest das Rezept noch einmal mit einer davon. In einem Fall urteilt der Lauf trotzdem: Genau eine der Pflanzen steht in der Gattung, die du eingegeben hast, und nichts deutet darauf hin, dass die gemeinte Pflanze in eine andere Gattung verschoben wurde. `Dracaena marginata` wird als *Dracaena reflexa* var. *angustifolia* beurteilt. Der Bericht sagt dann, dass der Name mehrdeutig ist, nennt die anderen Pflanzen und nennt die Pflanze nie `not toxic`. Antwortet der Namensdienst nicht, endet die Zeile mit `name lookup not reachable`; starte das Rezept dann später noch einmal. Beides ist keine Entwarnung.

## Quellen

- [`recipes/plant-toxicity-check.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/recipes/plant-toxicity-check.yaml) — die Parameter und das Berichtsformat
- [`.claude/skills/plant-toxicity-assess/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/plant-toxicity-assess/SKILL.md) — die Quellen, die Statusregeln und die Schweregradtabelle
- [`spec/process/plant-toxicity-assessment/de.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/process/plant-toxicity-assessment/de.md) — der Prozess, den dieses Rezept umsetzt
