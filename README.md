# ASKAIA PDF Studio

Offline-PDF-Editor für Baupläne – eine einzige HTML-Datei, die in Edge oder Firefox läuft.

Dieses Repository enthält **nur die Veröffentlichungen** (Releases) für die automatische Aktualisierung,
keinen Quellcode. Jede Veröffentlichung besteht aus drei Dateien:

| Datei | Zweck |
|---|---|
| `ASKAIA-PDF-Studio.html` | das Programm |
| `aktualisieren.ps1` | der Aktualisierer |
| `latest.json` | Version, Prüfsummen (SHA-256) und Signaturen |

Ein eingerichteter PC übernimmt eine neue Version nur, wenn Grösse, Prüfsumme und Signatur stimmen.
Das Programm selbst greift nicht aufs Internet zu; nur der Aktualisierer lädt von hier.

---

Offline PDF editor for construction plans – a single HTML file that runs in Edge or Firefox.
This repository holds **release files only** for automatic updates, no source code.
Each release contains the program, the updater and a signed `latest.json`.
