# Supermêlée

## Grundkonzept

Beim Supermêlée melden sich die Spieler **individuell** an. Die Teams werden für jede Spielrunde neu ausgelost. Es gibt keine festen Teams über mehrere Runden.

- Keine Freilose
- Paarungen: Triplette; bei ungerader Spielerzahl werden Doublettes aufgefüllt (Modulo-Algorithmus)
- Spieler werden pro Spielrunde nur einmal im gleichen Team gelost
- Flexibler Ein-/Ausstieg: Spieler können jederzeit ein- oder aussteigen
- Setzpositionen: Spieler mit gleicher Setzposition werden nicht im selben Team gelost
- Optional mit Zeitlimit: Das Spiel muss nicht bis 13 gespielt werden
- Mehrere Spieltage möglich; bei mehreren Spieltagen wird der schlechteste Spieltag gestrichen
- Fehlrunden (nicht gespielte Runden): standardmäßig 0:13

## Spieltage und Spielrunden

Ein Turnier kann aus mehreren **Spieltagen** bestehen, jeder Spieltag aus mehreren **Spielrunden**.

- **Tagesrangliste**: Rangliste für den aktuellen Spieltag
- **Endrangliste**: Gesamtrangliste über alle Spieltage (mit Streichresultat)

## Menü-Workflow

| Menüpunkt | Beschreibung |
|---|---|
| Start (neues Turnier) | Neue Meldeliste erstellen |
| Meldeliste aktualisieren | Einträge in der Meldeliste bearbeiten |
| Anmeldungen | Anmeldungen verwalten |
| Teilnehmer | Teilnehmerliste anzeigen |
| Neue Spielrunde | Nächste Runde generieren (Paarungen auslosen) |
| Spielrunde neu auslosen | Aktuelle Runde neu auslosen |
| Spielrundenplan | Rundenplan anzeigen |
| Spieltag Rangliste | Tagesrangliste erstellen |
| Spieltag-Rangliste sortieren | Tagesrangliste sortieren |
| Nächster Spieltag | Neuen Spieltag beginnen |
| Endrangliste | Gesamtrangliste generieren |
| Endrangliste sortieren | Gesamtrangliste sortieren |
| Team-Paarungen | Bisherige Team-Paarungen anzeigen |
| Spieltag prüfen | Spieltagdaten validieren |
| Rangliste prüfen | Ranglistendaten validieren |

## Konfiguration

Die Konfiguration erfolgt über **PétTurnMngr → Konfiguration → Turnier**.

| Option | Typ | Standard | Beschreibung |
|---|---|---|---|
| Supermêlée Modus | Auswahl | T | T=Triplette, D=Doublette |
| Nicht ges. Runde – Punkte (−) | Integer | 13 | Verlust-Punkte für nicht gespielte Runde |
| Nicht ges. Runde – Punkte (+) | Integer | 0 | Gewinn-Punkte für nicht gespielte Runde |
| Spielrunde Spielbahn | Auswahl | X | X=keine, L=leer, N=nummeriert, R=zufällig |
| Setzpositionen beachten | Boolean | true | Setzpositionen aus Meldeliste berücksichtigen |
| Spielrunde Plan | Boolean | false | Rundenplan mit jeder Runde erstellen |
| Anzahl gespielte Spieltage | Integer | 99 | Anz. vergangener Spieltage für Paarungsberechnung |
| Endrangliste Sortiermodus | Auswahl | D | D=Standard, T=nach Spielanzahl |
| Kopfzeile Spieltag 1–10 | Text | `{N}. Spieltag` | Kopfzeilentext je Spieltag (`{N}` = Spieltagnummer) |

## Doublette/Triplette-Aufteilung

Der Algorithmus teilt die Spieler wie folgt auf:

- Spielerzahl ganzzahlig durch 3 teilbar → alle Triplettes
- Rest 1 → zwei Doublettes
- Rest 2 → eine Doublette

Bei aktivierter Option „Nur Doublette" werden bei gerader Spielerzahl ausschließlich Doublettes gebildet.

## Zeitlimit-Variante

Wenn ein Zeitlimit gesetzt ist, wird eine zusätzliche Runde aufgenommen (Zusatzaufnahme), sobald das Zeitlimit abgelaufen ist. Die Ergebnisse werden nach aktuellem Spielstand gewertet.
