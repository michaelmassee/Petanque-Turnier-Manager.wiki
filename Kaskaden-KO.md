# Kaskaden-K.O.-System

## Grundkonzept

Das Kaskaden-K.O.-System ist ein erweitertes ABCD-K.O.-Format. Teams scheiden nach einer Niederlage nicht sofort aus, sondern „fallen" in tiefer liegende Consolante-Felder. Das System kann bis zu H-Felder haben (A, B, C, D, E, F, G, H), abhängig von der konfigurierten Anzahl der Kaskaden-Runden.

Ziel: Kein frühzeitiges Ausscheiden, klare Leistungsgruppen, viele garantierte Spiele.

## Grundstruktur

**Runde 1 – A/C-Trennung:**
- Gewinner → A-Ebene
- Verlierer → C-Ebene

**Runde 2 – A/B und C/D:**
- A-Gewinner bleiben in A, A-Verlierer → B
- C-Gewinner bleiben in C, C-Verlierer → D

Ergebnis nach 2 Kaskaden-Runden: 4 Turnierfelder (A, B, C, D).

**Runde 3 und mehr:** Jede weitere Kaskaden-Runde verdoppelt die Anzahl der Felder (bis max. H bei 3 Runden → 8 Felder).

## Garantierte Spielanzahl

| Kaskaden-Runden | Felder | Mindest-Spiele pro Team |
|---|---|---|
| 1 | A, B | 2 |
| 2 | A–D | 3 |
| 3 | A–H | 4 |

## Cadrage

Falls ein K.O.-Feld keine Zweierpotenz ergibt, wird eine Cadrage gespielt (gleiche Logik wie [K.O.-System](KO-System)).

## Menü-Workflow

| Menüpunkt | Beschreibung |
|---|---|
| Start (neues Turnier) | Neues Turnier anlegen |
| Meldeliste Aktualisieren | Einträge bearbeiten |
| Teilnehmer | Teilnehmerliste anzeigen |
| Neue Kaskadenrunde | Nächste Kaskaden-Runde generieren |
| Aktuelle Runde neu erstellen | Aktuelle Runde neu generieren |
| KO-Felder erstellen | K.O.-Felder (A/B/C/D…) aufstellen |

## Konfiguration

| Option | Typ | Beschreibung |
|---|---|---|
| Kaskaden-Modus | Ganzzahl | Anzahl der Kaskaden-Runden (1=AB, 2=ABCD, 3=ABCDEFGH) |
| Meldeliste Formation | Auswahl | TETE / DOUBLETTE / TRIPLETTE |
