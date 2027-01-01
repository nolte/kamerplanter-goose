---
title: Referenzen
audience: [recipe-author, self-hoster, maintainer]
content_mode: meta
track: developer-docs
last_updated: 2027-01-01
---

# Referenzen

Nachschlagematerial: die mitgelieferten Rezepte, die gemeinsamen MCP-Extensions, die Umgebungsvariablen, die jeder Lauf konsumiert, und die Projekt-Skills. Die Parameter eines Rezepts stehen in seiner Anleitung. Für die erste Einrichtung beginne mit [Erste Schritte](../getting-started/index.md).

## Rezepte

Ein Rezept, das Projekt-Skills lädt, muss mit diesem Repository-Checkout als Arbeitsverzeichnis gestartet werden, weil die Skill-Auffindung relativ zum Arbeitsverzeichnis des Goose-Prozesses erfolgt. `connectivity-check`, `provider-surface-check`, `plant-master-data-check` und die `-apply`-Rezepte für Pläne, Bewässerung und Düngung (`garden-plan-apply`, `crop-rotation-plan-apply`, `bed-layout-plan-apply`, `watering-decision-apply`, `fertilization-decision-apply`) laden keinen und laufen von überall, solange `GOOSE_RECIPE_PATH` auf `recipes/` im Klon zeigt. Die drei Plan-Rezepte darunter lösen ein relatives `plan_file` gegen das Arbeitsverzeichnis auf.

`provider-plugin-check` lädt ebenfalls keinen Skill und braucht dieses Checkout trotzdem: Seine letzten drei Sonden dispatchen Agents, die in diesem Baum definiert sind. Anderswo gestartet meldet es sie als unerreichbar — eine falsche Messung, kein fehlgeschlagener Lauf, und für eines der beiden verglichenen Verzeichnisse nicht vom echten Ergebnis zu unterscheiden.

Zu jedem Rezept gibt es eine eigene Anleitung, verlinkt über seinen Namen.

| Rezept | Schreibt | Zweck |
|--------|:--------:|-------|
| [`connectivity-check`](../guides/connectivity-check.md) | nein | Prüft beide MCP-Server nur lesend und druckt PASS/FAIL je Schritt |
| [`provider-surface-check`](../guides/provider-surface-check.md) | nein | Inventarisiert die Werkzeuge, die der Agent unter dem aktuellen Provider tatsächlich hält |
| [`provider-plugin-check`](../guides/provider-plugin-check.md) | nein | Ob Plugin-Skills, Plugin-Agents und Projekt-Agents aus einem Lauf erreichbar sind |
| [`nutrient-imbalance-check`](../guides/nutrient-imbalance-check.md) | nein | Unterversorgung, Überversorgung, Nichtverfügbarkeit bei ausreichender Versorgung oder Versorgung im Ziel, für eine Pflanze |
| [`pest-pressure-check`](../guides/pest-pressure-check.md) | nein | Ob ein Schädlings- oder Krankheitsverdacht biologisch tragfähig ist |
| [`daily-garden-check`](../guides/daily-garden-check.md) | nein | Was in einem Garten heute Aufmerksamkeit verdient, nach Dringlichkeit geordnet; wendet nichts an |
| [`watering-decision`](../guides/watering-decision.md) | nein | Jetzt gießen, warten oder zu wenig Beleg, für eine Pflanze; gießt nichts |
| [`watering-decision-apply`](../guides/watering-decision.md) | **ja** | Bestätigt eine Pflegeerinnerung, nach der eine Person gehandelt hat |
| [`fertilization-decision`](../guides/fertilization-decision.md) | nein | Düngen, nicht düngen oder zu wenig Beleg, für eine Pflanze; düngt nichts |
| [`fertilization-decision-apply`](../guides/fertilization-decision.md) | **ja** | Hält eine Düngung fest, die eine Person ausgeführt hat |
| [`growth-stage-check`](../guides/growth-stage-check.md) | nein | Erfasstes Stadium passend, fraglich (voraus, hinterher, unklar) oder zu wenig Beleg, für eine Pflanze; ändert keine Phase |
| [`weather-impact-check`](../guides/weather-impact-check.md) | nein | Je Wetterfaktor eine Exposition, keine oder keine Quelle, für bis zu fünf Pflanzen; steuert nichts an |
| [`plant-health-assessment`](../guides/plant-health-assessment.md) | nein | Eine Differenzialbetrachtung für eine Pflanze: führende oder konkurrierende Erklärungen, nur Vermutung, nichts Auffälliges oder zu wenig Beleg; nie eine Diagnose |
| [`pest-ipm-plan`](../guides/pest-ipm-plan.md) | nein | Vier IPM-Stufen für einen Schädlings- oder Krankheitsverdacht, eine Behandlung nur an der Schwelle und mit ihrem Sicherheitsblock; behandelt und hält nichts fest |
| [`harvest-readiness-check`](../guides/harvest-readiness-check.md) | nein | Reif, nahe der Reife, nicht reif, nicht erntbar oder zu wenig Beleg, für eine Pflanze, mit ihrer Sperre durch die Wartezeit; erntet nichts |
| [`harvest-plan`](../guides/harvest-plan.md) | nein | Die Ernten von bis zu fünf Pflanzen in einer Reihenfolge, mit Fenstern und Arbeitszählungen; plant nichts ein |
| [`garden-review`](../guides/garden-review.md) | nein | Die bisherige Geschichte eines Gartens, Pflanze für Pflanze, mit Lehren und einem Block für den nächsten Zyklus; schreibt nichts |
| [`garden-review` `season=…`](../guides/season-review.md) | nein | Die Geschichte einer Saison, archivierte Pflanzen eingeschlossen, übergeben an den nächsten Plan; schreibt nichts |
| [`species-baseline-check`](../guides/species-baseline-check.md) | nein | Ob ein Artdatensatz plausibel ist und wie sein Lebenszyklus aussieht |
| [`plant-toxicity-check`](../guides/plant-toxicity-check.md) | nein | Wie giftig eine Art für Kinder, Hunde, Katzen und Weidetiere ist |
| [`woody-plant-care-check`](../guides/woody-plant-care-check.md) | nein | Eine Pflegefrage zu Strauch, Hecke oder Baum: entschieden oder offen, mit Quellen |
| [`garden-context-check`](../guides/garden-context-check.md) | nein | Welche Teile des Kontexts eines Gartens bekannt sind und welche fehlen |
| [`crop-selection`](../guides/crop-selection.md) | nein | Welche Kandidaten ein Standort trägt und welche Bedingungen er verfehlt |
| [`planting-calendar`](../guides/planting-calendar.md) | nein | Wann jede gewählte Kultur an einem Garten gesät, umgepflanzt und geerntet werden kann |
| [`garden-plan`](../guides/garden-plan.md) | nein | Vorschläge für Pflanzdurchläufe zu gewählten Kulturen, zur Prüfung; wendet nichts an |
| [`garden-plan` `view=months`](../guides/season-plan.md) | nein | Der Plan auf zwölf Monate gelegt, mit seinen Folgesaaten |
| [`garden-plan-apply`](../guides/garden-plan.md#einen-genehmigten-plan-anwenden) | **ja** | Hält die Durchläufe eines genehmigten Gartenplans, die eine Person nennt, als geplante Pflanzdurchläufe fest |
| [`crop-rotation-plan`](../guides/crop-rotation-plan.md) | nein | Eine Pflanzenfamilie je Beet und Saison, mit Urteilen und Konflikten; hält nichts fest |
| [`crop-rotation-plan-apply`](../guides/crop-rotation-plan.md#einen-freigegebenen-plan-festhalten) | **ja** | Hält die Platzierungen eines freigegebenen Fruchtfolgeplans, die eine Person nennt, als geplante Pflanzdurchläufe an ihren Beeten fest; legt ein Beet nur auf Verlangen an |
| [`succession-plan`](../guides/succession-plan.md) | nein | Aufeinanderfolgende und gestaffelte Folgesaaten je Beet für eine Saison; hält nichts fest |
| [`bed-layout-plan`](../guides/bed-layout-plan.md) | nein | Durchläufe je Beet mit Kapazität je Monat, Konflikten und nicht platzierten Durchläufen; hält nichts fest |
| [`bed-layout-plan-apply`](../guides/bed-layout-plan.md#eine-freigegebene-beetaufteilung-festhalten) | **ja** | Hält die Platzierungen einer freigegebenen Beetaufteilung, die eine Person nennt, als geplante Pflanzdurchläufe oder als Folgesaatplan fest; legt ein Beet nur auf Verlangen an |
| [`plant-master-data-check`](../guides/plant-master-data-check.md) | nein | Welchen Pflanzen die Stammdaten fehlen, die eine spätere Analyse braucht |
| [`domain-review`](../guides/domain-review.md) | nur nach `.audits/` | Prüft ein Rezept oder eine Spezifikation aus Sicht einer Anbau-Persona |
| [`diary-photo-analysis-apply`](../guides/diary-analysis-queue.md) | **ja** | Analysiert einen wartenden Tagebucheintrag und übermittelt das Ergebnis |
| [`diary-analysis-queue-apply`](../guides/diary-analysis-queue.md) | **ja** | Arbeitet die Analyse-Warteschlange Eintrag für Eintrag ab |

## Extensions

Jeder MCP-Server ist genau einmal deklariert, in [`extensions.yaml`](https://github.com/nolte/kamerplanter-goose/blob/develop/extensions.yaml), und wird über `GOOSE_ADDITIONAL_CONFIG_FILES` geladen. Kein Rezept hier deklariert eigene.

| Extension | Adresse | Zugangsdaten | Von den Rezepten genutzt |
|-----------|---------|--------------|--------------------------|
| `kamerplanter` | `${KAMERPLANTER_URL}/api/v1/mcp` | `KAMERPLANTER_API_KEY`, als `X-API-Key` | ja |
| `home_assistant` | `${HA_URL}/api/mcp` | `HA_MCP_TOKEN`, als Bearer-Token | ja |
| `github` | `https://api.githubcopilot.com/mcp` | `GITHUB_MCP_PAT`, als Bearer-Token | nein |

Zwei Regeln gelten, wenn du eine solche Datei schreibst oder änderst:

- Liste jede `${VARIABLE}`, die eine Extension verwendet, unter ihren `env_keys` auf. Sonst sendet Goose den Text wörtlich, und der Server antwortet mit `401`, als wäre der Key falsch.
- Ein `extensions:`-Block in einem Rezept ersetzt diese Datei für den Lauf; er ergänzt sie nicht.

## Umgebungsvariablen

| Variable | Nötig für | Wert |
|----------|-----------|------|
| `KAMERPLANTER_URL` | jeden Lauf | Adresse von Kamerplanter, ohne Schrägstrich am Ende |
| `KAMERPLANTER_API_KEY` | jeden Lauf | API-Key eines Kamerplanter-Kontos |
| `HA_URL` | jeden Lauf | Adresse von Home Assistant, ohne Schrägstrich am Ende |
| `HA_MCP_TOKEN` | jeden Lauf | langlebiges Zugriffstoken |
| `GITHUB_MCP_PAT` | jeden Lauf: muss gesetzt sein, darf leer sein | leer lassen, solange du die Extension `github` nicht brauchst |
| `GOOSE_ADDITIONAL_CONFIG_FILES` | jeden Lauf | Pfad zu `extensions.yaml` |
| `GOOSE_RECIPE_PATH` | Rezepte aus dem Klon über ihren Namen starten | Pfad zu `recipes/`; mehrere Verzeichnisse mit `:` trennen |
| `GOOSE_RECIPE_GITHUB_REPO` | hier nichts | nicht setzen: Goose sucht auf `main` einen Ordner je Rezept, die Rezepte hier sind aber einzelne Dateien, also findet es keines |
| `TASK_X_REMOTE_TASKFILES`, `TASK_TRUSTED_HOSTS` | nur die `task`-Befehle | `1` und `raw.githubusercontent.com` |

Eine Variable, die unter den `env_keys` einer Extension steht, wirkt fehlend anders als leer. Fehlt sie, stoppt sie jeden Lauf vor dem Start, mit `Configuration value not found: <VAR>`, es sei denn, Goose findet in seiner eigenen Konfiguration einen Wert dieses Namens. Ist sie leer, fällt nur ihre Extension aus dem Lauf, mit der Warnung `Failed to start extension`.

## Projekt-Skills

Werden namentlich aus `.claude/skills/` geladen. Die Auffindung ist relativ zum Arbeitsverzeichnis des Goose-Prozesses.

**Gartenverfahren** — die meisten lesen den Kamerplanter-MCP-Server, bei den übrigen steht es dabei:

| Skill | Beantwortet |
|-------|-------------|
| `plant-context-collect` | Was für genau diese Pflanze normal ist |
| `plant-photo-read` | Was ein Tagebuchfoto zeigt, gemessen an diesem Kontext |
| `nutrient-imbalance-assess` | In welche Richtung ein Nährstoffproblem läuft |
| `pest-pressure-assess` | Ob ein Schädlingsverdacht seine Falsifikationstests übersteht |
| `species-baseline-verify` | Ob dem Artdatensatz zu trauen ist |
| `plant-toxicity-assess` | Ob eine Art für Kinder, Hunde, Katzen oder Weidetiere giftig ist; stützt sich auf Webquellen |
| `woody-plant-care-assess` | Wann und wie stark ein Gehölz geschnitten wird und ob es winterhart ist; stützt sich auf Webquellen |
| `plant-lifecycle-resolve` | Einjährig, zweijährig oder mehrjährig — und die daraus folgenden Fenster |
| `diary-analysis-claim` | Das Claim-and-Submit-Protokoll der Analyse-Warteschlange |
| `garden-context` | Was über einen Garten bekannt ist und was fehlt |
| `decision-policy` | Wie weit einer Empfehlung zu trauen ist; liest keinen Garten, arbeitet auf den übergebenen Belegen |
| `site-analysis` | Was über einen Standort bekannt ist, Parameter für Parameter, und was nicht |
| `crop-selection` | Welche Kandidaten ein Standort trägt, mit Gründen und verfehlten Bedingungen |
| `planting-calendar` | Die Fenster für Aussaat, Umpflanzen und Ernte je Kultur und Wachstumsperiode, mit der Regel dahinter |
| `plant-planning` | Vorschläge für Pflanzdurchläufe mit Kennungen, Begründung und Konfidenz; ruft kein Werkzeug auf |
| `rotation-history-collect` | Familie, Bedarfsklasse und Gründüngungseignung jeder Kultur sowie Pflanzen und Inspektionen je Standort, archivierte eingeschlossen |
| `crop-rotation-planning` | Eine Familie je Beet und Saison, mit einem Urteil und seiner Regel für jede betrachtete Kultur und jedem Konflikt benannt; ruft kein Werkzeug auf |
| `companion-spacing-collect` | Die Nachbarn jeder Kultur im Katalog mit ihren Werten und ihre Saatdichte nur als Kontext |
| `succession-planning` | Welche Durchläufe in einem Beet aufeinander folgen können, und gestaffelte Aussaaten im Abstand des Aufrufers; ruft kein Werkzeug auf |
| `bed-layout-planning` | Welcher Durchlauf in welchem Beet steht, sein Bedarf und die Kapazität je Beet und Monat; ruft kein Werkzeug auf |
| `diary-measurements-read` | Die erfassten Messwerte aus dem Tagebuch einer Pflanze, mit einem Bericht, wie viel gelesen wurde |
| `care-planning` | Die Domänenergebnisse in einer nach Dringlichkeit geordneten Liste, mit dem, was keine Handlung ergibt; ruft kein Werkzeug auf |
| `watering-decision` | Jetzt gießen, warten oder unzureichender Beleg, aus dem gegenwärtigen Zustand der Pflanze; ruft kein Werkzeug auf |
| `fertilization-decision` | Düngen, nicht düngen oder unzureichender Beleg, aus der Nährstoffprüfung; ruft kein Werkzeug auf |
| `growth-stage-assessment` | Erfasstes Stadium passend, fraglich oder unzureichender Beleg, aus Beobachtungen gegen zeitliche Erwartungen; liest Phasenstatus und Phasenverlauf |
| `weather-impact-analysis` | Wetterexpositionen je Faktor, getrennt von Symptomen; liest eine Home-Assistant-Wetter-Entität nur, wo erlaubt |
| `plant-health-assessment` | Kandidaten-Erklärungen je Klasse, jede gestützt, Vermutung, widerlegt oder nicht beurteilbar, und ein Gesamtergebnis; ruft kein Werkzeug auf |
| `pest-ipm-planning` | Bestätigung, Umweltkorrektur, kulturelle Maßnahmen und gezielte Behandlung in Reihenfolge, mit Voraussetzungen und Sicherheitsauflagen je Behandlung; liest die Katalogdatensätze des Kandidaten |
| `harvest-planning` | Reif, nahe der Reife, nicht reif, nicht erntbar oder unzureichender Beleg aus einem beobachteten Reifemerkmal, eine Sperre durch die Wartezeit und eine Erntereihenfolge für bis zu fünf Pflanzen; liest die Erntereife- und Behandlungsdaten |
| `garden-review` | Verlaufsdatensätze, Leistung der Sorten, Lehren und ein Block für den nächsten Zyklus für einen Garten oder eine Saison; ruft kein Tool auf |

**Prüfperspektiven** — lesen dieses Checkout, nie einen Garten. Eine je Lauf; sie sollen sich uneinig sein:

| Skill | Prüft als |
|-------|-----------|
| `agronomy-review` | Pflanzenwissenschaftlerin, auf biologische Korrektheit |
| `indoor-grower-review` | Zeltbetreiber, auf Alltagstauglichkeit |
| `casual-owner-review` | Jemand mit drei Zimmerpflanzen und wenig Geduld |
| `outdoor-gardener-review` | Beetgärtnerin, über Jahreszeiten und 120 Pflanzen hinweg |

## Agents

`.claude/agents/` enthält ausschließlich Messsonden, keine Arbeitsartefakte. Ein Projekt-Agent ist aus genau diesem Verzeichnis dispatchbar und aus keinem anderen — nicht aus `.agents/agents/`, das Gooses eigene Dokumentation empfiehlt, und nicht aus einem Plugin. Siehe die [Spezifikation des Rezeptprojekt-Musters](https://github.com/nolte/kamerplanter-goose/blob/develop/spec/goose/recipe-project-pattern/de.md).
