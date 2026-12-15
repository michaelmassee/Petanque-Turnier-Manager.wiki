# KI-Assistent

PTM bietet zwei KI-gestützte Funktionen im Menü **PétTurnMngr → KI**: die **KI-Hilfe**, die Fragen
zu PTM und zum geöffneten Turnier beantwortet, sowie den Export der Turnierdaten für
NotebookLM/Gemini. Die KI-Hilfe setzt eine einmalig konfigurierte API-Anbindung voraus.

## API-Anbindung konfigurieren

Unter **Extras → Optionen → PétTurnMngr → KI-Assistent** wird der Zugang zu einem KI-Anbieter
eingerichtet:

| Feld | Beschreibung |
|---|---|
| Anbieter | `OpenAI`, `Gemini (Google)` oder `Claude (Anthropic)` |
| API-Key erstellen | Öffnet die Seite des gewählten Anbieters im Browser, auf der ein API-Key erzeugt werden kann |
| Standardwerte | Setzt Modell, API-URL und Timeout auf die Standardwerte des gewählten Anbieters zurück |
| Prüfen | Testet die aktuelle Konfiguration und ruft die verfügbaren Modelle vom Anbieter ab |
| API-Key | Zugangsschlüssel; wird lokal in den LibreOffice-Optionen gespeichert, nicht im Turnierdokument. Leerzeichen und Zeilenumbrüche, die beim Einfügen mitrutschen, entfernt PTM automatisch |
| Modell | Zu verwendendes Modell des Anbieters (Standard: `gemini-flash-latest`, `claude-haiku-5-5` bzw. `gpt-5.5`) |
| API-URL | Basis-URL der API (bei Standard-Anbietern i. d. R. nicht anzupassen) |
| Timeout | Wartezeit für API-Anfragen in Sekunden (Standard: 30) |
| Turnierdaten mitsenden (ohne Namen und Ergebnisse) | Die KI erfährt Turniersystem, aktuelle Runde und Spieltag, die Blattnamen und die Einstellungen des Dokuments. So kann sie Fragen zum geöffneten Turnier beantworten. Spielernamen und Ergebnisse werden **nie** gesendet, Zugangsdaten (Passwörter, Token) ebenfalls nicht |

Der Einrichtungs-Hinweis auf der Optionsseite fasst den Ablauf zusammen: **1.** Anbieter wählen,
**2.** API-Key erstellen, **3.** Key einfügen, **4.** Konfiguration mit „Prüfen" testen.

**Datenschutz-Hinweis:** Die Frage, die Turnierdaten (falls aktiviert) und Auszüge aus diesem
Handbuch werden an die API des gewählten Anbieters gesendet.

## KI-Hilfe: Fragen zu PTM

**PétTurnMngr → KI → KI-Hilfe: Frage zu PTM** öffnet einen Dialog, in dem du Fragen zur Bedienung
von PTM oder zum geöffneten Turnier stellst, z. B. „Wie lege ich eine Supermêlée an?" oder
„Warum kann ich keine neue Spielrunde auslosen?".

- Frage eingeben und **Fragen** klicken. Während die KI arbeitet, steht „Denke nach …" im Dialog;
  mit **Abbrechen** lässt sich die Anfrage beenden.
- Die Antwort erscheint im Verlauf. **Folgefragen** sind möglich, solange der Dialog offen ist – die
  KI kennt die bisherigen Fragen und Antworten (die letzten zehn Wortwechsel).
- Die KI antwortet in der Sprache der LibreOffice-Oberfläche, bei einer Frage in einer anderen
  Sprache in dieser Sprache. Am Ende nennt sie die passende Seite dieses Handbuchs.
- Die KI **verändert nichts am Dokument**. Sie beschreibt die Schritte, die du selbst ausführst.
- Steht etwas nicht im Handbuch, sagt die KI das, statt zu raten.

Ist noch kein API-Key eingetragen, bietet PTM beim Aufruf an, direkt die Optionsseite zu öffnen.
Fehler (ungültiger Key, Zeitüberschreitung, keine Verbindung …) erscheinen als verständliche
Meldung im Dialog, die Frage steht dann wieder im Eingabefeld. Details stehen im PTM-Log.

### Woher die KI ihr Wissen hat

Grundlage ist dieses Wiki. PTM lädt die Seiten aus der Seitenleiste (ohne die Entwicklerseiten) und
hält sie 24 Stunden lang lokal unter `~/.petanqueturniermanager/ki-wissen/` vor. Ist das Internet
nicht erreichbar, wird der zuletzt geladene Stand verwendet. Gibt es noch gar keinen Stand, antwortet
die KI ohne PTM-Dokumentation und der Dialog weist darauf hin.

Pro Frage werden nur die passenden Seiten mitgeschickt (Stichwortsuche über Titel und Text, dazu
immer die Startseite und der Systemvergleich). Das Wiki beschreibt den neuesten Stand – nutzt du eine
ältere PTM-Version, weist die KI bei Bedarf auf ein mögliches Update hin.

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
