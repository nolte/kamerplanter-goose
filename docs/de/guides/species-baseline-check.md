---
title: Artdaten-Prüfung
audience: [plant-owner, maintainer]
content_mode: how-to
track: user-docs
last_updated: 2027-01-01
---

# Artdaten-Prüfung

Jede Beurteilung einer Pflanze steht auf ihrem Artdatensatz: Keimtemperatur, Saattiefe, Winterhärte, die Zeitfenster. Ist einer dieser Werte falsch, ist alles falsch, was darauf aufbaut — und kein späterer Lauf wird es bemerken. `species-baseline-check` liest einen Artdatensatz, prüft ihn auf agronomische Plausibilität, ermittelt den Lebenszyklus, wo der Datensatz ihn nicht nennt, und schlägt eine Korrektur nur vor, wenn drei unabhängige Quellen übereinstimmen.

Viele zweifelhafte Werte zu finden und keine Korrektur vorzuschlagen ist das erwartete Ergebnis, kein schwaches.

Dieser Lauf **liest nur**. Er ändert keinen Datensatz — eine vorgeschlagene Korrektur richtet sich an [nolte/kamerplanter](https://github.com/nolte/kamerplanter), damit ein Mensch sie umsetzt.

## Bevor du startest

- **Starte den Lauf aus diesem Repository-Checkout.** Das Rezept lädt die Projekt-Skills `species-baseline-verify` und `plant-lifecycle-resolve` aus `.claude/skills/`, und die Skill-Auffindung erfolgt relativ zum Arbeitsverzeichnis des Goose-Prozesses. Ein anderswo gestarteter Lauf verliert den Skill stillschweigend und liefert trotzdem eine plausible Antwort.
- **Der Lauf recherchiert im Web.** Wie [`plant-toxicity-check`](plant-toxicity-check.md) liest er Quellen außerhalb deiner beiden Server, weil ein Wert gegen irgendetwas geprüft werden muss. Nichts, was er behauptet, darf aus dem Gedächtnis des Modells stammen.

## Ausführen

```sh
goose run --recipe species-baseline-check \
  --params species_key=allium-porrum \
  --params tenant=my-garden
```

| Parameter | Pflicht | Wirkung, wenn weggelassen |
|-----------|:-------:|---------------------------|
| `species_key` | ja | — |
| `plant_key` | nein | die Phase und das Überwinterungsprofil der Pflanze werden als nicht geprüft gemeldet, und der Standort wird über die Pflanzen des Gartens gesucht |
| `tenant` | nein | der Lauf verwendet den einzigen Garten, für den dein Schlüssel gilt; gilt dein Schlüssel für mehrere Gärten, werden die Frostprüfungen und die Prüfungen von Phase und Überwinterung der Pflanze als nicht gelaufen gemeldet |

Zeitprüfungen hängen am letzten Frost, den Eisheiligen und dem ersten Frost aus dem Aussaatkalender — nicht an einer Faustregel. Diese Daten sind nur dann die deines Gartens, wenn der Lauf den Schlüssel des Gartenstandorts kennt. Er nimmt ihn von der Pflanze, die du nennst, sonst von den Pflanzen des Gartens, wenn sie alle an einem Standort stehen. Steht keine Pflanze an einem Standort oder stehen sie an mehreren, gibt es keinen Schlüssel: Die Daten sind dann allgemeine Standardwerte, und der Bericht kennzeichnet sie so. Auch mit dem Schlüssel füllt der Server ein Datum auf, das am Standort nicht gespeichert ist, daher kennzeichnet der Bericht einen letzten Frost am 1. Mai und einen Eisheiligen-Termin am 15. Mai als `possibly a server default`. Jedes andere Datum, das du in Kamerplanter am Standort speicherst, erscheint ohne Kennzeichnung. Ein gespeicherter 1. Mai oder 15. Mai behält sie, weil die Antwort dieser Serverversion nicht sagt, ob das Datum gespeichert oder aufgefüllt ist. Neuere Versionen sagen es selbst: Ein gespeichertes Datum trägt dann keine Kennzeichnung, ein aufgefülltes die als allgemeiner Standardwert. Der Bericht nennt den Garten und den Standort, die er verwendet hat.

Ein `tenant`, den dein Schlüssel nicht abdeckt, wird nicht durch einen anderen Garten ersetzt: Der Lauf verwendet keinen, nennt die Gärten, die er lesen darf, und meldet die Frostprüfungen und die Prüfungen von Phase und Überwinterung der Pflanze als nicht gelaufen.

## Was geprüft wird

Der Artdatensatz liefert nur seine befüllten Felder zurück. Ein fehlender Schlüssel heißt deshalb „für diese Art nicht befüllt“ — nie „trifft nicht zu“. Der Lauf listet daher **vor** jeder Prüfung auf, welche Felder vorhanden und welche abwesend sind, und hält Prüfungen, die nicht laufen konnten, getrennt von Prüfungen, die liefen und bestanden. Beides zusammenzuwerfen machte aus einer Lücke eine falsche Sicherheit.

Danach ermittelt er den Lebenszyklus zuerst aus Wachstumsperioden und Monatsfeldern, dann durch Recherche unter der Drei-Quellen-Regel, wo diese den botanischen Zyklus offenlassen. Mit einem `plant_key` liest er auch die zugewiesene Phase der Pflanze und ihr Überwinterungsprofil; sie können das Ergebnis stützen oder ihm widersprechen, entscheiden es aber nie, denn auch eine zweijährige Pflanze ruht über den Winter. Botanischer und kultivierter Zyklus werden getrennt genannt, wo sie sich unterscheiden — Lauch ist zweijährig und wird einjährig kultiviert, und nur eines davon beantwortet eine Erntefrage.

## Was eine Korrektur erlaubt

| Sicherheit | Grundlage | Erlaubt |
|------------|-----------|---------|
| **Established** | Drei oder mehr unabhängige Quellen stimmen überein | Eine vorgeschlagene Korrektur, mit ihren Quellen |
| **Probable** | Zwei stimmen überein, oder drei mit kleinen Abweichungen | Einen Befund. Der erfasste Wert bleibt stehen |
| **Uncertain** | Quellen widersprechen sich, oder es gab nur eine | Einen Befund, der den Widerspruch benennt. Der Wert bleibt stehen |
| **Unverifiable** | Keine brauchbare Quelle | Eine benannte Lücke. Der Wert bleibt stehen |

Unabhängig heißt: einander nicht zitierend. Drei Seiten, die den Katalogtext einer Gärtnerei wiederholen, sind eine Quelle. Universitäre Beratungsdienste, RHS und ISTA stehen am höchsten; Saatguthäuser zählen speziell für Zeitangaben; Foren stützen, tragen aber nie eine Aussage. Wikipedia, KI-generierter Text und Blogbeiträge ohne Autorenschaft reichen nie allein.

## Das Ergebnis lesen

Der Bericht beginnt mit einer Feldtabelle — Art, vorhandene Felder, abwesende Felder, Zyklus, Frostanker, Befunde nach Schweregrad — und listet dann jeden Befund mit Sicherheit und Quellen, die Prüfungen, die nicht laufen konnten, und jede vorgeschlagene Korrektur mit ihren drei Quellen.

| Schlusszeile | Bedeutung |
|--------------|-----------|
| `BASELINE: plausible` | nichts im Datensatz widerspricht dem, was die Quellen sagen |
| `BASELINE: findings:<n>` | gefolgt von einer zweiten Zeile, die den folgenreichsten Befund benennt |

Ein Befund ist kein Mangel dieses Repositorys. Er ist eine Aussage über den Artdatensatz in Kamerplanter, und der Bericht ist so geschrieben, dass er dort unverändert eingereicht werden kann.

## Quellen

- [`recipes/species-baseline-check.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/recipes/species-baseline-check.yaml) — die Parameter und das Berichtsformat
- [`.claude/skills/species-baseline-verify/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/species-baseline-verify/SKILL.md) — die Plausibilitätsprüfungen, die Quellenrangfolge und die Drei-Quellen-Regel
- [`.claude/skills/plant-lifecycle-resolve/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/plant-lifecycle-resolve/SKILL.md) — die Auflösungsreihenfolge und die zwei Zyklen
- [`spec/process/species-baseline-verification/de.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/process/species-baseline-verification/de.md) — der Prozess, den dieses Rezept umsetzt
