# Siegergeld

## Was macht diese Funktion?

**PétTurnMngr → Siegergeld berechnen** erzeugt ein eigenes Tabellenblatt, das aus der
Teilnehmerzahl und einem Startgeld-Betrag automatisch eine Preisgeld-Verteilung nach
Platzierung berechnet.

## Unterstützte Turniersysteme

Siegergeld wird für folgende Turniersysteme unterstützt:

- Supermêlée
- Liga
- Schweizer System
- Formule X
- Trip-Tête
- Jeder gegen Jeden
- Maastrichter

Für K.-O., Poule-A/B und Kaskaden-K.O. steht die Funktion nicht zur Verfügung.

## Aufbau des Siegergeld-Sheets

| Spalte | Beschreibung |
|---|---|
| Gruppe | Gruppenbezeichnung (bei Systemen mit mehreren Endgruppen, z. B. Maastrichter-Finalgruppen) |
| Platz | Platzierung innerhalb der Gruppe |
| Platzanteil % | Prozentualer Anteil am Auszahlungstopf der Gruppe für diesen Platz |
| Gruppenanteil % | Prozentualer Anteil der Gruppe am Gesamt-Auszahlungstopf |
| Betrag berechnet | Automatisch berechneter Auszahlungsbetrag |
| Betrag aufgerundet | Auf einen praktischen Wert aufgerundeter Auszahlungsbetrag |
| Betrag (manuell) | Frei editierbares Feld, um einen abweichenden Betrag von Hand einzutragen |

Zusätzlich zeigt der Kopfbereich des Sheets:

| Feld | Beschreibung |
|---|---|
| Teilnehmer | Anzahl der aktiven Teilnehmer/Teams (aus der Meldeliste übernommen) |
| Startgeld | Startgeld pro Teilnehmer/Team |
| Gesamt-Startgeld | Teilnehmer × Startgeld |
| Auszahlungsanteil % | Wie viel Prozent des Gesamt-Startgelds in den Auszahlungstopf fließt |
| Auszahlungstopf | Gesamt-Startgeld × Auszahlungsanteil % |
| Summe | Summe aller berechneten Auszahlungsbeträge (zur Kontrolle gegen den Auszahlungstopf) |

## Standard-Verteilung

Ohne manuelle Anpassung wird der Auszahlungstopf einer Gruppe wie folgt auf die ersten drei
Plätze verteilt:

| Platz | Anteil am Auszahlungstopf |
|---|---|
| 1. Platz | 60 % |
| 2. Platz | 30 % |
| 3. Platz | 10 % |
| ab 4. Platz | 0 % |

Bei Systemen mit mehreren Endgruppen erhält standardmäßig nur die erste Gruppe (in der Regel die
A-Gruppe/Hauptgruppe) einen Anteil am Gesamttopf; alle anderen Gruppen stehen mit 0 % im Sheet und
können bei Bedarf über die Spalte **Gruppenanteil %** individuell angepasst werden.

## Bedienung in der Praxis

1. Turnier bis zur finalen Rangliste durchführen (die Rangliste muss vorhanden sein, da
   Siegergeld die Platzierungen daraus übernimmt).
2. **PétTurnMngr → Siegergeld berechnen** ausführen.
3. Im erzeugten Sheet **Teilnehmer**, **Startgeld** und **Auszahlungsanteil %** eintragen.
4. Bei Bedarf **Platzanteil %** bzw. **Gruppenanteil %** anpassen, um von der Standard-Verteilung
   abzuweichen (z. B. auch Plätze 4 und weiter auszahlen).
5. Optional in der Spalte **Betrag (manuell)** einen abweichenden Betrag pro Platz eintragen, der
   die automatische Berechnung überschreibt.
6. Die Zeile **Summe** dient als Kontrolle: Sie sollte dem **Auszahlungstopf** entsprechen.
