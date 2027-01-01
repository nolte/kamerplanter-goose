# Goose-Rezept-Projektmuster

Status: Entwurf
Portfolio-Scope: local

## Kontext

Ein Repository, das wiederverwendbare Goose-Rezepte ausliefert, stößt auf dieselben Hindernisse, unabhängig davon, was die Rezepte tun. Extension-Blöcke werden in jede Datei kopiert. Ein Zugangsdatum wird still nicht ersetzt, und der Lauf meldet einen Serverausfall. Eine Nebenbedingung im falschen Schlüssel wird bei einem Headless-Lauf ignoriert. Der Agent hält am Ende Werkzeuge, die niemand deklariert hat.

Nichts davon lässt sich durch Lesen eines Rezepts entdecken. Jede Regel unten wurde gegen **Goose 1.45.0** mit dem Provider `claude-code` gemessen — durch Mitschnitt der tatsächlich abgesetzten Requests und durch Abfragen der Werkzeugoberfläche des laufenden Agenten —, weil beobachtetes und dokumentiertes Verhalten an mehreren Stellen auseinandergehen.

Diese Spec ist die Mechanik-Ebene dieses Repositorys. Die Backend-Specs unter `spec/mcp/` beschreiben, *was ein Server anbietet*; diese hier beschreibt, *wie ein Goose-Projekt darum herum gebaut wird*, sodass dieselbe Regel nicht je Backend wiederholt wird.

Leserschaft: alle, die hier ein Rezept ergänzen, sowie alle, die ein vergleichbares Goose-Repository beginnen und die Fehlermodi vorab kennen wollen statt einzeln je Debugging-Sitzung.

## Ziele

- Ein MCP-Server wird einmal pro Repository deklariert, nicht einmal pro Rezept
- Ein falsch konfiguriertes Zugangsdatum erzeugt eine Meldung, die das Zugangsdatum benennt, keinen Fehlbericht über den Server
- Die Lese-/Schreibgrenze eines Rezepts ist am Dateinamen sichtbar und dort durchgesetzt, wo Goose tatsächlich durchsetzt
- Die Werkzeuge, die ein Agent wirklich hält, sind bekannt, bevor ihm ein Rezept anvertraut wird
- Ein Rezept, das die Skills eines Projekts wiederverwendet, benennt, was es von der Umgebung braucht, statt still zu scheitern, wenn es fehlt
- Ein neues Rezept kostet einen Prompt, kein Setup

## Nicht-Ziele

- Prompt-Gestaltung oder Ausgabeformat von Rezepten
- Welche MCP-Backends genutzt werden und was deren Tools bedeuten — das ist `spec/mcp/`
- Goose-Provider-Auswahl, Modellwahl oder Kostensteuerung
- Paketierung von Rezepten für Konsumenten außerhalb der Verteilung dieses Repositorys

## Gemessenes Verhalten

### Deklaration von Extensions und Vorrang

Extensions dürfen im `extensions:`-Block eines Rezepts oder in einer geteilten Datei stehen, die über `GOOSE_ADDITIONAL_CONFIG_FILES` geladen wird. **Beide werden nicht zusammengeführt.** Gemessen: Waren eine geteilte und eine rezeptlokale Extension gleichzeitig konfiguriert, verband sich nur die rezeptlokale; der geteilte Eintrag erzeugte überhaupt keinen Request.

Ein Rezept deklariert daher entweder jede Extension, die es braucht, oder gar keine und erbt den geteilten Satz. Ein „geteilt plus eine weitere" gibt es nicht.

Die beiden Orte nutzen unterschiedliche Formen für dieselben Daten:

| Ort | Form |
|-----|------|
| Geteilte Konfigurationsdatei | `extensions:` ist eine **Map**, nach Namen verschlüsselt, jeder Eintrag braucht `enabled: true` |
| Rezept | `extensions:` ist eine **Liste**, ohne `enabled`-Schlüssel |

### Ersetzung von Umgebungsvariablen

`${VAR}` innerhalb einer Extension wird **nur** ersetzt, wenn `VAR` in den `env_keys` dieser Extension steht. Gegen einen Mitschnitt-Server gemessen:

| Deklaration | Was Goose sendete |
|-------------|-------------------|
| `${SECRET}`, ohne `env_keys` | `${SECRET}` — die literale Zeichenkette |
| `${SECRET}` mit `env_keys: ["SECRET"]` | den Wert |
| `{{ param }}` als Rezeptparameter | den Wert |

Der Fehler ist still und irreführend: Das Rezept validiert, die Extension verbindet sich, und der Server antwortet `401`, als wären die Zugangsdaten falsch.

**Eine `env_keys`-Variable, die gar nicht gesetzt ist, bricht den ganzen Lauf ab.** Gemessen am 2026-11-05 mit Goose 1.45.0: Fehlte eine von `HA_URL`, `HA_MCP_TOKEN`, `GITHUB_MCP_PAT` oder `KAMERPLANTER_URL` in der Umgebung, stoppte `goose run` vor der Sitzung mit `Failed to fetch secret '<VAR>' from config: Configuration value not found: <VAR>` und Exit-Code 1 — für jedes Rezept wie für einen einfachen `-t`-Prompt, nicht nur für Läufe, die diesen Server nutzen. Die Meldung zeigt, dass Goose den Wert nach der Umgebung in seiner eigenen Konfiguration sucht; ein dort über `goose configure` hinterlegter Wert würde genügen, was der wahrscheinliche, aber nicht gemessene Grund ist, warum ein nicht gesetzter `KAMERPLANTER_API_KEY` auf derselben Maschine nicht abbrach.

**Eine auf die leere Zeichenkette gesetzte Variable lässt nur ihre Extension wegfallen.** Das hinterlässt `export X=$(pass …)`, wenn `pass` nicht entschlüsseln kann. Am selben Tag für alle vier gemessen: Der Lauf geht weiter, Goose versucht die Extension, und es meldet `Failed to start extension '<name>' … continuing without it`. Eine frühere Beobachtung hielt den leeren Fall als stilles Verschwinden ohne Warnung fest; die Messung vom 2026-11-05 hat das nicht bestätigt. So oder so kann der Agent die fehlenden Tools noch als „keine MCP-Server konfiguriert" deuten, was falsch ist.

`--render-recipe` klärt das nicht: Es druckt `${VAR}` in beiden Fällen unersetzt.

### Templating des Prompts

Der `prompt` eines Rezepts ist eine Vorlage, die Goose rendert, bevor das Modell sie sieht, und ein bedingter Block funktioniert. Gemessen am 2026-11-06 mit `goose run --render-recipe` an einem Probe-Rezept mit `{% if view == "months" %}MONTHS BRANCH{% else %}RUNS BRANCH{% endif %}`: `view=runs` ergab `RUNS BRANCH`, `view=months` ergab `MONTHS BRANCH`. Ein Tag muss eingerückt sein wie der übrige Blockskalar — in Spalte 0 lädt die Datei nicht, mit `Invalid recipe: found character that cannot start any token`. `--render-recipe` zeigt, was ein Lauf bekommt; es ruft kein Modell auf, was das Modell mit dem gerenderten Text macht, ist also eine eigene Frage.

Deshalb kann ein Rezept zwei Berichtsformen über derselben Orchestrierung bedienen: `garden-plan` mit `view=months` hat `season-plan` ersetzt, und `garden-review` mit gesetztem `season` hat `season-review` ersetzt (#87). Der Validator liest den ungerenderten Text, ein Policy-Block innerhalb einer Bedingung würde also mitgezählt, obwohl ein gerenderter Lauf ihn nie sehen könnte.

### Auffinden und Verteilung von Rezepten

- `GOOSE_RECIPE_PATH` akzeptiert mehrere Verzeichnisse, getrennt durch `:`
- Das Auffinden ist **flach** — `*.yaml` direkt unter jedem Verzeichnis; Unterordner werden nicht durchlaufen
- `GOOSE_RECIPE_GITHUB_REPO` nimmt `owner/repo` und holt Rezepte nach Namen. Es sucht im Wurzelverzeichnis von `origin/main` ein Verzeichnis mit dem Namen des Rezepts, ein flaches `recipes/`-Verzeichnis wird also nicht bedient. Gemessen am 2027-01-01 mit Goose 1.45.0 gegen dieses Repository: `goose run --recipe connectivity-check --explain` brach ab mit `fatal: not a valid object name: origin/main:connectivity-check` und `No recipe file found`
- Es holt **nur Rezepte**. Eine geteilte Extension-Datei ist nicht Teil dieser Übertragung, sodass ein so bezogenes Rezept ohne Server ankommt, sofern der Konsument die Konfiguration nicht separat bereitstellt

### Wo Nebenbedingungen durchgesetzt werden

Ein Rezept mit `instructions`, aber ohne `prompt`, lädt und validiert, scheitert dann bei einem Headless-Lauf mit `no text provided for prompt`. Nebenbedingungen, die nur in `instructions` stehen, wurden beobachtet ignoriert. Was gelten muss, gehört in `prompt`.

### Werkzeugoberfläche des Providers

Der Provider ist nicht zwingend ein nackter Modell-Endpunkt. Gemessen mit `GOOSE_PROVIDER=claude-code` meldete ein Rezept ohne jede Extension und ohne geladene geteilte Konfiguration dennoch **29 Nicht-MCP-Tools**, darunter `Bash`, `Read`, `Write`, `Edit`, `WebFetch`, `WebSearch`, `Agent`, `Workflow`, `Skill` sowie die Familien `Task*` und `Cron*`.

Ein „nur lesendes" Rezept hält unter einem solchen Provider Shell-Zugriff, Schreibzugriff auf Dateien und die Fähigkeit, Subagenten zu starten. Seine Nur-Lese-Eigenschaft ist **Prompt-Disziplin, keine technische Grenze**. MCP-Tools aus Goose-Extensions erscheinen als `mcp__<server>__<tool>`.

Die Zahl ist nicht stabil: Eine wiederholte Inventur am 2026-08-05 ergab beim selben Provider **32** Nicht-MCP-Tools, von denen nur zehn (`Agent`, `Bash`, `Edit`, `Read`, `ReportFindings`, `ScheduleWakeup`, `Skill`, `ToolSearch`, `Workflow`, `Write`) direkt aufrufbar waren — der Rest lag zurückgestellt hinter `ToolSearch` und brauchte zuerst einen Schema-Abruf. Zurückgestellt heißt nicht abwesend: `Bash` und `Write` gehören ohnehin zum direkt aufrufbaren Satz, die obige Grenze verschiebt sich also nicht.

**Der Provider ersetzt den gesamten Goose-Werkzeugsatz, nicht einen Teil davon.** In derselben Inventur erschien keine einzige Goose-Platform-Extension — kein Tool aus `developer`, `todo`, `analyze` oder `summon` —, obwohl alle vier in `~/.config/goose/config.yaml` auf `enabled: true` stehen. Nur MCP-Extensions überleben die Ersetzung, als `mcp__*`. Was Goose als Platform-Tool anbietet, ist unter diesem Provider deshalb als fehlend anzunehmen, bis das Gegenteil gemessen ist.

### Verfügbarkeit von Plugins

Unter dem Provider `claude-code` gemessen:

| Fähigkeit | Ergebnis | Beleg |
|-----------|----------|-------|
| Plugin-**Skill** laden | funktioniert | `Skill(frontend-design:frontend-design)` aus dem Plugin-Cache geladen |
| Plugin-**Agent** dispatchen | scheitert | `Agent type '…' not found. Available agents: claude, Explore, general-purpose, Plan, statusline-setup` |

Sichtbar sind nur Skills aus Plugins, die installiert und aktiviert sind; Skills, die in einer interaktiven Claude-Code-Sitzung über einen anderen Mechanismus erreichbar sind, nicht.

**Auch die Hooks der Plugins eines Nutzers laufen in einem Rezept-Lauf.** Gemessen am 2027-01-01 mit Goose 1.45.0 in einem einzelnen `goose run` ohne Dialog, mit einer einzeiligen Aufgabe und einem für den Nutzer aktivierten Plugin: Dessen Protokoll hält den Start seiner Handler für `SessionStart`, `UserPromptSubmit` und `Stop` fest, und der `Stop`-Handler stellte drei Beiträge der Sitzung zum Speichern in eine Warteschlange. Der Server des Plugins lief nicht; ob Text aus früheren Sitzungen in die Eingabe gelangt, wurde also nicht gemessen. Daraus folgt: Ein Plugin, das Sitzungen speichert, speichert auch Rezept-Läufe. Welche Plugins aktiv sind, regeln die Einstellungen, zum Beispiel `enabledPlugins` in der `.claude/settings.local.json` des Projekts; ein Rezept-Feld dafür ist nicht bekannt.

### Agents aus einem Projekt-Checkout

Dass ein Plugin-Agent unerreichbar ist, sagt nichts über einen Agent, der im Checkout selbst definiert ist. Goose dokumentiert eine eigene Agent-Ebene — Markdown-Dateien mit den Frontmatter-Schlüsseln `name`, `description` und `model`, aufgefunden unter `.agents/agents/`, `.goose/agents/` und `.claude/agents/` im Projekt sowie deren `~`-Entsprechungen, aufgerufen im Gespräch per `@name` oder per Delegationsbitte. Als Ort für neue Projekt-Agents nennt sie `.agents/agents/`.

Gemessen am 2026-08-07 mit zwei Sonden-Agents, deren einzige Aufgabe eine Ein-Wort-Antwort ist und die sich nur im Verzeichnis unterscheiden:

| Fähigkeit | Ergebnis | Beleg |
|-----------|----------|-------|
| Projektlokalen **Agent-Typ** auflisten | funktioniert | `probe-agent-reachable` erschien neben den fünf eingebauten Typen in der Registry, mit eigener `description` und `(Tools: Read)` |
| Aus `.claude/agents/` dispatchen | funktioniert | `Agent(subagent_type: probe-agent-reachable)` lieferte `reachable` |
| Den Zwilling aus `.agents/agents/` dispatchen | scheitert | `Agent type 'probe-agents-dir' not found. Available agents: claude, Explore, general-purpose, Plan, probe-agent-reachable, statusline-setup` |
| Plugin-Agent im selben Lauf dispatchen | scheitert | `Agent type 'nolte-shared:project-structure-reviewer' not found.` — dieselbe Liste |

Drei Ergebnisse aus einem Lauf klären, welche Ebene antwortet. Die Registry führt Claude Codes eigene eingebaute Typen (`Explore`, `Plan`, `general-purpose`), der Dispatch läuft über das `Agent`-Tool des Providers mit einem `subagent_type`, und gelesen wird ausschließlich das `.claude/`-Verzeichnis. **Das ist die Agent-Ebene des Providers, nicht die von Goose** — die genaue Entsprechung zur Lage bei den Skills, wo der `.claude/skills/`-Leser des Providers überlebt und Gooses `load_skill` nicht.

Daraus folgt eine Falle, denn die beiden Ebenen sind sich über den Ablageort uneinig:

| Verzeichnis | Gooses Dokumentation | Aus einem Recipe-Lauf hier erreichbar |
|-------------|----------------------|----------------------------------------|
| `.claude/agents/` | unterstützt, überkommen | ja |
| `.agents/agents/` | empfohlen für neue Projekt-Agents | **nein** |
| `~/.claude/plugins/*/agents/` | nicht Gooses Mechanismus | nein |

Wer Gooses eigener Empfehlung folgt, legt einen Projekt-Agent dorthin, wo dieser Provider ihn nicht sieht — und der Fehlschlag ist ein schlichtes „not found" gegen eine Liste, die vollständig aussieht. Ob Gooses `@name`-Aufruf unter einem nativen Provider funktioniert, ist hier ungetestet; konfiguriert ist nur `claude-code`, sodass „unter diesem Provider abwesend" und „überall abwesend" ununterscheidbar bleiben — genau wie bei `load_skill`.

Die Auffindung ist genauso arbeitsverzeichnisrelativ wie bei Projekt-Skills und trägt dieselbe Fehlerart: Ein aus einem anderen Verzeichnis gestarteter Lauf verliert den Agent ohne Fehlermeldung. Anders als bei einem Skill gibt es kein Gegenstück zu `disable-model-invocation`, ein Agent lässt sich einem nicht-interaktiven Lauf also nicht vorenthalten.

Dieses Repository liefert dennoch Skills statt Agents, weil ein Skill im Kontext des Aufrufers läuft und mit den übrigen komponiert, statt aus einem frischen Kontext zu antworten. Die beiden Sonden existieren, damit die Aussagen oben Messungen bleiben und keine Annahmen — andere Agents gibt es hier nicht.

### Skills aus einem Projekt-Checkout

Goose hat eine eigene Skill-Ebene — eine Platform-Extension `skills`, den Befehl `goose skills list` und ein Tool `load_skill`, dokumentiert als „Load a skill's full content into your context so you can follow its instructions". Gefunden werden Skills unter `.claude/skills/`, `.agents/skills/` und `.goose/skills/` im aktuellen Projekt sowie unter `~/.agents/skills/`, `~/.agents/plugins/*/skills/` und `builtin://skills/`.

**Unter dem Provider `claude-code` ist diese Ebene unerreichbar.** `goose skills list` aus einem Projekt-Checkout heraus listete dessen 18 Skills vollständig auf, doch ein im selben Verzeichnis gestarteter Lauf meldete `load_skill` als abwesend — im Einklang mit der oben beschriebenen Ersetzung des gesamten Werkzeugsatzes. `goose skills list` ist eine Aussage über das Auffinden, nicht über die Verfügbarkeit zur Laufzeit.

Was stattdessen funktioniert, ist das providereigene Gegenstück, das dasselbe Verzeichnis `.claude/skills/` liest — relativ zum **Arbeitsverzeichnis des Goose-Prozesses**. Durchgängig gemessen: Ein über `GOOSE_RECIPE_PATH` aus dem einen Repository aufgelöstes Rezept, ausgeführt mit dem Arbeitsverzeichnis eines zweiten Repositorys, lud den Projekt-Skill dieses zweiten Repositorys und erhielt den `{{ parameter }}` des Rezepts als `$ARGUMENTS` des Skills.

Ein einziger Frontmatter-Schlüssel entscheidet, ob ein Projekt-Skill für einen Rezept-Lauf überhaupt existiert:

| Skill-Frontmatter | Für einen Rezept-Lauf sichtbar |
|-------------------|--------------------------------|
| ohne Schlüssel `disable-model-invocation` | ja |
| `disable-model-invocation: true` | nein |

Gemessen mit zwei ansonsten identischen Probe-Skills in einem Verzeichnis: Der Lauf listete den ersten und nicht den zweiten. Der Schlüssel bedeutet „nur ein Mensch darf das aufrufen, per Slash-Befehl" — und ein Rezept-Lauf hat keinen Menschen. Goose' eigenes `skills list` ignoriert den Schlüssel und zeigt solche Skills trotzdem an; die beiden Sichten widersprechen sich also, und die optimistische ist die, die das Rezept nicht ausführt.

**Die Skill-Liste eines Laufs zeigt die meisten Projekt-Skills ohne ihre Beschreibung.** Gemessen am 2026-11-06: Ein Headless-Lauf in diesem Checkout, gebeten, seine Skill-Liste wörtlich wiederzugeben, führte alle 32 Projekt-Skills unter 113, aber nur 5 Projekt-Skills mit Beschreibung (`bed-layout-planning`, `crop-rotation-planning`, `nutrient-imbalance-assess`, `plant-context-collect`, `succession-planning`) und 40 der 113 insgesamt. Die Länge entscheidet das nicht: Die fünf behaltenen liegen zwischen 456 und 826 Zeichen, und die vier kürzesten (423–444) fielen weg. Beschreibungen zu kürzen hilft also nicht, und über die Grenze des Formats von 1.024 Zeichen hinaus wird kein Budget für das Repository gesetzt. Ein Rezept ist nicht betroffen, weil es jeden Skill, den es lädt, beim Namen nennt; eine Beschreibung zählt nur dort, wo das Modell einen Skill selbst wählt. Die übrigen 81 Einträge sind Plugin- und eingebaute Skills des Nutzers, die dieselbe Liste teilen und die keine Datei hier steuert.

**Ein verdichteter Kontext behält nur den Anfang jedes Skills.** So steht es in der Dokumentation von Claude Code: Nach einer Verdichtung bleiben die ersten 5.000 Token jedes geladenen Skills und 25.000 Token aller Skills zusammen, die zuletzt geladenen zuerst (<https://code.claude.com/docs/en/skills>). In einem Lauf dieses Repositorys wurde das nicht beobachtet. Was am Ende eines langen Skills steht, geht zuerst verloren, und ebenso die Skills, die ein langer Lauf am Anfang geladen hat. Die Grenzen unten rechnen mit vier Bytes je Token, das ist eine Schätzung.

Das Arbeitsverzeichnis ist der einzige Hebel. Gemessen änderten weder `GOOSE_SEARCH_PATHS` noch `GOOSE_WORKING_DIR` etwas am Gefundenen; das Rezept-Schema kennt keinen Schlüssel `skills:` und `goose run` kein entsprechendes Flag. Einem Symlink `.claude/skills` in ein anderes Checkout wird **gefolgt**, was das Auffinden verlagert, ohne den Prozess zu verlagern — ein Skill, der die Dateien seines eigenen Repositorys liest, braucht dieses Repository aber ohnehin als Arbeitsverzeichnis.

### Unter-Rezepte

Das Rezept-Schema nimmt eine Liste `sub_recipes:` an — Einträge mit `name`, `path`, `values` und `sequential_when_repeated` —, und `goose run` nimmt ein wiederholbares Flag `--sub-recipe`. Beides ist der naheliegende Weg, einen Warteschlangen-Läufer zu bauen, der ein Einzel-Rezept je Element aufruft.

**Unter dem Provider `claude-code` funktioniert keines von beidem.** Gemessen am 2026-08-05 mit einem Kind-Rezept, dessen einzige Aufgabe ein `touch` auf eine Markierungsdatei war: mit einem `sub_recipes:`-Block und ebenso mit `--sub-recipe` meldete der Lauf kein Unter-Rezept-Tool, und **es entstand keine Markierungsdatei**. Der Mechanismus ist als Goose-Tool registriert und verschwindet damit in derselben Ersetzung des Werkzeugsatzes, die auch `load_skill` entfernt.

Der Fehlermodus verdient eine eigene Erwähnung, weil er kein sauberer Fehler ist. Auf die Frage, ob ein Unter-Rezept-Tool existiere, antwortete ein Lauf einmal mit `subrecipe__echo_child` — ein plausibler, aus dem Feld `name:` des Rezepts konstruierter Name, ohne dass ein solches Tool vorhanden gewesen wäre. Die Behauptung eines Modells, es habe ein Unter-Rezept aufgerufen, ist kein Beleg dafür, dass etwas lief; nur eine beobachtbare Nebenwirkung ist es.

Eine Schleife über N Elemente hat hier deshalb zwei Formen: innerhalb eines Rezepts über geteilte Skills iterieren und einen Kontext für den ganzen Stapel in Kauf nehmen, oder je Element einen eigenen Goose-Prozess aus einem Shell-Skript starten, was die Isolation je Element erhält und einen Prozessstart kostet.

`goose plugin install <git-url>` installiert ein Git-Repository mit `plugin.json` (oder `.goose-plugin/plugin.json` oder `.plugin/plugin.json`) samt `skills/`, `agents/` und `.mcp.json` nach `~/.agents/plugins/` und hebt das Auffinden auf der Goose-Seite aus dem Arbeitsverzeichnis heraus. Hier hilft das nicht: Das Tool, das solche Skills laden würde, ist genau das, welches der Provider entfernt hat.

## Projektlayout

```
recipes/                       ein Rezept je Datei, flach — das ausgelieferte Artefakt
extensions.yaml                jeder MCP-Server, einmal deklariert
spec/                          diese Ebene plus eine Spec je Backend
.envrc                         Endpunkte, Zugangsdaten-Abrufe, Konfigurationspfad
```

## Anforderungen

- **MUSS [MUST]** jeden MCP-Server genau einmal für das Repository deklarieren — in `extensions.yaml` —, und Rezepte, die sich darauf stützen, **DÜRFEN NICHT [MUST NOT]** einen eigenen `extensions:`-Block tragen, da ein rezeptlokaler Block den geteilten Satz ersetzt, statt ihn zu erweitern
- **MUSS [MUST]** jede `${VAR}`, die eine Extension referenziert, in deren `env_keys` aufführen, wo immer die Extension deklariert ist
- **MUSS [MUST]** Zugangsdaten aus der Umgebung beziehen; ein literales Zugangsdatum **DARF NICHT [MUST NOT]** in einem Rezept, in `extensions.yaml` oder in einer versionierten Datei auftauchen
- **MUSS [MUST]** jede Nebenbedingung, die gelten muss, in den `prompt` des Rezepts setzen; `instructions` **KANN [MAY]** Rahmen und Ton tragen, **DARF** aber **NICHT [MUST NOT]** der einzige Ort eines Verbots sein
- **MUSS [MUST]** die konkreten Tools benennen, die ein nur lesendes Rezept nicht aufrufen darf, statt nur die Kategorie zu beschreiben, damit das Verbot nicht von der Einordnung des Modells abhängt
- **MUSS [MUST]** das Dateinamens-Suffix `-apply` tragen und die Wirkung in `description` benennen, wenn ein Rezept ein Tool aufruft, das den Zustand eines Backends ändert: Kamerplanters Klassen `mcp.write` und `mcp.setup` sowie jedes Home-Assistant-Tool, das aktuiert — ein Gerät ein- oder ausschalten, einen Wert setzen, ein Skript, eine Szene oder eine Automation ausführen. Maschinell prüfbar ist nur die Kamerplanter-Hälfte, weil dieser Katalog aufzählbar ist und der von Home Assistant je Instanz zusammengesetzt wird; die aktuierende Hälfte ruht auf der [Home-Assistant-Server-Spezifikation](../../mcp/home-assistant-mcp-server/de.md) und auf dem Review
- **DARF NICHT [MUST NOT]** das Suffix tragen, wenn ein Rezept keinen Backend-Zustand ändert und nur eine Datei in den gitignorierten `.audits/`-Baum schreibt, und **MUSS [MUST]** stattdessen in seiner `description` sagen, was es schreibt. Das Suffix ist eine Aussage über den Garten von jemandem, nicht über das Dateisystem, und es an einen Bericht zu verschwenden, den niemand verlieren kann, entwertet es dort, wo es zählt
- **MUSS [MUST]** `recipes/` flach halten; Gruppierung **MUSS [MUST]** in Dateinamen kodiert werden, da das Auffinden keine Unterverzeichnisse durchläuft
- **MUSS [MUST]** im README des Repositorys angeben, dass der Bezug von Rezepten über `GOOSE_RECIPE_GITHUB_REPO` das separate Bereitstellen der Extension-Konfiguration erfordert
- **DARF NICHT [MUST NOT]** einen nur lesenden Prompt als Sicherheitsgrenze behandeln, wenn der Provider Ausführungswerkzeuge mitbringt; ein Rezept, das nicht vertrauenswürdige Eingaben verarbeitet, **MUSS [MUST]** unter einem Provider ohne solche Werkzeuge oder unter `--no-profile` laufen
- **MUSS [MUST]** das erforderliche Arbeitsverzeichnis in der `description` eines Rezepts benennen, das einen Projekt-Skill lädt, da das Auffinden von Skills relativ zum Arbeitsverzeichnis des Goose-Prozesses geschieht und ein anderswo gestartetes Rezept den Skill ohne Fehlermeldung verliert
- **DARF NICHT [MUST NOT]** `load_skill` aufrufen oder sich anderweitig auf Goose' eigene Skill-Ebene stützen, solange der Provider den Goose-Werkzeugsatz ersetzt; ein von `goose skills list` angezeigter Name **DARF NICHT [MUST NOT]** als Beleg dafür gelten, dass der Skill zur Laufzeit ladbar ist
- **DARF NICHT [MUST NOT]** sich unter einem solchen Provider auf `sub_recipes:` oder `--sub-recipe` stützen, und **MUSS [MUST]** jeden behaupteten Unter-Rezept-Aufruf an einer beobachtbaren Nebenwirkung prüfen statt am Bericht des Laufs, da ein Lauf ein plausibles, nicht existierendes Unter-Rezept-Tool benennt
- **DARF NICHT [MUST NOT]** `disable-model-invocation: true` in einem Projekt-Skill tragen, den ein Rezept laden soll, da der Schlüssel den Skill für jeden nicht-interaktiven Lauf unsichtbar macht
- **MUSS [MUST]** einen Projekt-Agent unter `.claude/agents/` ablegen statt unter dem von Gooses eigener Dokumentation empfohlenen `.agents/agents/`, da nur Ersteres in der Registry steht, die ein Lauf unter diesem Provider sieht
- **MUSS [MUST]** das erforderliche Arbeitsverzeichnis in der `description` eines Rezepts benennen, das einen projektlokalen Agent dispatcht — aus demselben Grund wie bei einem Skill: `.claude/agents/` löst gegen das Arbeitsverzeichnis des Goose-Prozesses auf, und es gibt keinen Frontmatter-Schlüssel, der einen Agent gezielt unsichtbar machen würde, wenn es das nicht tut
- **MUSS [MUST]** seine Werkzeugpolitik im `prompt` unter zwei wörtlichen Markern führen — `Forbidden by name:` und, bei einem `-apply`-Rezept, `Permitted by name:` —, die jeweils einen Block eröffnen, dessen Rumpf aus in Backticks gesetzten Werkzeugnamen und Satzzeichen besteht. Ein Name innerhalb eines solchen Blocks ist Politik, ein Name außerhalb aller Blöcke ein Aufruf. Das über eine Konvention statt über das Lesen der umgebenden Prosa zu entscheiden, macht es überhaupt prüfbar: Zwölf Review-Runden flossen in einen Parser, der es aus Satz- und Listenstruktur erschloss, und er las es durchgehend in beide Richtungen falsch. Ein Marker innerhalb von Code — einem Fenced-Block oder einem Inline-Span, dessen Backtick-Folgen sich wie in CommonMark paaren — ist eine Erwähnung der Konvention und eröffnet keinen Block, sodass eine zitierte Vorlage weder eine Politik deklariert noch den Aufruf dahinter verbirgt. Eine Lesart ist die Ausnahme: ob ein Skill, den ein nur lesendes Rezept lädt, einen Schreibzugriff erlaubt — dort zählt ein `Permitted by name:`-Block auch innerhalb von Code, weil das Modell ihn liest und die strenge Lesart diejenige ist, die scheitert
- **MUSS [MUST]** jeden Policy-Block (`Forbidden by name:`, `Permitted by name:`, `Forbidden on Home Assistant:`) außerhalb eines `{% if %}`- oder `{% for %}`-Blocks in seinem `prompt` halten. Jede Prüfung hier liest die ungerenderte Vorlage; ein Block innerhalb einer Bedingung wird mitgezählt, obwohl der gerenderte Prompt ihn womöglich nicht enthält.
- **MUSS [MUST]** `decision-policy` im `prompt` vor dem ersten Projekt-Skill laden, dessen Anweisung verlangt, sie anzuwenden. Skills kommen in der Reihenfolge in den Kontext, in der sie geladen werden; eine danach geladene Richtlinie fehlte also, als der frühere Skill sie brauchte, und der Lauf zeigt keinen Fehler.
- **MUSS [MUST]** eine `SKILL.md` auf höchstens 20.000 Bytes halten und Einzelheiten in Dateien unter `references/` des Skills auslagern, jede in der `SKILL.md` bei dem Schritt genannt, der sie braucht. Eine `SKILL.md` nahe dieser Größe **SOLLTE [SHOULD]** ihre harten Regeln vor dem Ablauf nennen. Trägt eine Referenzdatei eine Sicherheitsbedingung, **MUSS [MUST]** die `SKILL.md` sagen, was gilt, wenn die Datei nicht gelesen wurde. Eine Referenzdatei **DARF NICHT [MUST NOT]** ein zustandsänderndes Werkzeug nennen, weil die Policy-Prüfungen nur die `SKILL.md` lesen.
- **MUSS [MUST]** in einem Rezept, dessen geladene Skills zusammen mehr als 100.000 Bytes haben, den Lauf anweisen, einen Skill erneut zu laden, wenn sein Text nicht mehr im Kontext steht
- **MUSS [MUST]** die Anweisung eines Projekt-Skills von seiner Erläuterung über Überschriften trennen: Erläuterung ist genau der Inhalt unter einer ATX-Überschrift der Ebene 2, deren Text wörtlich `Gotchas` oder `Source` lautet, bis zur nächsten Überschrift der Ebene 1 oder 2, ATX oder Setext — exakt und unter Beachtung der Groß- und Kleinschreibung verglichen; eine Zeile innerhalb eines umzäunten Codeblocks oder eines HTML-Kommentars zählt nie als Überschrift, und eine Setext-Überschrift kann einen Erläuterungsabschnitt beenden, aber nie eröffnen. Alles andere ist Anweisung: der Text vor der ersten Überschrift, Frontmatter eingeschlossen; jede andere Überschrift; ein `### Gotchas`, das unter einem anderen Abschnitt verschachtelt ist; und ein umzäunter Block außerhalb der beiden Erläuterungsabschnitte. Das über eine wörtliche Überschrift statt über das Lesen des Satzes zu entscheiden, hält es prüfbar — aus demselben Grund wie bei den Policy-Markern
- **MUSS [MUST]** die Policy-Marker-Regel innerhalb der Anweisung eines Skills unverändert anwenden: Ein zustandsändernder Name innerhalb eines `Forbidden by name:`- oder `Permitted by name:`-Blocks ist Politik, jeder andere, bloß oder mit Server-Präfix, ist ein Aufruf. Ein Skill **KANN [MAY]** nur die Namen aufrufen, die sein eigener `Permitted by name:`-Block führt — ein Skill hat keinen Dateinamen-Suffix, also ist dieser Block seine einzige Erlaubnis, wo die eines Rezepts der `-apply`-Suffix ist. Eine Zeile, deren Wortlaut eine Prozess-Spec wörtlich vorschreibt, **KANN [MAY]** durch eine Ausnahme im Validator gehalten werden, die genau diese Zeile speichert, diese Spec nennt und fehlschlägt, sofern die Zeile nicht genau einmal vorkommt; die Ausnahme gilt je exakter Zeile, nie für ein Präfix und nie je Skill
- **MUSS [MUST]** in einem Rezept ohne `-apply`-Suffix das Schalten über Home Assistant im `prompt` unter dem wörtlichen Marker `Forbidden on Home Assistant:` verbieten, und der Satz, in dem dieser Marker steht — bis zum ersten `.`, `!` oder `?`, dem Leerraum folgt, früher beendet durch eine Leerzeile, einen Listeneintrag (`-`, `*`, `+`, `1.`, `1)`), der nicht tiefer eingerückt ist als die Zeile des Markers, oder eine Prosazeile, die weniger eingerückt ist als der Text der Marker-Zeile — **MUSS [MUST]** die fünf Kategorien `on or off`, `value`, `script`, `scene` und `automation` nennen; auch der Punkt einer Abkürzung (`e.g.`) beendet diesen Satz, ein Marker innerhalb von Code (einem Fenced-Block oder einem wie oben gepaarten Inline-Span) eröffnet keinen, die Begriffe werden als ganze Wörter (ein Plural-`s` erlaubt) ohne Rücksicht auf Groß- und Kleinschreibung und mit zusammengefasstem Leerraum abgeglichen, mehrere Marker zählen gemeinsam. Dasselbe Rezept **MUSS [MUST]** `TimeTillErnte` und `time_till` innerhalb eines `Forbidden by name:`-Blocks seines `prompt` nennen und nirgends außerhalb eines solchen — ein Name außerhalb jedes Blocks ist ein Aufruf, und `Permitted by name:` ist in einem nur lesenden Rezept keine Policy —, und ein Projekt-Skill **MUSS [MUST]** sie nur innerhalb eines Policy-Blocks seiner Anweisung nennen; ein Skill, der sie unter `Permitted by name:` führt, erlaubt einen Schreibzugriff, und ein nur lesendes Rezept **DARF NICHT [MUST NOT]** ihn laden. Warum die schaltende Seite eine Kategorie bleibt und diese beiden Intents beim Namen genannt werden, begründet die [Home-Assistant-Server-Spezifikation](../../mcp/home-assistant-mcp-server/de.md). Die fünf Begriffe sind Schlüsselwörter, keine Struktur: Ein Absatz kann sie enthalten, ohne etwas zu verbieten; die Bedeutung trägt der Marker, den Rest das Review. `tests/validate_recipes.py` setzt beide Regeln durch
- **DARF NICHT [MUST NOT]** einen Skill, dessen `Permitted by name:`-Block einen zustandsändernden Namen führt, aus einem Rezept ohne `-apply`-Suffix laden. Ein Skill setzt sich in den Kontext des Aufrufers zusammen, also wird eine Erlaubnis, die er deklariert, zu der des Rezepts; das ist das skillseitige Gegenstück zur Regel, dass ein Rezept mit einem `Permitted by name:`-Block ein Schreiber ist. Ein Rezept lädt einen Skill, wenn dessen Name irgendwo im Text des Rezepts als ganzes Token vorkommt, und über einen anderen geladenen Skill, wenn er in dessen Anweisungsabschnitten vorkommt; eine Erwähnung unter `## Gotchas` oder `## Source` erzeugt kein Laden
- **DARF NICHT [MUST NOT]** eine Anweisung, ein zustandsänderndes Tool aufzurufen, in einen Erläuterungsabschnitt eines Skills setzen. Der Guard vertraut dieser Deklaration und kann einen dort geschriebenen Aufruf nicht sehen, also wird diese Hälfte durch Review durchgesetzt — dasselbe Vertrauen, das der `Forbidden by name:`-Block eines Rezeptautors bereits erhält
- **DARF NICHT [MUST NOT]** in einem Skill, der innerhalb des Schreibzyklus eines anderen Skills läuft, die Tools dieses Zyklus verbieten; der Skill nennt sie in seiner Erläuterung als Eigentum des anderen Skills. Ein Verbot setzt sich in den Kontext des Aufrufers zusammen und kämpft gegen die Pflicht, den Zyklus abzuschließen
- **DARF NICHT [MUST NOT]** einen von einem Plugin bereitgestellten Agent-Typ aus einem Rezept dispatchen; in der Registry, die ein Lauf sieht, stehen nur die eingebauten Typen und die aus `.claude/agents/` des Arbeitsverzeichnisses
- **SOLLTE [SHOULD]** ein Konnektivitätsrezept ausliefern, das jeden deklarierten Server nur lesend prüft und je Server PASS/FAIL meldet, und **SOLLTE [SHOULD]** es ausführen, bevor einem anderen Rezept in einer neuen Umgebung vertraut wird
- **SOLLTE [SHOULD]** ein Provider-Oberflächen-Rezept ausliefern, das die Werkzeuge des Agenten inventarisiert, damit die Ausführungsoberfläche eine Messung statt einer Annahme ist
- **SOLLTE [SHOULD]** ein fehlendes Tool als ausdrückliches Schrittergebnis melden, das das Tool benennt, nie als stille Ersetzung
- **SOLLTE [SHOULD]** ein Rezept, das einen Skill lädt, diesen Ladevorgang als benanntes Schrittergebnis melden lassen, da ein nicht geladener Skill einen Lauf hinterlässt, der allein aus dem Prompt weiterhin eine plausible Antwort erzeugt
- **SOLLTE [SHOULD]** die Verfügbarkeit eines Skills in der Zielumgebung messen, bevor ein Rezept sich darauf stützt — so wie die Werkzeugoberfläche des Providers gemessen statt angenommen wird
- **SOLLTE [SHOULD]** beim Melden eines Fehlers ein nicht gesetztes Zugangsdatum von einem nicht erreichbaren Server unterscheiden, da eine nicht gesetzte `env_keys`-Variable den Lauf mit einem Konfigurationsfehler abbricht, der die Variable nennt, und eine leere die Extension hinter einer leicht zu übersehenden Startwarnung wegfallen lässt
- **KANN [MAY]** Extensions innerhalb eines einzelnen Rezepts deklarieren, wenn es eigenständig konsumiert werden soll, wobei es dann auf den geteilten Satz vollständig verzichtet

## Akzeptanzkriterien

- [ ] Jeder MCP-Server erscheint genau einmal im gesamten Repository
- [ ] Kein Rezept, das sich auf `extensions.yaml` stützt, deklariert einen `extensions:`-Block
- [ ] Jede in einer Extension verwendete `${VAR}` steht in deren `env_keys`
- [ ] Keine versionierte Datei enthält ein literales Zugangsdatum
- [ ] Jedes Verbot, auf das sich ein Rezept stützt, steht in seinem `prompt`
- [ ] Jedes Rezept, das ein `mcp.write`- oder `mcp.setup`-Tool aufruft, trägt einen `-apply`-Dateinamen
- [ ] Jedes Rezept, das überhaupt etwas schreibt, sagt das in seiner `description` — mit Suffix oder ohne
- [ ] `recipes/` enthält keine Unterverzeichnisse
- [ ] Das README benennt die Anforderung an die Extension-Konfiguration für über GitHub bezogene Rezepte
- [ ] Ein Konnektivitätsrezept existiert und läuft gegen die aktuelle Umgebung durch
- [ ] Ein Provider-Oberflächen-Rezept existiert und sein letztes Ergebnis ist festgehalten
- [ ] Kein Rezept ruft `load_skill` auf
- [ ] Kein Rezept deklariert `sub_recipes:` oder wird mit `--sub-recipe` gestartet, solange der Provider den Goose-Werkzeugsatz ersetzt
- [ ] Jedes Rezept, das einen Projekt-Skill lädt, benennt das erforderliche Arbeitsverzeichnis in seiner `description`
- [ ] Kein von einem Rezept geladener Skill trägt `disable-model-invocation: true`
- [ ] Kein Rezept dispatcht einen von einem Plugin bereitgestellten Agent-Typ
- [ ] Jeder Projekt-Agent liegt unter `.claude/agents/`, nicht unter `.agents/agents/`
- [ ] Jedes zustandsändernde Tool, das ein Rezept außerhalb eines `Forbidden by name:`- oder `Permitted by name:`-Blocks nennt, gehört zu einem `-apply`-Rezept
- [ ] Kein Skill nennt ein zustandsänderndes Tool in einem Anweisungsabschnitt außerhalb eines Policy-Blocks, es sei denn, sein eigener `Permitted by name:`-Block führt es oder eine Ausnahme für genau diese Zeile hält sie
- [ ] Jeder Skill, dessen `Permitted by name:`-Block einen zustandsändernden Namen führt, wird nur von `-apply`-Rezepten geladen
- [ ] Kein `## Gotchas`- oder `## Source`-Abschnitt eines Skills weist einen Aufruf eines zustandsändernden Tools an
- [ ] Jedes Rezept ohne `-apply`-Suffix führt `Forbidden on Home Assistant:` mit allen fünf Kategorien in seinem `prompt` und nennt `TimeTillErnte` und `time_till` innerhalb eines `Forbidden by name:`-Blocks und nirgends außerhalb eines solchen
- [ ] Kein Skill nennt `TimeTillErnte` oder `time_till` in einem Anweisungsabschnitt außerhalb eines Policy-Blocks
- [ ] Kein Rezept hat einen Policy-Marker innerhalb einer Vorlagen-Bedingung in seinem `prompt`
- [ ] Kein Rezept lädt einen Skill, der `decision-policy` anwendet, bevor es `decision-policy` lädt
- [ ] Keine `SKILL.md` hat mehr als 20.000 Bytes, und jede Datei unter `references/` eines Skills wird in dessen `SKILL.md` genannt und nennt kein zustandsänderndes Werkzeug
- [ ] Jedes Rezept, das mehr als 100.000 Bytes an Skills lädt, weist an, einen verlorenen erneut zu laden
- [ ] `goose recipe validate` läuft für jede Datei in `recipes/` durch

## Offene Fragen

- Ob sich die Werkzeugoberfläche des Providers je Rezept statt je Lauf einschränken lässt; `--no-profile` ist als „lässt Standard-Extensions weg" dokumentiert, seine Wirkung auf providerseitige Werkzeuge wurde nicht gemessen.
- Wie mehrere Dateien in `GOOSE_ADDITIONAL_CONFIG_FILES` getrennt werden und ob sich `~/.config/goose/config.yaml` identisch zu einer zusätzlichen Datei verhält. Ungetestet — die globale Konfiguration des Nutzers wurde bewusst nicht angefasst.
- Ob MCP-Server, die in den Einstellungen des Providers konfiguriert sind, dem Goose-Agenten zugänglich gemacht werden. Die Prüfung ergab keine, aber die Server des Providers waren zu diesem Zeitpunkt fehlerhaft, sodass „nicht weitergereicht" und „weitergereicht, aber defekt" am Ergebnis nicht unterscheidbar sind.
- Ob ein als Plugin installierter Skill für Goose sofort sichtbar wird oder erst nach einem Sitzungsneustart.
- Ob `load_skill` unter einem nativen Modell-Provider wie `anthropic` oder `openai` erscheint, was Goose' eigene Skill-Ebene — und damit `~/.agents/plugins/` und `goose plugin install` — nutzbar machen würde. Ungetestet: Hier ist nur `claude-code` konfiguriert, sodass „unter diesem Provider abwesend" und „überall abwesend" an der Messung nicht unterscheidbar sind.
- Ob Gooses eigene Agent-Ebene — der `@name`-Aufruf und das von ihr dokumentierte Verzeichnis `.agents/agents/` — unter einem nativen Modell-Provider funktioniert. Ungetestet aus demselben Grund wie bei `load_skill`: Konfiguriert ist nur `claude-code`, und darunter antwortet stattdessen die Agent-Ebene des Providers. Falls ja, hätte ein Agent je nach Provider zwei unvereinbare Ablageorte — schlechter als der eine, den es derzeit gibt.
- Ob die Verteilung von Skills als providerseitiges Plugin ein stabilerer Weg ist als das Arbeitsverzeichnis, da an diesem zugleich die Dateipfade eines Skills hängen. Nicht gemessen; beide Belange ziehen in entgegengesetzte Richtungen, und noch stützt sich kein Rezept hier auf einen Skill.
- Ob die am 2026-08-05 beobachtete Trennung in zurückgestellte und direkt aufrufbare Tools je nach Provider-Version oder Sitzung variiert und ob ein Tool während eines laufenden Durchgangs zwischen beiden Mengen wechseln kann.
- Was entscheidet, welche Skills in der Liste eines Laufs ihre Beschreibung behalten. Weder Länge noch Form des Frontmatters trennen die fünf behaltenen vom Rest; eine interaktive Sitzung im selben Checkout behielt dieselben fünf und zusätzlich `diary-measurements-read`.

## Quelle

- Gemessen gegen Goose 1.45.0 mit `GOOSE_PROVIDER=claude-code`, 2026-08-04: Vorrang von Extensions und `env_keys`-Ersetzung mitgeschnitten mit einem lokalen HTTP-Server, der eingehende Header protokolliert; Auffinden von Rezepten geprüft mit `goose recipe list`; Werkzeugoberfläche und Plugin-Verfügbarkeit geprüft mit `recipes/provider-surface-check.yaml` und `recipes/provider-plugin-check.yaml`
- Gemessen gegen Goose 1.45.0 mit `GOOSE_PROVIDER=claude-code`, 2026-08-05: Auffinden von Skills geprüft mit `goose skills list` aus mehreren Arbeitsverzeichnissen und mit einem symlinkten Skills-Verzeichnis; Verfügbarkeit von `load_skill`, Werkzeug-Inventur und Wirkung von `disable-model-invocation` geprüft mit Headless-Läufen `goose run --no-session`, letztere gegen zwei eigens gebaute Probe-Skills, die sich nur in diesem Schlüssel unterscheiden; Durchreichen von Parametern nach `$ARGUMENTS` geprüft mit einem Wegwerf-Rezept auf `GOOSE_RECIPE_PATH`, ausgeführt aus dem Checkout eines anderen Repositorys; Auffindpfade und Aufbau des Plugin-Manifests aus den eingebetteten Strings der Binärdatei gelesen; Verfügbarkeit von Unter-Rezepten geprüft mit einem Kind-Rezept, dessen einzige Wirkung das Anlegen einer Markierungsdatei war, einmal über einen `sub_recipes:`-Block und einmal über `--sub-recipe`
- Gemessen gegen Goose 1.45.0 mit `GOOSE_PROVIDER=claude-code`, 2026-08-07: Auffinden und Dispatch projektlokaler Agents geprüft mit `recipes/provider-plugin-check.yaml`, erweitert um drei Schritte, gegen zwei eigens gebaute Sonden-Agents, die sich nur im Verzeichnis unterscheiden — `.claude/agents/probe-agent-reachable.md` und `.agents/agents/probe-agents-dir.md`; der Plugin-Agent-Dispatch im selben Lauf lieferte das dritte Kontrastergebnis
- Gemessen gegen Goose 1.45.0, 2026-11-06 (#87): Templating des `prompt` mit `goose run --render-recipe` an einem Wegwerf-Rezept mit einem `{% if %}`-/`{% else %}`-Block, einmal je Parameterwert und einmal mit dem Tag in Spalte 0; danach am zusammengeführten `garden-plan` (`view` = `runs`, `months`, ein ungültiger Wert) und `garden-review` (mit und ohne `season`), jeder gerenderte Prompt Zeile für Zeile mit dem ersetzten Rezept verglichen
- Gemessen gegen Goose 1.45.0 mit `GOOSE_PROVIDER=claude-code`, 2026-11-06 (#89): die Skill-Liste, die ein Lauf bekommt, über `goose run --no-session -q -t` mit der Bitte an das Modell, sie wörtlich wiederzugeben, ohne etwas zu laden; jeder der 32 Projekt-Skills eingeordnet als mit oder ohne Beschreibung aufgeführt, gegen die Länge seiner Frontmatter-`description`
- Goose-Dokumentation, *Custom Agents* (`https://goose-docs.ai/docs/guides/context-engineering/custom-agents/`), gelesen am 2026-08-07, für die dokumentierten Auffindverzeichnisse, das Frontmatter aus `name` / `description` / `model` und die Empfehlung, `.agents/agents/` zu verwenden — jene Empfehlung, der die Messung oben unter diesem Provider widerspricht
- `goose run --help`, `goose recipe --help`, `goose skills --help`, `goose plugin install --help` (Goose 1.45.0) für Auffind- und Extension-Optionen
- Backend-Verträge: `spec/mcp/kamerplanter-mcp-server/de.md`, `spec/mcp/home-assistant-mcp-server/de.md`
