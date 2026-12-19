# Training

## Was ist Training?

**Training** stellt für den Trainingsabend im Verein Spiele zusammen. Es ist ausdrücklich **kein
Turnier**: Es gibt keine Ergebnisse, keine Tabelle und keine Rangliste. Ziel ist, dass alle Anwesenden
mitspielen und die Spielführer ausprobieren können, wer mit wem gut harmoniert.

Gedacht ist es für Vereine mit mehreren Mannschaften im Ligabetrieb, zu deren Training auch Gastbouler
kommen. Die Idee stammt aus [Issue #47](https://github.com/michaelmassee/Petanque-Turnier-Manager/issues/47).

Alle Befehle stehen im Menü **PétTurnMngr → Training**, unter den Turniersystemen: **Start (neuer
Trainingstag)**, **Spielführer-Dateien erstellen**, **Spielführer-Dateien einlesen**, **Auslosen** und die
**Spielsystem-Beschreibung**. Ein zusätzliches Plugin ist nicht nötig. Über den Start-Button in einem leeren
Dokument lässt sich Training wie ein Turnier auswählen.

### Toolbar und Turniermodus

Die Toolbar-Buttons bedeuten im Training dasselbe wie bei den Turnieren:

| Button | Im Training |
|---|---|
| **Weiter**, **Neu auslosen** | Auslosen |
| **Checkin** | Blatt „Teilnehmer“ (die Anwesenheitsliste) neu aufbauen und anzeigen |
| **Spieler-DB: Meldungen übernehmen** | Gäste und Nachzügler eintragen |
| **Nächster Spieltag** (Spieltag-Leiste) | Start (neuer Trainingstag) |
| Konfiguration, Bahnen, Drucken, Webserver | wie bei den Turnieren |

Meldeliste aktualisieren, Teilnehmer, Abschluss, Vorrunden-Rangliste und Gesamtrangliste gibt es im Training nicht.
Spielführer-Dateien erstellen und einlesen, die Spieler-Datenbank und „Mein Verein“ erreichst du über das Menü.

Der **Turniermodus** funktioniert wie bei den Turnieren: Er blendet Menü und Leisten aus und schützt die Blätter
„Teilnehmer“ und „Training Auslosung“ gegen versehentliches Überschreiben. Ausfüllen lassen sich dann nur die farbig
hinterlegten Zellen. Für Menübefehle schaltest du ihn kurz über den Toolbar-Button aus. Ohne Turniermodus sind die
Blätter nicht geschützt. Ist die Option **„Turniermodus nach jeder Aktion automatisch aktivieren“** eingeschaltet,
schaltet er sich auch im Training nach einer Aktion wie dem Auslosen von selbst ein.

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
7. **Auslosen** und das Blatt „Training Auslosung“ drucken oder über den [Webserver](#auslosung-auf-dem-monitor)
   auf einem Monitor zeigen.

Schritt 3 bis 5 sind freiwillig: Der Admin kann die Anwesenden auch direkt im Blatt „Teilnehmer“ abhaken.

Wer mitspielen soll, muss in der Spieler-Datenbank stehen. Fehlt jemand, wird er zuerst dort erfasst
(bei Vereinsspielern mit Mannschaft) und dann über **Spieler-DB: Meldungen übernehmen** dazugenommen.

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

## Start (neuer Trainingstag)

**PétTurnMngr → Training → Start (neuer Trainingstag)** (in der Toolbar: **Nächster Spieltag**) fragt nach dem Verein und seinen Mannschaften (Häkchenliste).
Beim ersten Mal sind alle Mannschaften angehakt; danach merkt sich das Dokument Verein und Auswahl. Ist unter
**Extras → Optionen → PétTurnMngr → Mein Verein** ein Verein eingetragen, ist er beim ersten
Mal vorausgewählt (siehe [Konfiguration](Konfiguration#mein-verein)). Ein neues Trainingsdokument übernimmt
außerdem die dort eingetragenen Bahnen des Platzes.

Der PTM baut daraus das Blatt **„Teilnehmer“** und kennzeichnet das Dokument als Trainingsdokument:

| Mannschaft | Vorname | Nachname | Anwesend | Formation |
|---|---|---|---|---|
| 1. Mannschaft | Hans | Müller | | |
| 1. Mannschaft | Petra | Klein | | |
| 2. Mannschaft | Anna | Weber | | |

- Verein und Datum der Vorbereitung stehen in der Kopfzeile beim Drucken, links das Logo von „Mein Verein“,
  falls eines hinterlegt ist (auch auf dem Blatt „Training Auslosung“).
- Sortiert nach Mannschaft, dann Nachname und Vorname. Gäste stehen am Ende.
- Vereinsspieler ohne Mannschaft kommen nicht ins Blatt; sie können als Gast dazukommen.
- Ausfüllen musst du nur **Mannschaft** (Auswahl, siehe
  [Spieler umsetzen](#spieler-umsetzen)), **Anwesend** (Auswahl „x“) und **Formation**; sie sind farbig
  hinterlegt; im [Turniermodus](#toolbar-und-turniermodus) lassen sich nur diese Zellen ändern. Vor- und
  Nachname kommen aus der Spieler-Datenbank. Steht derselbe Name zweimal im Blatt, wird
  er rot markiert.
- Eine ausgeblendete Spalte enthält die Nummer des Spielers in der Spieler-Datenbank.

Ruft man den Befehl in einem schon vorbereiteten Dokument erneut auf, beginnt nach einer Rückfrage ein
**neuer Trainingstag**: Der Stand wird frisch aus der Datenbank geholt, Anwesend, Formation und Gäste werden
geleert und die alte Auslosung gelöscht. Ein Dokument kann so die ganze Saison verwendet werden.

In einem Dokument mit einem Turnier (Supermêlée, Schweizer System, …) funktioniert der Befehl nicht.
Für das Training ist also ein eigenes Dokument nötig.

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

- Eine feste Formation hat **2 oder 3** anwesende Spieler. Sie wird bei der Auslosung nicht verändert.
- Die Nummern gelten **nur innerhalb einer Mannschaft**: Formation „1“ der 1. Mannschaft und Formation „1“
  der 2. Mannschaft sind zwei verschiedene Formationen. Jeder Spielführer kann also bei 1 anfangen.
- Haben mehr als 3 Anwesende dieselbe Nummer, wird die Formation sofort **rot**, und rechts neben der Tabelle
  steht in roter Schrift der Grund, z. B. „Formation 1: 4 Anwesende, höchstens 3“. Das Auslosen bricht in diesem
  Fall mit einer Meldung ab, die Mannschaft und Formation nennt.
- Ist von einer Formation nur ein Spieler da, wird er automatisch eingeteilt. Die Kurzbilanz weist
  darauf hin.

## Spielführer-Dateien

Damit nicht alle Spielführer am selben Laptop stehen müssen, bekommt jeder eine eigene Datei.

### Erstellen

**PétTurnMngr → Training → Spielführer-Dateien erstellen** fragt nach einem Ordner, zum Beispiel einem USB-Stick.
Dort entsteht für jede Mannschaft des Blatts „Teilnehmer“ eine Datei „Training – &lt;Mannschaft&gt;.ods“ mit
allen Spielern der Mannschaft. Für Gäste gibt es keine Datei.

Die Datei ist ein ganz normales Tabellendokument ohne Makros. Der Spielführer braucht dafür nur
LibreOffice oder Excel, aber **nicht** den Pétanque-Turnier-Manager. Sie sieht so aus:

| | | | |
|---|---|---|---|
| **Mannschaft:** | **1. Mannschaft** | | |
| Anwesend: x eintragen · Formation: gleiche Zahl = spielen zusammen (2 oder 3 Spieler) · fehlende Spieler bitte in der Spieler-DB erfassen lassen | | | |
| | | | |
| **Vorname** | **Nachname** | **Anwesend** | **Formation** |
| Hans | Müller | | |
| Petra | Klein | | |

Ausfüllen sollen die Spielführer nur „Anwesend“ (Auswahl „x“) und „Formation“. Ein geänderter Name wird beim
Einlesen nicht übernommen, sondern als unbekannt gemeldet. Liegen im Ordner
schon Dateien mit gleichem Namen, kommt eine Rückfrage. Bei „Nein“ wird keine einzige Datei geschrieben.

Die Datei kann der Spielführer an jedem Trainingstag wiederverwenden. Neu erstellen muss man sie nur, wenn
sich die Spieler der Mannschaft in der Datenbank geändert haben.

### Einlesen

**PétTurnMngr → Training → Spielführer-Dateien einlesen** öffnet eine Dateiauswahl; mehrere Dateien auf einmal
sind möglich (ODS und XLSX). Die Mannschaft wird an ihrem Namen erkannt. Für jede Datei gilt:

- Die Datei bestimmt **Anwesend und Formation ihrer Mannschaft**, so wie sie im Blatt „Teilnehmer“ steht.
- Wer erst nach dem Erstellen der Datei in die Mannschaft gekommen ist (umgesetzt oder als Gast übernommen),
  steht nicht in der Datei und **bleibt unverändert**.
- **Das Blatt hat Vorrang:** Ein Spieler, der inzwischen in eine andere Mannschaft umgesetzt wurde, wird aus der
  Datei seiner alten Mannschaft nicht übernommen. Die Meldung nennt ihn mit seiner neuen Mannschaft.
- **Namen, die es im Blatt nicht gibt, werden nicht übernommen.** Die Meldung nennt sie; diese Spieler müssen
  zuerst in der Spieler-Datenbank erfasst und der Mannschaft zugeordnet werden.
- Andere Mannschaften und die Gäste bleiben unverändert. Dieselbe Datei noch einmal einzulesen ändert nichts.
- Namen werden ohne Rücksicht auf Groß- und Kleinschreibung und Leerzeichen am Rand verglichen.

Übersprungen und in der Meldung genannt werden Dateien,

- die sich nicht öffnen lassen,
- in denen keine Mannschaft zu erkennen ist,
- deren Mannschaft es im Blatt „Teilnehmer“ nicht gibt,
- in denen ein Name doppelt vorkommt.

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

## Auslosen

**PétTurnMngr → Training → Auslosen** lost alle Anwesenden aus und erzeugt das Blatt **„Training Auslosung“**. Es sieht
aus wie eine Spielrunde im Supermêlée:

- eine Zeile pro Begegnung: **Bahn**, **Anwurf** (●, A oder B), die Spieler von Mannschaft A und von Mannschaft B,
- darunter eine **Kurzbilanz**, z. B. „37 Spieler · 14 Doubletten · 3 Tripletten“.

Bahnspalte, Anwurf und Farben stellst du wie bei den Turnieren unter **PétTurnMngr → Konfiguration** ein
(Bahnen: Standard „durchnummerieren“; „Anwurf auslosen“ ist ausgeschaltet, bis du es einschaltest). Den Bahnvorrat
eines neuen Trainingsdokuments übernimmt der PTM aus „Mein Verein“, sofern dort Bahnen eingetragen sind.

Ein anwesender Spieler, der nicht aus der Spieler-Datenbank stammt, bricht das Auslosen mit einer Meldung ab,
die die Zeile nennt.

Das Blatt kann direkt gedruckt werden. Erneutes Auslosen (auch über **Neu auslosen** in der Toolbar)
überschreibt die alte Auslosung nach einer Rückfrage, etwa wenn noch jemand dazukommt. Wer nach der Auslosung
kommt, lässt sich aber auch ohne neue Auslosung [nachtragen](#spieler-nach-der-auslosung-tauschen).

### Mehrere Spiele mit denselben Formationen

Es wird **einmal ausgelost**, gespielt werden danach mehrere Spiele: Die Formationen bleiben, nur die Gegner
wechseln. Wie viele Spiele es sind, stellst du unter **PétTurnMngr → Konfiguration** bei **Anzahl Spiele** ein
(1 bis 3, Standard 2).

- Jedes Spiel steht als eigener Block untereinander („Training – Datum · Spiel 1“, „… · Spiel 2“) und beginnt beim
  Drucken auf einer neuen Seite.
- Ab Spiel 2 spielt möglichst niemand noch einmal gegen denselben Gegner. Lässt sich das nicht vermeiden (etwa bei
  nur zwei Formationen), nennt die Kurzbilanz die Zahl der Begegnungen, die es in einem früheren Spiel schon gab.
- Geht die Zahl der Formationen nicht auf, hat in jedem Spiel möglichst eine andere Formation spielfrei.
- Bahnen und Anwurf werden für jedes Spiel neu vergeben.
- **Neu auslosen** lost immer den ganzen Tag neu aus, also Formationen und alle Spiele.

### Spieler nach der Auslosung tauschen

Die Formationen stehen in **Spiel 1**. Nur dort kannst du Spieler ändern; im Turniermodus sind alle anderen Zellen
des Blatts gegen versehentliches Überschreiben geschützt.

- Klicke in eine Spielerzelle von Spiel 1 und wähle einen Namen aus der Liste. Die Liste enthält alle Spieler des
  Blatts „Teilnehmer“. Einen Namen, der nicht darin steht, nimmt der PTM nach einer Warnung trotzdem an.
- Spiel 2 und Spiel 3 übernehmen die Änderung automatisch, denn dort stehen dieselben Formationen.
- Steht ein Spieler doppelt in Spiel 1, werden beide Zellen **rot**.
- Unter der Kurzbilanz steht **„Nicht eingeteilt: …“**, solange ein anwesender Spieler in keiner Formation steht.
- **Kommt jemand später**, setze ihn im Blatt „Teilnehmer“ auf anwesend und trage ihn in Spiel 1 in die freie dritte
  Zelle einer Doublette ein. Daraus wird dann eine Triplette.

### Auslosung auf dem Monitor

Über den [Webserver](Webserver) lässt sich die Auslosung im Vereinsheim auf einem Monitor zeigen. Wähle als
Tabelle **„Training Auslosung“**. Eine Monitor-Einstellung aus dem Turnierbetrieb mit **„Aktuelle Spielrunde“**
zeigt im Training ebenfalls die Auslosung, ohne dass du etwas umstellen musst. Angezeigt wird das ganze Blatt mit
allen Spielen untereinander; passt es nicht auf den Bildschirm, hilft ein kleinerer **Zoom** in der
Webserver-Konfiguration. Das Blatt „Teilnehmer“ wird nicht angezeigt.

### Lieblingsbahnen

Haben die Vereinsmannschaften [Lieblingsbahnen](#vereinsmannschaften-in-der-spieler-datenbank), vergibt der PTM
die Bahnen so:

- In **Spiel 1** (und Spiel 3) bekommt eine Begegnung bevorzugt eine freie Bahn aus dem Bereich der Mannschaft A,
  in **Spiel 2** aus dem der Mannschaft B. Ist dort keine frei, eine aus dem Bereich der anderen Mannschaft.
- Die übrigen Begegnungen bekommen die restlichen Bahnen, aufsteigend oder zufällig wie eingestellt.
- Gesperrte Bahnen bleiben gesperrt. Gäste haben keine Lieblingsbahnen.
- Das gilt nur, wenn der PTM die Bahnen vergibt (Bahnspalte „durchnummerieren“ oder „zufällig“). Die
  Lieblingsbahnen liest der PTM beim Auslosen aus der Spieler-Datenbank; Änderungen gelten also sofort.

### Nach welchen Regeln wird ausgelost?

1. **Doubletten haben Vorrang.** Tripletten gibt es nur, wenn es sonst nicht aufgeht.
2. **Formationen innerhalb einer Mannschaft:** Die Spieler einer Mannschaft spielen zusammen.
   Feste Formationen bleiben unverändert.
3. **Gäste füllen auf:** Hat eine Mannschaft eine ungerade Zahl Spieler, bekommt sie zuerst einen Gast.
   Die übrigen Gäste bilden eigene Formationen.
4. **Niemand bleibt übrig:** Bleibt ein Einzelner, macht er eine Doublette zur Triplette, bevorzugt in
   seiner Mannschaft. Gibt es keine Doublette, gibt eine Triplette einen Spieler an ihn ab. Gibt es nur feste
   Formationen, kommt er zu einer festen Doublette dazu; ist die einzige Formation eine feste Triplette, werden
   daraus mit ihm zwei Doubletten. Die Kurzbilanz nennt das. Geht die Zahl der Formationen nicht auf, werden aus
   einer Doublette zwei Tripletten, die dann gegeneinander spielen.
5. **Gegner:** Tripletten spielen bevorzugt gegen Tripletten. Danach wird möglichst gegen eine Formation
   aus einer **anderen Mannschaft** gelost.
6. **Doublette gegen Triplette** gibt es nur als Notlösung. Die Kurzbilanz nennt solche Spiele, ebenso
   Spiele zweier Formationen derselben Mannschaft, wenn sich das nicht vermeiden lässt.
7. **Ab dem zweiten Spiel** gilt zuerst: kein Gegner aus einem früheren Spiel. Danach gelten die Regeln 5 und 6.

### Sonderfälle

- Es müssen mindestens **4 Spieler** anwesend sein. Bei 5 Spielern gibt es ein Spiel Doublette gegen
  Triplette.
- Bei genau **7 Anwesenden** geht es rechnerisch nicht auf: Zwei Formationen fassen höchstens 6 Spieler,
  vier Formationen brauchen mindestens 8. Dann gibt es ein Spiel Doublette gegen Triplette, und eine
  Doublette hat spielfrei.
- Gibt es nur feste Formationen und ist ihre Zahl ungerade, hat eine Formation spielfrei. Ausnahme: Eine
  einzige feste Triplette und ein weiterer Spieler spielen als zwei Doubletten.

## Geplant für später

- Anmeldung der Spielführer am Handy über [PTM-Online](PTM-Online)
- „Wer gegen wen“ selbst festlegen
- Besonders wichtige Spiele hervorheben
