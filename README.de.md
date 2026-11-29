# KI-News-Recherche-Agent (n8n)

Ein n8n-Workflow, der täglich KI-Artikel aus RSS-Feeds sammelt, von einem LLM-Agenten auswählen und mit Quellenangaben zusammenfassen lässt und das Ergebnis als HTML-E-Mail per Gmail versendet.

![KI News Recherche Agent Übersicht](screenshot.png)
[Inhalte der E-Mail](Email Nachricht.md)

## Funktionen

- Täglicher Start per Zeitplan (Schedule Trigger)
- Mehrere RSS-Quellen in einer Liste zusammengeführt (Google DeepMind, Hugging Face)
- Deduplizierung, damit derselbe Artikel nicht mehrfach versendet wird
- Sortierung nach Veröffentlichungsdatum und Begrenzung auf die neuesten Artikel, um Kosten und Kontextlänge zu steuern
- LLM-Agent (OpenAI), der Themen gruppiert, wichtige Artikel auswählt und eine kurze Zusammenfassung mit Quellenlinks erstellt
- HTTP-Request-Tool, mit dem der Agent den Volltext lesen kann, wenn der RSS-Auszug leer ist
- Umwandlung von Markdown in HTML mit maskierter Ausgabe (eigener JavaScript-Code-Node)
- Versand als HTML-E-Mail per Gmail

## Funktionsweise

```
Schedule Trigger
  → RSS Feed Read (DeepMind, Hugging Face)
  → Merge (append)
  → Remove Duplicates
  → Sort (neueste zuerst)
  → Limit
  → Aggregate
  → AI Agent (OpenAI Chat Model + HTTP-Request-Tool)
  → Code (Markdown → HTML)
  → Gmail (Nachricht senden)
```

1. **Sammeln:** Jeder RSS-Node ruft einen Feed ab, der Merge-Node führt sie zusammen.
2. **Filtern:** Remove Duplicates behält nur Artikel, die in früheren Ausführungen noch nicht verarbeitet wurden. Sort ordnet nach `isoDate` (absteigend), Limit behält die neuesten.
3. **Aggregieren:** Alle ausgewählten Artikel werden zu einem Item zusammengefasst, damit der Agent nur einmal läuft.
4. **Recherchieren:** Der Agent erhält Titel, Links, Datum und Textauszüge, wählt die wichtigsten Artikel aus und schreibt die Zusammenfassung. Fehlt ein Textauszug, liest er den Artikel über das HTTP-Request-Tool.
5. **Formatieren und senden:** Ein Code-Node wandelt die Markdown-Ausgabe in HTML um, der Gmail-Node verschickt sie.

## Voraussetzungen

- n8n (Cloud oder selbst gehostet)
- OpenAI-API-Schlüssel
- Gmail-Konto mit OAuth2-Zugangsdaten (alternativ SMTP)

## Einrichtung

1. `KI News Recherche Agent.json` in n8n importieren 
2. Zugangsdaten anlegen:
   - OpenAI-API-Schlüssel (Chat-Model-Node)
   - Gmail OAuth2 (Gmail-Node)
3. Im Gmail-Node die eigene Empfängeradresse eintragen.
4. Optional: RSS-URLs, Anzahl der Artikel im Limit-Node oder den System Prompt des AI Agents anpassen.


## Konfigurationshinweise

| Einstellung | Ort | Zweck |
|---|---|---|
| RSS-URLs | RSS-Feed-Read-Nodes | Nachrichtenquellen festlegen |
| Max Items | Limit-Node | Anzahl der Artikel für den Agenten |
| System Message | AI-Agent-Node | Ausgabestruktur, Regeln, Quellenpflicht |
| Max Iterations | AI-Agent-Node | Begrenzt Tool-Aufrufe und Kosten |
| Zeitplan | Schedule Trigger | Uhrzeit des täglichen Laufs (Zeitzone des Workflows setzen) |

## Designentscheidungen

- **Limit vor dem Agenten:** Ein kompletter Feed-Verlauf überschreitet das Kontextfenster des Modells, daher wird die Eingabe begrenzt und gekürzt.
- **Deduplizierung:** Funktioniert nur bei geplanten Läufen eines aktiven Workflows. Manuelle Testläufe speichern keine verarbeiteten Einträge.
- **Quellenpflicht:** Der System Prompt erlaubt nur URLs aus der Artikelliste oder aus Tool-Ergebnissen. Aussagen ohne Quelle werden weggelassen.
- **Maskiertes HTML:** Der Code-Node maskiert die Modellausgabe, bevor die E-Mail erstellt wird.

## Sicherheit

- Der Agent liest nicht vertrauenswürdige Webinhalte. Der System Prompt weist ihn an, Artikeltext als Daten zu behandeln und darin enthaltenen Anweisungen nie zu folgen.
- Der Agent hat keine E-Mail- oder Datei-Tools. Der Empfänger ist fest im Gmail-Node hinterlegt.
- Die Workflow-Datei enthält keine API-Schlüssel, Zugangsdaten werden in n8n verwaltet.

## Mögliche Erweiterungen

- Weitere RSS-Quellen (arXiv, Unternehmensblogs, Nachrichtenseiten)
- Das LLM Kandidaten aus einem größeren Pool vorauswählen lassen
- Zusammenfassungen in Notion oder Google Docs speichern


## Tech-Stack

n8n, OpenAI API, RSS, Gmail API, JavaScript


