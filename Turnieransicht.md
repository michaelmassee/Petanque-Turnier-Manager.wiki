# Turnieransicht (Kiosk-Modus)

## Überblick

Die **Turnieransicht** (auch Kiosk-Modus) ist **nicht für die Darstellung/Präsentation** des Dokuments gedacht, sondern für die **vereinfachte Ergebnis-Erfassung durch Laien**. Sie blendet alle Standard-LibreOffice-Bedienelemente aus und zeigt ausschließlich das Turnierdokument mit der PTM-Toolbar — so kann z. B. ein Teilnehmer oder Schiedsrichter an einem Erfassungs-PC Ergebnisse eintragen, ohne sich in Calc-Menüs oder -Symbolleisten zu verirren.

Freigegeben sind ausschließlich die für die Erfassung benötigten Zellen (z. B. Ergebnisspalten); alle übrigen Zellen und nicht benötigten Calc-Funktionen sind gesperrt bzw. ausgeblendet. Die PTM-Sidebar bleibt eingeblendet. Der Blattschutz wird automatisch aktiviert, damit außerhalb der freigegebenen Felder keine Daten versehentlich verändert werden können.

## Aktivieren und Deaktivieren

Die Turnieransicht wird über die **PTM-Toolbar** oder das Menü **PétTurnMngr** ein- und ausgeschaltet:

| Zugang | Beschreibung |
|---|---|
| Toolbar-Schaltfläche „Turnieransicht" | Ein/Aus-Schalter in der PTM-Toolbar |
| Menü → PétTurnMngr → Turnieransicht | Derselbe Befehl über das Menü |

Der Zustand (aktiv / inaktiv) wird **im Dokument gespeichert**. Beim nächsten Öffnen der Datei wird die Turnieransicht automatisch wieder aktiviert, wenn sie beim Speichern aktiv war.

## Was wird ausgeblendet?

| LibreOffice-Element | Im Kiosk-Modus |
|---|---|
| Menüleiste | Ausgeblendet |
| Standard-Toolbar | Ausgeblendet |
| Format-Toolbar | Ausgeblendet |
| Statusleiste | Ausgeblendet |
| Eingabe-/Rechenleiste | Ausgeblendet |
| **PTM-Toolbar** | **Sichtbar** |
| **PTM-Sidebar** | **Sichtbar** |

## Blattschutz

Beim Aktivieren der Turnieransicht wird der Blattschutz für das aktive Turniersystem automatisch gesetzt. Dadurch können Teilnehmer beim Erfassen der Ergebnisse keine anderen Daten versehentlich überschreiben. Beim Deaktivieren wird der Blattschutz wieder aufgehoben, damit die Turnierverwaltung weiterarbeiten kann.

Der Blattschutz wird systemspezifisch über die `BlattschutzRegistry` gesteuert — jedes Turniersystem definiert seine eigenen editierbaren Bereiche (z. B. Ergebnisspalten).

## Sicher arbeiten im laufenden Turnier

In den PTM-Tabellen stehen außerhalb der vorgesehenen Eingabefelder häufig Formeln und interne Daten. Sie werden für Paarungen, Ranglisten und die weitere Turnierverwaltung benötigt. Deshalb gilt: **Nur die farblich hervorgehobenen Eingabefelder bearbeiten.** Änderungen an anderen Zellen können dazu führen, dass einzelne Turnierfunktionen oder Berechnungen nicht mehr richtig arbeiten.

Für die Ergebniserfassung während eines laufenden Turniers sollte deshalb immer die **Turnieransicht** eingeschaltet sein. Sie sperrt alle nicht freigegebenen Bereiche und lässt nur die für das jeweilige Turniersystem vorgesehenen Felder bearbeiten. Die Turnierleitung kann die Ansicht zum Verwalten des Turniers wieder ausschalten.

Auch Bahnangaben nicht direkt in einer erzeugten Spielrunde überschreiben. Die Vergabe wird in der Turnier-Konfiguration festgelegt: **PétTurnMngr → Konfiguration → Turnier**. Je nach Turniersystem heißt die Option beispielsweise **Spielrunde Spielbahn** oder **Spielbaum Spielbahn**; ihre genaue Beschreibung steht in den [turnierspezifischen Konfigurationsoptionen](Konfiguration#turnierspezifische-optionen). Nach einer Änderung die betroffene Spielrunde erst dann neu erzeugen, wenn noch keine Ergebnisse eingetragen wurden; siehe [Spielrunde neu auslosen](Spielrunde-neu-auslosen).

## Automatische Wiederherstellung beim Öffnen

Wenn das Dokument mit aktiver Turnieransicht gespeichert und erneut geöffnet wird:

1. Der `ProtocolHandler` liest beim Start die Dokumenteigenschaft `TurnierModus`
2. Ist sie `true`, wird die Turnieransicht automatisch aktiviert
3. Alle UI-Elemente werden ausgeblendet, Blattschutz und Sidebar werden gesetzt

So kann das Turnierdokument an einem Erfassungs-PC geöffnet werden, ohne dass jemand manuell die Ansicht umschalten muss.

## Technische Details

| Aspekt | Details |
|---|---|
| Befehl | `ptm:turnier_modus` |
| Java-Klasse | `de.petanqueturniermanager.toolbar.TurnierModus` |
| Dokumenteigenschaft | `TurnierModus` (Boolean) |
| Toolbar-Icon | `images/toolbar-turnier-modus.png` |
| Sidebar | `PetanqueTurnierManagerDeck` wird automatisch geöffnet |
