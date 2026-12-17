# PTM-Training

## Was ist PTM-Training?

**PTM-Training** stellt für den Trainingsabend im Verein Spiele zusammen. Es ist ausdrücklich **kein
Turnier**: Es gibt keine Ergebnisse, keine Tabelle und keine Rangliste. Ziel ist, dass alle Anwesenden
mitspielen und die Spielführer ausprobieren können, wer mit wem gut harmoniert.

Gedacht ist es für Vereine mit mehreren Mannschaften im Ligabetrieb, zu deren Training auch Gastbouler
kommen. Die Idee stammt aus [Issue #47](https://github.com/michaelmassee/Petanque-Turnier-Manager/issues/47).

Alle Befehle stehen im eigenen Menü **PTM-Training** in der Menüleiste von LibreOffice Calc, direkt
neben dem Menü **PétTurnMngr**. Ein zusätzliches Plugin ist nicht nötig.

## Ablauf am Trainingstag

1. Einmalig: **Stammspieler anlegen**, die Mannschaften im Blatt „Mannschaften“ und alle Vereinsspieler im
   Blatt „Stammspieler“ eintragen – von Hand oder [aus der Spieler-Datenbank](#spieler-aus-der-spieler-datenbank-übernehmen).
2. **Spielführer-Dateien erstellen**, zum Beispiel auf einen USB-Stick.
3. Jeder Spielführer trägt in seiner Datei ein, wer da ist, und gibt sie zurück.
4. **Spielführer-Dateien einlesen**.
5. **Auslosen** und das Blatt „Training Auslosung“ drucken.

Schritt 2 bis 4 sind freiwillig: Der Admin kann die Anwesenden auch direkt im Blatt „Stammspieler“
abhaken.

## Das Blatt „Mannschaften“

Hier stehen alle Mannschaften des Vereins, eine pro Zeile:

| Nr | Mannschaft |
|---|---|
| | Gast |
| 1 | 1. Mannschaft |
| 2 | 2. Mannschaft |

- Die erste Zeile ist immer **„Gast“** (grau, ohne Nummer). Der PTM stellt sie wieder her, falls sie gelöscht
  oder überschrieben wurde; eine dort eingetragene Mannschaft rückt ans Ende der Liste.
- Eine neue Mannschaft trägt man einfach in die nächste freie Zeile der Spalte „Mannschaft“ ein. Sie ist sofort
  im Blatt „Stammspieler“ wählbar. Die **Nummer** vergibt der PTM wie in der Meldeliste, sobald man auf ein
  anderes Blatt wechselt, spätestens beim nächsten Befehl aus dem Menü PTM-Training.
- Die Nummer ist reine Anzeige und kann nicht von Hand geändert werden. Steht dieselbe Nummer zweimal da,
  bekommt die untere Mannschaft automatisch die nächste freie.
- In der Nr-Zelle steckt unsichtbar eine feste Kennung der Mannschaft. Daran erkennt der PTM die Mannschaft
  auch nach einer Umbenennung wieder und ordnet Spielführer-Dateien richtig zu. Die Zeilen dürfen sortiert
  werden, die Kennung wandert mit.
- **Umbenennen** ist erlaubt: Sobald man das Blatt verlässt, wird der neue Name automatisch in alle
  Spielerzeilen dieser Mannschaft übernommen.
- Jeder Mannschaftsname darf nur einmal vorkommen. Ein doppelter Name wird sofort **rot** markiert; solange er
  da ist, vergibt der PTM keine Nummern, und die Befehle aus dem Menü PTM-Training brechen mit einer Meldung ab,
  die die Zeile nennt.
- Wie in der Meldeliste sind die Felder, in die man etwas eintragen soll, **farbig hinterlegt** (hier die
  Mannschaftsnamen). Nr-Spalte und Gast-Zeile sind nicht hinterlegt.

## Das Blatt „Stammspieler“

Das Blatt enthält alle Spieler des Vereins. Es wird einmal angelegt, bleibt die ganze Saison bestehen
und wird an jedem Trainingstag nur aktualisiert.

**PTM-Training → Stammspieler anlegen** legt in einem leeren Dokument die Blätter „Mannschaften“ und
„Stammspieler“ an und kennzeichnet das Dokument als Trainingsdokument. Gibt es die Blätter schon, werden sie
nicht überschrieben; fehlende Teile werden ergänzt.
In einem Dokument mit einem Turnier (Supermêlée, Schweizer System, …) funktioniert der Befehl nicht.
Für das Training ist also ein eigenes Dokument nötig.

| Mannschaft | Name | Anwesend | Formation |
|---|---|---|---|
| 1. Mannschaft | Hans Müller | x | 1 |
| 1. Mannschaft | Petra Klein | x | 1 |
| 1. Mannschaft | Klaus Groß | | |
| 2. Mannschaft | Anna Weber | x | |
| Gast | Gerd Gast | x | |

| Spalte | Bedeutung |
|---|---|
| Mannschaft | **Auswahlliste** aus dem Blatt „Mannschaften“. Andere Werte lehnt Calc ab. Steht hier **„Gast“ oder nichts**, gilt die Person als Gastbouler. |
| Name | Jeder Name darf nur **einmal** vorkommen. Ein doppelter Name wird sofort **rot** markiert und bricht Auslosen und Einlesen mit einer Meldung ab, die die Zeile nennt – die Spieler wären sonst nicht zu unterscheiden. |
| Anwesend | **Auswahl „x“**: spielt heute mit. Leer heißt: nicht da. Andere Werte lehnt Calc ab. |
| Formation | Optional. Spieler **derselben Mannschaft** mit gleichem Eintrag (z. B. „1“) spielen zusammen, siehe [Feste Formationen](#feste-formationen). Leer heißt: wird automatisch eingeteilt. |

Alle vier Spalten sind wie in der Meldeliste als Eingabefelder farbig hinterlegt. Neue Spieler und Gäste trägt
man jederzeit einfach unten an. Eine neue Mannschaft gehört zuerst ins Blatt
„Mannschaften“.

## Spieler aus der Spieler-Datenbank übernehmen

Wer seine Vereinsspieler schon in der Spieler-Datenbank des PTM pflegt, muss sie nicht noch einmal abtippen.

### Vereinsmannschaften in der Spieler-Datenbank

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

### Übernehmen

Im Trainingsdokument öffnet der Toolbar-Button **Spieler-DB: Meldungen übernehmen** die bekannte
Spielersuche, hier mit dem Ziel „Stammspieler (Training)“.

- **Ganze Mannschaft übernehmen**: Im Filter „Mannschaft“ die Mannschaft wählen und den Button klicken. Gibt
  es die Mannschaft im Blatt „Mannschaften“ noch nicht, wird sie angelegt; alle ihre Spieler kommen in diese
  Mannschaft.
- **Einzelne Spieler** (Doppelklick oder Button): Steht die Mannschaft des Spielers im Blatt „Mannschaften“,
  kommt er in diese Mannschaft, sonst ist er **Gast**. So lassen sich beliebige Gäste übernehmen, auch Spieler
  anderer Vereine oder Vereinsmitglieder, die in keiner Mannschaft spielen.
- Die Spieler werden im Dialog nur **vorgemerkt**. Eingetragen werden sie beim Schließen in einem Rutsch;
  danach zeigt eine Meldung, wie viele Mannschaften und Spieler neu sind.
- Steht ein Name schon im Blatt „Stammspieler“, legt der PTM ihn nicht doppelt an. Er übernimmt nur die
  Mannschaft aus der Datenbank, falls es diese im Blatt gibt; Anwesend bleibt, die Formation wird bei einem
  Mannschaftswechsel geleert. Zum Gast wird ein vorhandener Spieler dabei nie.
- Spieler, die nicht übernommen werden – Gäste, von Hand eingetragene oder über Spielführer-Dateien
  angehängte –, bleiben unverändert. Erneutes Übernehmen ändert nichts.
- In die Datenbank zurückgeschrieben wird nichts.

## Feste Formationen

Möchte ein Spielführer eine bestimmte Doublette oder Triplette testen, gibt er den Spielern dieselbe
Zahl in der Spalte „Formation“.

- Eine feste Formation hat **2 oder 3** anwesende Spieler. Sie wird bei der Auslosung nicht verändert und
  im Auslosungsblatt mit **★** markiert.
- Die Nummern gelten **nur innerhalb einer Mannschaft**: Formation „1“ der 1. Mannschaft und Formation „1“
  der 2. Mannschaft sind zwei verschiedene Formationen. Jeder Spielführer kann also bei 1 anfangen.
- Haben mehr als 3 Anwesende dieselbe Nummer, bricht das Auslosen mit einer Meldung ab, die Mannschaft
  und Formation nennt.
- Ist von einer Formation nur ein Spieler da, wird er automatisch eingeteilt. Die Kurzbilanz weist
  darauf hin.

## Spielführer-Dateien

Damit nicht alle Spielführer am selben Laptop stehen müssen, bekommt jeder eine eigene Datei.

### Erstellen

**PTM-Training → Spielführer-Dateien erstellen** fragt nach einem Ordner, zum Beispiel einem USB-Stick.
Dort entsteht für jede Mannschaft des Blatts „Mannschaften“ eine Datei „Training – &lt;Mannschaft&gt;.ods“ mit
allen Spielern der Mannschaft – auch für eine Mannschaft ohne Spieler, deren Spielführer sie dann selbst
einträgt. Für Gäste gibt es keine Datei, die pflegt der Admin selbst.

Die Datei ist ein ganz normales Tabellendokument ohne Makros. Der Spielführer braucht dafür nur
LibreOffice oder Excel, aber **nicht** den Pétanque-Turnier-Manager. Sie sieht so aus:

| | | |
|---|---|---|
| **Mannschaft:** | **1. Mannschaft** | |
| Anwesend: x eintragen · Formation: gleiche Zahl = spielen zusammen (2 oder 3 Spieler) · neue Spieler unten anfügen | | |
| | | |
| **Name** | **Anwesend** | **Formation** |
| Hans Müller | | |
| Petra Klein | | |

„Anwesend“ und „Formation“ sind beim Erstellen leer und farbig hinterlegt; „Anwesend“ ist auch hier eine Auswahl
mit „x“. Unter den Spielern sind einige leere Zeilen für neue Spieler vorbereitet. Die Datei
trägt unsichtbar die Kennung der Mannschaft. Liegen im Ordner schon Dateien mit gleichem Namen,
kommt eine Rückfrage. Bei „Nein“ wird keine einzige Datei geschrieben.

Die Datei kann der Spielführer behalten und an jedem Trainingstag wiederverwenden. Neu erstellen muss man
sie nur, wenn sich die Stammspieler geändert haben.

### Ausfüllen

Der Spielführer trägt bei jedem anwesenden Spieler ein „x“ ein, vergibt bei Bedarf Formationsnummern,
fügt neue Spieler unten an und speichert. Dateiname und die Zeile „Mannschaft:“ spielen fürs Einlesen keine
Rolle.

### Einlesen

**PTM-Training → Spielführer-Dateien einlesen** öffnet eine Dateiauswahl; mehrere Dateien auf einmal
sind möglich (ODS und XLSX). Die Mannschaft wird an der Kennung in der Datei erkannt – auch wenn sie
inzwischen umbenannt wurde. Fehlt die Kennung, zählt der Mannschaftsname. Für jede Datei gilt:

- Die Datei bestimmt **Anwesend und Formation ihrer Mannschaft**. Die bisherigen Einträge dieser
  Mannschaft werden ersetzt.
- **Neue Namen** werden als Stammspieler dieser Mannschaft angehängt.
- Wer in der Datei **fehlt**, gilt als nicht anwesend, bleibt aber im Blatt „Stammspieler“ stehen. Es wird
  nie jemand gelöscht.
- Andere Mannschaften und die Gäste bleiben unverändert.
- Namen werden ohne Rücksicht auf Groß- und Kleinschreibung und Leerzeichen am Rand verglichen.
- Dieselbe Datei noch einmal einzulesen ändert nichts.

Am Ende zeigt eine Meldung, wie viele Dateien eingelesen wurden, wie viele Spieler anwesend sind und wie
viele neu dazugekommen sind. Übersprungen und in der Meldung genannt werden Dateien,

- die sich nicht öffnen lassen,
- in denen keine Mannschaft zu erkennen ist,
- deren Mannschaft es im Blatt „Mannschaften“ nicht gibt,
- in denen ein Name doppelt vorkommt.

## Auslosen

**PTM-Training → Auslosen** lost alle Anwesenden aus und erzeugt das Blatt **„Training Auslosung“**:

- oben Datum und eine **Kurzbilanz**, z. B. „37 Spieler · 14 Doubletten · 3 Tripletten“,
- darunter eine Zeile pro Spiel: Spiel-Nr., Mannschaft und Spieler der einen Formation, „gegen“,
  Mannschaft und Spieler der anderen Formation.

Das Blatt ist für **A4 quer** eingerichtet und kann direkt gedruckt werden. Erneutes Auslosen
überschreibt die alte Auslosung nach einer Rückfrage, etwa wenn noch jemand dazukommt.

### Nach welchen Regeln wird ausgelost?

1. **Doubletten haben Vorrang.** Tripletten gibt es nur, wenn es sonst nicht aufgeht.
2. **Formationen innerhalb einer Mannschaft:** Die Spieler einer Mannschaft spielen zusammen.
   Feste Formationen bleiben unverändert.
3. **Gäste füllen auf:** Hat eine Mannschaft eine ungerade Zahl Spieler, bekommt sie zuerst einen Gast.
   Die übrigen Gäste bilden eigene Formationen.
4. **Niemand bleibt übrig:** Bleibt ein Einzelner, macht er eine Doublette zur Triplette, bevorzugt in
   seiner Mannschaft. Geht die Zahl der Formationen nicht auf, werden aus einer Doublette zwei Tripletten,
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
- Gibt es nur feste Formationen und ist ihre Zahl ungerade, hat eine Formation spielfrei.

## Für den nächsten Trainingstag

Einen Befehl „Neuer Trainingstag“ gibt es noch nicht. Die Häkchen im Blatt „Stammspieler“ löscht man von
Hand. Werden die Spielführer-Dateien wieder eingelesen, überschreiben sie Anwesend und Formation ihrer
Mannschaft ohnehin. Die Häkchen der Gäste leert der Admin selbst.

## Geplant für später

- Anmeldung der Spielführer am Handy über [PTM-Online](PTM-Online)
- Anzeige der Auslosung auf einem Monitor über den [Webserver](Webserver)
- Lieblingsbahnen der Mannschaften
- Spieler nach der Auslosung verschieben, „wer gegen wen“ selbst festlegen
- Besonders wichtige Spiele hervorheben
