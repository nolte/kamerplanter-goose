---
title: Anleitungen
audience: [plant-owner, self-hoster, queue-operator, recipe-author]
content_mode: meta
track: user-docs
last_updated: 2026-11-05
---

# Anleitungen

Aufgabenorientierte Anleitungen: eine Seite je mitgeliefertem Rezept, mit dem Befehl, den es nimmt, dem, worauf seine Antwort steht, und der Bedeutung seiner Schlusszeile. Die Rezepte nebeneinander stehen in der [Referenz](../references/index.md).

## Vor einem echten Lauf

- [Verbindungsprüfung](connectivity-check.md) — nachweisen, dass beide MCP-Server erreichbar sind, sich authentifizieren und antworten — und lesen, was ein Fehlschlag bedeutet

## Fragen an einen Garten

- [Gartenkontext-Prüfung](garden-context-check.md) — was über einen Garten bekannt ist und was fehlt, Feld für Feld, mit Grund
- [Kulturwahl](crop-selection.md) — welche Kandidaten ein Standort trägt, welche er ausschließt und warum, und was nicht gut genug bekannt ist, um zu entscheiden
- [Pflanzkalender](planting-calendar.md) — wann jede gewählte Kultur an diesem Garten gesät, vorgezogen, umgepflanzt und geerntet werden kann, und welche Regel jedes Fenster ergab
- [Gartenplan](garden-plan.md) — Vorschläge für Pflanzdurchläufe zu gewählten Kulturen, zur Prüfung, bevor etwas angewendet wird
- [Saisonplan](season-plan.md) — der Plan auf zwölf Monate gelegt, mit den Folgesaaten, die er nennt
- [Fruchtfolgeplan](crop-rotation-plan.md) — eine Pflanzenfamilie je Beet und Saison über mehrere Saisons, mit jedem Konflikt benannt, zur Prüfung, bevor etwas festgehalten wird
- [Folgesaatplan](succession-plan.md) — welche Pflanzdurchläufe in einer Saison in einem Beet aufeinander folgen können und welche gestaffelt gesät werden können, zur Prüfung
- [Beetplan](bed-layout-plan.md) — welcher Durchlauf in welchem Beet oder Gefäß steht, welche Fläche er braucht und ob er Monat für Monat hineinpasst, zur Prüfung, bevor etwas festgehalten wird
- [Pflanzenstammdaten-Prüfung](plant-master-data-check.md) — welchen Pflanzen die Stammdaten fehlen, die eine spätere Analyse braucht, und was jede Lücke verhindert
- [Nährstoffbilanz-Prüfung](nutrient-imbalance-check.md) — unter- oder überversorgt, oder unfähig aufzunehmen, was da ist, für eine Pflanze
- [Schädlingsdruck-Prüfung](pest-pressure-check.md) — ob ein Schädlings- oder Krankheitsverdacht dem Datenbestand standhält
- [Tägliche Gartenprüfung](daily-garden-check.md) — was in einem Garten heute Aufmerksamkeit verdient, nach Dringlichkeit geordnet, mit dem, worauf es ruht, und dem, was mangels Beleg keine Handlung ergibt
- [Bewässerungsentscheidung](watering-decision.md) — ob eine Pflanze jetzt gegossen werden soll, worauf das ruht und warum „zu wenig Beleg“ die übliche Antwort ist
- [Düngeentscheidung](fertilization-decision.md) — ob eine Pflanze gedüngt werden soll, aus ihrer Nährstoffprüfung, und wie du eine ausgeführte Düngung festhältst
- [Prüfung des Wachstumsstadiums](growth-stage-check.md) — ob die erfasste Phase einer Pflanze zu dem passt, was über sie bekannt ist, und warum „zu wenig Beleg“ die übliche Antwort ist
- [Prüfung der Wetterwirkung](weather-impact-check.md) — was das Wetter, das du angibst, für genannte Pflanzen bedeutet, getrennt von ihren Symptomen
- [Beurteilung der Pflanzengesundheit](plant-health-assessment.md) — die Kandidaten-Erklärungen für eine Pflanze nebeneinander, welche überleben und was sie unterscheiden würde; nie eine Diagnose
- [IPM-Plan](pest-ipm-plan.md) — was gegen einen Schädlings- oder Krankheitsverdacht zu tun ist und in welcher Reihenfolge, mit Wartezeit und Voraussetzungen jeder Behandlung
- [Prüfung der Erntereife](harvest-readiness-check.md) — ob eine Pflanze erntereif ist, worauf das ruht und ob die Wartezeit einer Behandlung die Ernte sperrt
- [Ernteplan](harvest-plan.md) — die Ernten von bis zu fünf Pflanzen in einer Reihenfolge, mit Fenstern, Arbeitszählungen und Lagerbedingungen
- [Gartenrückschau](garden-review.md) — was ein Garten in dieser Saison bisher erfasst hat, Pflanze für Pflanze, und was der nächste Plan beibehalten oder überdenken sollte
- [Saisonrückschau](season-review.md) — eine abgeschlossene Saison im Rückblick, archivierte Pflanzen eingeschlossen, übergeben an den Plan der nächsten Saison
- [Artdaten-Prüfung](species-baseline-check.md) — ob der Artdatensatz, auf dem eine Pflanze steht, plausibel ist, und wie sein Lebenszyklus aussieht
- [Giftigkeitsprüfung](plant-toxicity-check.md) — wie giftig eine Art für Kinder, Hunde, Katzen und Weidetiere ist, mit Quellen, und wo es niemand weiß
- [Gehölzpflegeprüfung](woody-plant-care-check.md) — wann und wie stark du Strauch, Hecke oder Baum schneidest und wo sich die Quellen widersprechen
- [Tagebuch-Analyse-Queue](diary-analysis-queue.md) — einen wartenden Tagebucheintrag analysieren, die Warteschlange abarbeiten oder beides nach Zeitplan laufen lassen

## Arbeit an diesem Repository

- [Persona-Review](domain-review.md) — ein Rezept oder eine Spezifikation als eine Anbau-Persona lesen und berichten, was diese Person damit anfängt
- [Provider-Werkzeuge prüfen](provider-surface-check.md) — die Werkzeuge inventarisieren, die ein Lauf unter dem aktuellen Provider tatsächlich hält
- [Provider-Plugins prüfen](provider-plugin-check.md) — ob Plugin-Skills, Plugin-Agents und Projekt-Agents aus einem Lauf erreichbar sind
