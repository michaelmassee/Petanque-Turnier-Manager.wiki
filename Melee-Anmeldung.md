# Mêlée-Anmeldung: lose Einzelspieler vor der Teambildung erfassen

## Was ist die Mêlée-Anmeldung?

In der Praxis wird ein Turnier vorab als eine von drei Anmeldearten ausgeschrieben:

- **Feste Teams**: Doubletten/Tripletten melden sich komplett an – der Normalfall bei den meisten
  Turniersystemen in PTM (Schweizer System, Jeder gegen Jeden, K.-O.-System, Kaskaden-K.O.,
  Poule-A/B, Formule X, Maastrichter System). Die Meldeliste erwartet von Anfang an fertige Teams
  mit Namen.
- **Mêlée**: Spieler melden sich einzeln, ohne Partner, an. Die Teams werden erst am Turniertag
  ausgelost, das eigentliche Turniersystem (Schweizer, K.-O. usw.) läuft danach wie gewohnt weiter.
- **Supermêlée**: wie Mêlée, aber die Teams werden in jeder Runde neu ausgelost – ein eigenständiges
  Turniersystem mit eigener Auswertung, nicht nur eine Anmeldeart.

Bisher ließ sich eine Mêlée-Anmeldeart nur über das eigenständige Supermêlée-System abbilden. Die
**Mêlée-Anmeldung** bringt das Mêlée-Konzept – lose Einzelspieler erfassen, einchecken, zu Teams
mischen – jetzt als **optionale Vorstufe** in alle sieben Systeme mit fester Teamanmeldung, ohne
deren übrige Turnierlogik (Spielrunden, Auswertung, K.-O.) zu verändern. Nach der Übernahme in die
Meldeliste läuft das Turnier exakt so weiter, als wären die Teams von Anfang an fest gemeldet
gewesen.

**Verfügbar für:** [Schweizer System](Schweizer-System), [Jeder gegen Jeden](Jeder-gegen-Jeden),
[K.-O.-System](KO-System), [Kaskaden-K.O.](Kaskaden-KO), [Poule-A/B](Poule-AB),
[Formule X](Formule-X) und [Maastrichter System](Maastrichter-System). Nicht verfügbar für Liga,
Supermêlée (dort ist die lose Einzelanmeldung bereits der Normalfall) und Trip-Tête.

Das Feature ist **rein additiv**: Ist die Option deaktiviert (Standardeinstellung), verhält sich das
jeweilige System genau wie vorher – kein zusätzliches Tabellenblatt, keine neuen Menüpunkte außer den
beiden hier beschriebenen (die dann inaktiv bleiben).

## Mêlée, Formée und Supermêlée: der genaue Unterschied

Die Begriffe beschreiben zwei verschiedene Dinge: **wie die Teams entstehen** und **ob sie für das
ganze Turnier bestehen bleiben**.

| Variante | Anmeldung | Wann entstehen Teams? | Bleiben Teams zusammen? | Was geschieht in der nächsten Runde? |
|---|---|---|---|---|
| **Formée** | Ein vollständiges Team meldet sich gemeinsam an. | Schon bei der Anmeldung. | Ja, für das ganze Turnier. | Dasselbe Team erhält einen neuen Gegner. |
| **Mêlée-Anmeldung** | Einzelspieler melden sich ohne Partner an. | Einmalig beim Kommando **Mêlée Anmeldungen übernehmen**, normalerweise nach dem Check-in. | Ja, ab der Übernahme für das ganze Turnier. | Dasselbe, einmal ausgeloste Team erhält einen neuen Gegner. |
| **Supermêlée** | Einzelspieler nehmen teil. | Vor jeder Spielrunde. | Nein. | PTM lost die Teams für die nächste Runde neu aus. |

### Formée: Teams sind schon bei der Anmeldung fertig

Bei einer **Formée** meldet ein Team seine Spieler als zusammengehörige Doublette oder Triplette.
Beispiel: Anna und Bernd melden sich als Doublette „Boulefreunde" an. PTM übernimmt diese
Zusammensetzung unverändert in die Meldeliste. Das Team spielt alle Runden zusammen; im Schweizer
System wechselt nur der Gegner.

### Mêlée-Anmeldung: aus Einzelpersonen wird einmal ein festes Team

Bei der **Mêlée-Anmeldung** gibt es zunächst keine Teams. Anna, Bernd, Claudia und Dieter tragen
sich einzeln ein und werden am Turniertag eingecheckt. Beim Kommando **Mêlée Anmeldungen
übernehmen** mischt PTM die anwesenden, noch offenen Personen zu vollständigen Doubletten oder
Tripletten. Diese Teamfindung geschieht **einmal**. Danach stehen die ausgelosten Teams als normale,
aktive Teams in der Meldeliste und werden vom gewählten Turniersystem – etwa Schweizer System –
genau wie Formée-Teams behandelt.

Damit ist die Mêlée-Anmeldung eine **Anmelde- und Teamfindungsart**, kein eigenes
Rundensystem. Sie kann deshalb vor mehreren Turniersystemen eingesetzt werden.

### Supermêlée: Mêlée-Teamfindung in jeder Runde

**Supermêlée** ist dagegen ein eigenständiges Turniersystem. Die Teilnehmer sind ebenfalls
Einzelspieler, aber die Teamfindung wird nicht nur vor Turnierbeginn vorgenommen: PTM lost die
Teams für jede Runde neu aus. Anna und Bernd können also in Runde 1 zusammen spielen, in Runde 2
aber in unterschiedlichen Teams stehen. Die Rangliste bewertet die einzelnen Spieler, nicht ein
einmal gebildetes dauerhaftes Team.

**Kurzform:** Formée = Team vorher fest; Mêlée-Anmeldung = Team einmal am Turniertag losen;
Supermêlée = Teams in jeder Runde neu losen.

## Voraussetzung: passende Meldeliste-Formation

Die Mêlée-Anmeldung ist nur bei den Formationen **Doublette** oder **Triplette** sinnvoll und daher
auch nur dann nutzbar:

- Bei **Tête** ist jeder Einzelspieler bereits sein eigenes Team – eine Vorstufe ergäbe keinen Sinn.
- Bei **Nur Teamname** werden ganze Teams am Stück gemeldet, ebenfalls ohne Einzelspieler-Erfassung.

Passt die eingestellte Formation nicht, bleibt die Option im Konfigurationsdialog zwar sichtbar,
aber ausgegraut.

Die Modi **Doublette ohne Freilos** und **Triplette ohne Freilos** bilden gemischte 2er- und
3er-Teams und brauchen deshalb immer eine Meldeliste mit der Formation **Triplette** (siehe
[Modi „ohne Freilos“](#modi-ohne-freilos-gemischte-teams-mit-gerader-teamzahl)).

## Aktivieren und konfigurieren

Die Mêlée-Anmeldung wird bereits beim Anlegen des Turniers im **Turnier-Startdialog** gewählt. Im
Schweizer System ist das der Dialog, der nach **Schweizer System → Start** erscheint. Dort befindet
sich die Auswahlliste **Mêlée-Anmeldung** direkt bei den Einstellungen zur Meldeliste. Sie ist nur
bei der Formation Doublette oder Triplette aktiv, bei Tête und Nur Teamname steht sie ausgegraut
auf „Keine“.

| Eintrag | Teambildung beim Übernehmen | Meldeliste-Formation |
|---|---|---|
| **Keine** (Standard) | – keine Mêlée-Anmeldung, die Meldeliste erwartet fest gemeldete Teams | beliebig |
| **Einfach** | Alle Teams haben die Größe der Formation (Doublette → 2er-Teams, Triplette → 3er-Teams). Überzählige Spieler bleiben offen, eine ungerade Teamzahl und damit ein Freilos ist möglich. | Doublette oder Triplette |
| **Doublette ohne Freilos** | Überwiegend Doubletten, ergänzt um so viele Triplettes, dass die Teamzahl **gerade** ist – wie die Doublette-Runden im [Supermêlée](Supermelee). | Triplette (wird automatisch gesetzt) |
| **Triplette ohne Freilos** | Überwiegend Triplettes, ergänzt um so viele Doubletten, dass die Teamzahl **gerade** ist – wie die Triplette-Runden im [Supermêlée](Supermelee). | Triplette (wird automatisch gesetzt) |

Die Auswahl im Dialog ist an die Formation gekoppelt:

- Wird ein Modus **„ohne Freilos“** gewählt, stellt der Dialog die Formation automatisch auf
  **Triplette** um.
- Wird die Formation danach wieder auf **Doublette** gestellt, fällt die Auswahl auf **Einfach**
  zurück; bei **Tête** oder **Nur Teamname** auf **Keine**.

Jede andere Auswahl als „Keine“ schaltet die beiden Mêlée-Menüpunkte frei und aktiviert die
kombinierte Anzeige in Check-in-Liste und Turnier-Startseite.

Der Modus lässt sich später im Turnier-Konfigurationsdialog über die Option
**Mêlée-Anmeldung Teams** ändern. Wird dort ein Modus „ohne Freilos“ gewählt, obwohl die
Meldeliste die Formation Doublette hat, bricht **Mêlée Anmeldungen übernehmen** mit einem Hinweis
ab, ohne etwas zu übernehmen – in diesem Fall den Modus wieder auf **Einfach** stellen.

## Menü-Workflow

Zwei neue Menüpunkte erscheinen im jeweiligen Turniersystem-Menü, direkt vor „Meldeliste
Aktualisieren":

| Menüpunkt | Beschreibung | Verfügbar wenn |
|---|---|---|
| Mêlée Anmeldung | Öffnet/erstellt das Mêlée-Anmeldung-Tabellenblatt | Mêlée Anmeldung aktiviert |
| Mêlée Anmeldungen übernehmen | Mischt alle offenen, eingecheckten Anmeldungen zu Teams und schreibt sie in die Meldeliste | Mêlée Anmeldung aktiviert **und** mindestens zwei offene, eingecheckte Anmeldungen vorhanden |

## Das Mêlée-Anmeldung-Tabellenblatt

Ein schlankes Tabellenblatt mit den Spalten:

| Nr | Vorname | Nachname | SP | Eingecheckt | Übernommen |
|---|---|---|---|---|---|

- **Nr** – wird automatisch fortlaufend vergeben, sobald das Blatt geöffnet oder „Übernehmen"
  ausgeführt wird. Nachträglich per Copy-Paste eingefügte Zeilen ohne Nummer werden dabei
  spätestens beim nächsten „Übernehmen" lückenlos durchnummeriert.
- **Vorname / Nachname** – wie in der Meldeliste, blockweise editierbar.
- **SP (Setzposition)** – optional. Spieler mit derselben, von 0 verschiedenen SP landen beim Mischen
  garantiert **nicht** im selben Team (typischer Einsatz: alle Spieler eines Vereins bekommen dieselbe
  SP, damit kein reines Vereinsteam entsteht). Ungültige Werte (Text, negative Zahlen) werden wie in
  der Meldeliste rot markiert.
- **Eingecheckt** – Markierung, sobald der Spieler vor Ort erschienen ist. Nur eingecheckte Spieler
  werden bei „Übernehmen" berücksichtigt.
- **Übernommen** – wird automatisch gesetzt, sobald eine Zeile in ein Team übernommen wurde. Die Zeile
  bleibt danach stehen (nichts wird gelöscht) und wird beim nächsten „Übernehmen" nicht noch einmal
  verarbeitet.

Im [Turnier-Modus](Turnieransicht) (Kiosk-Modus) sind – wie bei der Meldeliste – nur die vom Nutzer
zu befüllenden Spalten **Vorname, Nachname, SP und Eingecheckt** editierbar. **Nr** (wird beim Öffnen
des Sheets automatisch durchnummeriert) und **Übernommen** (wird vom „Übernehmen"-Kommando gesetzt)
bleiben gesperrt.

## Bedienung in der Praxis

1. Beim Anlegen des Turniers im **Turnier-Startdialog** bei **Mêlée-Anmeldung** einen Modus
   wählen (**Einfach**, **Doublette ohne Freilos** oder **Triplette ohne Freilos**). Für „Einfach“
   muss als Meldeliste-Formation **Doublette** oder **Triplette** gewählt sein; die Modi „ohne
   Freilos“ stellen die Formation selbst auf Triplette.
2. Menüpunkt **Mêlée Anmeldung** ausführen – legt das Tabellenblatt an (oder öffnet es, falls schon
   vorhanden).
3. Anmeldungen eintragen, sobald Spieler sich melden – auch schon vor dem Turniertag.
4. Am Turniertag: Spieler bei Ankunft in der Spalte **Eingecheckt** markieren.
5. Menüpunkt **Mêlée Anmeldungen übernehmen** ausführen, sobald genügend Spieler eingecheckt sind.
   PTM mischt alle offenen, eingecheckten Anmeldungen zu Teams (siehe unten) und schreibt sie als
   neuen Block ans Ende der Meldeliste – vorhandene Meldungen bleiben unangetastet.
6. Ab hier läuft das Turnier normal weiter: **Meldeliste Aktualisieren**, Spielrunden/Runden
   erzeugen usw., wie bei fest gemeldeten Teams.
7. Kommen später weitere Spieler dazu, einfach neue Zeilen im Mêlée-Anmeldung-Blatt ergänzen und
   **Übernehmen** erneut ausführen – bereits übernommene Zeilen werden dabei nicht noch einmal
   verarbeitet, offene werden zu weiteren Teams gemischt.

Die Übernahme ist **beliebig oft wiederholbar**, solange mindestens zwei neue offene, eingecheckte
Anmeldungen vorliegen – es entstehen dadurch keine doppelten Einträge in der Meldeliste.

> **Tipp für die Modi „ohne Freilos“:** Jede einzelne Übernahme erzeugt eine gerade Anzahl Teams.
> War die Meldeliste vorher leer oder gerade, bleibt sie es auch nach jeder weiteren Übernahme.
> Trotzdem lohnt es sich, erst zu übernehmen, wenn (fast) alle Spieler eingecheckt sind: Dann
> wird über das ganze Feld gemischt, und es bleiben am wenigsten Spieler offen. Nachzügler
> lassen sich später gesammelt in einer weiteren Übernahme verarbeiten – siehe
> [Beispiele](#beispiele-zur-übernahme).

## Durchgängiges Beispiel: Schweizer System mit Mêlée-Anmeldung

Dieses Beispiel beschreibt einen Turniertag mit **12 einzeln gemeldeten Spielern** und der
Formation **Doublette**. Nach der Mêlée-Übernahme enthält die Schweizer-Meldeliste sechs feste
Teams. Ab diesem Zeitpunkt ist es ein normales Schweizer Turnier: Die Teams bleiben zusammen;
sie werden **nicht** nach jeder Runde neu gemischt (das wäre [Supermêlée](Supermelee)).

### 1. Schweizer Turnier anlegen

1. Im Menü **Schweizer System → Start** ausführen.
2. Im daraufhin geöffneten **Turnier-Startdialog** bei **Meldeliste Formation** `Doublette`
   wählen.
3. Im selben Dialog bei **Mêlée-Anmeldung** den Eintrag **Einfach** wählen. Die Auswahl ist nur
   bei Doublette und Triplette aktiv.
4. Die übrigen Turnierparameter (zum Beispiel Ranglistenmodus und Anzahl der Bahnen) festlegen.
5. Den Dialog abschließen.

**Ergebnis:** Das Dokument ist ein Schweizer Turnier. Weil die Formation Doublette ist und die
Mêlée-Anmeldung eingeschaltet wurde, sind die Menüpunkte **Mêlée Anmeldung** und
**Mêlée Anmeldungen übernehmen** verfügbar. Die normale Meldeliste bleibt zunächst leer.

### 2. Einzelanmeldungen erfassen

1. **Schweizer System → Mêlée Anmeldung** ausführen.
2. Im Blatt *Mêlée Anmeldung* die zwölf Spieler zeilenweise in **Vorname** und **Nachname**
   eintragen.
3. Falls erwünscht, eine **SP** (Setzposition) eintragen. Gleiche SP-Werte größer als `0` sollen
   nicht zusammen in einem ausgelosten Team stehen; `0` bzw. leer bedeutet keine Setzposition.
4. Die Anmeldungen können schon vor dem Turniertag eingetragen werden. Ein erneutes Öffnen des
   Menüpunkts erhält die vorhandenen Daten.

**Ergebnis:** PTM vergibt die laufenden Nummern. Die zwölf Personen sind noch keine Teams und
stehen deshalb noch nicht in der Meldeliste.

### 3. Am Turniertag einchecken

1. Bei Ankunft jede anwesende Person in der Spalte **Eingecheckt** markieren.
2. Nicht erschienene oder noch nicht eingetroffene Personen unmarkiert lassen.
3. Vor dem Übernehmen kurz prüfen, ob Namen und Setzpositionen stimmen; die Spalte
   **Übernommen** bleibt leer und wird nicht manuell bearbeitet.

**Ergebnis:** Nur die eingecheckten und noch offenen Zeilen bilden den Los-Pool. In diesem
Beispiel sind alle zwölf Spieler eingecheckt.

### 4. Lose Einzelspieler in Doubletten übernehmen

1. **Schweizer System → Mêlée Anmeldungen übernehmen** ausführen.
2. PTM nummeriert bei Bedarf fehlende Zeilen nach und liest ausschließlich offene,
   eingecheckte Anmeldungen.
3. Die zwölf Spieler werden zufällig zu **sechs Doubletten** gemischt. Bei gültigen
   Setzpositionen versucht PTM, gleiche SP-Werte größer als `0` innerhalb eines Teams zu
   vermeiden.
4. PTM schreibt diese sechs Teams als neue aktive Zeilen ans Ende der Schweizer-Meldeliste.
   Ein eventuell aktivierter Teamname bleibt leer und kann bei Bedarf ergänzt werden.
5. PTM aktualisiert die Meldeliste und markiert genau die verwendeten zwölf Quellzeilen mit
   **Übernommen**.

**Ergebnis:** Die Mêlée-Anmeldung bleibt als nachvollziehbare Quelle erhalten; die sechs Teams
sind nun reguläre, aktive Schweizer-Teams. Ein erneutes Übernehmen verarbeitet diese zwölf
Personen nicht nochmals.

### 5. Sonderfall: noch kein vollständiges Team

Sind beispielsweise nur **11** Personen eingecheckt, entstehen bei Doublette fünf Teams aus den
ersten zehn offenen Zeilen. Die letzte offene Zeile bleibt im Mêlée-Anmeldungsblatt ohne
Übernommen-Markierung; PTM weist darauf hin. Sobald eine zwölfte Person eingecheckt ist, wird
**Mêlée Anmeldungen übernehmen** erneut ausgeführt und daraus entsteht die sechste Doublette.

Bei Triplette gilt derselbe Ablauf mit Dreier-Teams: 12 eingecheckte Personen ergeben vier
Tripletten. Im Modus **Einfach** bildet PTM bewusst keine unvollständigen oder gemischten
Teamgrößen. Wer stattdessen alle Spieler unterbringen und ein Freilos vermeiden möchte, wählt
einen Modus „ohne Freilos“ – mit 11 Spielern entstehen dann z. B. drei Triplettes und eine
Doublette (siehe unten).

### 6. Meldeliste vor der ersten Runde prüfen

1. Die Schweizer-Meldeliste öffnen und die sechs übernommenen Teams kontrollieren.
2. Falls weitere, bereits fest gemeldete Teams existieren, bleiben sie unverändert in der
   Meldeliste; die Mêlée-Teams wurden nur angehängt.
3. **Schweizer System → Meldeliste aktualisieren** ausführen, nachdem die Liste geprüft oder
   bearbeitet wurde.

**Ergebnis:** Die Meldeliste ist die verbindliche Grundlage für das Schweizer Turnier. Ab jetzt
arbeitet die Rundenlogik mit Teams, nicht mehr mit den losen Anmeldezeilen.

### 7. Schweizer Runden durchführen

1. **Schweizer System → Neue Spielrunde** ausführen. In Runde 1 werden die sechs Teams gelost;
   Setzpositionen aus der Meldeliste werden dabei berücksichtigt.
2. Die Ergebnisse der Runde in das erzeugte Spielrundenblatt eintragen.
3. **Schweizer System → Rangliste** ausführen. Sie ordnet die Teams nach dem gewählten
   Schweizer-Ranglistenmodus.
4. Für jede weitere Runde wieder **Neue Spielrunde**, Ergebnisse erfassen und **Rangliste**
   ausführen. Ab Runde 2 erzeugt PTM Paarungen aus dem aktuellen Ranglistenstand und vermeidet
   nach Möglichkeit Wiederholungspaarungen.
5. Nach der letzten Runde **Rangliste sortieren** ausführen, um die Abschlussrangliste zu
   erhalten.

**Ergebnis:** Die beim Mêlée einmal gebildeten Doubletten bleiben für alle Schweizer Runden
bestehen. Die Mêlée-Anmeldung war die Vorstufe zur Teamfindung; sie verändert weder die
Schweizer Paarungs- noch die Wertungsregeln.

## Die Teambildung im Detail

### Modus „Einfach“

Alle gebildeten Teams haben exakt dieselbe Größe – die der eingestellten Meldeliste-Formation
(Doublette = 2, Triplette = 3). PTM verteilt die offenen, eingecheckten Anmeldungen zufällig auf die
Teams (Team-**Zusammensetzung** ist gemischt) und bildet daraus so viele **volle** Teams dieser
Größe wie möglich.

**Reicht die Spielerzahl nicht für eine ganze Anzahl Teams**, bleiben die überzähligen Spieler
einfach offen stehen, statt ein zu großes oder zu kleines Team zu erzwingen. Welche Spieler das
sind, ist dabei **nicht zufällig**: PTM verarbeitet die Anmeldungen in ihrer Zeilenreihenfolge und
lässt bei einem Rest immer die **zuletzt** eingecheckten Anmeldungen offen. Beispiel: 7 eingecheckte
Anmeldungen (Nr. 1–7) bei Formation Doublette ergeben 3 volle Doubletten aus Nr. 1–6; Nr. 7 (die
zuletzt eingecheckte) bleibt offen, bis ein weiterer Spieler eingecheckt wird und „Übernehmen"
erneut ausgeführt wird. PTM zeigt in diesem Fall nach der Übernahme einen Hinweis mit
der genauen Anzahl der offen gebliebenen Spieler, damit das nicht unbemerkt bleibt.

### Modi „ohne Freilos“: gemischte Teams mit gerader Teamzahl

Mit **Doublette ohne Freilos** und **Triplette ohne Freilos** verteilt PTM die Spieler auf
Doubletten **und** Triplettes, sodass immer eine **gerade** Anzahl Teams entsteht und in Runde 1
niemand ein Freilos bekommt. Die Aufteilung wird mit derselben Rechenregel wie bei der
Teamauslosung im [Supermêlée](Supermelee) bestimmt:

- **Doublette ohne Freilos:** So viele Doubletten wie möglich. Bleibt bei der Division der
  Spielerzahl durch 4 ein Rest, wird diese Anzahl Teams zu Triplettes.
- **Triplette ohne Freilos:** So viele Triplettes wie möglich. Fehlen Spieler bis zum nächsten
  Vielfachen von 6, werden entsprechend viele Teams zu Doubletten.

| Eingecheckt | Doublette ohne Freilos | Triplette ohne Freilos |
|---|---|---|
| 4 | 2 Doubletten | 2 Doubletten |
| 5 | 1 Triplette + 1 Doublette | 1 Triplette + 1 Doublette |
| 6 | 2 Triplettes | 2 Triplettes |
| 7 | wie 6 – 1 Spieler bleibt offen | wie 6 – 1 Spieler bleibt offen |
| 8 | 4 Doubletten | 4 Doubletten |
| 9 | 1 Triplette + 3 Doubletten | 1 Triplette + 3 Doubletten |
| 10 | 2 Triplettes + 2 Doubletten | 2 Triplettes + 2 Doubletten |
| 11 | 3 Triplettes + 1 Doublette | 3 Triplettes + 1 Doublette |
| 12 | 6 Doubletten | 4 Triplettes |
| 13 | 1 Triplette + 5 Doubletten | 1 Triplette + 5 Doubletten |
| 14 | 2 Triplettes + 4 Doubletten | 2 Triplettes + 4 Doubletten |
| 18 | 2 Triplettes + 6 Doubletten | 6 Triplettes |
| 20 | 10 Doubletten | 4 Triplettes + 4 Doubletten |

**Nicht aufteilbare Spielerzahlen:** Mit **7** Spielern lässt sich keine gerade Teamzahl aus
Doubletten und Triplettes bilden. PTM übernimmt dann die ersten 6 und lässt den zuletzt
eingecheckten Spieler offen. Bei **weniger als 4** eingecheckten Spielern wird nichts übernommen;
PTM zeigt nur einen Hinweis. In beiden Fällen bleiben die offenen Zeilen für die nächste
Übernahme stehen.

**Darstellung in der Meldeliste:** Weil gemischte Teams bis zu drei Spieler haben, ist die
Meldeliste in diesen Modi immer eine **Triplette-Meldeliste**. Bei Doubletten bleibt die Spalte
für Spieler 3 einfach leer. Das ist gewollt: Meldeliste, Spielrunden, Ranglisten, Check-in-Liste
und Webserver zeigen das Team dann mit zwei Namen an, ohne zusätzliche Trennzeichen. Die Teams
selbst werden wie im Modus „Einfach“ zufällig zusammengesetzt; die Triplettes stehen in der
Meldeliste vor den Doubletten.

### Setzpositionen

Enthält die zu mischende Gruppe Spieler mit identischer SP > 0, mischt PTM bis zu
200 Mal neu, um eine Verteilung ohne SP-Konflikt im selben Team zu finden. Das gebildete Team erhält
als eigene Setzposition die niedrigste SP > 0 seiner Mitglieder, sodass die SP-Logik der Meldeliste
(z. B. bei der Auslosung von Runde 1) unverändert weiterwirkt. Ist die SP-Bedingung fachlich gar nicht
erfüllbar (z. B. alle Spieler mit derselben SP), gibt PTM nach 200 Versuchen auf und verwendet die
letzte Verteilung – die Übernahme schlägt bewusst nie hart fehl.

## Was beim Übernehmen genau passiert

Das Kommando **Mêlée Anmeldungen übernehmen** arbeitet immer in derselben Reihenfolge:

1. **Prüfen, ob die Mêlée-Anmeldung eingeschaltet ist.** Wenn nicht, erscheint der Hinweis
   *„Die Mêlée-Anmeldung ist für dieses Turnier nicht eingeschaltet oder mit der gewählten
   Formation nicht möglich.“* und es passiert nichts.
2. **Nummerieren.** Zeilen ohne Nr (z. B. per Copy-Paste eingefügt) erhalten eine fortlaufende
   Nummer.
3. **Los-Pool bilden.** Berücksichtigt werden nur Zeilen, die in **Eingecheckt** ein `X` haben
   **und** in **Übernommen** noch leer sind. Sind das weniger als zwei, erscheint *„Es sind keine
   offenen, eingecheckten Mêlée-Anmeldungen vorhanden.“*
4. **Modus und Formation abgleichen.** Ist ein Modus „ohne Freilos“ eingestellt, die Meldeliste
   aber keine Triplette-Meldeliste, erscheint *„Der Modus … benötigt eine Meldeliste mit der
   Formation Triplette …“* und es wird nichts übernommen.
5. **Teams bilden.** Je nach Modus mit fester Teamgröße (Einfach) oder gemischt (ohne Freilos),
   jeweils zufällig und unter Beachtung der Setzpositionen. Passen nicht alle Spieler in volle
   Teams, bleiben die Zeilen, die im Blatt **weiter unten** stehen, offen. Lässt sich aus dem Pool
   gar kein Team bilden (Modus „ohne Freilos“ mit 2 oder 3 Spielern), erscheint ebenfalls der
   Hinweis aus Schritt 3.
6. **In die Meldeliste schreiben.** Die Teams werden als Block an die erste freie Zeile **unter**
   den vorhandenen Meldungen angehängt: Spielernamen, Setzposition des Teams (niedrigste SP > 0 der
   Mitglieder), Aktiv = `1`. Teamname und Verein bleiben leer. Bei gemischten Teams stehen die
   Triplettes vor den Doubletten; bei Doubletten bleibt Spieler 3 leer. Anschließend wird die
   Meldeliste aktualisiert, dabei erhalten die neuen Teams ihre Teamnummern.
7. **Markieren.** Im Mêlée-Anmeldung-Blatt bekommen genau die übernommenen Zeilen in
   **Übernommen** ein `X`.
8. **Rest melden.** Sind Spieler offen geblieben, erscheint *„n Spieler konnten zu keinem vollen
   Team ergänzt werden und bleiben offen. …“*

Vorhandene Meldungen in der Meldeliste werden dabei nie verändert, gelöscht oder umsortiert.

## Beispiele zur Übernahme

Die folgenden Beispiele gelten für alle sieben Turniersysteme gleich. Die konkreten
Teamzusammensetzungen sind ausgelost und daher nur beispielhaft; die **Anzahl** und **Größe** der
Teams ist dagegen fest vorgegeben.

In den Tabellen steht `X` für eine markierte Zelle, „–“ für eine leere.

### Beispiel 1: Einfach / Doublette mit einem Nachzügler

**Einstellung:** Formation Doublette, Mêlée-Anmeldung **Einfach**. Neun Spieler sind gemeldet und
eingecheckt.

| Nr | Vorname | Nachname | SP | Eingecheckt | Übernommen |
|---|---|---|---|---|---|
| 1 | Anna | Albers | – | X | – |
| 2 | Bernd | Bauer | – | X | – |
| 3 | Claudia | Christ | – | X | – |
| 4 | Dieter | Dahl | – | X | – |
| 5 | Eva | Ernst | – | X | – |
| 6 | Frank | Fuchs | – | X | – |
| 7 | Gabi | Graf | – | X | – |
| 8 | Hans | Haas | – | X | – |
| 9 | Ines | Igel | – | X | – |

**1. Übernahme:** Neun Spieler ergeben vier volle Doubletten. Nr. 1–8 werden ausgelost, Nr. 9
steht am weitesten unten und bleibt offen. PTM meldet *„1 Spieler konnten zu keinem vollen Team
ergänzt werden …“*.

Meldeliste danach (z. B., Vor- und Nachname hier zusammengefasst):

| Nr | Spieler 1 | Spieler 2 | SP | Aktiv |
|---|---|---|---|---|
| 1 | Claudia Christ | Hans Haas | – | 1 |
| 2 | Anna Albers | Frank Fuchs | – | 1 |
| 3 | Gabi Graf | Bernd Bauer | – | 1 |
| 4 | Eva Ernst | Dieter Dahl | – | 1 |

Im Mêlée-Blatt haben Nr. 1–8 jetzt ein `X` in **Übernommen**, Nr. 9 nicht.

**Nachzügler:** Jan Jung kommt dazu. Er wird als Nr. 10 eingetragen und eingecheckt.

**2. Übernahme:** Der Los-Pool besteht jetzt nur aus Nr. 9 und Nr. 10 – die bereits übernommenen
Zeilen zählen nicht mehr mit. Es entsteht die Doublette *Ines Igel / Jan Jung* als Team 5. Kein
Spieler bleibt offen.

**Ergebnis:** 5 Teams – im Schweizer System bekommt also in jeder Runde ein Team ein Freilos. Wer
das vermeiden möchte, nutzt einen Modus „ohne Freilos“ (Beispiel 3).

### Beispiel 2: Einfach / Triplette mit Rest

**Einstellung:** Formation Triplette, Mêlée-Anmeldung **Einfach**. 14 Spieler sind eingecheckt.

| Übernahme | Los-Pool | Gebildete Teams | Offen geblieben |
|---|---|---|---|
| 1. | Nr. 1–14 | 4 Triplettes aus Nr. 1–12 | Nr. 13, 14 (Hinweis „2 Spieler …“) |
| Nr. 15 checkt ein | | | |
| 2. | Nr. 13, 14, 15 | 1 Triplette | – |

**Ergebnis:** 5 Triplettes mit allen 15 Spielern.

Wären nur Nr. 13 und 14 offen und niemand käme mehr dazu, könnten die beiden manuell in der
Meldeliste zu einem Team zusammengefasst oder auf vorhandene Teams verteilt werden – PTM erzwingt
im Modus Einfach keine unvollständigen Teams.

### Beispiel 3: Doublette ohne Freilos mit 10 Spielern

**Einstellung:** Im Startdialog **Doublette ohne Freilos** gewählt – die Formation wurde dadurch
automatisch auf **Triplette** gestellt. Zehn Spieler sind eingecheckt.

Zum Vergleich: Im Modus Einfach mit Doubletten gäbe es 5 Teams und damit ein Freilos.

**Übernahme:** 10 geteilt durch 4 ergibt den Rest 2, also werden 2 Teams zu Triplettes. Es
entstehen **2 Triplettes + 2 Doubletten = 4 Teams**. Alle zehn Spieler sind untergebracht, kein
Freilos.

Meldeliste danach (z. B.):

| Nr | Spieler 1 | Spieler 2 | Spieler 3 | SP | Aktiv |
|---|---|---|---|---|---|
| 1 | Bernd Bauer | Ines Igel | Eva Ernst | – | 1 |
| 2 | Hans Haas | Anna Albers | Jan Jung | – | 1 |
| 3 | Dieter Dahl | Gabi Graf | – | – | 1 |
| 4 | Frank Fuchs | Claudia Christ | – | – | 1 |

Die Triplettes stehen oben, die Doubletten darunter; bei den Doubletten bleibt Spieler 3 leer.
In Spielrunden und Ranglisten erscheinen die Doubletten mit zwei Namen.

### Beispiel 4: Doublette oder Triplette ohne Freilos – derselbe Pool, unterschiedliche Teams

Bei vielen Spielerzahlen liefern beide Modi dasselbe Ergebnis (siehe Tabelle oben). Unterschiede
gibt es vor allem, wenn sich die Spielerzahl glatt durch 4 oder durch 6 teilen lässt:

| Eingecheckt | Doublette ohne Freilos | Triplette ohne Freilos |
|---|---|---|
| 12 | 6 Doubletten (6 Teams) | 4 Triplettes (4 Teams) |
| 16 | 8 Doubletten (8 Teams) | 4 Triplettes + 2 Doubletten (6 Teams) |
| 24 | 12 Doubletten (12 Teams) | 8 Triplettes (8 Teams) |

**Faustregel:** *Doublette ohne Freilos* ergibt mehr, kleinere Teams (mehr Spiele, mehr Bahnen
nötig); *Triplette ohne Freilos* ergibt weniger, größere Teams (weniger Bahnen nötig).

### Beispiel 5: Ohne Freilos mit 7 Spielern und Nachzüglern

**Einstellung:** Triplette ohne Freilos. Zunächst sind sieben Spieler eingecheckt.

| Schritt | Offen + eingecheckt | Ergebnis |
|---|---|---|
| 1. Übernahme | Nr. 1–7 (7 Spieler) | 7 lässt sich nicht gerade aufteilen → Nr. 1–6 werden zu **2 Triplettes**; Nr. 7 bleibt offen (Hinweis „1 Spieler …“). |
| Nr. 8 und 9 checken ein | Nr. 7, 8, 9 (3 Spieler) | – |
| 2. Übernahme | 3 Spieler | Unter 4 Spielern lässt sich kein gerades Teampaar bilden → nichts wird übernommen, Hinweis *„Es sind keine offenen, eingecheckten Mêlée-Anmeldungen vorhanden.“* Die drei Zeilen bleiben offen. |
| Nr. 10 checkt ein | Nr. 7–10 (4 Spieler) | – |
| 3. Übernahme | 4 Spieler | **2 Doubletten** werden angehängt. |

**Ergebnis:** 2 Triplettes + 2 Doubletten = 4 Teams – die Teamzahl ist nach jeder erfolgreichen
Übernahme gerade geblieben.

Hätte man mit der Übernahme gewartet, bis alle zehn Spieler da sind, hätte PTM dieselbe Aufteilung
(2 Triplettes + 2 Doubletten) in einem Schritt gebildet, dabei aber alle zehn Spieler gemeinsam
gemischt.

### Beispiel 6: Setzpositionen gegen Vereinsteams

**Einstellung:** Doublette, Einfach. Acht Spieler, davon zwei vom BC Nord und zwei vom
SV Süd. Damit sie nicht zusammen spielen, bekommen die Nord-Spieler SP `1`, die Süd-Spieler SP `2`.

| Nr | Vorname | Nachname | SP | Eingecheckt |
|---|---|---|---|---|
| 1 | Anna | Albers | 1 | X |
| 2 | Bernd | Bauer | 1 | X |
| 3 | Claudia | Christ | 2 | X |
| 4 | Dieter | Dahl | 2 | X |
| 5 | Eva | Ernst | – | X |
| 6 | Frank | Fuchs | – | X |
| 7 | Gabi | Graf | – | X |
| 8 | Hans | Haas | – | X |

**Übernahme:** PTM mischt so lange neu (höchstens 200 Mal), bis weder Anna und Bernd noch Claudia
und Dieter im selben Team stehen. Ein mögliches Ergebnis:

| Team | Spieler | SP des Teams |
|---|---|---|
| 1 | Anna Albers / Claudia Christ | 1 (niedrigste SP > 0) |
| 2 | Bernd Bauer / Gabi Graf | 1 |
| 3 | Dieter Dahl / Eva Ernst | 2 |
| 4 | Frank Fuchs / Hans Haas | – |

Die Team-SP steht anschließend in der SP-Spalte der Meldeliste und wird dort wie jede andere
Setzposition behandelt, z. B. bei der Auslosung der ersten Spielrunde.

### Beispiel 7: Fest gemeldete Teams und Mêlée gemischt

**Einstellung:** Schweizer System, Triplette, Doublette ohne Freilos. In der Meldeliste stehen
bereits **6 fest gemeldete Triplettes** (Nr. 1–6) mit Teamnamen. Zusätzlich haben sich 11
Einzelspieler über die Mêlée-Anmeldung gemeldet.

**Übernahme:** 11 geteilt durch 4 ergibt den Rest 3 → **3 Triplettes + 1 Doublette**. Die vier Teams
werden **unter** den vorhandenen sechs Teams angehängt und erhalten die Nummern 7–10. Ihre
Teamnamen-Zelle bleibt leer und kann nachgetragen werden (z. B. „Mêlée 1“).

**Ergebnis:** 10 Teams, gerade Anzahl, kein Freilos. Die fest gemeldeten Teams bleiben unverändert.

Hinweis: Die gerade Teamzahl bezieht sich nur auf die Teams **einer** Übernahme. Wären vorher
5 fest gemeldete Teams vorhanden gewesen, ergäbe sich insgesamt 9 Teams – in diesem Fall also mit
einem Freilos rechnen oder ein fest gemeldetes Team hinzunehmen.

### Beispiel 8: Modus nachträglich umgestellt

**Ausgangslage:** Das Turnier wurde mit Formation Doublette und **Einfach** angelegt. Später wird
im Turnier-Konfigurationsdialog **Mêlée-Anmeldung Teams** auf **Doublette ohne Freilos** gestellt.

**Übernahme:** PTM bricht ab mit *„Der Modus „Doublette ohne Freilos“ bildet gemischte Doubletten
und Triplettes und benötigt eine Meldeliste mit der Formation Triplette. Bitte in der Konfiguration
den Modus „Einfach“ wählen.“* Weder Meldeliste noch Mêlée-Blatt werden verändert.

**Lösung:** Entweder den Modus wieder auf **Einfach** stellen, oder – solange noch keine Spielrunde
existiert – das Turnier neu mit **Doublette ohne Freilos** anlegen; der Startdialog stellt die
Formation dann automatisch auf Triplette.

### Beispiel 9: Niemand oder nur eine Person eingecheckt

Sind alle Zeilen ohne `X` in **Eingecheckt**, oder ist nur eine einzige offene Zeile eingecheckt,
erscheint *„Es sind keine offenen, eingecheckten Mêlée-Anmeldungen vorhanden.“* Das passiert auch,
wenn alle eingecheckten Spieler schon übernommen wurden – ein versehentlich doppelter Aufruf des
Kommandos ist daher harmlos.

## Zusammenspiel mit Check-in-Liste und Turnier-Startseite

Ist die Mêlée-Anmeldung aktiv, zeigen sowohl die gedruckte **Check-in-Liste** als auch die
[Turnier-Startseite](Turnier-Startseite) dieselbe kombinierte Sicht:

- die noch **offenen** Mêlée-Einzelspieler (links: noch nicht eingecheckt, rechts: eingecheckt, aber
  noch nicht übernommen),
- **plus** die bereits per Übernahme gebildeten Teams, die als reguläre (aktive) Meldungen in der
  Meldeliste stehen.

Nach einer Übernahme entsteht dadurch **keine Lücke** in der Anzeige: Ein Spieler verschwindet nicht
einfach, sondern taucht ab dem Zeitpunkt der Übernahme als Teil seines neuen Teams auf.

In der [Sidebar](Sidebar) (Panel „Blätter") erscheint das Mêlée-Anmeldung-Sheet – als fachliche
Vorstufe – direkt **vor** der Meldeliste des jeweiligen Turniersystems.

## Warum nicht für alle Systeme?

Liga, Supermêlée und Trip-Tête sind bewusst ausgenommen:

- **Supermêlée** ist bereits von Grund auf ein Einzelspieler-System – die Mêlée-Anmeldung würde hier
  eine bereits vorhandene Funktion duplizieren.
- **Liga** und **Trip-Tête** kennen keine über den Konfigurationsdialog wählbare Meldeliste-Formation
  (Doublette/Triplette/Tête) – die fachliche Grundvoraussetzung fehlt.
