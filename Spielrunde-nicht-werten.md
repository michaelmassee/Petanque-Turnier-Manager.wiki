# Spielrunde werten / nicht werten

## Zweck

Mit **Spielrunde werten / nicht werten** wird eine bereits ausgeloste Spielrunde
aus der Wertung genommen, **ohne sie zu löschen**. Typische Fälle:

- Eine Runde wurde versehentlich doppelt ausgelost und schon teilweise gespielt.
- Eine Testrunde soll nicht zählen.
- Eine Runde wurde vor Ort abgesagt oder abgebrochen.

Das Blatt der Runde und die Nummerierung aller Runden bleiben erhalten. Die
Runde zählt danach aber:

- **nicht in der Rangliste**: Siege, Punkte und bei Schweizer/Maastrichter auch BHZ/FBHZ,
- **nicht in der Paarungshistorie** der nächsten Auslosung: Gegner,
  Mit- und Gegenspieler sowie Freilose.

Ein zweiter Aufruf auf derselben Runde nimmt sie wieder in die Wertung auf.

Die Funktion gibt es für **Supermêlée**, **Schweizer**, **Maastrichter**
(nur Vorrunden) und **Formule X**. In den übrigen Turniersystemen sind die
Runden fest geplant. Dort erscheint der Hinweis „nicht verfügbar“.

## So wird eine Runde aus der Wertung genommen

1. Das Blatt der betreffenden Spielrunde anzeigen. Die Aktion wirkt immer auf
   das **gerade aktive Blatt**. Ist kein Spielrunden-Blatt aktiv, erscheint ein
   Hinweis und es passiert nichts.
2. Im Turniermenü **Spielrunde werten / nicht werten** wählen.
3. Die Rückfrage bestätigen.
4. PTM färbt den Tab der Runde **grau**, streicht sie in der Sidebar-Blätterliste durch und baut eine vorhandene Rangliste neu auf.

Zum Zurücknehmen dieselbe Runde anzeigen und den Menüpunkt erneut wählen. Der
Tab bekommt wieder die normale Spielrunden-Farbe.

> PTM legt vor und nach der Aktion eine Dokument-Sicherung an.

## Was passiert genau?

| Bereich | Wirkung |
|---|---|
| Spielrunden-Blatt | bleibt unverändert, Tab wird grau, in der Sidebar-Blätterliste durchgestrichen |
| Rundennummern | bleiben unverändert, keine Lücke und kein Nachrücken |
| Rangliste | zählt die Runde nicht mehr |
| Nächste Auslosung | Paarungen der Runde dürfen sich wiederholen, ein Freilos dieser Runde zählt nicht |
| Später ausgeloste Runden | bleiben unverändert und werden **nicht** neu ausgelost |
| Neu auslosen der Runde | die neu ausgeloste Runde ist wieder gewertet |

### Supermêlée

- In der **Spieltag-Rangliste** bleibt die Runde als Spalte stehen. Ihre
  Punkte-Spalten sind leer, im Kopf steht **n.g.** (nicht gewertet).
- Für die Runde werden **keine Ersatzpunkte** für „nicht gespielt“ gebucht.
- Die **Endrangliste** übernimmt die Summen der Spieltag-Rangliste beim
  nächsten Aufruf bzw. Blattwechsel.
- Andere Spieltage sind nicht betroffen.

### Maastrichter

Eine Vorrunde lässt sich nur aus der Wertung nehmen oder wieder aufnehmen,
**solange noch keine Finalrunde erzeugt wurde**. Danach hat die
Vorrunden-Rangliste die Finalgruppen bereits festgelegt, und die Aktion wird
mit einem Hinweis abgelehnt.

### Formule X

Der Siegaufschlag richtet sich weiterhin nach der Gesamtzahl der Spielrunden
des Turniers.

### PTM Online

Die neu berechnete Rangliste wird übertragen. Die nicht gewertete Runde selbst
wird online weiterhin als normale Runde angezeigt.

## Abgrenzung zu „Spielrunde neu auslosen“

[Spielrunde neu auslosen](Spielrunde-neu-auslosen) ersetzt die **aktuelle**,
noch nicht gespielte Runde. **Spielrunde werten / nicht werten** dagegen eignet
sich für **beliebige** Runden, auch bereits gespielte oder solche, auf die
schon weitere Runden folgen.

## Makro-Aufruf

Die Aktion kann auch aus LibreOffice-Basic über `DispatchHelper` aufgerufen
werden (siehe [Makros & Formeln](Makros-und-Formeln)). Der Befehl ist für alle
unterstützten Turniersysteme derselbe und wirkt auf das aktive Blatt:

| Befehl | Beschreibung |
|---|---|
| `ptm:spielrunde_wertung` | Aktive Spielrunde werten / nicht werten |
