# Bahnvergabe: Anzahl Bahnen und gesperrte Bahnen

*Ab Version 5.40.50*

PTM kann den Partien einer Runde automatisch Bahnen zuweisen. Damit die Vergabe zum Gelände passt,
gebt ihr an, **wie viele Bahnen** es gibt und **welche Bahnen gesperrt** sind. PTM verteilt die
Partien dann gleichmäßig über das Gelände und lässt gesperrte Bahnen aus.

Verfügbar für [Schweizer System](Schweizer-System), [Maastrichter System](Maastrichter-System),
[Formule X](Formule-X), [Supermêlée](Supermelee), [K.-O.-System](KO-System) und den K.-o.-Baum der
Finalrunde bei [Jeder gegen Jeden](Jeder-gegen-Jeden).

## Einstellungen

Alle Bahn-Einstellungen stehen im Dialog **PétTurnMngr › Konfiguration › Bahnen**. Der Dialog zeigt
nur die Felder, die das aktuelle Turniersystem hat. Die Farbe der Bahnspalte im K.-o.-Baum bleibt im
Farben-Dialog.

| Option | Standard | Bedeutung |
|---|---|---|
| Spielrunde Spielbahn / Spielbaum Spielbahn | X | Wie die Bahnspalte gefüllt wird, siehe [Modi](#modi-der-bahnspalte) |
| Anzahl Bahnen | 0 | Bahnen des Geländes, nummeriert 1 bis N. `0` = keine feste Anzahl, die Bahnen werden fortlaufend ab 1 vergeben. |
| Gesperrte Bahnen | leer | Bahnen, die nie belegt werden, z. B. `4, 11, 20-22`. Einzelne Nummern und Bereiche durch Komma trennen. |

Eine ungültige Eingabe bei den gesperrten Bahnen wird im Dialog rot markiert und nicht gespeichert.

Änderungen wirken erst auf die **nächste** erzeugte Runde. Bereits erzeugte Runden bleiben
unverändert.

## Modi der Bahnspalte

| Modus | Bedeutung | Anzahl / gesperrte Bahnen wirken? |
|---|---|---|
| X | Keine Bahnspalte, nur laufende Paarungsnummer | nein |
| L | Leere Spalte, die Turnierleitung trägt die Bahnen selbst ein | nein |
| N | Bahnen nummeriert, aufsteigend in der Reihenfolge der Partien | ja |
| R | Dieselben Bahnen wie bei N, aber zufällig auf die Partien verteilt | ja |

Im Modus **L** ist die Eingabe bewusst locker: Bahnnamen wie „A3“ sind erlaubt, doppelte Bahnen
werden nur markiert, nicht abgelehnt.

## So verteilt PTM die Partien

- **Weniger Partien als freie Bahnen:** Die Partien werden gleichmäßig über das ganze Gelände
  gespreizt, damit zwischen den Spielen Platz bleibt. Die erste Partie liegt auf Bahn 1, die letzte
  auf der höchsten Bahn.
  *Beispiel:* 6 Partien auf 10 Bahnen → Bahnen 1, 3, 5, 6, 8, 10.
- **Gesperrte Bahnen** werden übersprungen, die Partie rückt auf die nächstgelegene freie Bahn.
  Das gilt auch ohne festgelegte Anzahl Bahnen: Dann werden die Bahnen fortlaufend ab 1 vergeben,
  ohne die gesperrten.
- **Mehr Partien als freie Bahnen:** Alle freien Bahnen werden belegt, die übrigen Partien bekommen
  Nummern nach der höchsten Bahn. Die Runde wird trotzdem erzeugt, PTM zeigt einen Hinweis.
- **Freilose** belegen keine Bahn, ihre Zelle bleibt leer.
- **K.-o.-Baum:** Die Verteilung gilt für jede Runde des Baums, auch für die Cadrage. Die Option
  „Bahn nur Runde 1“ bleibt wirksam.

## Zusammenspiel mit dem Zeitplan

Ist der [Zeitplan](Zeitplan-Feature) aktiv, bestimmt die Anzahl **freier** Bahnen (Anzahl Bahnen
minus gesperrte Bahnen), wie viele Partien ein Durchgang hat. Jeder Durchgang belegt die Bahnen neu,
ein unvollständiger letzter Durchgang wird über das Gelände gespreizt.

## Umstieg von älteren Versionen

Bis Version 5.40.45 hieß die Einstellung „Zeitplan Anzahl Bahnen“ und wirkte nur auf den Zeitplan.
Beim ersten Lauf mit der neuen Version übernimmt PTM den Wert automatisch in „Anzahl Bahnen“. Steht
dort eine Zahl größer 0, werden die Partien ab der nächsten Runde über das Gelände verteilt.

## Nicht enthalten

- [Trip-Tête](Trip-Tete) (drei Bahnspalten je Begegnung) und [Poule-A/B](Poule-AB) (Bahnspalte nur
  ein/aus) nutzen keine Bahnanzahl und keine gesperrten Bahnen.
- [PTM-Online](PTM-Online) übernimmt die Bahn aus dem Turnierdokument als Text. Eine eigene
  Bahnvergabe mit Bahnanzahl und gesperrten Bahnen in PTM-Online folgt
  ([#46](https://github.com/michaelmassee/Petanque-Turnier-Manager/issues/46)).
