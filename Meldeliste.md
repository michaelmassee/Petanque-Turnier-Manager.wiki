# Meldeliste, Teilnahme-Status und Check-in

Die **Meldeliste** ist die führende Arbeitsliste des Turniers. Sie enthält Teams oder Spieler, Nummern, Namen, SP und den Teilnahme-Status. Für eine Auslosung zählt immer der Status in dieser Liste.

## Spalten und Toolbar-Knopf

| Spalte | Bedeutung |
|---|---|
| **Nr** | Eindeutige, von PTM vergebene Nummer. Nicht manuell ändern. |
| **Name / Team / Verein** | Meldedaten; sichtbare Spalten hängen von Formation und Konfiguration ab. |
| **SP** | Optionale Setzposition. |
| **Aktiv** bzw. bei Supermêlée die Spalte des aktuellen **Spieltags** | Teilnahme-Status für die nächste Auslosung. |

Der Toolbar-Knopf **Meldeliste aktualisieren** erneuert Nummerierung, Formeln und Formatierung, bereinigt ungültige Status- und SP-Eingaben und übernimmt die gewählte Sortierung. Der Aufklapppfeil bietet Sortierung nach Nummer, Name oder Team. Der Knopf erzeugt **keine** Spielrunde.

## Teamname

Jede Meldeliste führt Teamnamen in einem von drei Modi. Sie gelten in allen Turniersystemen gleich und entsprechen den Einstellungen in PTM Online.

| Modus | Meldeliste | PTM Online |
|---|---|---|
| **Kein Teamname** | nur Spieler | „Teamname abfragen“ aus |
| **Teamname zusätzlich** | Spalte **Teamname** vor den Spielern (`Meldeliste Teamname` = J) | „Teamname abfragen“ an, Angabe freiwillig |
| **Nur Teamname** | Formation „Nur Teamname“: nur die Spalte **Teamname**, keine Spieler | Formation „Andere“, Teamname Pflicht |

Der Start-Dialog belegt in allen Systemen „kein Teamname“ vor. Supermêlée meldet Einzelspieler und hat keine Teamnamen, die Liga führt immer Teams.

### Teamnamen mit PTM Online

- **Das Turnierdokument ist führend.** Beim Verbinden und bei jeder Änderung überträgt PTM Formation und Teamname-Einstellung nach PTM Online. Liegen online schon Anmeldungen vor, lässt sich die Formation nicht mehr ändern.
- **Leeres Dokument verbinden:** PTM legt die Meldeliste mit dem Modus des Online-Turniers an.
- **Teamnamen einzelner Meldungen** werden in beide Richtungen abgeglichen:

  | Lokal seit letztem Abgleich | Online seit letztem Abgleich | Ergebnis |
  |---|---|---|
  | unverändert | geändert | Online-Name kommt in die Meldeliste |
  | geändert | unverändert | lokaler Name geht nach PTM Online |
  | geändert | anders geändert | Eintrag **Teamnamenskonflikt** in der Konfliktliste: „Online übernehmen“ oder „Lokal behalten“ |

- Beim **Import** kommt der Teamname einer Online-Anmeldung in die Teamname-Spalte; ein lokal schon eingetragener Name bleibt stehen. Vor Ort erfasste Meldungen gehen mit ihrem Teamnamen online.
- **Nur Teamname:** Der Teamname ist die Meldung selbst und wird wie Spielernamen abgeglichen. Die Kontaktperson einer Online-Anmeldung steht nicht in der Meldeliste und bleibt online unverändert. Vor Ort erfasste Teams werden online ohne Kontaktperson angelegt. Die Konfliktliste zeigt den Teamnamen. Die Übernahme aus der Spieler-Datenbank ist bei dieser Formation nicht möglich.

## Teilnahme-Status: leer, `1` und `2`

| Eingabe | Bedeutung | Wirkung bei der nächsten Runde |
|---|---|---|
| leer | Nicht aktiv / noch nicht anwesend | Nicht auslosen. Die Meldung bleibt erhalten und kann später mit `1` aktiviert werden. |
| `1` | Nimmt teil | Kommt in den Los- und Paarungspool. |
| `2` | Ausgesetzt oder ausgestiegen | Wird nicht ausgelost; für einen vorzeitigen Ausstieg vorgesehen. |

Andere Werte, Text oder Leerzeichen sind ungültig. Bei PTM Online bedeutet `2` „ausgesetzt“; die Online-Anmeldung selbst wird dadurch nicht storniert.

### Beispiel

Vor Runde 1 eines Schweizer Turniers sind zwölf Teams gemeldet. Teams 1 bis 10 erhalten `1` und spielen. Team 11 ist noch nicht da und bleibt leer. Team 12 hat abgesagt und erhält `2`. Kommt Team 11 vor Runde 2, wird sein Status auf `1` gesetzt und es kann ab dieser Auslosung teilnehmen. Bei Supermêlée gilt der Status je Spieltag: Ein Spieler kann an Spieltag 1 `1` und an Spieltag 2 leer haben, ohne aus der Meldeliste gelöscht zu werden.

## SP – Setzposition

SP ist optional; leer oder `0` bedeutet „nicht gesetzt“. Erlaubt sind ganze Zahlen ab `0`.

- Bei **Schweizer**, **Maastrichter** und **Formule X** werden Teams mit gleicher SP größer als `0` in Runde 1 nicht gegeneinander ausgelost. Beispiel: „BC Nord 1“ und „BC Nord 2“ erhalten beide SP `7`; sie sollen erst ab Runde 2 aufeinandertreffen. Verschiedene SP-Werte haben keine Rangfolge-Wirkung.
- Bei **Supermêlée** verteilt SP `1` gesetzte Spieler auf verschiedene Teams. Das ist etwa sinnvoll, um erfahrene Spieler gleichmäßig zu verteilen. SP ist keine Ranglistenpunktzahl.
- In der [Mêlée-Anmeldung](Melee-Anmeldung) verhindert eine gleiche SP größer als `0` nach Möglichkeit, dass lose Einzelspieler in dasselbe Team kommen.

## Verhältnis zur Check-in-Liste

Die **Check-in-Liste** ist eine aus der Meldeliste erzeugte Anwesenheits- und Kontrollansicht. Sie übernimmt Nummern und Namen aus der Meldeliste und wird beim Öffnen beziehungsweise beim Wechsel auf das Blatt aktualisiert.

- Ein nicht leerer Status in der Meldeliste erscheint als Haken in der Check-in-Liste. Ein Haken zeigt daher nicht, ob die Meldung mit `1` aktiv ist oder mit `2` ausgesetzt wurde; hierfür immer die Meldeliste prüfen.
- Für die Auslosung bleibt die **Meldeliste** maßgeblich: Für Teilnahme `1` eintragen, bei Nichterscheinen leer lassen und bei Ausstieg `2` verwenden.
- Einen Haken in der Check-in-Liste nicht als Ersatz für die Statuspflege verwenden. Sie ist die abgeleitete Kontrollansicht, nicht die Quelle für die nächste Auslosung.

Nicht verwechseln: Die **Mêlée-Anmeldung** hat eine eigene Spalte „Eingecheckt“. Sie bestimmt, welche losen Einzelspieler beim Übernehmen zu Teams gemischt werden. Die so erzeugten Teams werden anschließend als aktive Meldungen in die eigentliche Meldeliste geschrieben.

## Zusammenhang mit Neu-Auslosen

Vor jeder neuen Runde liest PTM den aktuellen Status der Meldeliste: Nur `1` wird ausgelost. **Spielrunde neu auslosen** baut die schon erzeugte aktuelle Runde unter derselben Rundennummer neu auf und liest diesen Status erneut.

Beispiel: Team 8 stand vor Runde 2 auf `1`, erscheint aber nicht. Die Runde ist schon erstellt, es wurde aber noch kein Ergebnis eingetragen. Die Turnierleitung setzt Team 8 auf leer, wählt **Meldeliste aktualisieren** und anschließend **Spielrunde neu auslosen**. Team 8 ist dann nicht mehr in Runde 2; andere Paarungen können sich ebenfalls ändern.

Dieser Ablauf gilt nur vor Spielbeginn und ohne Ergebnisse der aktuellen Runde. Sind Spiele begonnen oder Ergebnisse eingetragen, nicht neu auslosen: Die aktuelle Runde würde ersetzt. Dann Ergebnisse und Rangliste fachlich korrigieren und erst anschließend die nächste Runde normal erzeugen. Details stehen unter [Spielrunde neu auslosen](Spielrunde-neu-auslosen).

## Empfohlener Ablauf am Turniertag

1. Namen, Teams und gegebenenfalls SP in der Meldeliste erfassen.
2. Bei Ankunft Status `1` setzen; fehlende Meldungen leer lassen.
3. Check-in-Liste als Kontroll- oder Druckansicht erzeugen.
4. Meldeliste aktualisieren und aktive Meldungen prüfen.
5. Neue Spielrunde erzeugen.
6. Ändert sich die Teilnahme vor dem ersten Wurf, Meldeliste korrigieren und die aktuelle Runde – nur ohne Ergebnisse – neu auslosen.
