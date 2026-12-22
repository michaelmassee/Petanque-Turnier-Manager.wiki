# Update und Version zurücksetzen

Jede neue Version wird vor dem Release so gründlich wie möglich getestet. Trotzdem kann ein Fehler durchrutschen, der genau in eurem Turnier auftritt. Deshalb:

> ⚠️ **Nicht kurz vor Turnierbeginn updaten!**
> Aktualisiert in Ruhe, z. B. ein paar Tage vorher, und probiert die neue Version einmal an einer Kopie eurer Turnierdatei aus.
> **Macht euch vorher damit vertraut, wie ihr eine Version zurücksetzt** (siehe unten), damit ihr im Ernstfall nicht erst suchen müsst.

Welche Version installiert ist, steht in der [Sidebar](Sidebar).

---

## Vor dem Update: Kopie der Turnierdatei anlegen

Neue Versionen stellen eine Turnierdatei manchmal beim ersten PTM-Befehl einmalig um, zum Beispiel wenn eine neue Spalte dazukommt. Eine umgestellte Datei läuft mit der alten Version danach nicht mehr richtig.

**Deshalb vor jedem Update eine Kopie jeder laufenden Turnierdatei anlegen**, z. B. `Tete-Cup_vor_Update_5.40.65.ods`. Zurück zur alten Version geht es nur mit dieser Kopie.

Das gilt besonders für Turniere, die über längere Zeit laufen (Liga, Jahres-Cup mit mehreren Spieltagen).

---

## Update installieren

* **In LibreOffice:** `Extras` ▸ `Extensions` ▸ **Nach Updates suchen**
* **Oder per Download:** die neue Version von den [GitHub Releases](https://github.com/michaelmassee/Petanque-Turnier-Manager/releases) herunterladen und wie unter [Installation](Installation) beschrieben installieren.

Danach LibreOffice neu starten, die Turnierdatei öffnen, einmal die Rangliste aktualisieren und kurz prüfen, ob Spielrunden und Rangliste wie gewohnt aussehen.

Wird die Turnierdatei auf mehreren Rechnern bearbeitet, auf **allen** Rechnern dieselbe Version installieren.

---

## Version zurücksetzen

1. **Alte Version herunterladen:** [GitHub Releases](https://github.com/michaelmassee/Petanque-Turnier-Manager/releases) öffnen → gewünschte Version → unter **„Assets“** die Datei `PetanqueTurnierManager-<version>.oxt` herunterladen.
2. **Aktuelle Version entfernen:** In LibreOffice `Extras` ▸ `Extensions` öffnen → „Petanque-Turnier-Manager“ markieren → **Entfernen** → LibreOffice komplett beenden und neu starten.
3. **Alte Version installieren:** `Extras` ▸ `Extensions` ▸ **Hinzufügen** → die heruntergeladene `.oxt` wählen → LibreOffice neu starten.
4. **Mit der Kopie weiterarbeiten,** die ihr vor dem Update angelegt habt.
5. In der [Sidebar](Sidebar) prüfen, dass die gewünschte Version angezeigt wird.

> **Hinweis:** Öffnet ihr eine Datei, die schon mit einer neueren Version bearbeitet wurde, warnt PTM, dass die Datei neuer als das installierte Plugin ist. Dann bitte die Kopie von vor dem Update verwenden.

---

## Wann wird eine Turnierdatei umgestellt?

Nur bei diesen Versionen stellt PTM bestehende Turnierdateien um. Wer über eine dieser Versionen hinweg aktualisiert, kommt nur mit der Kopie von vor dem Update zurück:

| Ab Version | Was wird umgestellt |
|---|---|
| 5.50.12 | Training: Das Blatt „Teilnehmer“ bekommt die Spalten „Wunschgegner“ und „Gegner-Formation“ |
| 5.40.56 | Spielrunden (Schweizer, Maastrichter-Vorrunde, Formule X, Supermêlée) bekommen die ausgeblendete Spalte für „Anwurf auslosen“ |
| 5.40.53 | Mêlée-Anmeldung bekommt oben eine Status- und eine Zählerzeile |
| 5.40.46 | Einstellung „Zeitplan Anzahl Bahnen“ heißt jetzt „Anzahl Bahnen“ |

Zwischen den übrigen Versionen bleibt die Turnierdatei unverändert; ein Wechsel hin und zurück ist dort ohne Kopie möglich. Eine Kopie anzulegen schadet trotzdem nie.

Dokumente aus Versionen **vor 5.40.00** lassen sich mit aktuellen Versionen nur noch ansehen, aber nicht mehr bearbeiten.
