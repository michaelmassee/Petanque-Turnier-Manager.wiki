# KI-Assistent

PTM bietet zwei KI-gestützte Funktionen im Menü **PétTurnMngr → KI**: die Turniererstellung per
Freitext-Beschreibung sowie den Export der Turnierdaten für NotebookLM/Gemini. Beide setzen eine
einmalig konfigurierte API-Anbindung voraus.

## API-Anbindung konfigurieren

Unter **Extras → Optionen → PétTurnMngr → KI-Assistent** wird der Zugang zu einem KI-Anbieter
eingerichtet:

| Feld | Beschreibung |
|---|---|
| Anbieter | `OpenAI`, `Gemini (Google)` oder `Claude (Anthropic)` |
| API-Key erstellen | Öffnet die Seite des gewählten Anbieters im Browser, auf der ein API-Key erzeugt werden kann |
| Standardwerte | Setzt Modell, API-URL und Timeout auf die Standardwerte des gewählten Anbieters zurück |
| Prüfen | Testet die aktuelle Konfiguration und ruft die verfügbaren Modelle vom Anbieter ab |
| API-Key | Zugangsschlüssel; wird lokal in den LibreOffice-Optionen gespeichert, nicht im Turnierdokument |
| Modell | Zu verwendendes Modell des Anbieters |
| API-URL | Basis-URL der API (bei Standard-Anbietern i. d. R. nicht anzupassen) |
| Timeout | Timeout für API-Anfragen in Sekunden |
| Vollständigen Turnierkontext senden | Sendet den kompletten Turnierkontext (nicht nur den Wunschtext) an die API mit – erhöht die Qualität der Antworten, aber auch den übertragenen Datenumfang |

Der Einrichtungs-Hinweis auf der Optionsseite fasst den Ablauf zusammen: **1.** Anbieter wählen,
**2.** API-Key erstellen, **3.** Key einfügen, **4.** Konfiguration mit „Prüfen" testen.

**Datenschutz-Hinweis:** Turnierwunsch, Kontext und ggf. Online-Wissen werden an die konfigurierte
API des gewählten Anbieters gesendet.

## Neues Turnier mit KI erstellen

**PétTurnMngr → KI → Neues Turnier mit KI erstellen** öffnet einen Dialog, in dem das gewünschte
Turnier in Freitext beschrieben (oder eine Frage zum Turnier gestellt) werden kann, z. B.
„Erstelle ein Schweizer System für 16 Teams mit 5 Runden".

Ablauf:

1. Wunsch/Frage eingeben und **Planen** klicken.
2. Die KI antwortet entweder mit einer reinen Text-Antwort, oder sie schlägt einen
   **Aktionsplan** vor (z. B. „Neues PTM-Turnier: Schweizer System" bzw. ein Zusatz-Sheet), inkl.
   einer Vorschau der geplanten Änderungen und ergänzenden Hinweisen.
3. Der Aktionsplan muss explizit bestätigt werden, bevor er ausgeführt wird – es wird nichts ohne
   Rückfrage im Dokument verändert.

## NotebookLM-Export

**PétTurnMngr → KI → Für Gemini Notebook exportieren** bündelt die aktuellen Turnierdaten und
Projektdokumentation in einem Ordner, der sich direkt als Quellen-Sammlung in
[NotebookLM](https://notebooklm.google.com) hochladen lässt – z. B. um im Anschluss Fragen zum
Turnierverlauf zu stellen oder eine Zusammenfassung generieren zu lassen.

Der Export erzeugt einen zeitgestempelten Ordner mit:

- den **Turnierdaten** des aktiven Systems als einzelnes Markdown-Dokument (dieselbe Export-Logik
  wie beim normalen Export in Verzeichnis, siehe [Konfiguration → Export-Optionen](Konfiguration#export-optionen))
- der mitgelieferten **Projektdokumentation** (Turniersystem-Regeln etc.) als eigener Unterordner
- einer **Quellen.md** mit Links zum PTM-Projekt, zum GitHub-Wiki sowie zu allgemeinen
  Wikipedia-Artikeln zu den jeweiligen Turnierformaten (z. B. Round-Robin, Single-Elimination,
  Swiss-System) als zusätzlicher Kontext

Nach dem Export wird NotebookLM automatisch im Browser geöffnet, sodass der erzeugte Ordner nur
noch als Quelle hochgeladen werden muss.
