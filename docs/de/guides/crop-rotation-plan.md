---
title: Fruchtfolgeplan
audience: [plant-owner, recipe-author]
content_mode: how-to
track: user-docs
last_updated: 2027-01-01
---

# Fruchtfolgeplan

Eine Fruchtfolge hält eine Pflanzenfamilie einige Saisons aus einem Beet fern, nachdem sie dort stand. `crop-rotation-plan` nimmt die Kulturen, die Sie anbauen wollen, Ihre Beete und was vorher darin stand, und schlägt für die genannten Saisons eine Familie je Beet und Saison vor. Jede Kultur, die es für ein Beet betrachtet hat, erhält ein Urteil mit der Regel dahinter; jeder Konflikt wird aufgeführt, auch einer, den Ihre eigene Festlegung verursacht; jede ausgelassene Kultur wird mit dem Grund aufgeführt.

Der Plan ist ein **Dokument zur Prüfung**. Er hält nichts fest. Die Platzierungen festzuhalten, die Sie freigeben, ist ein eigenes Rezept, `crop-rotation-plan-apply`, das **schreibt**: siehe [Einen freigegebenen Plan festhalten](#einen-freigegebenen-plan-festhalten).

Dieser Lauf **liest nur**. Er ändert keinen Datensatz.

!!! note "Noch nicht an einer laufenden Instanz ausgeführt"
    Das Rezept und seine beiden neuen Skills, `rotation-history-collect` und `crop-rotation-planning`, wurden geschrieben, während der Kamerplanter-MCP-Server nicht erreichbar war. Werkzeugnamen und Artfelder stammen aus der [Server-Spezifikation](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/mcp/kamerplanter-mcp-server/de.md) und der [Spezifikation zur Artdaten-Prüfung](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/process/species-baseline-verification/de.md), am 2026-08-07 an zwei Arten gemessen. Ob jede Art eine Familie trägt, ist nicht gemessen. Dass eine archivierte Pflanze den Tag ihrer Archivierung trägt, wurde am 2027-01-01 gemessen. Behandeln Sie den ersten echten Lauf als die Messung.

## Bevor Sie anfangen

- **Starten Sie den Lauf aus diesem Repository-Checkout.** Das Rezept lädt die Projekt-Skills `garden-context`, `rotation-history-collect`, `crop-rotation-planning` und `decision-policy` aus `.claude/skills/`, und die Skill-Auffindung ist relativ zum Arbeitsverzeichnis des Goose-Prozesses. Anderswo gestartet, gehen die Skills still verloren, und der Lauf liefert trotzdem eine plausible Antwort.
- **Wissen Sie, was der Katalog dem Lauf nicht sagen kann.** Die Familie einer Kultur stammt aus dem `family_key` des Artdatensatzes und aus nichts anderem. Der Katalog hat keine Beete, keine Beetvorgeschichte, keinen Fruchtfolgeabstand und keine Reihenfolge des Nährstoffbedarfs. Diese kommen von Ihnen, oder sie bleiben unbekannt.

## Ausführen

```sh
goose run --recipe crop-rotation-plan \
  --params tenant=my-garden \
  --params crops="solanum-lycopersicum,phaseolus-vulgaris,brassica-oleracea" \
  --params seasons="2027,2028,2029" \
  --params beds="bed-1,bed-2,bed-3" \
  --params bed_history="bed-1:2026:solanum-lycopersicum,bed-2:2026:none" \
  --params rotation_years=4
```

Die Schlüssel oben sind Beispiele; verwenden Sie die Artschlüssel, die der Katalog Ihres Gartens trägt.

| Parameter | Pflicht | Wirkung, wenn weggelassen |
|-----------|:-------:|---------------------------|
| `crops` | ja | — |
| `seasons` | ja | — |
| `tenant` | nein | der Lauf ermittelt den Garten-Slug aus `list_tenants` |
| `beds` | nein | nur die in `bed_history` oder in einer Festlegung genannten Beete werden geplant |
| `bed_history` | nein | die Vorgeschichte eines Beets stammt nur aus dem Katalog, und ein Beet, das der Katalog nicht abdeckt, bleibt unbekannt |
| `rotation_years` | nein | eine Wiederholung derselben Familie wird als `repeat — interval unknown` gemeldet, nie als Konflikt; jede andere Kultur ist bestenfalls `unknown`, weil der Lauf ohne Abstand die ganze Vorgeschichte des Beets bräuchte |
| `demand_sequence` | nein | die Bedarfsreihenfolge wird nicht ausgewertet |
| `constraints` | nein | keine Festlegung und kein Ausschluss |

`crops` ist eine durch Kommas getrennte Liste; jeder Eintrag ist ein Artschlüssel oder ein Artschlüssel und ein Sortenschlüssel, durch einen Doppelpunkt verbunden. `seasons` müssen aufeinanderfolgende Jahre sein; eine Lücke hält den Lauf an. `beds` ist eine durch Kommas getrennte Liste von Namen, jeder wahlweise gefolgt von `:area_or_volume`.

## Beetvorgeschichte und Abstand liefern

- **Die Beetvorgeschichte** ist `bed:season:crop`, durch Kommas getrennt, zum Beispiel `bed-1:2026:solanum-lycopersicum`. Schreiben Sie `bed:season:none` für eine Saison, in der das Beet leer stand. Die Vorgeschichte eines Beets zählt ab seinem frühesten Eintrag: Ab dieser Saison nimmt der Lauf, was Sie geschrieben haben, als vollständig, eine Saison, die Sie nicht genannt haben, trug also keine Kultur. Saisons vor Ihrem frühesten Eintrag bleiben unbekannt, `bed-2:2026:none` deckt also 2026 und danach ab und nichts davor. Ein Beet ganz ohne Vorgeschichte bleibt `unknown`, wo der Abstand vor die geplanten Saisons reicht.
- **Die Vorgeschichte aus dem Katalog** wird auch verwendet, aber nur, wo der Standortschlüssel einer Pflanze genau dem Beetnamen entspricht. Jeder andere Standort wird als Kontext aufgeführt. Die Saison einer Katalogpflanze ist das Jahr, in dem sie gepflanzt wurde, und sie zählt auch für jedes Jahr seither: eine nicht archivierte Pflanze bis zum Tag des Laufs, eine archivierte bis einschließlich des Jahres, in dem sie archiviert wurde. Eine nicht archivierte Pflanze blockiert ihr Beet auch in einer geplanten Saison bis zum Jahr des Laufs. Eine, die spätestens am Tag des Laufs archiviert wurde, tut das nicht mehr; der Platz nennt sie als entfernt. Für die Wiederholungsprüfung zählt sie in dieser Saison weiter: Eine Kultur derselben Familie ist dort nicht `clear`, außer `rotation_years` ist 1 oder Sie haben diese Saison in `bed_history` eingetragen. Archivieren Sie also eine Pflanze, wenn Sie sie entfernen, oder tragen Sie `<bed>:<season>:none` in `bed_history` ein; diese Angabe hat Vorrang. Ein gescheitertes oder unvollständiges Lesen wird gemeldet und nie als „hier wuchs nichts“ gelesen.
- **`rotation_years`** ist der kleinste Abstand in Saisons, in dem eine Familie wieder in einem Beet stehen darf. Mit `4` ist eine Familie, die 2026 gepflanzt wurde, 2027, 2028 und 2029 ein Konflikt und 2030 erlaubt. Keine Zahl ist eingebaut, weil der Katalog keine enthält.
- **`demand_sequence`** ist eine Reihenfolge von Bedarfsklassen, als Text mit dem `nutrient_demand_level` des Katalogs verglichen, zum Beispiel `heavy_feeder,medium_feeder,light_feeder,green_manure`. Nach einer Kultur einer Klasse wird die nächste Klasse der Reihenfolge bevorzugt; `green_manure` passt auch zu einer Kultur, die der Katalog als für Gründüngung geeignet kennzeichnet. Sie ordnet nur und ergibt nie einen Konflikt.
- **`constraints`** werden durch Semikolons getrennt. `pin=bed-1:2027:solanum-tuberosum` setzt diese Kultur dorthin, was auch immer ihr Urteil ist, und führt jede Regel auf, die sie bricht. `exclude=bed-3:brassica-oleracea` hält diese Kultur aus diesem Beet heraus. Jeder andere Text wird als nicht ausgewertet aufgeführt.

## Was die Urteile bedeuten

| Urteil | Bedeutet |
|--------|----------|
| `clear` | keine Kultur derselben Familie stand innerhalb des Abstands im Beet, und die Vorgeschichte deckt diese Spanne ab |
| `conflict` | eine Kultur derselben Familie stand innerhalb des von Ihnen angegebenen Abstands im Beet |
| `repeat — interval unknown` | eine Kultur derselben Familie stand früher im Beet, und Sie haben keinen Abstand angegeben, um es zu beurteilen |
| `caution` | nichts anderes trifft zu, und eine Pflanze an diesem Beet hat eine festgehaltene Inspektion; der Katalog hält keinen Wirtskreis fest, daher lässt sich ein Schädling nicht an eine Familie binden |
| `unknown` | die Kultur hat keine festgehaltene Familie, eine Kultur im Fenster hat keine, das Beet hat einen Eintrag mit unbekannter Saison, die Vorgeschichte des Beets reicht nicht weit genug zurück, oder ein Lesen der Inspektionen für das Beet ist gescheitert |

Je Beet und Saison wählt der Lauf eine Familie, bevorzugt `clear`, dann `caution`, dann `unknown`, dann eine Familie, die in dieser Saison weniger Beete schon tragen, dann die Bedarfsreihenfolge. Eine Familie mit `conflict` oder `repeat — interval unknown` wird nie gewählt, außer Sie haben sie festgelegt. Ein Beet in einer Saison ohne wählbare Familie ist `open`.

## Was der Plan nicht tut

- **Er hält nichts fest.** Das tut `crop-rotation-plan-apply`, für die Platzierungen, die Sie nennen.
- **Er teilt kein Beet auf.** Er nennt eine Familie und ihre Kulturen je Beet und Saison. Fläche, Abstände, Nachbarn und Folgesaaten sind Aufgabe des [Beetplans](bed-layout-plan.md) und des [Folgesaatplans](succession-plan.md), die diesen Plan lesen.
- **Er nennt keine Termine.** Aussaat- und Erntefenster kommen aus dem [Gartenplan](garden-plan.md). Jede Kultur ist als `species_key/cultivar_key` geschlüsselt, dasselbe Präfix wie ein Durchlauf des Gartenplans, sodass beide nebeneinander gelesen werden können.
- **Er erinnert sich nicht.** Keine Familie, kein Abstand und keine Bedarfsreihenfolge stammt aus Allgemeinwissen, und Nachbarn werden nicht als Fruchtfolgeregel gelesen.

## Das Ergebnis lesen

Der Bericht zeigt, welche Skills geladen wurden, dann eine Tabelle der Beete und Saisons, dann die Konflikte, die nicht platzierten Kulturen, den Kopf des Fruchtfolgeplans und die Beetvorgeschichte und den Anwendungsvertrag.

| Schlusszeile | Bedeutet |
|--------------|----------|
| `ROTATION: <p> placements, <c> conflicts, <u> unknown — <slug>` | wie viele Stellen (Beet, Saison) eine gewählte oder festgelegte Familie tragen, wie viele Konflikte der Plan enthält und wie viele Urteile über Kulturen unbekannt waren |
| `APPLY: crop-rotation-plan-apply, after review` | der Plan wird von einem eigenen Rezept festgehalten, sobald Sie ihn geprüft haben |

Ein Plan voller `unknown` ist das ehrliche Ergebnis, solange die Familien im Katalog nicht befüllt sind oder Ihre Beetvorgeschichte fehlt. `bed_history` und `rotation_years` zu liefern macht daraus Urteile.

## Wie weit „deterministisch“ reicht

Die Plan-Fakten sind eine Funktion dessen, was Sie liefern: die Platzierungen, die Urteile mit ihren Regeln, die Konflikte, die Gründe für *nicht platziert* und die Belegstufen. Zwei Läufe über dieselben Eingaben sollten dieselben Plan-Fakten ergeben; der Text drumherum kann abweichen. Die Reihenfolge, in der Sie Kulturen oder Beete aufführen, ändert sie nicht. Geprüft wurde das dreimal an einem erfundenen, als Text ausgeschriebenen Beispiel — vier Beete, drei Saisons, eine Kultur ohne Familie, eine widersprechende Festlegung, eine Wiederholung derselben Familie und eine Inspektion, einmal mit und einmal ohne Abstand —, nicht an einem laufenden Garten. In einer ersten Reihe stimmten Platzierungen, Urteile und nicht platzierte Kulturen überein, die aufgeführten Konflikte und die Stufen der Urteile nicht. Nachdem der Skill in beiden Punkten eindeutig gemacht wurde, stimmte eine zweite Reihe aus drei Läufen bei den Konflikten und bei jeder Stufe überein; zwei ihrer Läufe waren in jedem Plan-Fakt gleich, und einer ordnete in der Variante ohne Abstand ein Beet anders, worauf die Reihenfolge der Ordnungsschlüssel strenger formuliert wurde. Diese letzte Änderung wurde nicht erneut gemessen. Das Beispiel liegt nicht in diesem Repository.

## Einen freigegebenen Plan festhalten

`crop-rotation-plan-apply` **schreibt**: Es hält jede Platzierung, die Sie nennen, als einen geplanten Pflanzdurchlauf an ihrem Beet fest, mit einem Reservierungsfenster über diese Saison. Kamerplanter leitet die Fruchtfolge eines Beets aus den Pflanzdurchläufen an diesem Beet ab; dadurch zeigt die Fruchtfolge die Kultur. Es macht keinen Plan und ändert keinen; es sät und pflanzt nichts.

!!! warning "Nie an einem echten Garten gelaufen"
    Die Schreibwerkzeuge hinter diesem Rezept wurden am 2026-12-22 nur anhand ihrer deklarierten Schemata gemessen; keines wurde aufgerufen, auch nicht als Probelauf. Was ein Ergebnis zurückgibt und welche Eingaben der Server ablehnt, hält die [Server-Spezifikation](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/mcp/kamerplanter-mcp-server/de.md) als nicht gemessen fest. Lesen Sie den Probelauf-Schritt Ihres ersten Laufs, bevor Sie dem Rest vertrauen.

Speichern Sie den Bericht, den `crop-rotation-plan` ausgegeben hat, als Textdatei. Lesen Sie ihn, entscheiden Sie, welche Platzierungen Sie wollen, und nennen Sie sie genau so, wie der Block `APPLY CONTRACT` sie führt:

```sh
goose run --recipe crop-rotation-plan-apply \
  --params plan_file=plans/rotation-2027.txt \
  --params approved_placements="bed-1/2027/allium-porrum/none" \
  --params bed_locations="bed-1=<location_key>" \
  --params quantities="allium-porrum=40" \
  --params id_prefixes="allium-porrum=LEEK" \
  --params run_id=2026-12-22-a
```

| Parameter | Pflicht | Bedeutung |
|-----------|:-------:|-----------|
| `plan_file` | ja | der gespeicherte Plan; der Lauf liest diese eine Datei |
| `approved_placements` | ja | die Platzierungen, die Sie freigeben, `Beet/Saison/species_key/cultivar_key`, durch Semikolons getrennt; ein „alle“ gibt es nicht |
| `bed_locations` | nein | Beete, die es gibt, `Beet=location_key` |
| `create_beds` | nein | Beete, die zuerst anzulegen sind, `Beet=site_key\|location_type_key\|x,y,width_m,length_m`, durch Semikolons getrennt |
| `quantities` | ja | Pflanzen je Kultur; eine Platzierung ohne Angabe wird nicht festgehalten |
| `id_prefixes` | ja | das ID-Präfix des Eintrags jeder Kultur; das Werkzeug verlangt es, und kein Plan trägt es |
| `run_id` | ja | ein Unterscheidungsmerkmal für diesen Lauf; verwenden Sie es erneut, um ohne doppeltes Schreiben zu wiederholen |
| `tenant` | nein | der Garten; es muss der sein, für den der Plan gemacht wurde |

- **Ein Beet muss in Kamerplanter als Ort existieren.** Kein Werkzeug listet die Orte eines Standorts, also geben Sie den Schlüssel an: `bed_locations="bed-1=<location_key>"`. Der Lauf prüft jeden, bevor er schreibt.
- **Ein Beet, das es noch nicht gibt, wird nur angelegt, wenn Sie es verlangen**, unter `create_beds`, mit einem Standort, dem Ortstyp, den Ihre Instanz für ein Beet verwendet, und einem Rechteck: `bed-2=<site_key>|<location_type_key>|0,0,1.2,2.5`. Das braucht einen Schlüssel mit `mcp.setup`. Ein Beet, das in keiner der beiden Listen steht, wird nicht angelegt, und seine Platzierungen werden nicht festgehalten.
- **Festgehalten wird nur, was Sie genannt haben und der Plan führt.** Eine Kennung, die der Anwendungsvertrag nicht führt, beendet den Lauf, bevor etwas geschrieben wird.
- **Über einen Konflikt entscheiden Sie.** Eine Platzierung, die der Plan unter seinen Konflikten führt, wird nur festgehalten, weil Sie sie genannt haben, und der Bericht sagt das. Der Lauf übergibt keine Begründung für eine Ausnahme; lehnt der Server die Platzierung ab, wird das gemeldet und nichts erzwungen.
- **Jeder Schreibvorgang wird zuerst zur Probe ausgeführt.** Lehnt der Server den Probelauf eines Pflanzdurchlaufs ab, wird kein Pflanzdurchlauf geschrieben.
- **Die Fruchtfolge wird nicht zurückgelesen.** Kein MCP-Werkzeug liest die Fruchtfolge, die Kamerplanter ableitet; prüfen Sie sie in der App.

| Schlusszeile | Bedeutet |
|--------------|----------|
| `APPLIED: <a> placements recorded, <s> not applied, <b> beds created — <slug>` | jede Platzierung, die sich festhalten ließ, wurde festgehalten |
| `PARTIAL: <a> of <n> placements recorded — <reason>` | ein Schreibvorgang ist gescheitert, nachdem andere gelungen waren |
| `NOT APPLIED: <reason>` | keine Platzierung wurde festgehalten |

## Quellen

- [`recipes/crop-rotation-plan-apply.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/recipes/crop-rotation-plan-apply.yaml) — die Parameter, Schritte und das Berichtsformat des Festhaltens
- [`recipes/crop-rotation-plan.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/recipes/crop-rotation-plan.yaml) — die Parameter und das Berichtsformat
- [`.claude/skills/crop-rotation-planning/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/crop-rotation-planning/SKILL.md) — die Urteile, die Auswahl und der Anwendungsvertrag
- [`.claude/skills/rotation-history-collect/SKILL.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/.claude/skills/rotation-history-collect/SKILL.md) — was aus dem Katalog gelesen wird
- [`spec/process/crop-rotation-planning/de.md`](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/process/crop-rotation-planning/de.md) — der Prozess, den dieses Rezept umsetzt
