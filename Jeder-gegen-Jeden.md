# Jeder gegen Jeden

## Grundkonzept

Beim „Jeder gegen Jeden" (Round-Robin) spielt **jedes Team gegen jedes andere Team** genau einmal. Der Spielplan wird vorab komplett generiert.

- Feste Teams über das gesamte Turnier
- Vollständiger Spielplan wird einmalig generiert
- Alle Teams spielen gleich viele Spiele

## Auswertungskriterien

1. **Siege** (Anzahl gewonnener Spiele)
2. **Kugeldifferenz** bei Punktgleichheit
3. **Direktvergleich** bei vollständiger Punktgleichheit

## Menü-Workflow

| Menüpunkt | Beschreibung |
|---|---|
| Start (neues Turnier) | Neue Meldeliste erstellen |
| Meldeliste aktualisieren | Einträge bearbeiten |
| Teilnehmer | Teilnehmerliste anzeigen |
| Spielplan | Spielplan generieren |
| Rangliste | Rangliste generieren |
| Rangliste sortieren | Rangliste sortieren |
| Direktvergleich | Direktvergleich anzeigen |

## Bedienung in der Praxis

1. **Start (neues Turnier)** ausführen und Formation sowie Anzeigeoptionen wählen.
2. Teams in die Meldeliste eintragen.
3. **Meldeliste aktualisieren** ausführen, wenn Teams geändert wurden.
4. Optional **Teilnehmer** erzeugen, um eine kompakte Teilnehmerliste zu erhalten.
5. **Spielplan** erstellen. Der komplette Round-Robin-Plan wird auf einmal erzeugt.
6. Ergebnisse in den Spielplan eintragen.
7. **Rangliste** berechnen und bei Bedarf sortieren.
8. Bei Gleichständen den **Direktvergleich** öffnen.

## Konfiguration

| Option | Typ | Standard | Beschreibung |
|---|---|---|---|
| Meldeliste Formation | Auswahl | TETE | TETE / DOUBLETTE / TRIPLETTE |
| Meldeliste Teamname | Auswahl | N | Teamnamen in der Meldeliste anzeigen |
| Meldeliste Vereinsname | Auswahl | N | Vereinsnamen in der Meldeliste anzeigen |
| Spielplan Team Anzeige | Auswahl | NR | Teamnummer oder Teamname im Spielplan |
| Gruppengroesse | Integer | 0 | 0 = eine Gruppe; größer 0 teilt Teams in Gruppen dieser Größe |
| Rueckrunde | Boolean | false | Rückrunde zusätzlich zum einfachen Jeder-gegen-Jeden erzeugen |
| Freispiel Punkte + | Integer | 13 | Pluspunkte für ein Freispiel |
| Freispiel Punkte - | Integer | 7 | Minuspunkte für ein Freispiel |
| Kopfzeile Links/Mitte/Rechts | Text | (leer) | Kopfzeilen für Spielplan-Ausdrucke |
| Spielplan Hintergrund/Header | Farbe | Standardfarben | Farben des Spielplans |

## Hinweise

- Anzahl der Spiele pro Team: `n − 1` (wobei `n` = Anzahl der Teams)
- Bei einer geraden Anzahl von Teams gibt es pro Runde genau `n/2` Spiele
- Bei einer ungeraden Anzahl hat pro Runde ein Team ein Freilos
