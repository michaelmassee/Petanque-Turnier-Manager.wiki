# Schweizer System

## Grundkonzept

Beim Schweizer System spielen feste Teams gegeneinander. Die Paarungen werden nach dem aktuellen Ranglistenstand berechnet: Gleichstarke Teams spielen gegeneinander.

- Mindestanzahl: **6 Teams**
- Keine Ausscheidung – alle Teams spielen alle Runden
- Runde 1: Auslosung (unter Berücksichtigung von Setzpositionen)
- Ab Runde 2: Sieger gegen Sieger, Verlierer gegen Verlierer

## Auswertungskriterien

Die Rangliste wird nach folgenden Kriterien sortiert (in dieser Reihenfolge):

1. **Siege** (Anzahl gewonnener Spiele)
2. **Buchholz** (Summe der Siege der Gegner)
3. **Feinbuchholz** (Summe der Buchholz-Werte der Gegner)
4. **Punktedifferenz** (Kugelpunkte: gewonnene minus verlorene Punkte)
5. **Direktvergleich** (Ergebnis aus dem direkten Aufeinandertreffen)
6. **Los** (bei vollständiger Gleichheit)

Buchholz und Feinbuchholz werden mit einer Nachkommastelle angezeigt (z. B. `4,5`), weil ein Freilos halbe Punkte bringen kann.

### Freilos und Buchholz

Ein Freilos zählt als Sieg mit den Freispiel-Punkten. Welchen Buchholz-Beitrag es dem Freilos-Team selbst bringt, legt die Option **Freilos-Buchholz** fest:

| Einstellung | Beitrag je Freilos | Wann |
|---|---|---|
| **Neutral (fiktiver Gegner)** | Buchholz `(r − 1) / 2`, Feinbuchholz `eigene Siege + (r − 1) · r / 2` | Standard für neu angelegte Turniere |
| **Null (BPV-Regel)** | 0 Buchholz, 0 Feinbuchholz | Turniere, die vor dieser Option angelegt wurden |

`r` ist die Zahl der gewerteten Runden, in denen schon mindestens ein Ergebnis eingetragen ist. Bei **Neutral** wird das Freilos wie ein Gegner mit ausgeglichener Bilanz gewertet: Er verliert gegen das eigene Team und gewinnt in den übrigen Runden die Hälfte. Nach Runde 1 hat das Freilos-Team damit dieselben Werte wie jeder andere Sieger (Buchholz 0, Feinbuchholz 1). Mit **Null** hätte es Feinbuchholz 0 und stünde immer am Ende der Sieger.

| Gewertete Runden | Eigene Siege | Buchholz je Freilos | Feinbuchholz je Freilos |
|---|---|---|---|
| 1 | 1 | 0 | 1 |
| 3 | 2 | 1 | 5 |
| 5 | 3 | 2 | 13 |

Ein Freilos in einer ausgelosten, aber noch ungespielten Runde zählt noch nicht. Die Option lässt sich jederzeit ändern; die Rangliste wird beim nächsten Aktualisieren neu berechnet. Bei „Ohne Buchholz" hat sie keine Wirkung.

### Variante „Ohne Buchholz"

In dieser Variante werden Buchholz und Feinbuchholz übersprungen:

1. Siege
2. Punktedifferenz
3. Punkte+ (Gesamtzahl gewonnener Kugelpunkte)

## Menü-Workflow

| Menüpunkt | Beschreibung |
|---|---|
| Start | Neues Turnier anlegen |
| Spielsystem-Beschreibung | Kurzbeschreibung der Schweizer-System-Regeln anzeigen |
| Mêlée Anmeldung | Mêlée-Anmeldung-Blatt öffnen/erstellen (nur bei aktivierter Option) |
| Mêlée Anmeldungen übernehmen | Offene, eingecheckte Mêlée-Anmeldungen zu Teams mischen und in die Meldeliste übernehmen |
| Meldeliste aktualisieren | Einträge bearbeiten |
| Teilnehmer | Teilnehmerliste anzeigen |
| Checkin Liste | Check-in-Liste verwalten |
| Neue Spielrunde | Nächste Runde generieren (Paarungen berechnen) |
| Spielrunde neu auslosen | Aktuelle Runde neu auslosen; siehe [Spielrunde neu auslosen](Spielrunde-neu-auslosen) |
| Spielrunde werten / nicht werten | Aktive Runde aus der Wertung nehmen bzw. wieder aufnehmen; siehe [Spielrunde werten / nicht werten](Spielrunde-nicht-werten) |
| Rangliste | Rangliste generieren |
| Rangliste sortieren | Rangliste sortieren |

Die Bedeutung von **SP**, **Aktiv**, Check-in und Neu-Auslosen steht unter [Meldeliste und Check-in](Meldeliste).

## Bedienung in der Praxis

1. **Start** ausführen und Formation, Teamnamen/Vereinsnamen und Ranglistenmodus festlegen.
2. Teams in die Meldeliste eintragen.
3. **Meldeliste aktualisieren** ausführen, wenn Teams geändert wurden.
4. **Neue Spielrunde** erzeugen. Runde 1 wird gelost, spätere Runden werden nach aktueller Rangliste gepaart.
5. Ergebnisse in der Spielrunden-Tabelle eintragen.
6. **Rangliste** berechnen. Diese Rangliste ist die Grundlage für die nächste Spielrunde.
7. Schritte 4 bis 6 bis zur gewünschten Rundenzahl wiederholen.
8. Zum Abschluss **Rangliste sortieren** ausführen.

Die ausführliche Anleitung einschließlich Voraussetzungen und Folgen steht unter
[Spielrunde neu auslosen](Spielrunde-neu-auslosen). Die Aktion sollte nur
genutzt werden, solange die aktuelle Runde noch nicht gespielt wurde.

Soll eine bereits gespielte oder ältere Runde nicht zählen, hilft
[Spielrunde werten / nicht werten](Spielrunde-nicht-werten).

## Konfiguration

| Option | Typ | Standard | Beschreibung |
|---|---|---|---|
| Meldeliste Formation | Auswahl | TRIPLETTE | TETE / DOUBLETTE / TRIPLETTE |
| Meldeliste Teamname | Auswahl | J | J=Ja, N=Nein |
| Meldeliste Vereinsname | Auswahl | N | J=Ja, N=Nein |
| Spielplan Team Anzeige | Auswahl | NR | NR=Nummer, NAME=Name |
| Spielrunde Spielbahn | Auswahl | X | X=keine, L=leer, N=nummeriert, R=zufällig |
| Schweizer Ranking Modus | Auswahl | — | Mit Buchholz / Ohne Buchholz |
| Freispiel Punkte + | Integer | 13 | Pluspunkte für ein Freilos |
| Freispiel Punkte - | Integer | 7 | Minuspunkte für ein Freilos |
| Schweizer Freilos Buchholz | Auswahl | Neutral (neue Turniere) | Neutral / Null, siehe [Freilos und Buchholz](#freilos-und-buchholz) |
| Kopfzeile Links/Mitte/Rechts | Text | (leer) | Kopfzeilen für Spielrunden-Ausdrucke |
| Spielrunde Hintergrund/Header | Farbe | Standardfarben | Farben der Spielrundenblätter |

## Paarungsregeln

- Ziel ist, dass ein Team im gesamten Turnier **nicht zweimal gegen dasselbe Team** spielt
- Falls keine perfekte Paarung möglich ist, wird das Team mit der niedrigsten Priorität ein zweites Mal gepaart
- Freilose werden vergeben, wenn eine ungerade Anzahl von Teams vorliegt (das Team mit der schlechtesten Ranglistenposition bekommt das Freilos)

### Herunterlosen bei ungerader Sieggruppe

Ist eine Sieggruppe ungerade, spielt ein Team gegen einen Gegner aus der nächsttieferen Gruppe („herunterlosen"). Welches Team das trifft, entscheidet diese Reihenfolge:

1. nicht in der letzten Runde heruntergelost
2. nicht in der vorletzten Runde heruntergelost
3. bisher möglichst selten heruntergelost
4. rangniedrigstes Team der Gruppe

**Ein Freilos zählt dabei wie eine Herunterlosung:** Beides ist eine Runde ohne gleich starken Gegner. Das Freilos-Team wird deshalb in der folgenden Runde möglichst nicht auch noch heruntergelost.

Das ist eine Bevorzugung und kein Verbot: Die Auslosung blockiert nie, und die Vermeidung von Gegnerwiederholungen hat Vorrang.

## Mêlée-Anmeldung

Statt fester Teams können auch lose Einzelspieler vorab erfasst und am Turniertag zu Teams gemischt
werden – siehe [Mêlée-Anmeldung](Melee-Anmeldung).

Für einen vollständigen Turniertag vom Anlegen der Einzelanmeldungen über Check-in und Team-Mischung
bis zu den Schweizer Runden siehe das [Schritt-für-Schritt-Beispiel mit Doubletten](Melee-Anmeldung#durchgängiges-beispiel-schweizer-system-mit-mêlée-anmeldung).

## Zeitplan-Feature

Optional kann eine zu große Runde automatisch in mehrere zeitlich versetzte Durchgänge aufgeteilt
werden, wenn mehr Paarungen als Bahnen vorhanden sind – inklusive berechneter Start-/Endzeiten und
Bahn-Neu-Nummerierung pro Durchgang. Details siehe [Zeitplan-Feature](Zeitplan-Feature).

**Hinweis zum Algorithmus:** Die Vermeidung von Wiederholungspaarungen erfolgt per Greedy-Paarung
innerhalb der Score-Gruppen plus zwei Tausch-Heuristiken bei Konflikten – kein vollständiges
Backtracking. In seltenen Grenzfällen (viele Wiederholungen über mehrere Runden, viele Freilose)
kann die gefundene Lösung suboptimal sein, d. h. eine Wiederholungspaarung ist dann nicht immer
ausgeschlossen.
