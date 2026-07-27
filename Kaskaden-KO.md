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
| Spielsystem-Beschreibung | Kurzbeschreibung der Kaskaden-KO-Regeln anzeigen |
| Meldeliste Aktualisieren | Einträge bearbeiten |
| Teilnehmer | Teilnehmerliste anzeigen |
| Checkin Liste | Check-in-Liste verwalten |
| Neue Kaskadenrunde | Nächste Kaskaden-Runde generieren |
| Aktuelle Runde neu erstellen | Aktuelle Runde neu generieren |
| KO-Felder erstellen | K.O.-Felder (A/B/C/D…) aufstellen |
| Gruppen-Übersicht | Übersichtsblatt mit der Zuordnung der Teams zu den Kaskaden-Feldern anzeigen |

## Bedienung in der Praxis

1. **Start (neues Turnier)** ausführen und Teams in der Meldeliste erfassen.
2. **Meldeliste Aktualisieren** ausführen.
3. **Neue Kaskadenrunde** erzeugen, Ergebnisse eintragen und die nächste Kaskadenrunde erzeugen.
4. Dies bis zur konfigurierten Anzahl Kaskadenrunden wiederholen.
5. Danach **KO-Felder erstellen** ausführen. Die Teams werden abhängig von Sieg/Niederlage in A, B, C, D usw. einsortiert.
6. Ergebnisse in den erzeugten K.O.-Feldern eintragen.

**Aktuelle Runde neu erstellen** ersetzt die aktuelle Kaskadenrunde und sollte nur vor Spielbeginn genutzt werden.

## Konfiguration

| Option | Typ | Standard | Beschreibung |
|---|---|---|---|
| Kaskaden Anzahl | Auswahl | 2 | Anzahl der Kaskaden-Runden (2=ABCD, 3=ABCDEFGH) |
| Meldeliste Formation | Auswahl | DOUBLETTE | TETE / DOUBLETTE / TRIPLETTE |
| Meldeliste Teamname | Auswahl | J | Teamnamen in der Meldeliste anzeigen |
| Meldeliste Vereinsname | Auswahl | N | Vereinsnamen in der Meldeliste anzeigen |
| Freispiel Punkte + | Integer | 13 | Pluspunkte für ein Freispiel |
| Freispiel Punkte - | Integer | 7 | Minuspunkte für ein Freispiel |
| Aktive Kaskadenrunde | Integer | 0 | Interner Fortschrittswert der aktuellen Kaskadenrunde |
| KO-Felder erstellt | Text | N | Interner Status, ob die K.O.-Felder bereits erzeugt wurden |
| Kopfzeile Links/Mitte/Rechts | Text | (leer) | Kopfzeilen für Ausdrucke |

Die Kaskaden-K.O.-Konfiguration nutzt zusätzlich die allgemeinen Farben sowie die K.O.-Turnierbaumfarben aus [K.O.-System](KO-System).
