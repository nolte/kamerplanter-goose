---
title: Gehölzpflegeprüfung
audience: [plant-owner, maintainer]
content_mode: how-to
track: user-docs
last_updated: 2026-12-31
---

# Gehölzpflegeprüfung

`woody-plant-care-check` beantwortet eine Pflegefrage zu einem Strauch, einer Hecke, einer Kletterpflanze oder einem Gartenbaum: wann und wie stark du schneidest, ob sich die Pflanze von einem starken Rückschnitt erholt oder ob sie Frostschutz braucht. Der Lauf schlägt die Frage in gärtnerischen Quellen nach und sagt, ob sie sie klären.

Eine KI stellt das Ergebnis zusammen. Keine Fachperson aus Gartenbau oder Baumpflege prüft es. Es ist keine Rechtsauskunft: Ob du zu dieser Zeit schneiden darfst, ist eine eigene Frage.

Dieser Lauf **liest nur**. Eine vorgeschlagene Korrektur richtet sich an [nolte/kamerplanter](https://github.com/nolte/kamerplanter), damit ein Mensch sie umsetzt.

## Bevor du startest

- **Starte den Lauf aus diesem Repository-Checkout.** Das Rezept lädt den Projekt-Skill `woody-plant-care-assess` aus `.claude/skills/`, und die Skill-Auffindung erfolgt relativ zum Arbeitsverzeichnis des Goose-Prozesses. Fehlt der Skill, soll der Lauf mit `WOODY-CARE: skill not available` anhalten.
- **Verwende einen wissenschaftlichen Namen**, eine Gattung wie `Rhododendron spp.` oder eine Gruppe wie `Laubbäume im Garten`. Gib die Sorte an, wenn du sie kennst; die Antwort kann davon abhängen.
- **Stelle eine Frage je Lauf.** "Verjüngung aus altem Holz" bekommt eine bessere Antwort als "Pflege".
- **Du brauchst keinen erreichbaren Kamerplanter-Server.** Mit Server zeigt der Bericht zusätzlich den gespeicherten Wert neben dem Urteil.

## Ausführen

```sh
goose run --recipe woody-plant-care-check \
  --params species="Weigela florida" \
  --params measure="Auslichten im Winter oder erst nach der Blüte" \
  --params report_language=German
```

| Parameter | Pflicht | Wirkung, wenn weggelassen |
|-----------|:-------:|---------------------------|
| `species` | ja | — |
| `measure` | ja | — |
| `region` | nein | die Antwort gilt für Mitteleuropa |
| `tenant` | nein | nur der gemeinsame Katalog wird verglichen, nicht die Arten, die dein Garten selbst angelegt hat |
| `report_language` | nein | der Bericht erscheint auf Englisch |

## Das Ergebnis lesen

| Ergebnis | Bedeutung |
|----------|-----------|
| `decided` | Drei unabhängige Quellen stimmen überein, mindestens eine davon ist eine Hauptquelle wie eine Landesanstalt für Gartenbau, eine Universität oder die RHS, und keine brauchbare Quelle widerspricht |
| `partly decided` | Die Frage hat mehrere Teile, zum Beispiel je Sortengruppe, und nur einige sind entschieden |
| `open` | Die Quellen widersprechen sich, oder es sind zu wenige. Der Bericht nennt jede Position und was fehlt |

**`open` ist kein "Nein".** Es bedeutet, dass du dich bei dieser Frage nicht auf eine einzelne gefundene Anleitung verlassen solltest.

Zeitpunkt und Monate werden getrennt beurteilt. "Direkt nach der Blüte" kann entschieden sein, während die Monate offen bleiben. Jeder Monat trägt seine Herkunft:

| Herkunft | Bedeutung |
|----------|-----------|
| `stated` | Eine Quelle für deine Region nennt den Monat |
| `UK`, `US` | Eine Quelle für ein anderes Klima nennt ihn. Für deine Region zählt er nicht |
| `derived` | Der Lauf hat ihn aus dem Zeitpunkt und der Blüte- oder Erntezeit berechnet. Keine Quelle nennt ihn |

Die letzte Zeile ist für ein Skript gedacht:

```text
WOODY-CARE: <result> | <plant> | <measure>
```

`<result>` kann auch `not matched` sein, wenn der Pflanzenname nicht gefunden wird, oder `out of scope`, zum Beispiel bei einer Frage zu Recht, Giftigkeit oder Bewässerung. Beide enthalten kein Urteil.

## Wenn der Bericht eine Einschränkung nennt

Ein Schnitt zwischen März und September oder einer, der eine Pflanze oder einen großen Teil davon entfernt, kann gesetzlich eingeschränkt sein. Der Bericht weist darauf hin und prüft es nicht. Arbeiten in der Höhe, an starken Ästen oder an einem Baum mit Anzeichen von Fäule gehören in die Hand von Baumpflegern.

## Quellen

- [`recipes/woody-plant-care-check.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/recipes/woody-plant-care-check.yaml) — die Parameter und das Berichtsformat
- [`.claude/skills/woody-plant-care-assess/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/woody-plant-care-assess/SKILL.md) — die Arten von Quellen und die Regeln für eine Entscheidung
- [`spec/process/woody-plant-care-assessment/de.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/process/woody-plant-care-assessment/de.md) — der Prozess, den dieses Rezept umsetzt
