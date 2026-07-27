# Trip-Tête / Trio

> **Status:** Trip-Tête ist implementiert. Unterstützt werden Meldeliste, Spielplan, Rangliste, Teilnehmerliste, Check-in-Liste und Konfiguration.

## Grundkonzept

Das Trip-Tête-System (auch *Trio* oder *Mini-Mannschaft*) ist ein Turniermodus, bei dem ein **Team aus 3 Spielern** in drei Disziplinen gegen ein gegnerisches Team antritt:

- **Triplette** (3 vs 3)
- **Doublette** (2 vs 2)
- **Tête-à-tête** (1 vs 1)

Eine komplette Begegnung besteht aus **3 Spielen**, die in 2 Runden ausgetragen werden.

## Ablauf einer Begegnung

**Runde 1 – Triplette:**
- Alle 3 Spieler treten gemeinsam an
- Jeder Spieler hat 2 Kugeln
- Klassische Rollenverteilung: Leger – Milieu – Schießer

**Runde 2 – Doublette + Tête-à-tête (gleichzeitig):**
- 2 Spieler bilden das Doublette (je 3 Kugeln)
- 1 Spieler spielt das Tête-à-tête (3 Kugeln)
- Beide Partien finden parallel statt → kein Spieler wartet

## Wertungssystem

Jede Partie ist **1 Punkt** wert:

| Partie | Punkte |
|---|---|
| Triplette | 1 |
| Doublette | 1 |
| Tête-à-tête | 1 |

Ein Team gewinnt die Begegnung bei **mindestens 2 von 3 Punkten**.

## Rangliste

Die Rangliste wird nach folgenden Kriterien sortiert:

1. **Gewonnene Begegnungen**
2. **Gewonnene Partien** innerhalb der Begegnungen
3. **Spielpunkte plus**
4. **Spielpunkte Differenz**

## Menü-Workflow

| Menüpunkt | Beschreibung |
|---|---|
| Start / Neue Meldeliste | Neues Trip-Tête-Turnier mit Meldeliste anlegen |
| Spielsystem-Beschreibung | Kurzbeschreibung der Trip-Tête-Regeln anzeigen |
| Meldeliste aktualisieren | Teamliste prüfen und Formatierung/Formeln aktualisieren |
| Teilnehmer | Teilnehmerliste erzeugen |
| Check-in | Check-in-Liste für den Turniertag erzeugen |
| Spielplan | Spielplan mit Triplette-, Doublette- und Tête-Spalten erzeugen |
| Rangliste | Rangliste aus den eingetragenen Begegnungsergebnissen erstellen |

## Bedienung in der Praxis

1. **Start / Neue Meldeliste** ausführen.
2. Teams mit jeweils drei Spielern eintragen. Optional können Teamname und Vereinsname eingeblendet werden.
3. **Meldeliste aktualisieren** ausführen, nachdem Teams geändert wurden.
4. Optional **Teilnehmer** oder **Check-in** erzeugen.
5. **Spielplan** erstellen. Pro Begegnung werden drei Ergebnisspalten vorbereitet: Triplette, Doublette und Tête-à-tête.
6. Nach der Triplette-Partie wird die Aufteilung für Doublette und Tête-à-tête gespielt; Ergebnisse anschließend in den Spielplan eintragen.
7. **Rangliste** berechnen.

## Konfiguration

| Option | Typ | Standard | Beschreibung |
|---|---|---|---|
| Punktegrenze Partie | Integer | 13 | Zielpunktzahl je Triplette-, Doublette- und Tête-Partie |
| Meldeliste Teamname | Auswahl | N | Teamnamen in der Meldeliste anzeigen |
| Meldeliste Vereinsname | Auswahl | N | Vereinsnamen in der Meldeliste anzeigen |
| Spielplan Hintergrund Gerade/Ungerade | Farbe | Standardfarben | Zeilenfarben im Spielplan |
| Spielplan Header | Farbe | Standardfarbe | Kopfzeilenfarbe im Spielplan |
| Kopfzeile Links/Mitte/Rechts | Text | (leer) | Kopfzeilen für Spielplan-Ausdrucke |
| Check-in-Liste Sortierung | Auswahl | Name | Sortierung der Check-in-Liste |
| Teilnehmerliste Sortierung | Auswahl | Name | Sortierung der Teilnehmerliste |

Zusätzlich gelten die allgemeinen Meldelisten-, Ranglisten-, Fußzeilen- und Tab-Farben aus [Konfiguration](Konfiguration).
