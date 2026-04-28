# Turnieransicht (Kiosk-Modus)

## Überblick

Die **Turnieransicht** (auch Kiosk-Modus) blendet alle Standard-LibreOffice-Bedienelemente aus und zeigt ausschließlich das Turnierdokument mit der PTM-Toolbar. Sie ist dafür gedacht, das Dokument während eines laufenden Turniers auf einem Bildschirm zu präsentieren — z. B. für Teilnehmer, Schiedsrichter oder als öffentliche Anzeige.

Im Kiosk-Modus bleibt die PTM-Sidebar eingeblendet. Der Blattschutz wird automatisch aktiviert, damit keine Daten versehentlich verändert werden können.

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

Beim Aktivieren der Turnieransicht wird der Blattschutz für das aktive Turniersystem automatisch gesetzt. Dadurch können Teilnehmer oder Zuschauer keine Daten versehentlich überschreiben. Beim Deaktivieren wird der Blattschutz wieder aufgehoben, damit die Turnierverwaltung weiterarbeiten kann.

Der Blattschutz wird systemspezifisch über die `BlattschutzRegistry` gesteuert — jedes Turniersystem definiert seine eigenen editierbaren Bereiche (z. B. Ergebnisspalten).

## Automatische Wiederherstellung beim Öffnen

Wenn das Dokument mit aktiver Turnieransicht gespeichert und erneut geöffnet wird:

1. Der `ProtocolHandler` liest beim Start die Dokumenteigenschaft `TurnierModus`
2. Ist sie `true`, wird die Turnieransicht automatisch aktiviert
3. Alle UI-Elemente werden ausgeblendet, Blattschutz und Sidebar werden gesetzt

So kann das Turnierdokument auf einem Display-PC geöffnet werden, ohne dass jemand manuell die Ansicht umschalten muss.

## Technische Details

| Aspekt | Details |
|---|---|
| Befehl | `ptm:turnier_modus` |
| Java-Klasse | `de.petanqueturniermanager.toolbar.TurnierModus` |
| Dokumenteigenschaft | `TurnierModus` (Boolean) |
| Toolbar-Icon | `images/toolbar-turnier-modus.png` |
| Sidebar | `PetanqueTurnierManagerDeck` wird automatisch geöffnet |
