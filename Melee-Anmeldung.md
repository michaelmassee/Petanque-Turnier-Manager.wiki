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

## Voraussetzung: passende Meldeliste-Formation

Die Mêlée-Anmeldung ist nur bei den Formationen **Doublette** oder **Triplette** sinnvoll und daher
auch nur dann nutzbar:

- Bei **Tête** ist jeder Einzelspieler bereits sein eigenes Team – eine Vorstufe ergäbe keinen Sinn.
- Bei **Nur Teamname** werden ganze Teams am Stück gemeldet, ebenfalls ohne Einzelspieler-Erfassung.

Passt die eingestellte Formation nicht, bleibt die Option im Konfigurationsdialog zwar sichtbar,
aber ausgegraut.

## Aktivieren und konfigurieren

Im Konfigurationsblatt des jeweiligen Turniersystems, Abschnitt „Meldelisten und Teilnehmerlisten":

| Option | Typ | Standard | Bedeutung |
|---|---|---|---|
| Mêlée Anmeldung | Ja/Nein | Nein | Hauptschalter. Schaltet die beiden Mêlée-Menüpunkte frei und aktiviert die kombinierte Anzeige in Check-in-Liste und Turnier-Startseite. |

Eine eigene Team-Größen-Option gibt es nicht: Die Team-Größe ergibt sich beim Übernehmen
automatisch aus der im Turnier eingestellten **Meldeliste Formation** (Doublette → 2er-Teams,
Triplette → 3er-Teams) – siehe [Die Teambildung im Detail](#die-teambildung-im-detail) unten.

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

1. Im Konfigurationsdialog des Turniersystems **Mêlée Anmeldung** aktivieren.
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

## Die Teambildung im Detail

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

**Setzpositionen:** Enthält die zu mischende Gruppe Spieler mit identischer SP > 0, mischt PTM bis zu
200 Mal neu, um eine Verteilung ohne SP-Konflikt im selben Team zu finden. Das gebildete Team erhält
als eigene Setzposition die niedrigste SP > 0 seiner Mitglieder, sodass die SP-Logik der Meldeliste
(z. B. bei der Auslosung von Runde 1) unverändert weiterwirkt. Ist die SP-Bedingung fachlich gar nicht
erfüllbar (z. B. alle Spieler mit derselben SP), gibt PTM nach 200 Versuchen auf und verwendet die
letzte Verteilung – die Übernahme schlägt bewusst nie hart fehl.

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
