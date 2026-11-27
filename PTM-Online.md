# PTM-Online – Turnierdokument mit dem Online-Turnier verbinden

[PTM-Online](https://ptmonline.org) ist die Web-Anwendung zum Pétanque-Turnier-Manager. Dort schreibt der Veranstalter ein Turnier aus, Spieler und Teams melden sich online an und verfolgen das Turnier am Spieltag in der **Live-Ansicht** auf dem Handy. Zuschauer sehen Spielplan und Rangliste auf der öffentlichen **Turnierseite**.

Ist das Turnierdokument in LibreOffice Calc mit dem Online-Turnier verbunden, arbeiten beide zusammen:

- **Anmeldungen:** Bestätigte Online-Anmeldungen kommen in die Meldeliste. Nachmeldungen aus der Meldeliste (Telefon, Nachmeldung am Platz) gehen nach PTM-Online.
- **Turnierablauf:** Spielrunden, Ergebnisse und Rangliste werden laufend in die Live-Ansicht und auf die Turnierseite übertragen.
- **Ergebnismeldung:** Spieler können das Ergebnis ihrer Partie in der Live-Ansicht melden. PTM holt die Meldungen ab und trägt sie ein bzw. legt sie der Turnierleitung zur Prüfung vor.
- **Abschluss:** Am Ende veröffentlicht PTM die Endrangliste auf der Turnierseite und benachrichtigt auf Wunsch alle Teilnehmer.

> **Das verbundene Dokument führt das Turnier.** Solange die Verbindung besteht, sind Turnierstart, Auslosung und Ergebniseingabe in PTM-Online gesperrt. Ein Online-Turnier ist immer mit genau **einem** Dokument verbunden.

Die Bedienung von PTM-Online selbst (Turnier ausschreiben, Anmeldungen verwalten, Live-Ansicht) beschreibt das [PTM-Online-Wiki](https://github.com/michaelmassee/Petanque-Turnier-Manager-Online/wiki).

---

## Inhalt

- [Verbinden – Schritt für Schritt](#verbinden--schritt-für-schritt)
- [Warum ist ein Turnier nicht verbindbar?](#warum-ist-ein-turnier-nicht-verbindbar)
- [Verbindung übernehmen](#verbindung-übernehmen)
- [Häufige Fehlermeldungen beim Verbinden](#häufige-fehlermeldungen-beim-verbinden)
- [Nach dem Verbinden](#nach-dem-verbinden)
- [Turnier online abschließen](#turnier-online-abschließen)
- [Alle Menüpunkte im Überblick](#alle-menüpunkte-im-überblick)
- [Wo werden die Verbindungsdaten gespeichert?](#wo-werden-die-verbindungsdaten-gespeichert)
- [Tipps](#tipps)

---

## Verbinden – Schritt für Schritt

![PTM – Verbinden mit PTM Online, Schritt für Schritt](images/ptm-online-verbinden.png)

### Überblick

| Schritt | Wo | Was | Wie oft |
|---|---|---|---|
| 1 | PTM-Online | Konto anlegen und anmelden | einmal |
| 2 | PTM-Online | API-Zugang beantragen, Freigabe abwarten, Schlüssel kopieren | einmal je Rechner |
| 3 | LibreOffice | Zugangsdaten unter **Extras → Optionen → PétTurnMngr → PTM Online** eintragen und testen | einmal je Rechner |
| 4 | PTM-Online | Turnier anlegen | je Turnier |
| 5 | LibreOffice | Leeres Calc-Dokument oder passendes Turnierdokument öffnen und speichern | je Turnier |
| 6 | LibreOffice | **PétTurnMngr → PTM-Online → Mit Online-Turnier verbinden**, Turnier auswählen | je Turnier |
| 7 | LibreOffice | Ersteinstellungen für Live-Ansicht und Ergebnismeldung bestätigen | je Turnier |
| 8 | LibreOffice | **Meldungen abgleichen** (beim leeren Dokument automatisch) | je Turnier |

Die Schritte 1 bis 3 sind nur einmal nötig. Für jedes weitere Turnier geht es bei Schritt 4 weiter.

### 1. Konto in PTM-Online

Auf [ptmonline.org](https://ptmonline.org) registrieren und anmelden.

Ein API-Zugang sieht die Turniere des Kontos, mit dem er beantragt wurde: Turniere, deren **Besitzer** das Konto ist, und Turniere, in denen es als **Mitbearbeiter** eingetragen ist. Den Zugang daher mit dem Konto beantragen, das die Turniere anlegt oder mitbearbeitet.

### 2. API-Zugang beantragen

Der API-Zugang ist der Schlüssel, mit dem LibreOffice im Namen des Kontos auf PTM-Online zugreift.

1. In PTM-Online den Bereich **API-Zugänge** öffnen.
2. Einen Zugang beantragen und ihm eine eindeutige Bezeichnung geben, z. B. „Turnierrechner Vereinshaus“. So ist später erkennbar, welcher Rechner welchen Zugang nutzt.
3. Warten, bis ein Administrator den Zugang freigegeben hat. Jede Installation wird einzeln genehmigt. Vorher meldet LibreOffice beim Verbindungstest: *„Der API-Key ist noch nicht freigeschaltet.“*
4. Den geheimen Schlüssel (**API-Key**) kopieren und sicher ablegen. **Er wird nur einmal angezeigt.** Geht er verloren, den Zugang widerrufen und einen neuen beantragen.

> **Sicherheit:** Der API-Key gehört nicht in Screenshots, E-Mails, Chats oder öffentliche Dokumente. Er wird **nicht** im Turnierdokument gespeichert, sondern in den LibreOffice-Einstellungen des Rechners. Ein weitergegebenes Turnierdokument enthält ihn also nicht.

### 3. Zugangsdaten in LibreOffice eintragen

1. **Extras → Optionen → PétTurnMngr → PTM Online** öffnen.
2. Unter **API-Key** den Schlüssel aus Schritt 2 einfügen.
3. **Basis-URL** leer lassen bzw. `https://ptmonline.org` stehen lassen. Eine andere Adresse ist nur für einen eigenen Testserver nötig.
4. **Verbindung aktiv** anhaken.
5. **Verbindung testen** klicken. Erwartet wird *„Status: verbunden (Verbindungstest erfolgreich)“*.
6. Mit **OK** speichern.

Erst mit einem gespeicherten, aktiven Zugang

- füllt sich das Untermenü **PétTurnMngr → PTM-Online** (ohne Zugang ist es leer) und
- erscheint die Symbolleiste **PétTurnMngr PTM-Online**.

Bleibt das Untermenü leer oder fehlt die Symbolleiste, ist meist kein API-Key eingetragen oder **Verbindung aktiv** nicht angehakt.

### 4. Turnier in PTM-Online anlegen

In PTM-Online das Turnier mit Name, Termin und Ort anlegen. Entscheidend für das Verbinden sind drei Angaben:

| Angabe | Beispiele | Muss zum Dokument passen |
|---|---|---|
| **Turniersystem** | Schweizer, Supermêlée, KO, Maastricht, Poule … | ja |
| **Formation** | Tête, Doublette, Triplette | ja |
| **Anmeldeart** | Formée (Team meldet sich an), Mêlée (Einzelanmeldung, Teams werden ausgelost) | ja |

Passen diese Angaben nicht zum Turnierdokument, lässt sich das Turnier nicht verbinden (siehe [Warum ist ein Turnier nicht verbindbar?](#warum-ist-ein-turnier-nicht-verbindbar)). Mit einem **leeren** Dokument (Schritt 5a) passt immer alles, weil PTM die Meldeliste nach den Online-Angaben anlegt.

Bei Supermêlée und Mêlée melden sich Spieler einzeln an, bei allen anderen Systemen ein Team.

### 5. Turnierdokument vorbereiten

Es gibt zwei Wege.

**a) Leeres Calc-Dokument – empfohlen für neue Turniere**

1. Ein neues, leeres Calc-Dokument öffnen.
2. Speichern (siehe unten).
3. Direkt mit Schritt 6 weitermachen.

Die Auswahl zeigt dann alle nicht abgeschlossenen Online-Turniere, die noch frei sind. PTM legt beim Verbinden die passende Meldeliste mit Turniersystem, Formation und Anmeldeart des Online-Turniers an und übernimmt sofort die vorhandenen bestätigten Anmeldungen.

**b) Bestehendes Turnierdokument**

1. Ein Dokument mit Meldeliste des passenden Turniersystems öffnen oder neu anlegen über **PétTurnMngr → &lt;Turniersystem&gt; → Start (neues Turnier)**.
2. Formation und ggf. Mêlée-Anmeldung so einstellen wie im Online-Turnier.
3. Speichern.

Die Auswahl zeigt dann nur Online-Turniere, die zu diesem Dokument passen.

**Supermêlée:** Jeder Spieltag ist online ein eigenes Turnier. Verbunden wird der gerade aktive Spieltag. Beim Anlegen eines neuen Spieltags trennt PTM die Verbindung des bisherigen Spieltags und weist darauf hin, den neuen Spieltag mit einem neuen Online-Turnier zu verbinden.

> **Vor dem Verbinden speichern.** Die Verbindung wird im Dokument gespeichert. Ein ungespeichertes Dokument verliert sie beim Schließen.

### 6. Verbinden

**PétTurnMngr → PTM-Online → Mit Online-Turnier verbinden** wählen. PTM lädt die Turniere des API-Zugangs und öffnet den Dialog **Mit Online-Turnier verbinden** mit zwei Listen:

- **Verbindbar:** Turniere, die zu diesem Dokument passen. Jede Zeile nennt Name, Datum, Turniersystem, Formation, Anmeldeart und den Verbindungsstatus:
  - *nicht verbunden* – frei,
  - *mit diesem Dokument verbunden* – bereits verbunden (erneutes Verbinden ist möglich),
  - *mit anderem Dokument verbunden* – siehe [Verbindung übernehmen](#verbindung-übernehmen).
- **Nicht verbindbar:** alle übrigen Turniere mit dem Grund, warum sie nicht passen.

Ein Turnier in der oberen Liste auswählen. Darunter stehen zur Kontrolle die **Eckdaten des ausgewählten Turniers**:

- Turniersystem, Formation, Anmeldeart
- Beginn (Datum und Uhrzeit), Status, Anmeldungen (z. B. *12 / 32* bei einer Teilnehmergrenze von 32)
- Ort

Mit **OK** verbinden.

Steht dort *„Kein Online-Turnier lässt sich mit diesem Dokument verbinden. Die Gründe stehen in der unteren Liste.“*, hilft die Tabelle [Warum ist ein Turnier nicht verbindbar?](#warum-ist-ein-turnier-nicht-verbindbar).

### 7. Ersteinstellungen

Beim ersten Verbinden fragt PTM einmal die Einstellungen für den Turniertag ab:

| Schalter | Standard | Bedeutung |
|---|---|---|
| **Live-Ansicht freischalten** | an | Spieler sehen über ihren persönlichen Link (aus der Anmeldebestätigung oder als QR-Code) ihre Partien, Bahnen und die Rangliste. |
| **Spieler dürfen Ergebnisse melden** | an | Spieler dürfen das Ergebnis ihrer laufenden Partie in der Live-Ansicht melden. Nur mit Live-Ansicht. Bei Trip-Tête nicht verfügbar. |
| **Ergebnisse müssen von der Turnierleitung geprüft werden** | aus | Jede Meldung muss erst bestätigt werden, siehe [Gemeldete Ergebnisse](#gemeldete-ergebnisse). Nur mit Ergebnismeldung. |

Alle Schalter lassen sich später unter **PétTurnMngr → Konfiguration → PTM-Online** ändern. Weil das Dokument führt, überträgt PTM sie nach PTM-Online; dort sind sie nur noch zur Anzeige.

Danach meldet PTM *„Dokument erfolgreich mit Online-Turnier „…“ verbunden.“*

### 8. Meldungen abgleichen

- **Leeres Dokument (Weg a):** PTM startet den ersten Abgleich selbst.
- **Bestehendes Dokument (Weg b):** Jetzt **PétTurnMngr → PTM-Online → Meldungen abgleichen** ausführen.

Was dabei passiert, steht unter [Meldungen abgleichen](#meldungen-abgleichen).

---

## Warum ist ein Turnier nicht verbindbar?

| Grund in der Liste | Bedeutung und Abhilfe |
|---|---|
| Anderes Turniersystem (…) | Online-Turnier und Dokument haben verschiedene Turniersysteme. Passendes Dokument öffnen oder mit einem leeren Dokument verbinden. |
| Formation passt nicht (online …, Dokument …) | Formation in PTM-Online oder in der Meldeliste anpassen. Liegen online schon Anmeldungen vor, lässt sich die Formation dort nicht mehr ändern – dann das Dokument anpassen. |
| Anmeldeart passt nicht (online …, Dokument …) | Einzel- oder Teamanmeldung angleichen, z. B. Mêlée-Anmeldung im Dokument ein- bzw. ausschalten. |
| Mit einem anderen Dokument verbunden | Das Turnier gehört gerade einem anderen Dokument. Siehe [Verbindung übernehmen](#verbindung-übernehmen). |
| Turnier ist abgeschlossen | Ein abgeschlossenes Online-Turnier nimmt kein Dokument mehr an. |
| Turnierart kann PTM nicht anlegen | Nur beim leeren Dokument: Diese Online-Turnierart kann PTM nicht automatisch anlegen. Dokument von Hand mit dem passenden Turniersystem anlegen (Weg b). |

Meldet PTM *„Für dieses Turniersystem ist noch keine PTM-Online-Anbindung verfügbar.“*, hat das Turniersystem des Dokuments (noch) keine Anbindung an PTM-Online.

## Verbindung übernehmen

Ist das Online-Turnier schon mit einem anderen Dokument verbunden – z. B. auf einem anderen Rechner oder mit einer älteren Kopie –, fragt PTM, ob die Verbindung auf dieses Dokument übergehen soll. Das andere Dokument verliert seine Verbindung und kann danach nichts mehr übertragen.

> **Nur übernehmen, wenn dieses Dokument den aktuellen Stand hat.**

- Beim nächsten Rundenstart überschreibt dieses Dokument online Teilnahme und Setzpositionen.
- Meldungen werden dabei nur über gleiche Namen zugeordnet.
- Läuft das Online-Turnier bereits mit Runden, fragt PTM zusätzlich, ob dieses Dokument die Übertragung übernehmen soll. Online vorhandene Runden, die im Dokument fehlen, werden dabei gelöscht.

Ging die Datei verloren, die Online-Zuordnung besteht aber noch, hilft **PTM-Online → Zuordnung vom Server wiederherstellen**: PTM baut die Zuordnung Meldeliste ↔ Online-Anmeldungen aus den Daten des Servers neu auf (inklusive Teamnamen).

## Häufige Fehlermeldungen beim Verbinden

| Meldung | Ursache und Abhilfe |
|---|---|
| PTM-Online ist nicht konfiguriert. Bitte zuerst Base-URL und API-Key eintragen. | Schritt 3: API-Key eintragen und **Verbindung aktiv** anhaken. |
| Der API-Key ist noch nicht freigeschaltet. | Freigabe durch den PTM-Online-Administrator abwarten. |
| Fehler bei der Verbindung zu PTM-Online: … | Internetverbindung und Basis-URL prüfen, in den Optionen **Verbindung testen**. |
| PTM Online unterstützt die sichere Dokumentbindung noch nicht. | Die Basis-URL zeigt auf einen veralteten Server. |
| Dieses Dokument ist nicht mehr mit dem Online-Turnier verbunden … | Die Verbindung wurde in PTM-Online gelöst oder von einem anderen Dokument übernommen. Verbindung trennen und ggf. neu verbinden. |

---

## Nach dem Verbinden

### Meldungen abgleichen

**PétTurnMngr → PTM-Online → Meldungen abgleichen** arbeitet in beide Richtungen:

1. **Online → Dokument:** Neue oder geänderte **bestätigte** Online-Anmeldungen kommen in die Meldeliste. Offene, wartende (Warteliste), stornierte oder abgelehnte Anmeldungen werden nicht übernommen.
2. **Dokument → Online:** Meldungen, die nur in der Meldeliste stehen (Telefon, Nachmeldung am Platz), werden online angelegt.

Danach zeigt PTM eine Zusammenfassung. Alles, was PTM nicht selbst entscheiden kann, landet in der [Konfliktliste](#konfliktliste).

Der Abgleich ist bewusst ein eigener Schritt: Ein Rundenstart importiert nicht stillschweigend. Vor dem ersten Rundenstart prüft PTM aber, ob Anmeldungen fehlen oder Konflikte offen sind, und bietet den Abgleich an. Ist PTM-Online dabei nicht erreichbar, fragt PTM, ob das Turnier trotzdem starten soll.

**Eine Anmeldung ist keine Anwesenheit.** Importierte Meldungen sind zunächst nicht eingecheckt. Am Turniertag setzt die Turnierleitung den Check-in in der Meldeliste (siehe [Meldeliste und Check-in](Meldeliste)). Bei Mêlée bildet danach die [Mêlée-Anmeldung](Melee-Anmeldung) die Teams.

### Konfliktliste

Das Blatt **PTMOnline Konflikte** (**PTM-Online → Konfliktliste öffnen**) sammelt alles, was eine Entscheidung der Turnierleitung braucht. Jede Zeile nennt Art, beteiligte Meldungen und einen Hinweis.

| Art | Anlass | Mögliche Entscheidungen |
|---|---|---|
| Möglicherweise identisch | Lokal und online gleichnamig erfasst | *Verknüpfen* (eine Meldung) oder *Getrennt* (lokale Meldung zusätzlich online anlegen) |
| Namenskonflikt | Name oder Besetzung online und in der Meldeliste unterschiedlich | je nach Fall |
| Mögliche Dublette | Gleicher Name oder gleiche E-Mail ohne Konto | nur ein Hinweis |
| Online storniert/Warteliste | Eine übernommene Meldung ist online storniert oder auf der Warteliste; sie wird von der Auslosung ausgeschlossen | *Bewusst behalten* hebt den Ausschluss auf; zum Entfernen die Zeile löschen und erneut abgleichen |
| Lokal gelöscht | Die verknüpfte Meldung fehlt in der Meldeliste | *Nur lokal entfernen* (online bleibt alles, kein erneuter Import) oder *Online stornieren* |
| Nach Turnierstart eingegangen | Online-Anmeldung kam nach dem Start, wird nicht automatisch übernommen | *Übernehmen* (neue Meldelistenzeile) oder *Online stornieren* |
| Konto doppelt angemeldet | Dieselbe Person mit Konto steht in mehreren Anmeldungen; sie werden nicht ausgelost | in PTM-Online eine Anmeldung stornieren bzw. Person austauschen, oder *Verschiedene Personen* |
| Team unvollständig | Online fehlen Teammitglieder; das Team wird nicht ausgelost, bis es vollständig ist | in PTM-Online ergänzen |
| Ergebnis gemeldet | Ergebnismeldung eines Spielers, siehe [Gemeldete Ergebnisse](#gemeldete-ergebnisse) | *Ergebnis übernehmen* oder *Meldung verwerfen* |
| Vom Server abgelehnt / Nicht übertragen | PTM-Online hat eine Übertragung abgelehnt | *Zur Kenntnis genommen* |

In der Spalte **Entscheidung** wählt die Turnierleitung aus einer Auswahlliste. Die Spalte ist auch im Turnier-Modus bearbeitbar. Der nächste Abgleich bzw. der nächste Live-Durchlauf wendet die Entscheidung an und schreibt die Liste neu.

### Während des Turniers

Runden und Ergebnisse werden wie gewohnt im Dokument geführt. PTM überträgt Spielrunden, Ergebnisse und Rangliste im Hintergrund in die Live-Ansicht und auf die Turnierseite.

- Die Auslosung wartet nie auf das Netz.
- Fällt die Verbindung aus, läuft das Turnier lokal weiter. PTM überträgt den Stand, sobald PTM-Online wieder erreichbar ist.
- Bei längeren Offline-Phasen kann die Übertragung mit **Sync pausieren** angehalten werden. Nach **Sync fortsetzen** einmal **Meldungen abgleichen**.

### Gemeldete Ergebnisse

Ist **Spieler dürfen Ergebnisse melden** eingeschaltet, holt PTM gemeldete Ergebnisse automatisch ab, meist innerhalb weniger Sekunden. Sofort holen: **PTM-Online → Gemeldete Ergebnisse abholen**.

| „Ergebnisse müssen von der Turnierleitung geprüft werden“ | Verhalten |
|---|---|
| **aus** (Standard) | PTM trägt die Meldung direkt in die Spielrunde ein, wenn die Partie dort noch kein Ergebnis hat. Steht schon ein anderes Ergebnis dort, bleibt es unverändert und die Meldung kommt in die Konfliktliste. |
| **an** | Jede Meldung kommt in die Konfliktliste. Die Turnierleitung wählt **Ergebnis übernehmen** (trägt es in Spielrunde bzw. Turnierbaum ein, der Sieger rückt vor) oder **Meldung verwerfen**. |

Erledigte Meldungen bleiben mit ✓ in der Konfliktliste stehen, damit die übrigen Zeilen nicht verrutschen.

### Live-Ansicht für einzelne Spieler (QR-Code)

**PTM-Online → QR-Code Live-Ansicht öffnen** zeigt den QR-Code zum persönlichen Live-Link einer Meldung – praktisch für Spieler, die ihren Link nicht mehr finden. Vorher in der Meldeliste eine Zelle in der Zeile der Meldung markieren. Voraussetzungen: die Meldung ist abgeglichen und bestätigt, und die Live-Ansicht ist freigeschaltet.

### Ankündigung

**PétTurnMngr → Ankündigung** (eigener Hauptmenüpunkt und Button in der Symbolleiste) schickt eine kurze Nachricht der Turnierleitung, z. B. „Mittagspause bis 13:30“:

- an die Live-Ansicht und die Turnierseite (wenn mit PTM-Online verbunden),
- an die Seiten des eingebauten Webservers (wenn er läuft),
- optional an einen WhatsApp-Chat.

Die Ankündigung funktioniert auch ohne PTM-Online.

---

## Turnier online abschließen

Nach der letzten Runde **PTM-Online → Turnier online abschließen** wählen. PTM fragt nacheinander:

1. **Abschließen?** Vorher werden Spielrunden, Rangliste und Spieleinstellungen aus dem Dokument vollständig übertragen, damit online der Endstand des Dokuments steht.
2. **Endrangliste veröffentlichen?** Die Rangliste des Dokuments erscheint als Endrangliste auf der Turnierseite.
3. **Teilnehmer benachrichtigen?** Alle bestätigten Teilnehmer erhalten Mail, Postfach-Nachricht und Push mit dem Link zur Endrangliste. Wer schon früher benachrichtigt wurde, wird nicht erneut angeschrieben.

Ist das Turnier **privat**, können die Teilnehmer die Endrangliste nur über den Freigabelink öffnen. Fehlt dieser, aktiviert PTM ihn für die Benachrichtigung automatisch.

Ein abgeschlossenes Online-Turnier lässt sich nicht mehr mit einem anderen Dokument verbinden. Ein späterer Rundenstart aus dem verbundenen Dokument nimmt es aber wieder auf.

---

## Alle Menüpunkte im Überblick

Untermenü **PétTurnMngr → PTM-Online**, in der Reihenfolge des Turnierablaufs:

| Menüpunkt | Funktion |
|---|---|
| Mit Online-Turnier verbinden | Dokument mit einem Online-Turnier verbinden (siehe oben) |
| Meldungen abgleichen | Anmeldungen in beide Richtungen abgleichen |
| Konfliktliste öffnen | Blatt **PTMOnline Konflikte** öffnen |
| Gemeldete Ergebnisse abholen | Ergebnismeldungen der Spieler sofort holen |
| Online-Turnier im Browser öffnen | Turnierverwaltung in PTM-Online öffnen |
| Live-Turnierseite öffnen | Öffentliche Turnierseite öffnen |
| QR-Code Live-Ansicht öffnen | QR-Code zum Live-Link der markierten Meldung |
| Sync pausieren / Sync fortsetzen | Übertragung anhalten bzw. wieder aufnehmen |
| Turnier online abschließen | Endstand übertragen, Endrangliste veröffentlichen, Teilnehmer benachrichtigen |
| Zuordnung vom Server wiederherstellen | Zuordnung Meldeliste ↔ Online-Anmeldungen neu aufbauen, z. B. nach Datenverlust |
| Verbindung trennen | Verbindung lösen; das Online-Turnier wird danach wieder in PTM-Online geführt |

Die wichtigsten Punkte gibt es auch als Buttons in der Symbolleiste **PétTurnMngr PTM-Online**.

Außerdem:

| Wo | Funktion |
|---|---|
| **PétTurnMngr → Ankündigung** | Ankündigung an Live-Ansicht, Webserver und ggf. WhatsApp |
| **PétTurnMngr → Konfiguration → PTM-Online** | Live-Ansicht, Ergebnismeldung, Ergebnisprüfung und Sync-Blatt ein-/ausschalten |
| **Extras → Optionen → PétTurnMngr → PTM Online** | API-Key, Basis-URL, Verbindung aktiv, Verbindungstest |

---

## Wo werden die Verbindungsdaten gespeichert?

| Was | Wo |
|---|---|
| API-Key und Basis-URL | LibreOffice-Einstellungen des Rechners – **nicht** im Dokument |
| Verbindung, Zuordnung Meldeliste ↔ Online-Anmeldungen, offene Übertragungen | Im Turnierdokument (Dokument-Eigenschaften, nicht sichtbar) |
| Entscheidungen zu Konflikten | Blatt **PTMOnline Konflikte** |

Wer die Verbindungsdaten sehen möchte, schaltet unter **PétTurnMngr → Konfiguration → PTM-Online** die Option **Sync-Blatt anzeigen** ein (Standard: aus). PTM legt dann das Blatt **PTMOnline Sync** an. Es ist rein informativ: PTM liest es nicht, Änderungen darin haben keine Wirkung. Ohne die Option gibt es das Blatt nicht – für den Betrieb wird es nicht gebraucht.

---

## Tipps

- **Vor dem ersten echten Turnier** einmal mit einem Testturnier üben: verbinden, abgleichen, eine Runde auslosen, ein Ergebnis in der Live-Ansicht melden, abschließen.
- **Ein Dokument, ein Rechner.** Mit dem verbundenen Dokument nur auf einem Rechner arbeiten. Eine Kopie, die parallel weiterbearbeitet wird, erkennt PTM-Online und hält deren Übertragung an.
- **Regelmäßig speichern.** Die Verbindung und die Zuordnung der Meldungen stehen im Dokument.
- **Nach dem Turnier:** **Turnier online abschließen**, danach **Verbindung trennen** und das Dokument archivieren.
- **Online-Turnier gelöscht?** Das Turnier läuft im Dokument normal weiter; PTM hebt die Verbindung auf.
- **Supermêlée:** Für jeden Spieltag ein eigenes Online-Turnier anlegen und nach dem Anlegen des Spieltags neu verbinden.
