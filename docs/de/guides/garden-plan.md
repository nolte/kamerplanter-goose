---
title: Gartenplan
audience: [plant-owner, recipe-author]
content_mode: how-to
track: user-docs
last_updated: 2027-01-01
---

# Gartenplan

Ein Plan sagt, wann jede gewählte Kultur gesät wird, wann sie umgepflanzt wird, wann die Ernte erwartet wird und wohin sie kommt. `garden-plan` macht aus den genannten Kulturen Vorschläge für Pflanzdurchläufe für einen Kamerplanter-Garten: Jeder Durchlauf hat eine stabile Kennung, eine Anbauweise, Fenster mit der Regel dahinter und eine Konfidenz. Was es nicht planen kann, führt es mit dem Grund auf.

Der Plan ist ein **Dokument zur Prüfung**. Zwei Rezepte gehören zusammen und bleiben getrennt:

- **`garden-plan`** liest nur. Es wendet nichts an und ändert keinen Datensatz.
- **`garden-plan-apply`** **schreibt**: Es hält die Durchläufe eines Plans, den Sie genehmigt haben, als geplante Pflanzdurchläufe fest. Siehe [Einen genehmigten Plan anwenden](#einen-genehmigten-plan-anwenden).

Dieser Lauf **liest nur**. Er ändert keinen Datensatz.

!!! note "Noch nicht an einer laufenden Instanz ausgeführt"
    Das Rezept und seine sechs Skills wurden geschrieben, während der Kamerplanter-MCP-Server nicht erreichbar war. Werkzeugnamen und Artfelder stammen aus der [Server-Spezifikation](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/mcp/kamerplanter-mcp-server/de.md) und der [Spezifikation zur Artdaten-Prüfung](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/process/species-baseline-verification/de.md), am 2026-08-07 an zwei Arten gemessen. Behandeln Sie den ersten echten Lauf als die Messung.

## Bevor Sie anfangen

- **Starten Sie den Lauf aus diesem Repository-Checkout.** Das Rezept lädt die Projekt-Skills `garden-context`, `site-analysis`, `crop-selection`, `planting-calendar`, `plant-planning` und `decision-policy` aus `.claude/skills/`, und die Skill-Auffindung ist relativ zum Arbeitsverzeichnis des Goose-Prozesses. Anderswo gestartet, gehen die Skills still verloren, und der Lauf liefert trotzdem eine plausible Antwort.

## Ausführen

```sh
goose run --recipe garden-plan \
  --params tenant=my-garden \
  --params crops="allium-porrum" \
  --params beds="bed-1:2m2" \
  --params hardiness_zone=7b
```

| Parameter | Pflicht | Wirkung, wenn weggelassen |
|-----------|:-------:|---------------------------|
| `crops` | ja | — |
| `tenant` | nein | der Lauf ermittelt den Garten-Slug aus `list_tenants` |
| `goals` | nein | kein Ziel wird beurteilt; keines wird als erfüllt gemeldet |
| `harvest_window` | nein | die Erntepräferenz wird als unbekannt gemeldet; sie scheidet nie eine Kultur aus |
| `light`, `area_or_volume`, `water`, `constraints` | nein | der zugehörige Standortparameter ist unbekannt: Der Server hat dafür am Standort kein Feld, und die wenigen Felder eines einzelnen Ortes werden hier nicht verwendet |
| `hardiness_zone` | nein | die Härtezonen-Prüfung entfällt und hält keine Kultur zurück; der Bericht sagt das. Kein Werkzeug sagt, in welcher Zone ein Garten liegt |
| `beds` | nein | für die Beetaufteilung werden keine Beete aufgeführt |
| `planting_method` | nein | jede Anbauweise mit bekanntem Aussaatfenster wird angeboten, jede als eigener Durchlauf |
| `view` | nein | `runs`, diese Seite; `months` legt denselben Plan auf zwölf Monate — siehe den [Saisonplan](season-plan.md) |

`crops` ist eine durch Kommas getrennte Liste; jeder Eintrag ist ein Artschlüssel oder ein Artschlüssel und ein Sortenschlüssel, durch einen Doppelpunkt verbunden. `beds` ist eine durch Kommas getrennte Liste aus `name:area_or_volume`, zum Beispiel `bed-1:2m2,tub-1:10l`. `planting_method` ist `direct_sow` oder `indoor_then_transplant`; anderer Text ist keine Präferenz.

## Was zu einem Durchlauf wird

- **Nur eine geeignete Kultur mit bekanntem Aussaatfenster oder Datum der Vorkultur.** Jede andere Kultur steht unter *nicht geplant*: abgelehnt (mit der verfehlten Bedingung), unentschieden (mit der fehlenden Eingabe) oder Fenster unbekannt (mit der fehlenden Eingabe).
- **Ein Durchlauf je Wachstumsperiode und Anbauweise.** Eine Art mit Sommer- und Winterperiode ergibt zwei Durchläufe. Ohne Anbauweise-Präferenz erscheint eine Kultur, die für beide Anbauweisen in Frage kommt, zweimal; das sind Alternativen, zwischen denen Sie wählen.
- **Die Kennung sagt, was der Durchlauf ist**: Art, Sorte oder `none`, Anbauweise und die Monate der Periode. Sie hängt nicht von der Reihenfolge ab, in der Sie die Kulturen aufgelistet haben.
- **Es wird kein Beet zugeordnet.** Das tut die Beetaufteilung. Die von Ihnen gelieferten Beete stehen im Plankopf.
- **Die Fruchtfolge ist immer unbekannt**, weil einem Durchlauf kein Beet zugeordnet wird und die Fruchtfolge je Beet beurteilt wird; das tut der [Fruchtfolgeplan](crop-rotation-plan.md), und er schlüsselt seine Kulturen so, wie eine Durchlaufkennung beginnt. Nachbarn werden nicht als Fruchtfolgeregel gelesen.
- **Eine Folgesaat wird nur genannt, wo die Daten eine zeigen**: der letzte Erntemonat einer Periode vor dem ersten Saatmonat einer anderen. Beide Durchläufe sagen es, `precedes` am früheren und `follows` am späteren.

## Wie weit „deterministisch“ reicht

Die Plan-Fakten sind eine Funktion dessen, was Sie liefern: die Durchlaufkennungen, Anbauweisen, Fenster, Orte, ob eine Folgesaat genannt ist, die Hinweise zur Fruchtfolge, die Gründe für *nicht geplant* und die Konfidenzstufen. Zwei Läufe über dieselben Eingaben ergeben dieselben Plan-Fakten; der Text drumherum kann abweichen. Geprüft wurde das einmalig an einem erfundenen Beispiel aus als Text ausgeschriebenen Eingabeblöcken, nicht an einem laufenden Garten; dieses Beispiel liegt nicht in diesem Repository, die Prüfung lässt sich von hier aus also nicht wiederholen.

## Das Ergebnis lesen

Der Bericht ist eine Tabelle der Durchläufe, dann die Kulturen, die nicht geplant wurden, dann der Plankopf, die Begründung und die Belege hinter jedem Datum und der Anwendungsvertrag: eine `RUN`-Zeile je Durchlauf, das, was `garden-plan-apply` liest.

| Schlusszeile | Bedeutet |
|--------------|----------|
| `PLAN: <r> runs, <n> not planned — <slug>` | wie viele Durchläufe vorgeschlagen und wie viele Kulturen ausgelassen wurden |
| `APPLY: garden-plan-apply, after review` | der Plan wird von einem eigenen Rezept angewendet, sobald Sie ihn geprüft haben |

Ein Plan mit wenigen Durchläufen und einer langen Liste *nicht geplant* ist das ehrliche Ergebnis, wenn die Eingaben des Gartens nicht geliefert wurden.

## Einen genehmigten Plan anwenden

`garden-plan-apply` **schreibt**: Es legt in Kamerplanter für jeden Durchlauf, den Sie nennen, einen geplanten Pflanzdurchlauf an. Es macht keinen Plan und ändert keinen; es sät und pflanzt nichts.

!!! warning "Nie an einem echten Garten gelaufen"
    Die Schreibwerkzeuge hinter diesem Rezept wurden am 2026-12-22 nur anhand ihrer deklarierten Schemata gemessen; keines wurde aufgerufen, auch nicht als Probelauf. Was ein Ergebnis zurückgibt und welche Eingaben der Server ablehnt, hält die [Server-Spezifikation](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/mcp/kamerplanter-mcp-server/de.md) als nicht gemessen fest. Lesen Sie den Probelauf-Schritt Ihres ersten Laufs, bevor Sie dem Rest vertrauen.

Speichern Sie den Bericht, den `garden-plan` ausgegeben hat, in einer der beiden Ansichten als Textdatei. Lesen Sie ihn, entscheiden Sie, welche Durchläufe Sie wollen, und nennen Sie sie genau so, wie der Block `APPLY CONTRACT` sie führt:

```sh
goose run --recipe garden-plan-apply \
  --params plan_file=plans/2027-garden-plan.txt \
  --params approved_runs="allium-porrum/none/direct_sow/s3+4-h8+9+10" \
  --params season=2027 \
  --params quantities="allium-porrum=40" \
  --params id_prefixes="allium-porrum=LEEK" \
  --params run_id=2026-12-22-a
```

| Parameter | Pflicht | Bedeutung |
|-----------|:-------:|-----------|
| `plan_file` | ja | der gespeicherte Plan; der Lauf liest diese eine Datei |
| `approved_runs` | ja | die Durchlaufkennungen, die Sie genehmigen, durch Semikolons getrennt; ein „alle“ gibt es nicht |
| `season` | ja | das Jahr, vierstellig: Ein Plan nennt Monate und kein Jahr |
| `quantities` | ja | Pflanzen je Kultur, `species_key=<Pflanzen>`; ein Durchlauf ohne Angabe wird nicht festgehalten |
| `id_prefixes` | ja | das ID-Präfix des Eintrags jeder Kultur, `species_key=<Präfix>`; das Werkzeug verlangt es, und kein Plan trägt es |
| `run_id` | ja | ein Unterscheidungsmerkmal für diesen Lauf; verwenden Sie es erneut, um ohne doppeltes Schreiben zu wiederholen |
| `tenant` | nein | der Garten; es muss der sein, für den der Plan gemacht wurde |

- **Festgehalten wird nur, was Sie genannt haben und der Plan führt.** Eine Kennung, die der Anwendungsvertrag nicht führt, beendet den Lauf, bevor etwas geschrieben wird, ebenso eine Datei ohne Anwendungsvertrag oder ein Plan für einen anderen Garten.
- **Zwei Alternativen werden nicht beide festgehalten.** Nennen Sie dieselbe Kultur und Periode unter beiden Anbauweisen, hält der Lauf an und bittet Sie zu wählen.
- **Ein Durchlauf wird ohne Beet festgehalten**, wie der Plan ihn lässt. Sein Reservierungsfenster reicht vom ersten Tag seines ersten Belegungsmonats bis zum letzten Tag seines letzten; ein Durchlauf mit unbekannten Monaten wird nicht festgehalten.
- **Jeder Schreibvorgang wird zuerst zur Probe ausgeführt.** Lehnt der Server einen Probelauf ab, wird gar nichts geschrieben.
- **Ein Durchlauf, der schon da ist, wird nicht noch einmal geschrieben.** Der Lauf sucht zuerst nach einem Pflanzdurchlauf gleichen Namens.
- **Der Schlüssel braucht `mcp.write`.** Ohne es hält der Lauf vor jedem Schreibvorgang an.

| Schlusszeile | Bedeutet |
|--------------|----------|
| `APPLIED: <a> runs recorded, <s> not applied — <slug>` | jeder Durchlauf, der sich festhalten ließ, wurde festgehalten |
| `PARTIAL: <a> of <n> runs recorded — <reason>` | ein Schreibvorgang ist gescheitert, nachdem andere gelungen waren |
| `NOT APPLIED: <reason>` | nichts wurde geschrieben |

## Quellen

- [`recipes/garden-plan-apply.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/recipes/garden-plan-apply.yaml) — die Parameter, Schritte und das Berichtsformat des Anwendens
- [`recipes/garden-plan.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/recipes/garden-plan.yaml) — die Parameter und das Berichtsformat
- [`.claude/skills/plant-planning/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/plant-planning/SKILL.md) — die Durchläufe, ihre Kennungen und der Anwendungsvertrag
- [`.claude/skills/planting-calendar/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/planting-calendar/SKILL.md) — die Fenster hinter jedem Durchlauf
- [`.claude/skills/crop-selection/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/crop-selection/SKILL.md) — welche Kulturen geplant werden dürfen
- [`spec/process/plant-planning-and-planting-calendar/de.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/process/plant-planning-and-planting-calendar/de.md) — der Prozess, den dieses Rezept umsetzt
