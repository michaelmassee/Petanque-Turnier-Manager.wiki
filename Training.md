# Training

**Verfügbar ab Version 5.50.00.** Diese Anleitung beschreibt den Trainingsbetrieb mit dem
Pétanque-Turnier-Manager (PTM) in LibreOffice Calc.

## Was ist Training?

**Training** stellt für den Trainingsabend im Verein Spiele zusammen. Es ist ausdrücklich **kein
Turnier**: Es gibt keine Ergebnisse, keine Tabelle und keine Rangliste. Ziel ist, dass alle Anwesenden
mitspielen und die Spielführer ausprobieren können, wer mit wem gut harmoniert.

Gedacht ist es für Vereine mit mehreren Mannschaften im Ligabetrieb, zu deren Training auch Gastbouler
kommen. Die Idee stammt aus [Issue #47](https://github.com/michaelmassee/Petanque-Turnier-Manager/issues/47).

Mit **Vereinsmannschaft** ist hier zum Beispiel „1. Mannschaft“ oder „Bezirksliga“ gemeint.
Eine **Formation** ist die Doublette oder Triplette, die gemeinsam auf der Bahn spielt.
Eine Vereinsmannschaft kann mehrere Formationen stellen. Wer keiner Mannschaft des Trainingstags zugeordnet
ist, wird als **Gast** geführt und kann ebenfalls mitspielen.

Die Trainingsleitung sammelt die Anwesenheit, übernimmt die Wünsche der Spielführer und erstellt einen
gemeinsamen Spielplan. Die Spielführer können ihre Angaben entweder an die Trainingsleitung weitergeben oder
in einer eigenen Tabellendatei ausfüllen. Gespielt wird in **Runden**, so viele, wie der Abend hergibt; jede
Runde steht auf einem eigenen Blatt. Feste Formationen bleiben zusammen, alle anderen Spieler werden in jeder
Runde neu gemischt, und die Gegner wechseln nach Möglichkeit.

Alle Befehle stehen im Menü **PétTurnMngr → Training**, unter den Turniersystemen: **Start (neuer
Trainingstag)**, **Spielführer-Dateien erstellen**, **Spielführer-Dateien einlesen**, **Nächste Runde auslosen**,
**Aktuelle Runde neu auslosen** und die **Spielsystem-Beschreibung**. Ein zusätzliches Plugin ist nicht nötig. Über den Start-Button in einem leeren
Dokument lässt sich Training wie ein Turnier auswählen.

### Vorteile für euren Trainingsabend

**Weniger Organisation am Platz und mehr Zeit zum Spielen:** Training verbindet die gemeinsame Planung
des Vereinsabends mit der Möglichkeit, Mannschaftsaufstellungen gezielt auszuprobieren.

- **Weniger Vorbereitung:** Mannschaften und Spieler werden aus der Spieler-Datenbank übernommen.
  Einmal gepflegte Namen und Zuordnungen stehen für den nächsten Trainingstag wieder bereit; die
  Trainingsleitung muss keine neue Teilnehmerliste von Hand schreiben.
- **Formationen gezielt testen:** Spielführer können gewünschte Doubletten und Tripletten vorgeben und
  ihr Zusammenspiel gegen wechselnde Gegner beobachten. Diese festen Formationen bleiben im normalen
  Ablauf zusammen. So lassen sich mögliche Aufstellungen für den Ligabetrieb praktisch erproben.
- **Mehr Abwechslung:** Ohne feste Vorgabe werden die Partner in jeder Runde möglichst neu zusammengestellt.
  Der PTM berücksichtigt die bisherigen Runden des Tages und versucht, Wiederholungen bei Mitspielern und
  Gegnern zu vermeiden. Dadurch treffen die Spieler auf unterschiedliche Spielweisen.
- **Mehrere Vereinsmannschaften gemeinsam organisieren:** Ein Spielplan umfasst alle ausgewählten
  Mannschaften. Die automatischen Formationen entstehen möglichst innerhalb der jeweiligen Mannschaft;
  als Gegner werden möglichst andere Vereinsmannschaften berücksichtigt. Ab der zweiten Runde haben
  wechselnde Partner und Gegner Vorrang vor Begegnungen zwischen verschiedenen Mannschaften.
- **Gäste und Nachzügler leichter einbinden:** Gäste helfen beim Auffüllen der Formationen. Wer später
  dazukommt, kann ab der nächsten Runde mitspielen. Alle Teilnehmer müssen zuvor in der Spieler-Datenbank
  erfasst sein; Anwesenheitsänderungen werden für jede neue Auslosung berücksichtigt.
- **Aufgaben auf mehrere Schultern verteilen:** Jeder Spielführer kann Anwesenheit und Formationswünsche
  in einer eigenen Tabellendatei vorbereiten. Dafür braucht er keine PTM-Installation; ein Tabellenprogramm
  genügt. Die Trainingsleitung liest die zurückgegebenen Dateien in den gemeinsamen Tagesstand ein.
- **Flexibel auf den Abend reagieren:** Spieler können für einen Trainingstag einer anderen Mannschaft
  zugeordnet werden, etwa um eine Aufstellung auszuprobieren oder eine Lücke zu füllen. Ihre dauerhafte
  Mannschaftszuordnung in der Spieler-Datenbank bleibt dabei erhalten.
- **Spielpläne schnell bereitstellen:** Jede Runde steht auf einem eigenen Blatt zum Drucken oder zur
  Anzeige auf dem Vereinsmonitor. Automatische Bahnvergabe und hinterlegte Lieblingsbahnen unterstützen
  die Platzorganisation; Bahnwünsche werden nach Möglichkeit berücksichtigt.

**Beispiel aus dem Vereinsalltag:** Drei Ligamannschaften trainieren gemeinsam, dazu kommen einige Gäste.
Die Spielführer geben die Formationen vor, die sie für den nächsten Spieltag testen möchten. Der PTM teilt
die übrigen Anwesenden ein, berücksichtigt Gäste und erstellt die Begegnungen. In der nächsten Runde
bleiben die vorgegebenen Partner möglichst zusammen, während die Gegner wechseln. Frei eingeteilte
Spieler erhalten nach Möglichkeit neue Partner. Die Trainingsleitung kann so den Abend organisieren,
während sich die Spielführer auf die Beobachtung ihrer Aufstellungen konzentrieren.

Bei ungünstigen Teilnehmerzahlen können Pausen nötig sein; in Sonderfällen werden auch feste Formationen
ergänzt oder aufgeteilt. Die Kurzbilanz der Runde nennt solche Abweichungen. Die genauen Regeln stehen unter
[Auslosung](#nach-welchen-regeln-wird-ausgelost) und [Sonderfälle](#sonderfälle).

### Inhalt dieser Anleitung

- [Vorteile für euren Trainingsabend](#vorteile-für-euren-trainingsabend)
- [Ablauf eines Trainingsabends](#ablauf)
- [Verein, Mannschaften und Spieler vorbereiten](#vereinsmannschaften-in-der-spieler-datenbank)
- [Neuen Trainingstag starten](#start-neuer-trainingstag)
- [Anwesenheit und Formationen eintragen](#anwesenheit-eintragen)
- [Wunschgegner](#wunschgegner)
- [Spieler für einen Tag umsetzen](#spieler-umsetzen)
- [Mit Spielführer-Dateien arbeiten](#spielführer-dateien)
- [Gäste und Nachzügler übernehmen](#gäste)
- [Runden auslosen und den Spielplan anpassen](#runden-auslosen)
- [Häufige Fragen und Probleme](#häufige-fragen-und-probleme)

### Toolbar und Turniermodus

Die Toolbar-Buttons bedeuten im Training dasselbe wie bei den Turnieren:

| Button | Im Training |
|---|---|
| **Weiter** | Nächste Runde auslosen |
| **Neu auslosen** | Aktuelle Runde neu auslosen |
| **Checkin** | Blatt „Teilnehmer“ (die Anwesenheitsliste) neu aufbauen und anzeigen |
| **Spieler-DB: Meldungen übernehmen** | Gäste und Nachzügler eintragen |
| **Nächster Spieltag** (Spieltag-Leiste) | Start (neuer Trainingstag) |
| Konfiguration, Bahnen, Drucken, Webserver | wie bei den Turnieren |

Meldeliste aktualisieren, Teilnehmer, Abschluss, Vorrunden-Rangliste und Gesamtrangliste gibt es im Training nicht.
Spielführer-Dateien erstellen und einlesen, die Spieler-Datenbank und „Mein Verein“ erreichst du über das Menü.

Der **Turniermodus** funktioniert wie bei den Turnieren: Er blendet Menü und Leisten aus und schützt die Blätter
„Teilnehmer“ und alle Runden gegen versehentliches Überschreiben. Ausfüllen lassen sich dann nur die farbig
hinterlegten Zellen im Blatt „Teilnehmer“. Für Menübefehle schaltest du ihn kurz über den Toolbar-Button aus. Ohne Turniermodus sind die
Blätter nicht geschützt. Ist die Option **„Turniermodus nach jeder Aktion automatisch aktivieren“** eingeschaltet,
schaltet er sich auch im Training nach einer Aktion wie dem Auslosen von selbst ein.

**Checkin** zeigt die Anwesenheitsliste an. Der Button hakt die Spieler nicht automatisch ab.
Die freigegebenen Eingaben im Blatt „Teilnehmer“ sind Mannschaft, Anwesenheit, Formation und Wunschgegner. Die Blätter der
Runden sind nicht zum Bearbeiten gedacht und im Turniermodus vollständig geschützt.

## Ablauf

Alle Stammdaten stehen in der **Spieler-Datenbank** des PTM. Das Trainingsdokument enthält nur den
Trainingstag.

1. Einmalig in der Spieler-Datenbank: Vereinsmannschaften anlegen, die Spieler zuordnen und bei Bedarf
   Lieblingsbahnen eintragen (siehe [unten](#vereinsmannschaften-in-der-spieler-datenbank)). Empfehlenswert: unter
   **Extras → Optionen → PétTurnMngr → Mein Verein** den eigenen Verein und die Bahnen des Platzes eintragen
   (siehe [Konfiguration](Konfiguration#mein-verein)).
2. **Start (neuer Trainingstag)**: Der PTM holt die Mannschaften mit ihren Spielern ins Blatt „Teilnehmer“.
   Bei Bedarf Spieler für diesen Tag in eine andere Mannschaft [umsetzen](#spieler-umsetzen).
3. **Spielführer-Dateien erstellen**, zum Beispiel auf einen USB-Stick.
4. Jeder Spielführer trägt in seiner Datei ein, wer da ist und wer zusammen spielen soll, und gibt sie zurück.
5. **Spielführer-Dateien einlesen**.
6. Gäste und Nachzügler über den Toolbar-Button **Spieler-DB: Meldungen übernehmen** dazunehmen
   (siehe [Gäste](#gäste)).
7. **Nächste Runde auslosen** und das Blatt der Runde drucken oder über den [Webserver](#runde-auf-dem-monitor)
   auf einem Monitor zeigen. Für jede weitere Runde wieder **Nächste Runde auslosen**.

Schritt 3 bis 5 sind freiwillig: Der Admin kann die Anwesenden auch direkt im Blatt „Teilnehmer“ abhaken.

Wer mitspielen soll, muss in der Spieler-Datenbank stehen. Fehlt jemand, wird er zuerst dort erfasst
(bei Vereinsspielern mit Mannschaft) und dann über **Spieler-DB: Meldungen übernehmen** dazugenommen.

### Beispiel für einen Trainingsabend

Die 1. und 2. Mannschaft haben jeweils vier Anwesende. In jeder Mannschaft sollen zwei feste Doubletten
getestet werden. Die Spielführer geben den ersten beiden Spielern die Formation `1`, den beiden anderen
die Formation `2`. Nach dem Einlesen gibt es vier Formationen.

Ein möglicher Plan für zwei Runden sieht so aus:

| Runde | Begegnung 1 | Begegnung 2 |
|---|---|---|
| 1 | 1. Mannschaft / Formation 1 gegen 2. Mannschaft / Formation 1 | 1. Mannschaft / Formation 2 gegen 2. Mannschaft / Formation 2 |
| 2 | 1. Mannschaft / Formation 1 gegen 2. Mannschaft / Formation 2 | 1. Mannschaft / Formation 2 gegen 2. Mannschaft / Formation 1 |

Die festen Partner bleiben zusammen und lernen zwei verschiedene Gegner kennen. Die konkrete Reihenfolge und
Bahnvergabe können anders ausfallen. Ohne feste Formationsnummern stellt der PTM die Doubletten in jeder Runde
neu zusammen, möglichst mit Partnern, mit denen man an diesem Abend noch nicht gespielt hat.

### Wer macht was?

| Aufgabe | Trainingsleitung | Spielführer |
|---|---|---|
| Spieler und Mannschaften in der Spieler-Datenbank pflegen | Vor dem Training prüfen und ergänzen | Änderungen melden |
| Trainingstag und Teilnehmerliste vorbereiten | Verein und Mannschaften wählen | Mannschaftsaufstellung prüfen |
| Anwesenheit und gewünschte Formationen erfassen | Direkt eintragen oder Dateien einlesen | Eigene Datei ausfüllen und speichern |
| Gäste und Nachzügler aufnehmen | Aus der Spieler-Datenbank übernehmen | Trainingsleitung informieren |
| Runden auslosen und aushängen | Bilanz kontrollieren, drucken oder Monitor einschalten | Aufstellung mit den Spielern prüfen |

## Vereinsmannschaften in der Spieler-Datenbank

**PétTurnMngr → Spieler-DB → Vereinsmannschaften** verwaltet die Mannschaften eines Vereins: oben den Verein
wählen, dann Mannschaften anlegen, umbenennen oder löschen. Derselbe Dialog öffnet sich auch über den Knopf
**Vereinsmannschaften verwalten** auf der Seite [Mein Verein](Konfiguration#mein-verein).

- Jede Mannschaft gehört zu genau einem Verein. Der Name darf in einem Verein nur einmal vorkommen; zwei
  Vereine dürfen gleich benannte Mannschaften haben.
- Ein Spieler gehört zu **höchstens einer** Mannschaft, und zwar nur zu einer seines eigenen Vereins. Die
  Mannschaft wählt man beim Erfassen oder Bearbeiten eines Spielers aus; die Auswahl zeigt nur die
  Mannschaften des eingetragenen Vereins.
- Wechselt ein Spieler den Verein, verliert er seine Mannschaft. Der Dialog weist darauf hin.
- Wird eine Mannschaft gelöscht, bleiben ihre Spieler erhalten, nur ohne Mannschaft. Vorher kommt eine
  Rückfrage. Ein Verein mit Mannschaften lässt sich erst löschen, wenn seine Mannschaften gelöscht sind.
- Ist ein **Mein Verein** eingetragen (siehe [Konfiguration](Konfiguration#mein-verein)), ist er
  hier und beim Erfassen eines neuen Spielers vorausgewählt. Fehlt er in der Datenbank (etwa nach dem Austausch
  der Datenbank), legt der PTM ihn dabei wieder an.
- Neue und umbenannte Vereinsnamen werden bereinigt: überzählige Leerzeichen und Sonderzeichen fallen weg,
  erlaubt sind Buchstaben, Ziffern und `. - & ' / ( ) ,`.
- Die Spielersuche hat einen Filter **Mannschaft**; ist eine Mannschaft gewählt und das Suchfeld leer, zeigt
  die Liste alle ihre Spieler.
- **Lieblingsbahnen**: Mannschaft wählen und auf **Lieblingsbahnen** klicken, z. B. `1-3` oder `4, 5, 6` (wie
  die gesperrten Bahnen). Ein leeres Feld löscht sie. Die Liste zeigt sie hinter dem Namen. Beim Auslosen bekommt
  eine Begegnung bevorzugt eine Bahn ihrer Mannschaften (siehe [Auslosen](#lieblingsbahnen)).
- Export und Import im JSON-Format sowie die Datensicherung nehmen die Mannschaften mit Lieblingsbahnen mit, ebenso die Angaben
  von der Seite [Mein Verein](Konfiguration#mein-verein) (Vereinsdaten, Logo, Bahnen). CSV und Calc-Export
  enthalten sie nicht. Die Web-Ansicht zeigt die Mannschaft als Spalte und als Filter.

### Einmalige Vorbereitung Schritt für Schritt

1. Öffne **Extras → Optionen → PétTurnMngr → Mein Verein**, wähle deinen Verein und bestätige mit **OK**.
   Ein neuer Vereinsname wird bei Bedarf in der Spieler-Datenbank angelegt.
2. Öffne **Vereinsmannschaften verwalten** und lege die Mannschaften an, zum Beispiel „1. Mannschaft“,
   „2. Mannschaft“ und „Freizeit“. Optional hinterlegst du je Mannschaft Lieblingsbahnen.
3. Öffne die Spieler-Datenbank und bearbeite die Vereinsspieler. Wähle zunächst den richtigen Verein und
   anschließend die passende Mannschaft. Wiederhole das für alle Spieler, die automatisch auf der
   Teilnehmerliste erscheinen sollen.
4. Trage unter **Mein Verein** die Anzahl der Bahnen und gesperrte Bahnen ein, zum Beispiel `4, 11, 20-22`.
   Diese Angaben dienen als Vorgabe für Dokumente, die noch keinen eigenen Bahnvorrat haben. Bei einem bereits
   eingerichteten Trainingsdokument prüfst du die Bahnen in dessen Konfiguration.
5. Unter **Vereinsdaten…** kannst du ein Logo hinterlegen: PNG oder JPEG, höchstens 1 MB. Es erscheint in der
   Druckkopfzeile der beiden Trainingsblätter. Weitere Vereinsdaten erläutert die Seite
   [Konfiguration – Mein Verein](Konfiguration#mein-verein).

Die Spieler-Datenbank und das Trainingsdokument haben verschiedene Aufgaben: Eine dauerhafte Änderung der
Mannschaft gehört in die Datenbank; eine Vertretung nur für heute trägst du im Trainingsdokument ein.
Änderungen in der Datenbank ergänzen einen bereits gestarteten Trainingstag nicht automatisch. Neue Spieler
übernimmst du über **Spieler-DB: Meldungen übernehmen**. Den Befehl für einen neuen Trainingstag verwendest du
erst, wenn der bisherige Tagesstand zurückgesetzt werden darf.

## Start (neuer Trainingstag)

**PétTurnMngr → Training → Start (neuer Trainingstag)** (in der Toolbar: **Nächster Spieltag**) fragt nach dem Verein und seinen Mannschaften (Häkchenliste).
Beim ersten Mal sind alle Mannschaften angehakt; danach merkt sich das Dokument Verein und Auswahl. Ist unter
**Extras → Optionen → PétTurnMngr → Mein Verein** ein Verein eingetragen, ist er beim ersten
Mal vorausgewählt (siehe [Konfiguration](Konfiguration#mein-verein)). Ein neues Trainingsdokument übernimmt
außerdem die dort eingetragenen Bahnen des Platzes.

Der PTM baut daraus das Blatt **„Teilnehmer“** und kennzeichnet das Dokument als Trainingsdokument:

| Mannschaft | Vorname | Nachname | Anwesend | Formation | Wunschgegner | Gegner-Formation |
|---|---|---|---|---|---|---|
| 1. Mannschaft | Hans | Müller | | | | |
| 1. Mannschaft | Petra | Klein | | | | |
| 2. Mannschaft | Anna | Weber | | | | |

- Verein und Datum der Vorbereitung stehen in der Kopfzeile beim Drucken, links das Logo von „Mein Verein“,
  falls eines hinterlegt ist (auch auf den Blättern der Runden).
- Sortiert nach Mannschaft, dann Nachname und Vorname. Gäste stehen am Ende.
- Vereinsspieler ohne Mannschaft kommen nicht ins Blatt; sie können als Gast dazukommen.
- Ausfüllen musst du nur **Mannschaft** (Auswahl, siehe
  [Spieler umsetzen](#spieler-umsetzen)), **Anwesend** (Auswahl „x“), **Formation** und bei Bedarf
  den [Wunschgegner](#wunschgegner); sie sind farbig
  hinterlegt; im [Turniermodus](#toolbar-und-turniermodus) lassen sich nur diese Zellen ändern. Vor- und
  Nachname kommen aus der Spieler-Datenbank. Steht derselbe Name zweimal im Blatt, wird
  er rot markiert.
- Eine ausgeblendete Spalte enthält die Nummer des Spielers in der Spieler-Datenbank.

Ruft man den Befehl in einem schon vorbereiteten Dokument erneut auf, beginnt nach einer Rückfrage ein
**neuer Trainingstag**: Der Stand wird frisch aus der Datenbank geholt, Anwesend, Formation, Wunschgegner und Gäste werden
geleert und alle Runden gelöscht. Ein Dokument kann so die ganze Saison verwendet werden.

In einem Dokument mit einem Turnier (Supermêlée, Schweizer System, …) funktioniert der Befehl nicht.
Für das Training ist also ein eigenes Dokument nötig.

**Empfehlung für die Ablage:** Speichere das Trainingsdokument als ODS-Datei mit Datum, zum Beispiel
`Training 2026-12-19.ods`. Wenn du die Aufstellungen früherer Abende behalten möchtest, lege vor dem nächsten
Training eine Kopie an. „Start (neuer Trainingstag)“ führt kein Archiv der alten Runden.

### Anwesenheit eintragen

Im Blatt **„Teilnehmer“** arbeitest du vor dem Auslosen diese Angaben durch:

| Spalte | Was trägst du ein? | Wirkung |
|---|---|---|
| Mannschaft | Mannschaft aus der Liste; bei Gästen „Gast“ oder leer | Zugehörigkeit nur für diesen Trainingstag |
| Anwesend | `x`, wenn der Spieler heute mitspielt; sonst leer | Nur Anwesende werden ausgelost |
| Formation | Gleiche Nummer für gewünschte Partner; sonst leer | Festgelegte Doublette oder Triplette innerhalb dieser Mannschaft |
| Wunschgegner, Gegner-Formation | Nur bei Bedarf, siehe [Wunschgegner](#wunschgegner) | Gezielte Trainingspaarung statt Los |

Trage bei Abwesenden kein `x` ein und entferne ein vorhandenes `x`, wenn jemand doch nicht spielt.
Eine Formationsnummer allein meldet niemanden an: Ohne Anwesenheitsmarkierung nimmt der Spieler nicht teil.
Leere Formationszellen sind kein Fehler, sondern geben diese Spieler für die automatische Einteilung frei.

Vor- und Nachnamen werden aus der Spieler-Datenbank übernommen. Ergänze fehlende Personen über die
Spieler-Datenbank und die Übernahmefunktion, statt neue Namenszeilen von Hand anzulegen. Die ausgeblendete
Spieler-Nr verbindet den Teilnehmer mit seinem Datenbankeintrag.

### Hinweise neben der Tabelle

Rechts neben der Tabelle steht bei Bedarf ein Hinweis. **Rot** heißt: bitte korrigieren. **Schwarz** ist nur eine
Information, das Auslosen klappt trotzdem.

| Hinweis | Farbe | Was tun? |
|---|---|---|
| Formation 1: 4 Anwesende, höchstens 3 | rot | Formation aufteilen, sonst bricht das Auslosen ab |
| Spieler steht mehrfach als anwesend im Blatt (Zeilen …) | rot | Nur eine der genannten Zeilen auf anwesend lassen, sonst bricht das Auslosen ab |
| Nicht aus der Spieler-DB … | rot | Spieler über die Spieler-Datenbank übernehmen, sonst bricht das Auslosen ab |
| … ist schon Wunschgegner von …, … hat keine freie Formation mehr … | rot | Anderen [Wunschgegner](#wunschgegner) wählen |
| … nimmt heute nicht teil | rot | Die gewünschte Mannschaft steht nicht im Blatt; anderen Wunschgegner wählen |
| … hat keine andere Formation | rot | Für ein internes Duell fehlt eine zweite Formation |
| Formation 1 hat nur einen Anwesenden, der Wunschgegner gilt nicht | rot | Partner auf anwesend setzen oder den Wunsch löschen |
| Erst 3 anwesend, zum Auslosen mindestens 4 | schwarz | Weitere Spieler auf anwesend setzen |
| Wunschgegner … schon gespielt … | schwarz | Nichts; oder den Eintrag löschen, damit andere den Gegner wählen können |
| Wunschgegner …: noch niemand / noch nicht vollständig anwesend | schwarz | Nichts; der Wunsch gilt, sobald die Gegner da sind |
| Formation 1: nur 1 Anwesender, wird automatisch eingeteilt | schwarz | Nichts, oder einen Partner eintragen |

## Spieler umsetzen

Fehlen einer Mannschaft Spieler oder soll jemand probeweise in einer anderen Mannschaft spielen, wählt man
im Blatt „Teilnehmer“ in der Spalte **Mannschaft** eine andere aus. Die Auswahl enthält alle Mannschaften des
Vereins – auch die beim Start nicht angehakten – und **Gast**; eine leere Zelle gilt ebenfalls als Gast.
Andere Einträge werden abgewiesen.

- Das Umsetzen gilt **nur für diesen Trainingstag**. Die Spieler-Datenbank bleibt unverändert; ein neuer
  Trainingstag beginnt wieder mit den Mannschaften aus der Datenbank.
- Die Formation bleibt stehen. Passt sie in der neuen Mannschaft nicht, bitte anpassen – zu große Formationen
  werden wie immer rot.
- Der umgesetzte Spieler bleibt zunächst in seiner Zeile. Sobald der PTM das Blatt wieder schreibt
  (Spielführer-Dateien einlesen, Spieler aus der Datenbank übernehmen), ordnet er ihn in den Block seiner neuen
  Mannschaft ein.
- Auf diese Weise lässt sich auch eine beim Start nicht gewählte Mannschaft dazunehmen: Spieler dorthin
  umsetzen oder über die [Gäste-Übernahme](#gäste) holen.
- Am besten setzt man Spieler um, **bevor** man die Spielführer-Dateien erstellt; dann steht jeder in der
  Datei seiner neuen Mannschaft. Wer erst danach umgesetzt wird, bleibt beim Einlesen unverändert (siehe
  [Einlesen](#einlesen)).

## Feste Formationen

Möchte ein Spielführer eine bestimmte Doublette oder Triplette testen, gibt er den Spielern dieselbe
Zahl in der Spalte „Formation“.

- Eine feste Formation hat **2 oder 3** anwesende Spieler. Der PTM übernimmt diese Partner gemeinsam in
  den Spielplan. Für einzelne Restspieler gibt es [Ausnahmen](#sonderfälle), die die Kurzbilanz nennt.
- Die Nummern gelten **nur innerhalb einer Mannschaft**: Formation „1“ der 1. Mannschaft und Formation „1“
  der 2. Mannschaft sind zwei verschiedene Formationen. Jeder Spielführer kann also bei 1 anfangen.
- Haben mehr als 3 Anwesende dieselbe Nummer, wird die Formation sofort **rot**, und rechts neben der Tabelle
  steht in roter Schrift der Grund, z. B. „Formation 1: 4 Anwesende, höchstens 3“. Das Auslosen bricht in diesem
  Fall mit einer Meldung ab, die Mannschaft und Formation nennt.
- Ist von einer Formation nur ein Spieler da, wird er automatisch eingeteilt. Die Kurzbilanz weist
  darauf hin.

### Beispiel: Anwesenheit und Formation zusammen lesen

| Mannschaft | Spieler | Anwesend | Formation | Bedeutung |
|---|---|---|---|---|
| 1. Mannschaft | Hans Müller | x | 1 | Feste Doublette mit Petra |
| 1. Mannschaft | Petra Klein | x | 1 | Feste Doublette mit Hans |
| 1. Mannschaft | Anna Weber | x | | Automatisch einteilen |
| 1. Mannschaft | Tim Braun | x | | Automatisch einteilen |
| 1. Mannschaft | Lea Berg | | 2 | Nicht dabei; zählt nicht zur Formation 2 |
| 1. Mannschaft | Sven Wolf | x | 2 | Allein anwesend; wird automatisch eingeteilt |

In diesem Beispiel spielen fünf Personen mit. Hans und Petra bleiben zusammen; Anna, Tim und Sven
werden automatisch eingeteilt. Leas Formationsnummer spielt für diesen Abend keine Rolle.

**Formation bedeutet keine Rangfolge:** Die Nummer `1` ist nicht stärker oder höher gesetzt als `2`.
Sie dient nur dazu, Partner zusammenzufassen. Werden die Partner erst beim Training festgelegt, kannst du
die Nummern auch nach dem Einlesen der Spielführer-Dateien direkt im Blatt ändern.

## Wunschgegner

Möchte eine Formation gezielt gegen eine bestimmte Mannschaft spielen, zum Beispiel die 1. Mannschaft zur
Vorbereitung auf ein Ligaspiel, trägt sie vor dem Auslosen einen Wunschgegner ein. Das ist freiwillig: Ohne Eintrag
wird wie gewohnt gelost.

| Mannschaft | Spieler | Anwesend | Formation | Wunschgegner | Gegner-Formation | Bedeutung |
|---|---|---|---|---|---|---|
| 1. Mannschaft | Hans Müller | x | 1 | 2. Mannschaft | | Formation 1 spielt gegen irgendeine Formation der 2. Mannschaft |
| 1. Mannschaft | Petra Klein | x | 1 | | | Partnerin von Hans, der Eintrag gilt auch für sie |
| 1. Mannschaft | Tim Braun | x | 2 | 1. Mannschaft | 1 | Formation 2 spielt gegen Formation 1 der eigenen Mannschaft |
| 1. Mannschaft | Sven Wolf | x | 2 | | | Partner von Tim |

- Voraussetzung ist eine **feste Formation** (Spalte „Formation“). Ein Eintrag bei einem ihrer Spieler genügt.
- Beide Spalten sind Auswahllisten. Auch **Gast** und die eigene Mannschaft sind möglich.
- Eine **bestimmte Formation** kann nur einmal gewünscht werden. Tragen zwei Formationen „2. Mannschaft / 1“ ein, behält
  sie die obere im Blatt, bei der anderen wird der Eintrag rot („… ist schon Wunschgegner von …“). Frei wird der Gegner,
  sobald die obere Formation ihren Eintrag löscht oder ändert. Wünschen sich zwei Formationen gegenseitig, gehen sie
  unabhängig von der Reihenfolge vor. „2. Mannschaft“ **ohne Nummer** dürfen so viele wünschen, wie
  sie heute Formationen stellt. Hat sie nur eine und ist die schon vergeben, wird jeder weitere Wunsch rot
  („… hat keine freie Formation mehr …“).
- Der Gegner muss nicht zustimmen. Lassen sich nicht alle Wünsche gleichzeitig erfüllen, gehen Formationen vor, die
  sich **gegenseitig** wünschen; danach werden möglichst viele Wünsche erfüllt, sonst entscheidet das Los.
- Ein Wunsch hat Vorrang vor „neue Gegner“, „gleiche Größe“ und „andere Mannschaft“.
- Er gilt **einmal pro Trainingstag**. Danach wird die Formation wieder normal ausgelost. Der Eintrag darf stehen
  bleiben, hält den Gegner dann aber für andere besetzt. Ein unerfüllter Wunsch gilt in der nächsten Runde weiter, zum Beispiel wenn der Gegner noch nicht da ist.
  Wer danach einen anderen Gegner möchte, ändert einfach den Eintrag.
- Passt ein Eintrag nicht (etwa ohne Formation oder zwei verschiedene Wünsche in einer Formation), wird er **rot**, und
  rechts neben der Tabelle steht der Grund. Das Auslosen läuft trotzdem.

Unter der Runde nennt eine eigene Zeile, welche Wünsche erfüllt wurden und welche offen sind.
„1. Mannschaft/2“ bedeutet dort: Formation 2 der 1. Mannschaft.

## Spielführer-Dateien

Damit nicht alle Spielführer am selben Laptop stehen müssen, bekommt jeder eine eigene Datei.

### Erstellen

**PétTurnMngr → Training → Spielführer-Dateien erstellen** fragt nach einem Ordner, zum Beispiel einem USB-Stick.
Dort entsteht für jede Mannschaft des Blatts „Teilnehmer“ eine Datei „Training – &lt;Mannschaft&gt;.ods“ mit
allen Spielern der Mannschaft. Für Gäste gibt es keine Datei.

Ausgegeben werden die Mannschaften, die tatsächlich im Blatt „Teilnehmer“ vertreten sind – einschließlich
einer Mannschaft, die erst durch Umsetzen oder Übernehmen eines Spielers dazugekommen ist. Würden zwei
Mannschaftsnamen denselben Dateinamen ergeben, erhält eine Datei einen Zusatz wie ` (2)`.
Die Eingabefelder für Anwesenheit, Formation und Wunschgegner sind in den neu erzeugten Dateien **leer**, auch wenn im
Trainingsdokument bereits Angaben stehen.

Die Datei ist ein ganz normales Tabellendokument ohne Makros. Der Spielführer braucht dafür nur
LibreOffice oder Excel, aber **nicht** den Pétanque-Turnier-Manager. Sie sieht so aus:

| | | | | | |
|---|---|---|---|---|---|
| **Mannschaft:** | **1. Mannschaft** | | | | |
| Anwesend: x eintragen · Formation: gleiche Zahl = spielen zusammen (2 oder 3 Spieler) · fehlende Spieler bitte in der Spieler-DB erfassen lassen · Wunschgegner: freiwillig, gilt für die ganze Formation | | | | | |
| | | | | | |
| **Vorname** | **Nachname** | **Anwesend** | **Formation** | **Wunschgegner** | **Gegner-Formation** |
| Hans | Müller | | | | |
| Petra | Klein | | | | |

Ausfüllen sollen die Spielführer nur „Anwesend“ (Auswahl „x“), „Formation“ und bei Bedarf den
[Wunschgegner](#wunschgegner). Ein geänderter Name wird beim
Einlesen nicht übernommen, sondern als unbekannt gemeldet. Liegen im Ordner
schon Dateien mit gleichem Namen, kommt eine Rückfrage. Bei „Nein“ wird keine einzige Datei geschrieben.

Lege für jeden Trainingstag einen eigenen Ordner an. So bleiben bereits ausgefüllte Rückgaben erhalten:
Ein bestätigtes Überschreiben ersetzt die alten Dateien durch neue Formulare mit leeren Eingabefeldern.

Eine Datei kann für einen späteren Trainingstag wiederverwendet werden, wenn die Mannschafts- und Spielerliste
noch stimmt. Dabei müssen Anwesenheit und Formationen für den neuen Abend vollständig geprüft und alte
Markierungen entfernt werden. Bei geänderten Spielern, Namen oder Mannschaften erstellst du besser neue Dateien.
Der PTM prüft beim Einlesen nicht, zu welchem Trainingstag eine Datei gehört.

### Anleitung für den Spielführer

1. Öffne deine Mannschaftsdatei in LibreOffice Calc oder Excel. Die Trainingsdatei der Vereinsleitung
   brauchst du dafür nicht.
2. Trage bei jedem heute mitspielenden Spieler in **Anwesend** ein `x` ein. Abwesende bleiben leer.
3. Für eine gewünschte Doublette oder Triplette wählst du bei den anwesenden Partnern dieselbe
   **Formationsnummer**, zum Beispiel zweimal `1` und dreimal `2`. Lass die Nummer leer, wenn der PTM die
   Partner bestimmen soll. Pro Nummer dürfen höchstens drei Anwesende eingetragen sein.
4. Soll eine Formation gegen eine bestimmte Mannschaft spielen, wähle bei einem ihrer Spieler den
   **Wunschgegner** und, wenn es eine bestimmte Formation sein soll, deren Nummer. Die Datei prüft den Wunsch nicht;
   passt er nicht oder ist der Gegner schon vergeben, korrigiert ihn die Trainingsleitung nach dem Einlesen.
5. Ändere weder Spielernamen noch den Mannschaftskopf oder den Tabellenaufbau. Fehlt ein Spieler, melde
   ihn der Trainingsleitung; eine zusätzlich eingetippte Zeile meldet ihn nicht automatisch an.
6. **Speichere die Datei** und gib die gespeicherte Fassung zurück. ODS kann direkt eingelesen werden;
   bei Bearbeitung in Excel ist auch XLSX möglich. Eine PDF-Datei, ein Foto oder eine CSV-Datei genügt nicht.

Prüfe bei einer wiederverwendeten Datei besonders die alten `x` und Formationsnummern. Die Trainingsleitung
übernimmt die gespeicherten Angaben; nicht gespeicherte Änderungen sind in der zurückgegebenen Datei nicht enthalten.

### Einlesen

**PétTurnMngr → Training → Spielführer-Dateien einlesen** öffnet eine Dateiauswahl; mehrere Dateien auf einmal
sind möglich (ODS und XLSX). Die Mannschaft wird an ihrem Namen erkannt. Für jede Datei gilt:

- Die Datei bestimmt **Anwesend, Formation und Wunschgegner ihrer Mannschaft**, so wie sie im Blatt „Teilnehmer“ steht.
  Dateien, die mit einer Version vor 5.50.12 erstellt wurden, haben keine Spalten für den Wunschgegner; Wünsche im
  Blatt bleiben dann stehen.
- Wer erst nach dem Erstellen der Datei in die Mannschaft gekommen ist (umgesetzt oder als Gast übernommen),
  steht nicht in der Datei und **bleibt unverändert**.
- **Das Blatt hat Vorrang:** Ein Spieler, der inzwischen in eine andere Mannschaft umgesetzt wurde, wird aus der
  Datei seiner alten Mannschaft nicht übernommen. Die Meldung nennt ihn mit seiner neuen Mannschaft.
- **Namen, die es im Blatt nicht gibt, werden nicht übernommen.** Die Meldung nennt sie; diese Spieler müssen
  zuerst in der Spieler-Datenbank erfasst und der Mannschaft zugeordnet werden.
- Andere Mannschaften und die Gäste bleiben unverändert. Unmittelbar dieselbe Datei noch einmal einzulesen
  erzeugt keine zusätzlichen Teilnehmer. **Anwesenheit und Formation werden aber erneut aus der Datei
  übernommen**; zwischenzeitliche Handänderungen bei zugehörigen Spielern können dadurch überschrieben werden.
- Namen werden ohne Rücksicht auf Groß- und Kleinschreibung und Leerzeichen am Rand verglichen.

Übersprungen und in der Meldung genannt werden Dateien,

- die sich nicht öffnen lassen,
- in denen keine Mannschaft zu erkennen ist,
- deren Mannschaft es im Blatt „Teilnehmer“ nicht gibt,
- in denen ein Name doppelt vorkommt.

Die Mannschaft wird aus den gespeicherten Mannschaftsangaben der Datei erkannt, ersatzweise aus dem
Mannschaftskopf. Der **Dateiname allein** bestimmt die Zuordnung nicht. Eine Datei für die 1. Mannschaft
durch Umbenennen zur Datei der 2. Mannschaft zu machen, funktioniert deshalb nicht.

Nach dem Einlesen zeigt eine Meldung die Zahl eingelesener Dateien, die aktuelle Anzahl Anwesender und
gegebenenfalls übersprungene Dateien oder Namen. Gültige Dateien werden auch dann übernommen, wenn andere
Dateien der Auswahl nicht eingelesen werden können. Prüfe die Meldung und anschließend das Blatt
„Teilnehmer“, bevor du auslost. Wähle je Mannschaft die aktuelle Rückgabe des passenden Trainingstags.

**Beispiel für einen umgesetzten Spieler:** Hans stand beim Erstellen in der 1. Mannschaft. Die
Trainingsleitung setzt ihn danach im Blatt in die 2. Mannschaft um und trägt dort seine Anwesenheit ein.
Wird nun die Datei der 1. Mannschaft eingelesen, bleibt Hans in der 2. Mannschaft mit seinen bisherigen
Tagesangaben. Andere Spieler der 1. Mannschaft erhalten ihre Angaben aus der Datei.

Bei einem Spieler, der weiterhin derselben Mannschaft angehört und in der Datei steht, gilt dagegen:
Auch ein **leeres Anwesenheitsfeld** wird übernommen. Ein zuvor direkt im Blatt gesetztes `x` kann damit
wieder entfernt werden. Erledige individuelle Korrekturen deshalb nach dem letzten Einlesen oder korrigiere
die Rückgabedatei ebenfalls.

## Gäste

Gäste und Nachzügler kommen nur aus der Spieler-Datenbank: Im Trainingsdokument öffnet der Toolbar-Button
**Spieler-DB: Meldungen übernehmen** die Spielersuche „Spieler zum Training übernehmen“ mit dem Ziel
„Teilnehmer (Training)“.

- Doppelklick oder der Button **Als anwesend übernehmen** trägt den Spieler sofort ins Blatt „Teilnehmer“ ein,
  wie bei einer Meldeliste, und zwar gleich als **anwesend**. Der Dialog bleibt offen, so lassen sich mehrere
  Spieler nacheinander übernehmen; die Statuszeile zeigt, wie viele anwesend sind.
- Gehört seine Mannschaft zum Verein des Trainingstags, kommt er in diese Mannschaft (z. B. ein Spieler, der
  nach dem Vorbereiten in der Datenbank ergänzt wurde, oder aus einer beim Start nicht angehakten Mannschaft),
  sonst ist er **Gast**. So lassen sich beliebige Spieler übernehmen, auch aus anderen Vereinen oder
  Vereinsmitglieder ohne Mannschaft.
- Steht der Spieler schon im Blatt, wird er nur auf anwesend gesetzt; ein umgesetzter Spieler bleibt in seiner
  neuen Mannschaft.
- In die Datenbank zurückgeschrieben wird nichts.

Fehlt der Gast noch in der Datenbank, erfasse ihn zuerst dort und öffne danach die Übernahme erneut.
Für ein gelegentliches Mitspielen braucht er keine Vereinsmannschaft. Ein Spieler eines fremden Vereins
bleibt Gast, auch wenn seine dortige Mannschaft zufällig denselben Namen wie eine deiner Mannschaften hat.

Der neue Teilnehmer wird als anwesend eingetragen und ab der **nächsten Runde** berücksichtigt. Soll er schon in
der laufenden Runde mitspielen, lose sie mit **Aktuelle Runde neu auslosen** neu aus (siehe
[Zuspätkommer](#ändern-zuspätkommer-und-abmeldungen)).

## Runden auslosen

Jede Runde bekommt ein **eigenes Blatt** „Training 1. Runde“, „Training 2. Runde“ und so weiter, wie die
Spielrunden im Supermêlée.

- **PétTurnMngr → Training → Nächste Runde auslosen** (Toolbar: **Weiter**) lost die Anwesenden aus und legt das
  Blatt der nächsten Runde an.
- **PétTurnMngr → Training → Aktuelle Runde neu auslosen** (Toolbar: **Neu auslosen**) lost nur die letzte Runde
  nach einer Rückfrage neu aus. Frühere Runden bleiben unverändert.

Ein Rundenblatt sieht aus wie eine Spielrunde im Supermêlée:

- eine Zeile pro Begegnung: **Bahn**, **Anwurf** (●, A oder B), die Spieler von Mannschaft A und von Mannschaft B;
  sortiert wie im Supermêlée: erst die Doubletten-Spiele, dann Doublette gegen Triplette (die Doublette steht links),
  dann die Tripletten-Spiele, eine spielfreie Formation ganz unten,
- darunter die **Kurzbilanz** der Runde, z. B. „16 Spieler · 8 Doubletten · 0 Tripletten“.

Die Seiten A und B bezeichnen die beiden Formationen einer Begegnung. Sie sind keine festen Bezeichnungen
für die 1. und 2. Vereinsmannschaft. Ergebnisspalten gibt es im Training nicht.

Bahnspalte, Anwurf und Farben stellst du wie bei den Turnieren unter **PétTurnMngr → Konfiguration** ein
(Bahnen: Standard „durchnummerieren“; „Anwurf auslosen“ ist ausgeschaltet, bis du es einschaltest). Den Bahnvorrat
eines neuen Trainingsdokuments übernimmt der PTM aus „Mein Verein“, sofern dort Bahnen eingetragen sind. Bahnen und
Anwurf werden in jeder Runde neu vergeben.

Ein anwesender Spieler, der nicht aus der Spieler-Datenbank stammt, bricht das Auslosen mit einer Meldung ab,
die die Zeile nennt.

### Vor dem Auslosen kontrollieren

- Sind alle Mitspieler im Blatt „Teilnehmer“ mit `x` markiert und alle Abwesenden ohne Markierung?
- Stimmen die Tagesmannschaften und gewünschten Formationen?
- Sind mindestens **vier** Personen anwesend?
- Gibt es rote Formationszellen oder Hinweise auf mehr als drei Anwesende in einer Formation?
- Stimmen Bahnen und gesperrte Bahnen?

Jede Runde liest den aktuellen Stand des Blatts „Teilnehmer“. Änderungen dort schreiben eine schon vorhandene
Runde nicht von selbst um; sie gelten ab der nächsten (oder der neu ausgelosten) Runde.

### Wechselnde Mitspieler und Gegner

Jede Runde wird aus den Spielern gelost, die im Blatt „Teilnehmer“ **gerade anwesend** sind:

- **Feste Formationen** (Spalte „Formation“) bleiben in jeder Runde zusammen.
- Offene [Wunschgegner](#wunschgegner) werden zuerst berücksichtigt.
- Alle anderen werden in jeder Runde **neu gemischt**. Der PTM merkt sich, wer schon mit wem und gegen wen gespielt
  hat, und vermeidet zuerst gleiche Mitspieler, dann gleiche Gegner. Lässt sich das nicht vermeiden, nennt die
  Kurzbilanz die Zahl der Spielerpaare, die schon zusammen bzw. gegeneinander gespielt haben.
- Damit sich Gegner möglichst nicht wiederholen, spielen ab der zweiten Runde auch Formationen derselben Mannschaft
  gegeneinander; die Kurzbilanz nennt solche Spiele.
- Geht die Zahl der Formationen nicht auf, hat möglichst jemand spielfrei, der bisher noch nicht spielfrei war.

### Ändern, Zuspätkommer und Abmeldungen

Die Rundenblätter sind **nicht zum Bearbeiten** gedacht: Es gibt dort keine Eingabezellen, und im Turniermodus sind
sie vollständig geschützt. Änderungen machst du im Blatt „Teilnehmer“:

- **Kommt jemand später**, setze ihn dort auf anwesend (oder übernimm ihn als [Gast](#gäste)). Er spielt ab der
  nächsten Runde mit. Soll er schon in der laufenden Runde mitspielen, lose sie mit **Aktuelle Runde neu auslosen**
  neu aus.
- **Geht jemand früher**, nimm das `x` bei Anwesend weg. Ab der nächsten Runde wird er nicht mehr eingeteilt.
- Formationen und Tagesmannschaften änderst du ebenso dort; sie gelten ab der nächsten (oder der neu ausgelosten)
  Runde.

### Kurzbilanz und Hinweise verstehen

| Hinweis | Bedeutung und nächster Schritt |
|---|---|
| Spieler / Doubletten / Tripletten | Anzahl Anwesender und gebildeter Formationen der Runde |
| Doublette gegen Triplette | In diesen Begegnungen spielen zwei gegen drei Personen; Aufstellungen prüfen und Spielweise vor Ort absprechen |
| Spiele innerhalb einer Mannschaft | Zwei Formationen derselben Vereinsmannschaft treffen aufeinander; Aufstellungen und Wünsche für diesen Abend prüfen |
| Formation unvollständig, automatisch eingeteilt | Von einer gewünschten Formation ist nur eine Person anwesend; sie wurde dem automatischen Verfahren zugeordnet |
| Zu einer festen Formation dazugenommen | Ein Restspieler musste einer festen Formation zugeteilt werden; die betroffene Aufstellung kontrollieren |
| Wunschgegner erfüllt / offen | Diese Formationen spielen gegen ihren [Wunschgegner](#wunschgegner) bzw. warten noch darauf |
| Wunschgegner nicht berücksichtigt | Der Eintrag dieser Spieler passt nicht; der Grund steht im Blatt „Teilnehmer“ neben der Tabelle |
| Eine Formation hat spielfrei | In dieser Runde hat die Formation keinen Gegner und belegt keine Bahn |
| Mitspieler-Paare wie in einer früheren Runde | So viele Spielerpaare stehen erneut zusammen in einer Formation; bei wenigen Anwesenden nicht immer vermeidbar |
| Gegner-Paare wie in einer früheren Runde | So viele Spielerpaare stehen sich erneut als Gegner gegenüber; bei wenigen Formationen nicht immer vermeidbar |

### Drucken und aufbewahren

Das Blatt „Teilnehmer“ kann als Anwesenheitsliste ausgedruckt werden. Jede Runde steht auf ihrem eigenen
Blatt „Training n. Runde“ mit ihrer Kurzbilanz. Wähle vor dem Drucken das gewünschte Blatt und prüfe die
Druckvorschau von Calc. Das Vereinslogo erscheint in der Druckkopfzeile, wenn es hinterlegt ist.

Speichere den fertigen Tagesstand als ODS-Datei, bevor du den nächsten Trainingstag beginnst.
Für einen Aushang oder eine spätere Ansicht kannst du zusätzlich die normale PDF-Ausgabe von Calc verwenden.

### Runde auf dem Monitor

Über den [Webserver](Webserver) lässt sich die laufende Runde im Vereinsheim auf einem Monitor zeigen. Wähle als
Tabelle **„Aktuelle Trainingsrunde“**; angezeigt wird immer die neueste Runde. Eine Monitor-Einstellung aus dem
Turnierbetrieb mit **„Aktuelle Spielrunde“** zeigt im Training ebenfalls die neueste Runde, ohne dass du etwas
umstellen musst. Passt die Runde nicht auf den Bildschirm, hilft ein kleinerer **Zoom** in der
Webserver-Konfiguration. Das Blatt „Teilnehmer“ wird nicht angezeigt.

### Bahnen einstellen

Unter **PétTurnMngr → Konfiguration** legst du die Bahnvergabe für das Trainingsdokument fest.

| Einstellung der Spielbahn-Spalte | Wirkung |
|---|---|
| Nur laufende Nr | Nummeriert die Begegnungen; die Nummern sind keine Bahnzuweisung |
| Leere Spalte | Die Bahnspalte bleibt leer; die Bahnen sprichst du vor Ort ab |
| Durchnummerieren (1-n) | Der PTM vergibt Bahnen aufsteigend; Standard im Training |
| Zufällig vergeben | Der PTM verteilt die verfügbaren Bahnen zufällig |

Die **Anzahl Bahnen** beschreibt den nummerierten Bereich von `1` bis zur eingetragenen Zahl. Gesperrte
Bahnen werden daraus ausgenommen. Bei 12 Bahnen und der Sperrliste `4, 11` stehen beispielsweise zehn Bahnen
zur Verfügung. `0` bedeutet, dass kein begrenzter Bahnvorrat eingerichtet ist; dann wird ab Bahn 1 vergeben.

**Reichen die Bahnen nicht aus, plant der PTM im Training keine zeitversetzten Durchgänge.** Die Auslosung
wird trotzdem erstellt und kann Bahnnummern oberhalb des eingetragenen Vorrats enthalten. Prüfe deshalb, ob
für alle gleichzeitig angesetzten Begegnungen tatsächlich Bahnen vorhanden sind. Andernfalls musst du die
Belegung und Spielzeiten selbst organisieren.

### Lieblingsbahnen

Haben die Vereinsmannschaften [Lieblingsbahnen](#vereinsmannschaften-in-der-spieler-datenbank), vergibt der PTM
die Bahnen so:

- In der **1., 3., 5. … Runde** bekommt eine Begegnung bevorzugt eine freie Bahn aus dem Bereich der Mannschaft A,
  in der **2., 4. … Runde** aus dem der Mannschaft B. Ist dort keine frei, eine aus dem Bereich der anderen Mannschaft.
- Die übrigen Begegnungen bekommen die restlichen Bahnen, aufsteigend oder zufällig wie eingestellt.
- Gesperrte Bahnen bleiben gesperrt. Gäste haben keine Lieblingsbahnen.
- Das gilt nur, wenn der PTM die Bahnen vergibt (Bahnspalte „durchnummerieren“ oder „zufällig“). Die
  Lieblingsbahnen liest der PTM beim Auslosen aus der Spieler-Datenbank; Änderungen gelten also sofort.

Die Angaben werden für den **Verein des Trainingstags** gelesen. Ist ein begrenzter Bahnvorrat eingerichtet,
werden Lieblingsbahnen außerhalb dieses Bereichs nicht als Wunsch berücksichtigt. Ein Bahnwunsch ist keine
Reservierung: Treffen die Wünsche mehrerer Mannschaften aufeinander oder ist der Bereich schon belegt,
vergibt der PTM eine andere Bahn.

### Nach welchen Regeln wird ausgelost?

1. **Bei der automatischen Einteilung haben Doubletten Vorrang.** Tripletten entstehen zum Ausgleich,
   wenn es mit Doubletten nicht aufgeht. Gewünschte feste Tripletten können ebenfalls vorgegeben werden.
2. **Formationen innerhalb einer Mannschaft:** Der PTM bildet die automatischen Formationen möglichst
   innerhalb der Vereinsmannschaften. Bereits vollständige feste Formationen werden gemeinsam übernommen;
   Ausnahmen für Restspieler stehen unter [Sonderfälle](#sonderfälle).
3. **Gäste füllen auf:** Hat eine Mannschaft eine ungerade Zahl noch nicht fest eingeteilter Spieler,
   bekommt sie nach Möglichkeit zuerst einen Gast.
   Die übrigen Gäste bilden eigene Formationen.
4. **Einzelne unterbringen:** Einzelne freie Spieler verschiedener Mannschaften können gemeinsam eine
   Doublette bilden. Bleibt danach ein Einzelner, stockt er bevorzugt eine automatische Doublette seiner
   Mannschaft zur Triplette auf. Hilfsweise gibt eine automatische Triplette einen Spieler ab. Erst wenn
   diese Möglichkeiten fehlen, werden feste Formationen wie unten beschrieben ergänzt oder aufgeteilt.
   Bei ungerader Formationszahl kann außerdem eine automatische Doublette aufgelöst werden: Ihre beiden
   Spieler ergänzen zwei andere Doubletten zu Tripletten. Alternativ können aus zwei automatischen
   Tripletten drei Doubletten werden. Ist kein Ausgleich möglich, hat eine Formation spielfrei.
5. **Gegner:** Tripletten spielen bevorzugt gegen Tripletten. Danach wird möglichst gegen eine Formation
   aus einer **anderen Mannschaft** gelost.
6. **Doublette gegen Triplette** gibt es nur als Notlösung. Die Kurzbilanz nennt solche Spiele, ebenso
   Spiele zweier Formationen derselben Mannschaft, wenn sie im Plan vorkommen.
7. **Ab der zweiten Runde** gilt in dieser Reihenfolge: möglichst keine Mitspieler aus früheren Runden, dann
   möglichst keine Gegner aus früheren Runden, danach gleiche Formationsgröße und Gegner aus anderen
   Mannschaften. Wiederholungen können dennoch notwendig sein, zum Beispiel bei wenigen Anwesenden.

Die Wünsche können sich widersprechen: Eine Paarung ohne Wiederholung kann etwa Doublette gegen Triplette oder
ein Spiel innerhalb einer Mannschaft erfordern. Prüfe deshalb die Kurzbilanz und den ausgegebenen Plan.

### Sonderfälle

- Es müssen mindestens **4 Spieler** anwesend sein. Bei 5 Spielern gibt es ein Spiel Doublette gegen
  Triplette.
- Bei genau **7 Anwesenden** geht es rechnerisch nicht auf: Zwei Formationen fassen höchstens 6 Spieler,
  vier Formationen brauchen mindestens 8. Ohne feste Vorgaben gibt es ein Spiel Doublette gegen Triplette,
  und eine Doublette hat spielfrei. Feste Formationen können zu einer anderen Verteilung führen,
  beispielsweise zwei feste Tripletten gegeneinander und ein einzelner Spieler ohne Gegner.
- Gibt es nur feste Formationen und ist ihre Zahl ungerade, hat eine Formation spielfrei, in jeder Runde möglichst
  eine andere.
- **Feste Formation und einzelner Restspieler:** Findet sich kein Platz in einer automatischen Formation,
  kann der PTM eine feste Doublette zur Triplette ergänzen. Sind insgesamt nur eine feste Triplette und
  ein einzelner Spieler vorhanden, entstehen zwei Doubletten, damit überhaupt gespielt werden kann.
  Solche Eingriffe werden in der Kurzbilanz genannt. „Fest“ schützt also die gewünschte Aufstellung im
  normalen Ablauf, ist aber keine Zusage, dass niemals ein Restspieler dazukommt.
- Ein einzelner Restspieler neben mehreren festen Tripletten lässt sich nicht immer unterbringen,
  ohne eine feste Formation aufzulösen. Prüfe deshalb bei festen Vorgaben besonders die spielfreien
  Einträge; eine Anwesenheitsmarkierung garantiert nicht, dass jeder in jeder Runde einen Gegner erhält.
- **Spielfrei ist nicht abwesend:** Wer spielfrei hatte, spielt in der nächsten Runde wieder mit. Der PTM
  bevorzugt für die Pause eine Formation, deren Spieler bisher seltener spielfrei waren, bei Gleichstand die
  kleinere; sonst entscheidet der Zufall.
- **Nur eine Vereinsmannschaft:** Training ist auch mit einer einzigen Vereinsmannschaft möglich.
  Begegnungen innerhalb dieser Mannschaft sind dann selbstverständlich. Bei festen Formationen und
  ungünstiger Spielerzahl kann ebenfalls eine Pause nötig sein.

## Häufige Fragen und Probleme

| Beobachtung | Was prüfen oder tun? |
|---|---|
| Das Menü „Training“ fehlt | Training ist ab **5.50.00** enthalten. Prüfe die installierte PTM-Version und verwende ein Calc-Dokument. |
| „Start (neuer Trainingstag)“ funktioniert im Turnierdokument nicht | Öffne ein eigenes leeres Calc-Dokument oder ein vorhandenes Trainingsdokument. |
| Eine Mannschaft oder ein Spieler fehlt beim Start | Verein, Mannschaftszuordnung in der Spieler-Datenbank und die angehakten Mannschaften im Startdialog prüfen. Spieler ohne Mannschaft werden nicht automatisch geladen. |
| Ein neuer Datenbankspieler erscheint nicht im laufenden Trainingstag | Über **Spieler-DB: Meldungen übernehmen** in die Teilnehmerliste übernehmen; der Datenbankeintrag allein aktualisiert das Blatt nicht. |
| Die Namen lassen sich im Teilnehmerblatt nicht ändern | Sie stammen aus der Spieler-Datenbank. Korrigiere den Datenbankeintrag; bestehende Spielführer-Dateien mit dem alten Namen müssen anschließend erneuert werden. Für den nächsten vollständig neu gestarteten Tag werden die aktuellen Namen geladen. |
| Der Spielführer hat jemanden zusätzlich in seine Datei geschrieben | Person zuerst in der Spieler-Datenbank erfassen und in das Trainingsdokument übernehmen. Unbekannte Namen werden beim Einlesen nicht neu angelegt. |
| Eine Spielführer-Datei wird übersprungen | Meldung lesen: erkennbare und im Blatt vorhandene Mannschaft, eindeutige Namen, unterstütztes Dateiformat und gespeicherte Datei prüfen. |
| Nach erneutem Einlesen fehlen direkt gesetzte Anwesenheiten | Die Datei überschreibt Anwesenheit und Formation ihrer weiterhin zugehörigen Spieler, auch mit leeren Feldern. Korrekturen nach dem letzten Einlesen vornehmen oder die Datei mitkorrigieren. |
| Eine Formation ist rot | Mehr als drei Anwesende derselben Mannschaft haben diese Nummer. Anwesenheit und Formationsnummern korrigieren. |
| Gleiche Namen sind rot | Auf doppelte Einträge beziehungsweise gleichnamige Personen prüfen. Im Teilnehmerblatt sind Datenbanknummern die Identität; Spielführer-Dateien werden dagegen nach Namen abgeglichen. Doppelte Namen in einer solchen Datei verhindern ihr Einlesen. |
| Es wird niemand oder zu wenig ausgelost | Mindestens vier Spieler müssen mit `x` als anwesend markiert sein. Eine Formationsnummer ersetzt die Anwesenheit nicht. |
| Ein Nachzügler fehlt in der laufenden Runde | Er spielt ab der nächsten Runde. Soll er sofort mitspielen, **Aktuelle Runde neu auslosen**. |
| Im Rundenblatt lässt sich nichts ändern | Das ist beabsichtigt. Anwesenheit oder Formation im Blatt „Teilnehmer“ ändern und die Runde neu auslosen. |
| Partner bleiben von Runde zu Runde gleich | Das gilt nur für feste Formationen (Spalte „Formation“). Ohne Formationsnummer wird in jeder Runde neu gemischt. |
| Zwei Formationen derselben Mannschaft spielen gegeneinander | Ab der zweiten Runde hat „neue Gegner“ Vorrang vor „andere Mannschaft“. Die Kurzbilanz nennt solche Spiele. |
| Die Bahnnummer ist höher als die Zahl der Bahnen auf dem Platz | Der Bahnvorrat reicht für die gleichzeitig angesetzten Begegnungen nicht. Belegung und Spielzeiten vor Ort anpassen. |
| Eine Mannschaft bekommt nicht ihre Lieblingsbahn | Wünsche gelten bei „Durchnummerieren“ und „Zufällig vergeben“; Sperrungen, Bahnvorrat und bereits belegte Bahnen haben Vorrang. Wünsche sind keine Reservierungen. |
| Der Monitor zeigt nicht die Teilnehmerliste | Im Training ist die neueste Runde für die Monitoranzeige vorgesehen. Die Teilnehmerliste wird im Calc-Dokument bearbeitet und kann dort gedruckt werden. |

### Kontrolle zum Abschluss der Vorbereitung

1. Rückgabemeldungen der Spielführer-Dateien gelesen und fehlende Personen aus der Datenbank übernommen?
2. Anwesenheit, Tagesmannschaften und feste Formationen geprüft?
3. Erste Runde ausgelost?
4. Kurzbilanz und spielfreie Formationen geprüft?
5. Tatsächlich verfügbare Bahnen kontrolliert?
6. Tagesdatei gespeichert und den fertigen Plan gedruckt oder auf dem Monitor angezeigt?

## Geplant für später

Die folgenden Funktionen gehören nicht zum hier beschriebenen Trainingsablauf ab 5.50.00:

- Anmeldung der Spielführer am Handy über [PTM-Online](PTM-Online)
- „Wer gegen wen“ selbst festlegen
- Besonders wichtige Spiele hervorheben

Im Training gibt es außerdem keine Ergebniserfassung, Rangliste oder Synchronisierung des Trainingstags mit
PTM-Online. Die Spielführer-Dateien werden als Dateien ausgetauscht und anschließend lokal eingelesen.
