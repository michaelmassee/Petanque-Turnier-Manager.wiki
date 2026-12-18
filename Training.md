# Training

## Was ist Training?

**Training** stellt für den Trainingsabend im Verein Spiele zusammen. Es ist ausdrücklich **kein
Turnier**: Es gibt keine Ergebnisse, keine Tabelle und keine Rangliste. Ziel ist, dass alle Anwesenden
mitspielen und die Spielführer ausprobieren können, wer mit wem gut harmoniert.

Gedacht ist es für Vereine mit mehreren Mannschaften im Ligabetrieb, zu deren Training auch Gastbouler
kommen. Die Idee stammt aus [Issue #47](https://github.com/michaelmassee/Petanque-Turnier-Manager/issues/47).

Alle Befehle stehen im Menü **PétTurnMngr → Training**, unter den Turniersystemen. Ein zusätzliches Plugin
ist nicht nötig. In der Toolbar startet **Weiter** bzw. **Neu auslosen** die Auslosung; über den Start-Button
in einem leeren Dokument lässt sich Training wie ein Turnier auswählen.

## Ablauf

Alle Stammdaten stehen in der **Spieler-Datenbank** des PTM. Das Trainingsdokument enthält nur den
Trainingstag.

1. Einmalig in der Spieler-Datenbank: Vereinsmannschaften anlegen und die Spieler zuordnen
   (siehe [unten](#vereinsmannschaften-in-der-spieler-datenbank)).
2. **Start (neuer Trainingstag)**: Der PTM holt die Mannschaften mit ihren Spielern ins Blatt „Teilnehmer“.
3. **Spielführer-Dateien erstellen**, zum Beispiel auf einen USB-Stick.
4. Jeder Spielführer trägt in seiner Datei ein, wer da ist und wer zusammen spielen soll, und gibt sie zurück.
5. **Spielführer-Dateien einlesen**.
6. Gäste über den Toolbar-Button **Spieler-DB: Meldungen übernehmen** dazunehmen.
7. **Auslosen** und das Blatt „Training Auslosung“ drucken.

Schritt 3 bis 5 sind freiwillig: Der Admin kann die Anwesenden auch direkt im Blatt „Teilnehmer“ abhaken.

Wer mitspielen soll, muss in der Spieler-Datenbank stehen. Fehlt jemand, wird er zuerst dort erfasst
(bei Vereinsspielern mit Mannschaft) und dann neu vorbereitet oder als Gast übernommen.

## Vereinsmannschaften in der Spieler-Datenbank

**PétTurnMngr → Spieler-DB → Vereinsmannschaften** verwaltet die Mannschaften eines Vereins: oben den Verein
wählen, dann Mannschaften anlegen, umbenennen oder löschen.

- Jede Mannschaft gehört zu genau einem Verein. Der Name darf in einem Verein nur einmal vorkommen; zwei
  Vereine dürfen gleich benannte Mannschaften haben.
- Ein Spieler gehört zu **höchstens einer** Mannschaft, und zwar nur zu einer seines eigenen Vereins. Die
  Mannschaft wählt man beim Erfassen oder Bearbeiten eines Spielers aus; die Auswahl zeigt nur die
  Mannschaften des eingetragenen Vereins.
- Wechselt ein Spieler den Verein, verliert er seine Mannschaft. Der Dialog weist darauf hin.
- Wird eine Mannschaft gelöscht, bleiben ihre Spieler erhalten, nur ohne Mannschaft. Vorher kommt eine
  Rückfrage. Ein Verein mit Mannschaften lässt sich erst löschen, wenn seine Mannschaften gelöscht sind.
- Die Spielersuche hat einen Filter **Mannschaft**; ist eine Mannschaft gewählt und das Suchfeld leer, zeigt
  die Liste alle ihre Spieler.
- Export und Import im JSON-Format sowie die Datensicherung nehmen die Mannschaften mit. CSV und Calc-Export
  enthalten sie nicht. Die Web-Ansicht zeigt die Mannschaft als Spalte und als Filter.

## Start (neuer Trainingstag)

**PétTurnMngr → Training → Start (neuer Trainingstag)** fragt nach dem Verein und seinen Mannschaften (Häkchenliste).
Beim ersten Mal sind alle Mannschaften angehakt; danach merkt sich das Dokument Verein und Auswahl.

Der PTM baut daraus das Blatt **„Teilnehmer“** und kennzeichnet das Dokument als Trainingsdokument:

| Mannschaft | Vorname | Nachname | Anwesend | Formation |
|---|---|---|---|---|
| 1. Mannschaft | Hans | Müller | | |
| 1. Mannschaft | Petra | Klein | | |
| 2. Mannschaft | Anna | Weber | | |

- Verein und Datum der Vorbereitung stehen in der Kopfzeile beim Drucken.
- Sortiert nach Mannschaft, dann Nachname und Vorname. Gäste stehen am Ende.
- Vereinsspieler ohne Mannschaft kommen nicht ins Blatt; sie können als Gast dazukommen.
- Das Blatt ist **geschützt** (ohne Passwort). Ausfüllen lassen sich nur **Anwesend** (Auswahl „x“) und
  **Formation**; beide sind farbig hinterlegt. Mannschaft, Vor- und Nachname kommen aus der Spieler-Datenbank.
  Steht derselbe Name zweimal im Blatt, wird er rot markiert.
- Eine ausgeblendete Spalte enthält die Nummer des Spielers in der Spieler-Datenbank.

Ruft man den Befehl in einem schon vorbereiteten Dokument erneut auf, beginnt nach einer Rückfrage ein
**neuer Trainingstag**: Der Stand wird frisch aus der Datenbank geholt, Anwesend, Formation und Gäste werden
geleert und die alte Auslosung gelöscht. Ein Dokument kann so die ganze Saison verwendet werden.

In einem Dokument mit einem Turnier (Supermêlée, Schweizer System, …) funktioniert der Befehl nicht.
Für das Training ist also ein eigenes Dokument nötig.

## Feste Formationen

Möchte ein Spielführer eine bestimmte Doublette oder Triplette testen, gibt er den Spielern dieselbe
Zahl in der Spalte „Formation“.

- Eine feste Formation hat **2 oder 3** anwesende Spieler. Sie wird bei der Auslosung nicht verändert.
- Die Nummern gelten **nur innerhalb einer Mannschaft**: Formation „1“ der 1. Mannschaft und Formation „1“
  der 2. Mannschaft sind zwei verschiedene Formationen. Jeder Spielführer kann also bei 1 anfangen.
- Haben mehr als 3 Anwesende dieselbe Nummer, wird die Formation sofort **rot**, und die Spalte **Hinweis**
  nennt den Grund, z. B. „Formation 1: 4 Anwesende, höchstens 3“. Das Auslosen bricht in diesem Fall mit
  einer Meldung ab, die Mannschaft und Formation nennt.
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

Die Namen sind gesperrt; ausfüllen lassen sich nur „Anwesend“ (Auswahl „x“) und „Formation“. Liegen im Ordner
schon Dateien mit gleichem Namen, kommt eine Rückfrage. Bei „Nein“ wird keine einzige Datei geschrieben.

Die Datei kann der Spielführer an jedem Trainingstag wiederverwenden. Neu erstellen muss man sie nur, wenn
sich die Spieler der Mannschaft in der Datenbank geändert haben.

### Einlesen

**PétTurnMngr → Training → Spielführer-Dateien einlesen** öffnet eine Dateiauswahl; mehrere Dateien auf einmal
sind möglich (ODS und XLSX). Die Mannschaft wird an ihrem Namen erkannt. Für jede Datei gilt:

- Die Datei bestimmt **Anwesend und Formation ihrer Mannschaft**. Wer in der Datei fehlt, gilt als nicht
  anwesend.
- **Namen, die es in der Mannschaft nicht gibt, werden nicht übernommen.** Die Meldung nennt sie; diese
  Spieler müssen zuerst in der Spieler-Datenbank erfasst und der Mannschaft zugeordnet werden.
- Andere Mannschaften und die Gäste bleiben unverändert. Dieselbe Datei noch einmal einzulesen ändert nichts.
- Namen werden ohne Rücksicht auf Groß- und Kleinschreibung und Leerzeichen am Rand verglichen.

Übersprungen und in der Meldung genannt werden Dateien,

- die sich nicht öffnen lassen,
- in denen keine Mannschaft zu erkennen ist,
- deren Mannschaft es im Blatt „Teilnehmer“ nicht gibt,
- in denen ein Name doppelt vorkommt.

## Gäste

Gäste kommen nur aus der Spieler-Datenbank: Im Trainingsdokument öffnet der Toolbar-Button
**Spieler-DB: Meldungen übernehmen** die Spielersuche mit dem Ziel „Teilnehmer (Training)“.

- Doppelklick oder Button merkt einen Spieler vor; eingetragen wird beim Schließen in einem Rutsch, und zwar
  gleich als **anwesend**.
- Steht seine Mannschaft im Blatt „Teilnehmer“, kommt er dorthin (z. B. ein Spieler, der nach dem Vorbereiten
  in der Datenbank ergänzt wurde), sonst ist er **Gast**. So lassen sich beliebige Spieler übernehmen, auch aus
  anderen Vereinen oder Vereinsmitglieder ohne Mannschaft.
- Steht der Spieler schon im Blatt, wird er nur auf anwesend gesetzt.
- In die Datenbank zurückgeschrieben wird nichts.

## Auslosen

**PétTurnMngr → Training → Auslosen** lost alle Anwesenden aus und erzeugt das Blatt **„Training Auslosung“**. Es sieht
aus wie eine Spielrunde im Supermêlée:

- eine Zeile pro Spiel: **Bahn**, **Anwurf** (●, A oder B), die Spieler von Mannschaft A und von Mannschaft B,
- darunter eine **Kurzbilanz**, z. B. „37 Spieler · 14 Doubletten · 3 Tripletten“.

Bahnspalte, Anwurf und Farben stellst du wie bei den Turnieren unter **PTM → Konfiguration** ein
(Bahnen: Standard „durchnummerieren“; „Anwurf auslosen“ ist ausgeschaltet, bis du es einschaltest).

Ein anwesender Spieler, der nicht aus der Spieler-Datenbank stammt, bricht das Auslosen mit einer Meldung ab,
die die Zeile nennt.

Das Blatt kann direkt gedruckt werden. Erneutes Auslosen
überschreibt die alte Auslosung nach einer Rückfrage, etwa wenn noch jemand dazukommt.

### Nach welchen Regeln wird ausgelost?

1. **Doubletten haben Vorrang.** Tripletten gibt es nur, wenn es sonst nicht aufgeht.
2. **Formationen innerhalb einer Mannschaft:** Die Spieler einer Mannschaft spielen zusammen.
   Feste Formationen bleiben unverändert.
3. **Gäste füllen auf:** Hat eine Mannschaft eine ungerade Zahl Spieler, bekommt sie zuerst einen Gast.
   Die übrigen Gäste bilden eigene Formationen.
4. **Niemand bleibt übrig:** Bleibt ein Einzelner, macht er eine Doublette zur Triplette, bevorzugt in
   seiner Mannschaft. Gibt es keine Doublette, gibt eine Triplette einen Spieler an ihn ab. Gibt es nur feste
   Formationen, kommt er zu einer festen Doublette dazu; ist die einzige Formation eine feste Triplette, werden
   daraus mit ihm zwei Doubletten. Die Kurzbilanz nennt das. Geht die Zahl der Formationen nicht auf, werden aus einer Doublette zwei Tripletten,
   die dann gegeneinander spielen.
5. **Gegner:** Tripletten spielen bevorzugt gegen Tripletten. Danach wird möglichst gegen eine Formation
   aus einer **anderen Mannschaft** gelost.
6. **Doublette gegen Triplette** gibt es nur als Notlösung. Die Kurzbilanz nennt solche Spiele, ebenso
   Spiele zweier Formationen derselben Mannschaft, wenn sich das nicht vermeiden lässt.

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
- Anzeige der Auslosung auf einem Monitor über den [Webserver](Webserver)
- Lieblingsbahnen der Mannschaften
- Spieler nach der Auslosung verschieben, „wer gegen wen“ selbst festlegen
- Besonders wichtige Spiele hervorheben
