# PTM-Online – Turnierdokument mit dem Online-Turnier verbinden

[PTM-Online](https://ptmonline.org) ist die Web-Anwendung zum Pétanque-Turnier-Manager. Dort schreibt der Veranstalter ein Turnier aus, Spieler und Teams melden sich online an und verfolgen das Turnier am Spieltag in der Live-Ansicht auf dem Handy.

Ist das Turnierdokument in LibreOffice Calc mit dem Online-Turnier verbunden, arbeiten beide zusammen:

- Online-Anmeldungen kommen in die Meldeliste, Nachmeldungen aus der Meldeliste gehen nach PTM-Online.
- Runden, Ergebnisse und Rangliste werden laufend in die Live-Ansicht und auf die öffentliche Turnierseite übertragen.
- Spieler können Ergebnisse in der Live-Ansicht melden, die Turnierleitung übernimmt sie im Dokument.

**Das verbundene Dokument führt das Turnier.** Online-Start, Auslosung und Ergebniseingabe sind in PTM-Online gesperrt, solange die Verbindung besteht. Ein Online-Turnier ist immer mit genau einem Dokument verbunden.

Die Bedienung von PTM-Online selbst beschreibt das [PTM-Online-Wiki](https://github.com/michaelmassee/Petanque-Turnier-Manager-Online/wiki).

---

## Verbinden – Schritt für Schritt

### Überblick

| Schritt | Wo | Was |
|---|---|---|
| 1 | PTM-Online | Konto anlegen und anmelden |
| 2 | PTM-Online | API-Zugang beantragen, Freigabe abwarten, Schlüssel kopieren |
| 3 | PTM-Online | Turnier anlegen |
| 4 | LibreOffice | Zugangsdaten unter **Extras → Optionen → PétTurnMngr → PTM Online** eintragen und testen |
| 5 | LibreOffice | Turnierdokument öffnen oder leeres Calc-Dokument anlegen |
| 6 | LibreOffice | **PétTurnMngr → PTM-Online → Mit Online-Turnier verbinden** |
| 7 | LibreOffice | Turnier auswählen, Ersteinstellungen bestätigen |
| 8 | LibreOffice | **Meldungen abgleichen** |

Die Schritte 1 bis 4 sind nur einmal je Rechner nötig. Für jedes weitere Turnier geht es bei Schritt 3 weiter.

### 1. Konto in PTM-Online

Auf [ptmonline.org](https://ptmonline.org) registrieren und anmelden. Das Konto, mit dem der API-Zugang beantragt wird, muss Besitzer der Turniere sein, die verbunden werden sollen: Ein API-Zugang sieht nur die Turniere seines Besitzers.

### 2. API-Zugang beantragen

1. In PTM-Online den Bereich **API-Zugänge** öffnen.
2. Einen Zugang beantragen und ihm eine eindeutige Bezeichnung geben, z. B. „Turnierrechner Vereinshaus“.
3. Warten, bis ein Administrator den Zugang freigegeben hat. Vorher meldet LibreOffice beim Verbindungstest: *„Der API-Key ist noch nicht freigeschaltet.“*
4. Den geheimen Schlüssel (API-Key) kopieren und sicher ablegen. **Er wird nur einmal angezeigt.** Geht er verloren, den Zugang widerrufen und einen neuen beantragen.

> Der API-Key gehört nicht in Screenshots, E-Mails, öffentliche Dokumente oder ein weitergegebenes Turnierdokument. Er wird nicht im Dokument gespeichert, sondern in den LibreOffice-Einstellungen des Rechners.

### 3. Turnier in PTM-Online anlegen

In PTM-Online das Turnier mit Name, Termin, **Turniersystem**, **Formation** und **Anmeldeart** anlegen. Diese drei Angaben müssen später zum Turnierdokument passen, sonst lässt sich das Turnier nicht verbinden (siehe [Warum ist ein Turnier nicht verbindbar?](#warum-ist-ein-turnier-nicht-verbindbar)).

Bei Supermêlée und Mêlée melden sich Spieler einzeln an. Bei allen anderen Systemen meldet sich ein Team an.

### 4. Zugangsdaten in LibreOffice eintragen

1. **Extras → Optionen → PétTurnMngr → PTM Online** öffnen.
2. **API-Key** einfügen.
3. **Basis-URL** leer lassen bzw. `https://ptmonline.org` stehen lassen. Eine andere Adresse ist nur für einen eigenen Testserver nötig.
4. **Verbindung aktiv** anhaken.
5. **Verbindung testen** klicken. Erwartet wird *„Status: verbunden (Verbindungstest erfolgreich)“*.
6. Mit **OK** speichern.

Erst mit einem gespeicherten, aktiven Zugang erscheinen das Untermenü **PétTurnMngr → PTM-Online** und die Symbolleiste **PétTurnMngr PTM-Online**. Fehlen sie, ist meist kein API-Key eingetragen oder **Verbindung aktiv** nicht angehakt.

### 5. Turnierdokument vorbereiten

Es gibt zwei Wege:

**a) Leeres Calc-Dokument (empfohlen für neue Turniere).** Ein neues, leeres Calc-Dokument öffnen und direkt mit Schritt 6 weitermachen. Die Auswahl zeigt dann alle freien, nicht abgeschlossenen Online-Turniere. PTM legt beim Verbinden die passende Meldeliste mit Turniersystem, Formation und Anmeldeart des Online-Turniers an und übernimmt sofort die vorhandenen Online-Anmeldungen. Es gibt also nichts, was nicht zusammenpasst.

**b) Bestehendes Turnierdokument.** Ein Dokument mit Meldeliste des passenden Turniersystems öffnen (bzw. neu anlegen über **PétTurnMngr → <Turniersystem> → Start (neues Turnier)**). Die Auswahl zeigt dann nur Online-Turniere, die zu diesem Dokument passen. Bei Supermêlée wird der gerade aktive Spieltag verbunden.

Das Dokument vor dem Verbinden einmal **speichern**. Die Verbindung wird im Dokument gespeichert; ein ungespeichertes Dokument verliert sie beim Schließen.

### 6. Verbinden

**PétTurnMngr → PTM-Online → Mit Online-Turnier verbinden** wählen. PTM lädt die Turniere des API-Zugangs und zeigt den Dialog **Mit Online-Turnier verbinden** mit zwei Listen:

- **Verbindbar:** Turniere, die zu diesem Dokument passen, jeweils mit Status *nicht verbunden*, *mit diesem Dokument verbunden* oder *mit anderem Dokument verbunden*.
- **Nicht verbindbar:** alle übrigen Turniere mit dem Grund, warum sie nicht passen.

Ein Turnier auswählen. Darunter stehen die **Eckdaten des ausgewählten Turniers** zur Kontrolle (Name, Termin, System, Formation). Mit **OK** verbinden.

Steht dort *„Kein Online-Turnier lässt sich mit diesem Dokument verbinden“*, nennt die untere Liste die Gründe.

### 7. Ersteinstellungen

Beim ersten Verbinden eines Dokuments fragt PTM einmal die Schalter für den Turniertag ab:

| Schalter | Standard | Bedeutung |
|---|---|---|
| **Live-Ansicht** | an | Spieler sehen ihre Partien, Bahnen und die Rangliste in der Live-Ansicht. |
| **Ergebnismeldung durch Spieler** | an | Spieler dürfen das Ergebnis ihrer laufenden Partie in der Live-Ansicht melden. Nur mit Live-Ansicht, nicht bei Trip-Tête. |
| **Ergebnisse müssen von der Turnierleitung geprüft werden** | aus | Siehe [Gemeldete Ergebnisse](#gemeldete-ergebnisse). Nur mit Ergebnismeldung. |

Die Schalter lassen sich später unter **PétTurnMngr → Konfiguration → PTM-Online** ändern. Weil das Dokument führt, überträgt PTM Live-Ansicht und Ergebnismeldung nach PTM-Online; dort sind sie dann nur zur Anzeige.

Danach meldet PTM *„Dokument erfolgreich mit Online-Turnier „…“ verbunden.“* und legt das Blatt **PTMOnline Sync** an. Es enthält die Zuordnung zwischen Meldelisten-Zeilen und Online-Anmeldungen. **In diesem Blatt nichts von Hand ändern.**

### 8. Meldungen abgleichen

Bei einem bestehenden Dokument (Weg b) jetzt **PétTurnMngr → PTM-Online → Meldungen abgleichen** ausführen. Beim leeren Dokument (Weg a) startet PTM den ersten Abgleich selbst. Siehe [Meldungen abgleichen](#meldungen-abgleichen).

### Warum ist ein Turnier nicht verbindbar?

| Grund in der Liste | Abhilfe |
|---|---|
| Anderes Turniersystem (…) | Online-Turnier und Dokument müssen dasselbe System haben. Passendes Dokument öffnen oder mit einem leeren Dokument verbinden. |
| Formation passt nicht (online …, Dokument …) | Formation in PTM-Online oder die Meldeliste im Dokument anpassen. Liegen online schon Anmeldungen vor, lässt sich die Formation dort nicht mehr ändern. |
| Anmeldeart passt nicht (online …, Dokument …) | Einzel- oder Teamanmeldung angleichen, z. B. Mêlée-Anmeldung im Dokument ein- bzw. ausschalten. |
| Mit einem anderen Dokument verbunden | Siehe [Verbindung übernehmen](#verbindung-übernehmen). |
| Turnier ist abgeschlossen | Ein abgeschlossenes Online-Turnier lässt sich nicht mehr verbinden. |
| Turnierart kann PTM nicht anlegen | Nur beim leeren Dokument: Diese Online-Turnierart kennt PTM nicht. Dokument von Hand anlegen. |

Meldet PTM *„Für dieses Turniersystem ist noch keine PTM-Online-Anbindung verfügbar“*, hat das Turniersystem des Dokuments keine Anbindung an PTM-Online.

### Verbindung übernehmen

Ist das Online-Turnier schon mit einem anderen Dokument verbunden (z. B. auf einem anderen Rechner oder einer älteren Kopie), fragt PTM, ob die Verbindung auf dieses Dokument übergehen soll. Das andere Dokument verliert seine Verbindung und kann danach nichts mehr übertragen.

**Nur übernehmen, wenn dieses Dokument den aktuellen Stand hat.** Beim nächsten Rundenstart überschreibt es online Teilnahme und Setzpositionen. Meldungen werden dabei nur über gleiche Namen zugeordnet. Läuft das Online-Turnier bereits mit Runden, fragt PTM zusätzlich, ob dieses Dokument die Übertragung übernehmen soll; online vorhandene Runden, die im Dokument fehlen, werden dabei gelöscht.

Ging die Datei verloren, aber die Online-Zuordnung besteht noch, hilft **PTM-Online → Zuordnung vom Server wiederherstellen**.

### Häufige Fehlermeldungen beim Verbinden

| Meldung | Ursache / Abhilfe |
|---|---|
| PTM-Online ist nicht konfiguriert. | Schritt 4: API-Key eintragen. |
| Der API-Key ist noch nicht freigeschaltet. | Freigabe durch den Administrator abwarten. |
| Fehler bei der Verbindung zu PTM-Online: … | Internetverbindung und Basis-URL prüfen, **Verbindung testen**. |
| PTM Online unterstützt die sichere Dokumentbindung noch nicht. | Die Basis-URL zeigt auf einen veralteten Server. |
| Dieses Dokument ist nicht mehr mit dem Online-Turnier verbunden … | Die Verbindung wurde in PTM-Online gelöst oder von einem anderen Dokument übernommen. Verbindung trennen oder neu verbinden. |

---

## Nach dem Verbinden

### Meldungen abgleichen

**PTM-Online → Meldungen abgleichen** arbeitet in beide Richtungen:

1. Neue oder geänderte **bestätigte** Online-Anmeldungen kommen in die Meldeliste. Offene, wartende oder stornierte Anmeldungen werden nicht übernommen.
2. Meldungen, die nur in der Meldeliste stehen (Telefon, Nachmeldung am Platz), werden online angelegt.

Danach zeigt PTM eine Zusammenfassung. Der Abgleich ist bewusst ein eigener Schritt: Ein Rundenstart importiert nicht stillschweigend. Vor dem ersten Rundenstart prüft PTM aber, ob Anmeldungen fehlen oder Konflikte offen sind, und bietet den Abgleich an.

**Eine Anmeldung ist keine Anwesenheit.** Importierte Meldungen sind zunächst nicht eingecheckt. Am Turniertag setzt die Turnierleitung den Check-in in der Meldeliste (siehe [Meldeliste und Check-in](Meldeliste)). Bei Mêlée bildet danach die [Mêlée-Anmeldung](Melee-Anmeldung) die Teams.

### Konfliktliste

Alles, was PTM nicht selbst entscheiden kann, steht im Blatt **PTMOnline Konflikte** (**PTM-Online → Konfliktliste öffnen**): gleichnamige Meldungen, abweichende Namen oder Besetzungen, online stornierte oder lokal gelöschte Meldungen, mögliche Dubletten, gemeldete Ergebnisse und vom Server abgelehnte Übertragungen.

In der Spalte **Entscheidung** wählt die Turnierleitung aus einer Auswahlliste, was passieren soll. Die Spalte ist auch im Turnier-Modus bearbeitbar. Der nächste Abgleich bzw. der nächste Live-Durchlauf wendet die Entscheidung an und schreibt die Liste neu.

### Während des Turniers

Runden und Ergebnisse werden wie gewohnt im Dokument geführt. PTM überträgt Spielrunden, Ergebnisse und Rangliste im Hintergrund in die Live-Ansicht und auf die öffentliche Turnierseite; die Auslosung wartet dabei nie auf das Netz. Fällt die Verbindung aus, läuft das Turnier lokal weiter, und PTM überträgt den Stand, sobald PTM-Online wieder erreichbar ist.

### Gemeldete Ergebnisse

Ist die Ergebnismeldung durch Spieler eingeschaltet, holt PTM gemeldete Ergebnisse automatisch ab, meist innerhalb weniger Sekunden. Sofort holen: **PTM-Online → Gemeldete Ergebnisse abholen**.

| Turnier-Konfiguration „Ergebnisse müssen von der Turnierleitung geprüft werden“ | Verhalten |
|---|---|
| **aus** (Standard) | PTM trägt die Meldung direkt in die Spielrunde ein, wenn die Partie dort noch kein Ergebnis hat. Steht schon ein anderes Ergebnis dort, bleibt es unverändert und die Meldung kommt in die Konfliktliste. |
| **an** | Jede Meldung kommt in die Konfliktliste. Die Turnierleitung wählt **Ergebnis übernehmen** oder **Meldung verwerfen**. |

### Weitere Menüpunkte

| Menüpunkt | Funktion |
|---|---|
| Ankündigung | Ankündigung an die Live-Ansicht (und ggf. Webserver/WhatsApp) senden |
| Online-Turnier im Browser öffnen | Turnierverwaltung in PTM-Online öffnen |
| Live-Turnierseite öffnen | Öffentliche Turnierseite öffnen |
| QR-Code Live-Ansicht öffnen | QR-Code zum Live-Link der in der Meldeliste markierten Meldung |
| Sync pausieren / Sync fortsetzen | Übertragung anhalten, z. B. bei längerer Offline-Phase; nach dem Fortsetzen einmal abgleichen |
| Turnier online abschließen | Spielrunden, Rangliste und Spieleinstellungen vollständig übertragen und das Online-Turnier abschließen; ein späterer Rundenstart aus dem Dokument nimmt es wieder auf |
| Zuordnung vom Server wiederherstellen | Zuordnung Meldeliste ↔ Online-Anmeldungen neu aufbauen, z. B. nach Datenverlust |
| Verbindung trennen | Verbindung lösen; das Online-Turnier wird danach wieder online geführt |

---

## Tipps

- Vor dem ersten echten Turnier einmal mit einem Testturnier üben.
- Mit dem Dokument nur auf **einem** Rechner arbeiten. Eine Kopie, die parallel weiterbearbeitet wird, erkennt PTM-Online und hält deren Übertragung an.
- Nach dem Turnier **Turnier online abschließen**, dann **Verbindung trennen** und das Dokument samt Sync-Blatt archivieren.
- Wird das Online-Turnier gelöscht, läuft das Turnier im Dokument weiter; das Sync-Blatt bleibt als Archiv.
