# FTP-Server

## Was ist das?

Unter **Extras → Optionen → PétTurnMngr → FTP-Server** lassen sich beliebig viele **benannte
FTP/SFTP-Zielserver** anlegen. Diese Server stehen anschließend beim Export
(PétTurnMngr → **Export** → **FTP/SFTP hochladen**) zur Auswahl, sodass Zugangsdaten nur einmal
eingetragen werden müssen und nicht bei jedem Export erneut.

## Server verwalten

Die Optionsseite zeigt eine Liste aller konfigurierten Server:

| Element | Beschreibung |
|---|---|
| Liste der Server | Zeigt Name, Protokoll sowie Host:Port jedes konfigurierten Servers |
| + Hinzufügen | Öffnet den Detail-Dialog für einen neuen Server |
| Bearbeiten | Öffnet den Detail-Dialog für den ausgewählten Server |
| Klonen | Legt eine Kopie des ausgewählten Servers an (Name mit Zusatz „(Kopie)"), praktisch um z. B. einen Test- und einen Produktivserver mit gleichen Zugangsdaten schnell anzulegen |
| Löschen | Entfernt den ausgewählten Server |

## Detail-Dialog („FTP-Server konfigurieren")

| Feld | Beschreibung |
|---|---|
| Name | Anzeigename des Servers (erscheint in der Serverauswahl beim Export) |
| Protokoll | `FTP` (Standardport 21) oder `SFTP` (Standardport 22) |
| Host | Adresse des Zielservers |
| Port | TCP-Port (1–65535); wird beim Wechsel des Protokolls automatisch auf den jeweiligen Standardport vorbelegt |
| Benutzer | Benutzername für die Anmeldung |
| Passwort | Passwort für die Anmeldung; über die Schaltflächen „Anzeigen"/„Verbergen" ein-/ausblendbar |
| Verzeichnis | Ziel-Verzeichnis auf dem Server, in das die exportierten Dateien hochgeladen werden |

**Validierung:** Host, Benutzer und Verzeichnis dürfen nicht leer sein; der Port muss zwischen 1
und 65535 liegen. Bei ungültigen Eingaben wird der Dialog mit einer entsprechenden Fehlermeldung
nicht geschlossen.

## Bedienung in der Praxis

1. **Extras → Optionen → PétTurnMngr → FTP-Server** öffnen.
2. **+ Hinzufügen** klicken, Server benennen und Zugangsdaten eintragen.
3. Optionsseite mit „OK" verlassen.
4. Beim nächsten **PétTurnMngr → Export → FTP/SFTP hochladen** steht der neu angelegte Server zur
   Auswahl.

## Zusammenhang mit den Export-Optionen

Was genau beim Export übertragen wird (Rangliste, zusätzlich Spielrunden, Teilnehmerliste,
Abschluss-Sheet), wird nicht hier, sondern über die turnierspezifischen **Export-Optionen** im
Konfigurationsblatt des jeweiligen Turniers gesteuert – siehe
[Konfiguration → Export-Optionen](Konfiguration#export-optionen).
