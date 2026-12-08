# Maastrichter System

## Grundkonzept

Das Maastrichter System kombiniert eine **Schweizer Vorrunde** (3 Runden) mit einer anschließenden **Aufteilung in leistungsbasierte K.O.-Felder**. Es eignet sich für mittelgroße bis große Turniere.

Ablauf:
1. Vorrunde: 3 Schweizer Runden (Paarung nach [Schweizer System](Schweizer-System)-Regeln)
2. Aufteilung in Finalfelder (A, B, C, D …) nach Gesamtrangliste
3. K.O.-Phase in jedem Feld (mit Cadrage falls nötig)

## Finalgruppen-Einteilung (Implementierung)

> **Hinweis:** Die Software teilt die Teams **gleichmäßig** aus der Gesamtrangliste auf — nicht strikt nach Sieganzahl. Teams werden nach Schweizer-Kriterien (Siege → BHZ → FBHZ → Differenz) gesamtsortiert und dann gleichmäßig in Gruppen aufgeteilt (max. Gruppengröße als Parameter).
>
> Das bedeutet: Teams mit unterschiedlicher Sieganzahl können in derselben Finalgruppe landen.

Die klassische Spezifikation (3 Siege → A, 2 Siege → B, 1 Sieg → C, 0 Siege → D) wird damit nicht exakt umgesetzt.

## Zeitplan-Feature

Für die Schweizer Vorrunden kann optional eine automatische Aufteilung großer Runden in mehrere
zeitlich versetzte Durchgänge aktiviert werden (übernimmt die Logik des Schweizer Systems 1:1).
Details siehe [Zeitplan-Feature](Zeitplan-Feature).

## Cadrage-Berechnung

```
Ziel      = größte Zweierpotenz ≤ Feldgröße
Differenz = Feldgröße − Ziel
Cadrage   = 2 × Differenz Teams spielen Ausscheidungsrunde
```

## Menü-Workflow

| Menüpunkt | Beschreibung |
|---|---|
| Start (neues Turnier) | Neue Meldeliste erstellen |
| Spielsystem-Beschreibung | Kurzbeschreibung der Maastrichter-Regeln anzeigen |
| Mêlée Anmeldung | Mêlée-Anmeldung-Blatt öffnen/erstellen (nur bei aktivierter Option) |
| Mêlée Anmeldungen übernehmen | Offene, eingecheckte Mêlée-Anmeldungen zu Teams mischen und in die Meldeliste übernehmen |
| Meldeliste Aktualisieren | Teamliste bearbeiten |
| Teilnehmerliste | Teilnehmerliste anzeigen |
| Checkin Liste | Check-in-Liste verwalten |
| Neue Vorrunde | Nächste Schweizer Vorrunde generieren |
| Vorrunde neu auslosen | Aktuelle Vorrunde neu auslosen; siehe [Spielrunde neu auslosen](Spielrunde-neu-auslosen) |
| Spielrunde werten / nicht werten | Aktive Vorrunde aus der Wertung nehmen bzw. wieder aufnehmen (nur vor den Finalrunden); siehe [Spielrunde werten / nicht werten](Spielrunde-nicht-werten) |
| Vorrunden-Rangliste | Rangliste nach der Vorrunde erstellen |
| Finalrunden erstellen | K.O.-Felder (A/B/C/D) aufstellen |
| Gruppen-Übersicht | Übersichtsblatt mit der finalen Gruppenzuordnung (A/B/C/D) nach der Vorrunde anzeigen |

Die Bedeutung von **SP**, **Aktiv**, Check-in und Neu-Auslosen steht unter [Meldeliste und Check-in](Meldeliste).

## Bedienung in der Praxis

1. **Start (neues Turnier)** ausführen und Teams in die Meldeliste eintragen.
2. **Meldeliste Aktualisieren** ausführen, bevor die erste Vorrunde erstellt wird.
3. **Neue Vorrunde** erzeugen, Ergebnisse eintragen und danach **Vorrunden-Rangliste** berechnen.
4. Schritt 3 bis zur konfigurierten Anzahl Vorrunden wiederholen.
5. Nach der letzten Vorrunde **Finalrunden erstellen** ausführen. PTM teilt die Teams nach Gruppen-Modus in Finalfelder ein und erzeugt K.O.-Bäume.
6. Ergebnisse in den Finalfeldern eintragen.

Die Finalrunden sollten erst erstellt werden, wenn alle Vorrundenergebnisse vollständig eingetragen und die Vorrunden-Rangliste aktuell ist.

Die aktuelle Vorrunde kann vor Spielbeginn mit **Vorrunde neu auslosen**
ersetzt werden. Voraussetzungen, Ablauf und Folgen beschreibt
[Spielrunde neu auslosen](Spielrunde-neu-auslosen).

Eine Vorrunde kann bis zur Erstellung der Finalrunden mit
[Spielrunde werten / nicht werten](Spielrunde-nicht-werten) aus der Wertung
genommen werden.

## Konfiguration

| Option | Typ | Standard | Beschreibung |
|---|---|---|---|
| Anzahl Vorrunden | Integer | 3 | Anzahl Schweizer Vorrunden vor der Finalphase |
| Gruppen-Modus | Auswahl | Nach Gruppengröße | Finalfelder gleichmäßig nach Größe oder alternativ nach Siegen bilden |
| Meldeliste Formation | Auswahl | TRIPLETTE | TETE / DOUBLETTE / TRIPLETTE / NUR_TEAMNAME |
| Meldeliste Teamname | Auswahl | N | Zusatzspalte Teamname, siehe [Meldeliste](Meldeliste#teamname) |
| Meldeliste Vereinsname | Auswahl | N | Vereinsnamen in der Meldeliste anzeigen |
| Mêlée Anmeldung | Ja/Nein | Nein | Vorstufe zur Meldeliste für lose Einzelspieler aktivieren, siehe [Mêlée-Anmeldung](Melee-Anmeldung) |
| Mêlée-Anmeldung Teams | Auswahl | Einfach | Teambildung beim Übernehmen: Einfach, Doublette ohne Freilos oder Triplette ohne Freilos (gemischte Teams, benötigt Triplette-Meldeliste), siehe [Mêlée-Anmeldung](Melee-Anmeldung#modi-ohne-freilos-gemischte-teams-mit-gerader-teamzahl) |
| Spielplan Team Anzeige | Auswahl | NR | Teamnummer oder Teamname in der Vorrunde |
| Spielrunde Spielbahn | Auswahl | X | X=keine, L=leer, N=nummeriert, R=zufällig |
| Anzahl Bahnen | Zahl | 0 | Bahnen des Geländes, siehe [Bahnvergabe](Bahnvergabe) |
| Gesperrte Bahnen | Text | (leer) | Bahnen, die nie belegt werden, z. B. `4, 11, 20-22`, siehe [Bahnvergabe](Bahnvergabe) |
| Schweizer Ranking Modus | Auswahl | Mit Buchholz | Mit Buchholz / Ohne Buchholz |
| Schweizer Freilos Buchholz | Auswahl | Null | Buchholz-Wertung eines Freiloses in den Vorrunden: Null / Neutral, siehe [Schweizer System](Schweizer-System#freilos-und-buchholz) |
| Turnierbaum Gruppen Größe | Auswahl | 16 | Maximale Teamanzahl pro Finalfeld |
| Turnierbaum Min. letzte Gruppe | Auswahl | 4 | Mindestgröße für ein eigenständiges Restfeld |
| Spielbaum Team Anzeige | Auswahl | NR | Teamnummer oder Teamname in den Finalfeldern |
| Spielbaum Spielbahn | Auswahl | X | X=keine, L=leer, N=nummeriert, R=zufällig |
| Spielbaum Spiel um Platz 3 | Auswahl | N | Kleines Finale anzeigen |
