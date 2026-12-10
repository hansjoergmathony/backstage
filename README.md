# BackStage – Back-Journal für Hobbybäcker

**BackStage** ist ein Back-Journal für Hobbybäcker, mit dem sich Backergebnisse (inklusive Rezept und Foto) dokumentieren, kommentieren und teilen lassen[cite: 9].

## Projektstruktur im Verzeichnis

* `backstage_back_journal.html`: Hauptanwendung als HTML-Datei
* `Backstage_Bedienungsanleitung.pdf`: Bedienungsanleitung zur Nutzung der App
* `Backstage Prompt.pdf`: Ursprünglicher Prompt / Konzeptionsgrundlage zur App
* `.gitignore`: Ignoriert System- und Editor-Dateien wie `.DS_Store`, `.vscode/` und `.idea/`[cite: 10, 11]

## Lokale Nutzung

1. Repository klonen oder den Projektordner öffnen:
   ```bash
   git clone [https://github.com/](https://github.com/)<dein-username>/<repo-name>.git
   cd <repo-name>

## Datenspeicherung

Alle Daten bleiben lokal im Browser:

* **localStorage** (`backstage_journal_v3`): Texte der Einträge (Rezept, Kommentare, Bildunterschriften) und Foto-IDs.
* **IndexedDB** (`backstage_media`): die Fotos selbst (bis zu 2 pro Eintrag). Sie werden beim Hochladen per Canvas auf max. 1600 px verkleinert und als JPEG komprimiert (Ziel ca. 450 KB).

Ältere Einträge, deren Fotos noch direkt im localStorage lagen, werden beim ersten Öffnen automatisch nach IndexedDB verschoben (sehr große Fotos werden dabei nachkomprimiert). Ist IndexedDB nicht verfügbar, landen die komprimierten Fotos wie bisher im localStorage.
