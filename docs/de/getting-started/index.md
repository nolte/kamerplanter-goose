---
title: Erste Schritte
audience: [plant-owner, self-hoster]
content_mode: how-to
track: user-docs
last_updated: 2027-01-01
---

# Erste Schritte

Vom Klon bis zum ersten erfolgreichen Lauf: Du sagst Goose, wo deine Systeme laufen, prüfst, ob beide antworten, und stellst dann eine erste Frage zu deinem Garten. Nichts auf dieser Seite ändert etwas in Kamerplanter oder Home Assistant.

## Was du brauchst

- **[Goose](https://github.com/block/goose) ab Version 1.45** mit eingerichtetem KI-Provider (`goose configure`). Getestet sind die Rezepte mit Goose 1.45.0 und dem Provider `claude-code`; andere Provider geben dem Agenten möglicherweise andere Werkzeuge.
- **Einen Kamerplanter-Garten** mit eingeschaltetem MCP-Server (`MCP_SERVER_ENABLED=true`) und einem API-Key. Ein Key darf alles, was sein Konto darf, und zwar in jedem Garten dieses Kontos. Lege deshalb für Goose einen eigenen an, den du einzeln zurückziehen kannst.
- **Eine Home-Assistant-Instanz** mit der [MCP-Server-Integration](https://www.home-assistant.io/integrations/mcp_server/) und einem langlebigen Zugriffstoken.

## 1. Repository klonen

```sh
git clone https://github.com/nolte/kamerplanter-goose.git
cd kamerplanter-goose
```

Führe `direnv allow` nicht mit der `.envrc` aus dem Klon aus. Sie enthält die Adressen und Passwortmanager-Pfade des Maintainers. Auf deiner Maschine schlagen diese Abfragen fehl, beide Systeme fallen mit der Warnung `Failed to start extension` aus dem Lauf, und das Ergebnis sieht nach einem Goose-Problem aus. Bist du in der GitHub-CLI angemeldet, gibt sie außerdem dein GitHub-Token an jeden Lauf weiter (siehe Schritt 2).

## 2. Umgebung setzen

Führe diese Zeilen in der Shell aus, aus der du Goose startest, mit deinen eigenen Adressen und Abfragen. `pass` ist nur ein Beispiel: Nimm den Befehl deines eigenen Passwortmanagers.

```sh
# ohne Schrägstrich am Ende: `extensions.yaml` hängt `/api/...` an
export KAMERPLANTER_URL="https://kamerplanter.example.com"
export HA_URL="https://ha.example.com"

# aus einem Passwortmanager geholt, damit der Wert nirgends im Klartext steht
export KAMERPLANTER_API_KEY=$(pass path/to/kamerplanter/token-mcp)
export HA_MCP_TOKEN=$(pass path/to/homeassistant/token-mcp)

# leer, aber gesetzt: Kein Rezept braucht sie, doch ungesetzt stoppt sie jeden Lauf
export GITHUB_MCP_PAT=""

export GOOSE_RECIPE_PATH="$PWD/recipes"
export GOOSE_ADDITIONAL_CONFIG_FILES="$PWD/extensions.yaml"
```

Die Zeilen gelten nur für diese Shell. Führe sie in einem neuen Terminal erneut aus, und zwar im Klon, denn `$PWD` muss auf ihn zeigen.

Ohne Passwortmanager gibst du den Key so ein, dass er weder angezeigt noch im Shell-Verlauf gespeichert wird. Führe in bash oder zsh eine Zeile nach der anderen aus: Füge nach jeder den Wert ein und drücke Enter. Angezeigt wird dabei nichts.

```sh
read -rs KAMERPLANTER_API_KEY; export KAMERPLANTER_API_KEY
read -rs HA_MCP_TOKEN; export HA_MCP_TOKEN
```

Mit leerem `GITHUB_MCP_PAT` gibt jeder Lauf die Warnung `Failed to start extension 'github'` aus. Das ist so erwartet. Trägst du einen Wert ein, wird dein GitHub-Token an den Copilot-MCP-Endpunkt von GitHub gesendet.

Wenn du direnv nutzt, ersetze zuerst die Zeilen in der `.envrc` durch deine eigenen und führe erst danach `direnv allow` aus. Übersieh dabei `GITHUB_MCP_PAT` nicht: Die Datei füllt es aus `gh auth token`. Ersetze diese Zeile durch `export GITHUB_MCP_PAT=""`, sonst wird dein GitHub-Token bei jedem Lauf mitgesendet. Behalte die beiden `TASK_*`-Variablen, wenn du die `task`-Befehle nutzen willst. Die Datei wird von git verfolgt, schreib also nie einen Key im Klartext hinein. Alle Variablen stehen in der [Referenz](../references/index.md#umgebungsvariablen).

## 3. Verbindung prüfen

```sh
goose run --recipe connectivity-check
```

Der Lauf druckt eine Zeile je Schritt und endet mit `VERDICT: PASS`, wenn alle vier Schritte bestehen. Der erste Schritt listet die Gärten auf, die dein Key lesen darf. Merke dir den Kurznamen (Slug) deines Gartens, denn andere Rezepte erwarten ihn als `tenant`.

Meldet ein Schritt `SKIP`, gilt der Lauf ebenfalls nicht als bestanden: siehe [Das Ergebnis lesen](../guides/connectivity-check.md#das-ergebnis-lesen). Endet er mit `VERDICT: FAIL` oder bricht er vor dem Start ab, schlag die Meldung unter [Was ein Fehlschlag dir sagt](../guides/connectivity-check.md#was-ein-fehlschlag-dir-sagt) nach. Behebe das, bevor du etwas anderes ausführst: Ein Rezept, das deine Daten nicht erreicht, gibt unter Umständen trotzdem eine Antwort.

## 4. Nach deinem Garten fragen

Ersetze `my-garden` durch den Slug aus Schritt 3:

```sh
goose run --recipe garden-context-check --params tenant=my-garden
```

Du siehst, was über deinen Garten bekannt ist und was fehlt. Die Lücken erklären, warum ein späteres Rezept „nicht genug Belege“ antworten kann.

**Starte Rezepte immer aus dem Klon heraus.** Die meisten laden ihr Wissen aus Dateien darin, relativ zu dem Ordner, in dem du startest. Anderswo gestartet antwortet ein Rezept trotzdem, aber ohne dieses Wissen und ohne es dir zu sagen.

## Wie es weitergeht

```sh
goose recipe list -v                   # alle Rezepte mit Beschreibung
goose run --recipe <name> --explain    # was ein Rezept braucht, ohne die KI aufzurufen
```

- [Tägliche Gartenprüfung](../guides/daily-garden-check.md): was heute Aufmerksamkeit verdient
- [Anleitungen](../guides/index.md): eine Seite je Aufgabe
- [Referenzen](../references/index.md): alle Rezepte nebeneinander, und welche davon schreiben

Rezepte, deren Name auf `-apply` endet, ändern etwas in Kamerplanter. Lies vor dem ersten Lauf ihre Anleitung.
