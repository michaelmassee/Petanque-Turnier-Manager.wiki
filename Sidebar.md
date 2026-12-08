# Sidebar

## Überblick

Die PTM-Sidebar ist ein LibreOffice-Seitenbereich, der beim Öffnen eines Turnierdokuments verfügbar ist. Sie besteht aus vier Panels und zeigt Live-Informationen zum laufenden Turnier.

Die Sidebar erscheint unter dem Namen **PétTurnMngr** in der LibreOffice-Sidebar-Leiste (erkennbar am PTM-Logo).

## Panels

### Panel 1 – PTM Info

Zeigt eine kompakte Übersicht des aktuellen Turnierstatus:

| Bereich | Inhalt |
|---|---|
| Version | Installierte Plugin-Version |
| Turniersystem | Name des aktiven Systems (z. B. „Supermêlée") |
| Fortschritt | Aktueller Spielstand – systemspezifisch (siehe unten) |
| Timer | Laufzeit des aktiven Spielzeitgebers (wenn aktiv) |
| Webserver | „Webserver: aktiv“ oder „Webserver: gestoppt“, siehe [Webserver](Webserver) |
| WhatsApp | Zustand der WhatsApp-Verbindung (nur sichtbar, wenn WhatsApp-Chats konfiguriert sind), siehe unten |

**Fortschrittsanzeige je System:**

| System | Anzeige |
|---|---|
| Supermêlée | Spieltag: X / Runde: Y |
| Formule X | Runde X/Y: Z/W |
| Maastrichter | Vorrunde X: Y/Z |
| Kaskaden-KO | X. Kaskaden-Runde: Y/Z |
| Liga / Jeder-gegen-Jeden | HR X/Y · RR X/Y |
| Poule-A/B | Vorrunde: X/Y |
| K.O.-System | „K.-O. läuft" |

Das Info-Panel aktualisiert sich automatisch bei Änderungen im Dokument (Turnier-Events) sowie bei jedem Tick des Timers.

**WhatsApp-Zeile** *(ab Version 5.40.52)*

Sind unter Extras › Optionen › PétTurnMngr › WhatsApp-Chats Chats eingetragen, zeigt das Info-Panel
den Zustand der [WhatsApp](WhatsApp)-Verbindung. Ein Tooltip erklärt jeweils, was zu tun ist.

| Symbol | Anzeige | Bedeutung |
|---|---|---|
| grün | WhatsApp: verbunden | Posts werden sofort gesendet |
| gelb | WhatsApp: Anmeldung nötig | In den Optionen „Login / QR-Code“ klicken und mit dem Handy scannen |
| gelb | WhatsApp: verbindet… | Verbindung wird aufgebaut oder nach einer Unterbrechung neu versucht |
| gelb | WhatsApp: reagiert nicht | Die Bridge antwortet gerade nicht; der Status wird weiter geprüft |
| gelb | WhatsApp: wird eingerichtet… | Die Bridge wird installiert oder aktualisiert |
| rot | WhatsApp: abgelehnt | WhatsApp lehnt die Verbindung ab (405) – PétTurnMngr aktualisieren |
| rot | WhatsApp: Fehler | Die Bridge meldet einen Fehler (Text im Tooltip) |
| grau | WhatsApp: nicht gestartet | Normalzustand nach dem Start von LibreOffice; die Bridge startet beim nächsten Login oder Post |

Die Anzeige gilt für den ganzen Rechner, nicht pro Dokument. Sie wird nach eigenen Aktionen (Login,
Post, Ankündigung, Trennen, Installation) sofort aktualisiert und sonst etwa alle 15 Sekunden geprüft.
Die Prüfung ist eine reine lokale Abfrage der Bridge: Sie startet die Bridge nie, greift nicht auf das
Turnierdokument zu und stört den Turnierbetrieb nicht. Antwortet die Bridge wiederholt nicht, wird
seltener geprüft (bis einmal pro Minute).

---

### Panel 2 – PTM-Online

Zeigt den Zustand der [PTM-Online](PTM-Online)-Verbindung des Dokuments: Verbindung, letzte
Übertragung und Status des Online-Turniers, was gerade im Hintergrund läuft, den letzten nennenswerten
Vorgang sowie Störungen. Zeilen ohne Inhalt sind ausgeblendet, zu lange Zeilen werden mit „…“ gekürzt
(voller Text im Tooltip). Maßgeblich ist immer das Dokument dieser Sidebar – bei mehreren offenen
Turnieren zeigt jede Sidebar ihr eigenes.

---

### Panel 3 – Turniertabellen

Zeigt alle vom PTM verwalteten Tabellenblätter des Dokuments als **kollabierbaren Baum**. Ein Klick auf einen Eintrag navigiert direkt zum entsprechenden Blatt.

Einträge werden in Gruppen zusammengefasst:

| Gruppe | Inhalt |
|---|---|
| Turniersystem-Gruppe | [Mêlée-Anmeldung](Melee-Anmeldung) (falls aktiviert, direkt vor der Meldeliste), Meldeliste, Spielrunden, Ranglisten des aktiven Systems |
| Spieltag X | Spielrunden und Rangliste des jeweiligen Spieltags (Supermêlée) |
| KO-Felder / Finalrunden | Einzelne K.O.-Bäume (Maastrichter, Kaskade, Poule) |
| Allgemein | Konfigurationsblatt, Timer, sonstige PTM-Blätter |

Gruppen und Spieltage lassen sich auf- und zuklappen. Während ein Hintergrundprozess (z. B. „Neue Spielrunde generieren") läuft, ist die Liste gesperrt und wird nach Abschluss automatisch aktualisiert.

---

### Panel 4 – Webserver Regie

Verwaltet die Ziele der [Webserver-Regie](Webserver-Regie): pro Zeile ein Name (daraus wird die
URL abgeleitet), eine Auswahl der Quelle (aktiver Composite View oder Turnier-Startseite) und ein
Aktiv-Schalter. Über „+" wird eine neue Zielzeile angelegt, über „−" eine Zeile entfernt.
Änderungen werden automatisch nach kurzer Verzögerung gespeichert und wirken sich sofort auf
bereits geöffnete Browserfenster aus – siehe [Webserver-Regie](Webserver-Regie) für Details.

---

## Automatische Aktivierung

Die Sidebar öffnet sich automatisch in zwei Situationen:

1. **Turnieransicht aktivieren** – Beim Einschalten der [Turnieransicht (Kiosk-Modus)](Turnieransicht) wird die PTM-Sidebar automatisch eingeblendet.
2. **Dokument öffnen mit gespeicherter Turnieransicht** – Wurde das Dokument mit aktiver Turnieransicht gespeichert, öffnet sich die Sidebar beim nächsten Laden automatisch.

Ohne aktive Turnieransicht kann die Sidebar jederzeit manuell über die LibreOffice-Sidebar-Leiste geöffnet werden.

## Registrierung

Die Sidebar ist als LibreOffice-Erweiterungskomponente registriert:

- **Deck-ID:** `PetanqueTurnierManagerDeck`
- **Kontext:** Calc (alle Dokumente)
- **Factory:** `PetanqueTurnierManagerPanelFactory` (UNO-Service)
- **Panel „PTM Info":** `InfoPanel`
- **Panel „PTM-Online":** `PtmOnlinePanel`
- **Panel „Turniertabellen":** `SheetListePanel`
- **Panel „Webserver Regie":** `WebserverRegiePanel`
