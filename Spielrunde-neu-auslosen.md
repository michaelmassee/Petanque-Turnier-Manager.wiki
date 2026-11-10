# Spielrunde neu auslosen

## Zweck

Mit **Spielrunde neu auslosen** wird die bereits erzeugte, aktuelle Spielrunde
noch einmal aufgebaut. Das ist sinnvoll, wenn vor dem Spiel ein Fehler in den
Paarungen auffällt, sich die anwesenden Teilnehmer geändert haben oder sich
eine für die Auslosung relevante Einstellung geändert hat. Es wird dabei
**keine neue Rundennummer** angelegt.

Die Funktion steht für die rundenbasierten Turniersysteme **Schweizer**,
**Supermêlée**, **Maastrichter** (dort: *Vorrunde neu auslosen*) und
**Formule X** zur Verfügung. Für andere Turniersysteme ist sie nicht
verfügbar.

## Vor dem Neu-Auslosen

1. Prüfen, dass die betroffene Runde wirklich die **aktuelle** Runde ist.
2. Keine Ergebnisse dieser Runde eintragen beziehungsweise vorhandene
   Ergebnisse vorher sichern. Die Neu-Auslosung ersetzt den Inhalt der
   aktuellen Runde und ist deshalb nur vor Beginn der Spiele vorgesehen.
3. Wenn Teams oder Spieler fehlen, neu hinzugekommen sind oder aussetzen,
   diese Änderungen zuerst in der **Meldeliste** eintragen. Bei Bedarf
   **Meldeliste aktualisieren** ausführen.
4. Gegebenenfalls die Turnier-Konfiguration anpassen, etwa Spielbahnen,
   Setzpositionen oder Zeitplan-Einstellungen. Die neuen Einstellungen werden
   beim erneuten Aufbau der Runde berücksichtigt.

> PTM legt vor und nach der Aktion eine Dokument-Sicherung an. Sie ersetzt
> jedoch nicht die fachliche Prüfung: Nach dem Neu-Auslosen dürfen keine
> Ergebnisse der vorherigen Paarungen weiterverwendet werden.

## So wird die aktuelle Runde neu ausgelost

1. Das Turnierdokument geöffnet lassen und die aktuelle Spielrunde anzeigen.
2. In der PTM-Symbolleiste beziehungsweise im passenden Turniermenü
   **Spielrunde neu auslosen** wählen. Im Maastrichter System heißt der
   Eintrag **Vorrunde neu auslosen**.
3. Die Verarbeitung abwarten. PTM aktualisiert zunächst die Meldeliste und
   berücksichtigt dabei den aktuellen Teilnahme- und Check-in-Status.
4. Danach wird die aktuelle Runde unter derselben Rundennummer neu erzeugt;
   PTM wechselt anschließend zu diesem Spielrundenblatt.
5. Paarungen, Bahnen, anwesende Teilnehmer und die leeren Ergebnisfelder
   kontrollieren. Erst danach den Spielbetrieb freigeben.

Bei einer Verbindung zu PTM Online wird der Teilnahme- und
Registrierungsabgleich auch beim Neu-Auslosen ausgeführt. Lokale Auslosung
und Online-Abgleich bleiben dabei getrennt: Eine Online-Fehlermeldung soll die
lokale Runde nicht daran hindern, weiterzuarbeiten. Die angezeigte Rückmeldung
bitte trotzdem prüfen.

## Was wird berücksichtigt?

Die neue Paarung verwendet den Stand **vor der aktuellen Runde**:

- **Schweizer und Maastrichter:** Ergebnisse der früheren Runden bestimmen
  weiterhin Rangfolge und Paarungslogik; die laufende Runde wird neu
  berechnet.
- **Formule X:** Ergebnisse der früheren Runden bestimmen die Rangfolge; ab
  Runde 2 wird daraus erneut nach Rang gepaart.
- **Supermêlée:** Aktive Spieler, Setzpositionen und die berücksichtigte
  Paarungshistorie werden erneut ausgewertet. Die aktuelle Runde wird ersetzt,
  nicht als zusätzliche Runde gezählt.

Ein Neu-Auslosen ist daher nicht der richtige Weg, um eine bereits beendete
Runde nachträglich zu korrigieren. In diesem Fall zuerst die Ergebnisse und
die daraus entstandene Rangliste fachlich berichtigen und anschließend die
nächste Runde wie gewohnt erzeugen. Soll eine solche Runde gar nicht zählen,
kann sie mit [Spielrunde werten / nicht werten](Spielrunde-nicht-werten) aus
der Wertung genommen werden.

## Makro-Aufruf

Die Aktion kann auch aus LibreOffice-Basic über `DispatchHelper` aufgerufen
werden; das Grundmuster steht unter [Makros & Formeln](Makros-und-Formeln).

| Turniersystem | Befehl |
|---|---|
| Supermêlée | `ptm:aktuelle_spielrunde` |
| Schweizer | `ptm:schweizer_aktuelle_spielrunde` |
| Maastrichter | `ptm:maastrichter_aktuelle_vorrunde` |
| Formule X | `ptm:formulex_aktuelle_spielrunde` |

Auch bei einem Makro-Aufruf gilt: Die Aktion nur für die noch nicht gespielte
aktuelle Runde verwenden und die Auslosung danach kontrollieren.
