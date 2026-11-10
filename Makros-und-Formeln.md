# Makros & Formeln – Öffentliche API

Das Plugin stellt eine öffentliche API für die Nutzung in LibreOffice Basic-Makros und Calc-Formeln bereit.

---

## VB-Makros – Befehle auslösen (`ptm:` Protokoll)

Alle Menüaktionen des Plugins können über `DispatchHelper.executeDispatch()` aus Makros aufgerufen werden. Diese Aufrufe sind **fire-and-forget** (kein Rückgabewert).

**Grundmuster:**
```basic
Sub PtmBefehlAusfuehren(befehl As String)
    Dim oFrame As Object
    Dim oDispatcher As Object
    oFrame = ThisComponent.CurrentController.Frame
    oDispatcher = createUnoService("com.sun.star.frame.DispatchHelper")
    oDispatcher.executeDispatch(oFrame, "ptm:" & befehl, "", 0, Array())
End Sub
```

### Supermêlée

| Befehl | Beschreibung |
|---|---|
| `ptm:neue_meldeliste` | Neues Supermêlée-Turnier erstellen |
| `ptm:update_meldeliste` | Meldeliste aktualisieren |
| `ptm:anmeldungen` | Anmeldungs-Sheet erstellen |
| `ptm:teilnehmer` | Teilnehmer-Sheet erstellen |
| `ptm:naechste_spielrunde` | Nächste Spielrunde auslosen |
| `ptm:aktuelle_spielrunde` | Aktuelle Spielrunde neu auslosen |
| `ptm:super_spielrundeplan` | Spielrundenplan erstellen |
| `ptm:spieltag_rangliste` | Spieltag-Rangliste berechnen |
| `ptm:spieltag_rangliste_sort` | Spieltag-Rangliste sortieren |
| `ptm:naechste_spieltag` | Nächsten Spieltag beginnen |
| `ptm:supermelee_endrangliste` | Endrangliste berechnen |
| `ptm:supermelee_endrangliste_sort` | Endrangliste sortieren |
| `ptm:supermelee_teampaarungen` | Team-Paarungen-Sheet erstellen |
| `ptm:supermelee_validate` | Spielrunde validieren |
| `ptm:supermelee_spieltagrangliste_validate` | Spieltag-Rangliste validieren |

### Liga

| Befehl | Beschreibung |
|---|---|
| `ptm:liga_neue_meldeliste` | Neues Liga-Turnier erstellen |
| `ptm:liga_update_meldeliste` | Meldeliste aktualisieren |
| `ptm:liga_spielplan` | Spielplan berechnen |
| `ptm:liga_rangliste` | Rangliste berechnen |
| `ptm:liga_rangliste_sortieren` | Rangliste sortieren |
| `ptm:liga_direktvergleich` | Direktvergleich berechnen |
| `ptm:liga_export` | Liga-Daten exportieren |

### Jeder gegen Jeden

| Befehl | Beschreibung |
|---|---|
| `ptm:jgj_neue_meldeliste` | Neues JgJ-Turnier erstellen |
| `ptm:jgj_update_meldeliste` | Meldeliste aktualisieren |
| `ptm:jgj_spielplan` | Spielplan berechnen |
| `ptm:jgj_rangliste` | Rangliste berechnen |
| `ptm:jgj_rangliste_sortieren` | Rangliste sortieren |
| `ptm:jgj_direktvergleich` | Direktvergleich berechnen |

### Schweizer System

| Befehl | Beschreibung |
|---|---|
| `ptm:schweizer_start` | Neues Schweizer Turnier erstellen |
| `ptm:schweizer_neue_meldeliste` | Neue Meldeliste erstellen |
| `ptm:schweizer_update_meldeliste` | Meldeliste aktualisieren |
| `ptm:schweizer_naechste_spielrunde` | Nächste Spielrunde auslosen |
| `ptm:schweizer_aktuelle_spielrunde` | Aktuelle Spielrunde neu auslosen |
| `ptm:schweizer_rangliste` | Rangliste berechnen |
| `ptm:schweizer_rangliste_sortieren` | Rangliste sortieren |

### Maastrichter System

| Befehl | Beschreibung |
|---|---|
| `ptm:maastrichter_naechste_vorrunde` | Nächste Vorrunde erzeugen |
| `ptm:maastrichter_aktuelle_vorrunde` | Aktuelle Vorrunde neu auslosen |
| `ptm:maastrichter_vorrunden_rangliste` | Vorrunden-Rangliste berechnen |

### Formule X

| Befehl | Beschreibung |
|---|---|
| `ptm:formulex_naechste_spielrunde` | Nächste Spielrunde auslosen |
| `ptm:formulex_aktuelle_spielrunde` | Aktuelle Spielrunde neu auslosen |
| `ptm:formulex_rangliste` | Rangliste berechnen |

### Alle Spielrunden-Systeme

| Befehl | Beschreibung |
|---|---|
| `ptm:spielrunde_wertung` | Aktive Spielrunde werten / nicht werten (Supermêlée, Schweizer, Maastrichter, Formule X); siehe [Spielrunde werten / nicht werten](Spielrunde-nicht-werten) |

Die Hinweise zum sicheren Einsatz der Neu-Auslosung stehen unter
[Spielrunde neu auslosen](Spielrunde-neu-auslosen).

### Sonstige

| Befehl | Beschreibung |
|---|---|
| `ptm:abbruch` | Laufende Operation abbrechen |
| `ptm:konfiguration_turnier` | Turnier-Konfiguration öffnen |
| `ptm:konfiguration_kopffusszeilen` | Kopf-/Fußzeilen konfigurieren |
| `ptm:konfiguration_farben` | Farben konfigurieren |
| `ptm:releaseInfosAnzeigen` | Release-Infos anzeigen |
| `ptm:downloadExtension` | Extension herunterladen |
| `ptm:direktAktualisieren` | Extension direkt aktualisieren |
| `ptm:logfileAnzeigen` | Log-Datei öffnen |
| `ptm:processboxAnzeigen` | Prozess-Box anzeigen |

---

## VB-Makros – Daten abfragen (`PtmPublicService`)

Für Makros, die **Daten zurückbekommen** müssen, steht der `PtmPublicService` bereit. Dieser wird mit `createUnoService()` instanziiert und liefert direkte Rückgabewerte.

**Voraussetzung:** Das Plugin muss installiert sein und ein Turnierdokument muss geöffnet sein.

### Verfügbare Methoden

| Methode | Rückgabe | Beschreibung |
|---|---|---|
| `getTurniersystem()` | String | Name des aktiven Turniersystems |
| `getAktuelleRunde()` | Integer | Aktuelle Rundennummer (0 = kein Turnier) |
| `getAktuellerSpieltag()` | Integer | Aktueller Spieltag (0 = kein Spieltag) |
| `isOperationAktiv()` | Boolean | `True` wenn gerade eine Operation läuft |

### Mögliche Rückgabewerte von `getTurniersystem()`

- `"Supermêlée"`
- `"Liga"`
- `"Jeder gegen Jeden"`
- `"Maastricht"`
- `"Schweizer"`
- `"K.-O."`
- `"Poule A/B"`
- `"Kaskaden-KO"`
- `"Formule X"`
- `"Trip-Tête"`
- `"Kein"` (kein Turniersystem aktiv)

### Beispiel

```basic
Sub TurnierInfoAnzeigen()
    Dim oApi As Object
    oApi = createUnoService("de.petanqueturniermanager.PublicService")

    Dim system As String
    system = oApi.getTurniersystem()

    If system = "Kein" Then
        MsgBox "Kein aktives Turnier."
        Exit Sub
    End If

    Dim runde As Integer
    runde = oApi.getAktuelleRunde()

    Dim spieltag As Integer
    spieltag = oApi.getAktuellerSpieltag()

    Dim meldung As String
    meldung = "System:   " & system & Chr(10)
    meldung = meldung & "Runde:    " & runde & Chr(10)
    If spieltag > 0 Then
        meldung = meldung & "Spieltag: " & spieltag & Chr(10)
    End If
    If oApi.isOperationAktiv() Then
        meldung = meldung & Chr(10) & "⚠ Eine Operation läuft gerade."
    End If

    MsgBox meldung, 0, "Turnier-Info"
End Sub
```

---

## Calc-Formeln (`PTM.ALG.*`)

Alle Formeln stehen in jedem Calc-Sheet des Turnierdokuments zur Verfügung und können direkt in Zellen eingegeben werden.

### PTM.ALG.TURNIERSYSTEM()

Gibt den Namen des aktiven Turniersystems zurück.

```
=PTM.ALG.TURNIERSYSTEM()
```

**Rückgabe:** String, z. B. `"Supermêlée"`, `"Liga"`, `"Jeder gegen Jeden"`, `"Schweizer"`, `"Formule X"`, `"Trip-Tête"` oder `"Kein"`.

---

### PTM.ALG.AKTUELLE_RUNDE()

Gibt die aktuelle Rundennummer zurück.

```
=PTM.ALG.AKTUELLE_RUNDE()
```

**Rückgabe:** Integer (0 wenn kein Turnier aktiv)

---

### PTM.ALG.AKTUELLE_SPIELTAG()

Gibt den aktuellen Spieltag zurück (relevant für Supermêlée).

```
=PTM.ALG.AKTUELLE_SPIELTAG()
```

**Rückgabe:** Integer (0 wenn kein Spieltag vorhanden)

---

### PTM.ALG.OPERATION_AKTIV()

Gibt 1 zurück, wenn gerade eine Hintergrund-Operation (z.B. Rangliste berechnen) läuft.

```
=PTM.ALG.OPERATION_AKTIV()
```

**Rückgabe:** Integer (1 = aktiv, 0 = inaktiv)

---

### PTM.ALG.INTPROPERTY(propname)

Liest einen ganzzahligen Konfigurationswert aus den Dokumenteigenschaften.

```
=PTM.ALG.INTPROPERTY("AnzahlRunden")
```

**Parameter:** `propname` – Name der Dokumenteigenschaft (String)
**Rückgabe:** Integer (0 wenn nicht vorhanden)

---

### PTM.ALG.STRINGPROPERTY(propname)

Liest einen Text-Konfigurationswert aus den Dokumenteigenschaften.

```
=PTM.ALG.STRINGPROPERTY("TurnierName")
```

**Parameter:** `propname` – Name der Dokumenteigenschaft (String)
**Rückgabe:** String

---

### PTM.ALG.DIREKTVERGLEICH(teamA; teamB; begegnungen; siege; spielpunkte)

Berechnet den Direktvergleich zwischen zwei Teams.

```
=PTM.ALG.DIREKTVERGLEICH(A2; B2; Paarungen; Siege; Punkte)
```

Weitere Details: siehe [Formeln](Formeln)

---

### PTM.ALG.BOOLEANPROPERTY(propname)

Liest einen Boolean-Konfigurationswert aus den Dokumenteigenschaften.

```
=PTM.ALG.BOOLEANPROPERTY("SetzpositionenBeachten")
```

**Parameter:** `propname` – Name der Dokumenteigenschaft (String)
**Rückgabe:** Integer (0/1)

---

### PTM.ALG.TEAMANZEIGE(teamnameAnzeigen; anzSpieler; vereinsnameAnzeigen; meldelistenZeile)

Formatiert eine Meldelisten-Zeile als Team-Anzeigetext.

Weitere Details: siehe [Formeln](Formeln)

---

## Weitere Funktionsfamilien

Neben `PTM.ALG.*` stellt das Plugin noch weitere Funktionspräfixe bereit. Die vollständige
Parameter-Referenz für alle folgenden Funktionen steht in [Formeln](Formeln):

| Präfix | Zweck |
|---|---|
| `PTM.CADRAGE.*` | Cadrage-Berechnungen für das K.-O.-System (Anzahl Cadrage-Teams, Ziel-Teamanzahl, ...) |
| `PTM.SUPERMELEE.*` | Doublette-/Triplette-Aufteilung und Paarungs-/Bahnenberechnung für Supermêlée |
| `PTM.POULE.*` | Gruppeneinteilung (Vierer-/Dreiergruppen) für Poule-A/B |
| `PTM.DB.SPIELER.*` | Zugriff auf die Spieler-Datenbank (Anzahl, Suche) |
| `PTM.PLANUNG.*` | Eigenständiger Planungsrechner (Durchgänge pro Runde, Zeitlimit, Turnierende, kompletter Zeitplan) – siehe auch [Planungsrechner](Planungsrechner) |

---

## Formeln in VB-Makros setzen

Formeln können auch per Makro in Zellen eingetragen werden:

```basic
Sub FormelInZelleSetzen()
    Dim oSheet As Object
    Dim oZelle As Object
    oSheet = ThisComponent.Sheets.getByIndex(0)
    oZelle = oSheet.getCellByPosition(0, 0) ' Zelle A1

    ' Formel in Zelle schreiben
    oZelle.setFormula("=PTM.ALG.AKTUELLE_RUNDE()")
End Sub
```

---

## Komplettbeispiel: Automatisiertes Turnier-Reporting

```basic
' Führt nach jeder Spielrunde automatisch Rangliste + Report aus.
' Aufruf z.B. per Button-Klick oder Event.
Sub NaechsteRundeUndReport()
    Dim oApi As Object
    oApi = createUnoService("de.petanqueturniermanager.PublicService")

    ' Abbruch wenn Operation läuft
    If oApi.isOperationAktiv() Then
        MsgBox "Es läuft gerade eine Operation. Bitte warten.", 48
        Exit Sub
    End If

    Dim system As String
    system = oApi.getTurniersystem()

    Dim oFrame As Object
    Dim oDispatcher As Object
    oFrame = ThisComponent.CurrentController.Frame
    oDispatcher = createUnoService("com.sun.star.frame.DispatchHelper")

    ' Systemspezifische Aktion
    Select Case system
        Case "Schweizer"
            oDispatcher.executeDispatch(oFrame, "ptm:schweizer_naechste_spielrunde", "", 0, Array())
        Case "Supermêlée"
            oDispatcher.executeDispatch(oFrame, "ptm:naechste_spielrunde", "", 0, Array())
        Case "Liga"
            oDispatcher.executeDispatch(oFrame, "ptm:liga_spielplan", "", 0, Array())
        Case "Jeder gegen Jeden"
            oDispatcher.executeDispatch(oFrame, "ptm:jgj_spielplan", "", 0, Array())
        Case "Trip-Tête"
            oDispatcher.executeDispatch(oFrame, "ptm:triptete_spielplan", "", 0, Array())
        Case Else
            MsgBox "Kein aktives Turnier.", 48
            Exit Sub
    End Select

    ' Kurze Pause (Operation läuft asynchron)
    Wait 500

    ' Neue Runde auslesen und ausgeben
    Dim neueRunde As Integer
    neueRunde = oApi.getAktuelleRunde()
    MsgBox "Runde " & neueRunde & " wurde gestartet.", 64, "Turnier-Manager"
End Sub
```
