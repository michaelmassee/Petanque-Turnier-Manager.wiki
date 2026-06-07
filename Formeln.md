# Formeln (Calc-Funktionen)

Das Plugin stellt eigene Calc-Funktionen mit dem Prefix `PTM.ALG.` bereit. Diese können in beliebigen Zellen des Turnierdokuments verwendet werden.

---

## PTM.ALG.TURNIERSYSTEM()

**Parameter:** keine

**Rückgabe:** String

Gibt den Namen des im Dokument aktiven Turniersystems zurück.

Mögliche Rückgabewerte:
- `"Supermelée"`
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

**Beispiel:**
```
=PTM.ALG.TURNIERSYSTEM()
```

---

## PTM.ALG.INTPROPERTY(propname)

**Parameter:**
- `propname` – Name der Dokumenteigenschaft (String)

**Rückgabe:** Integer (0, wenn die Eigenschaft nicht vorhanden ist)

Liest einen ganzzahligen Konfigurationswert aus den Dokumenteigenschaften. Nützlich für eigene Formeln, die auf die Turnierkonfiguration zugreifen.

**Beispiel:**
```
=PTM.ALG.INTPROPERTY("AnzahlRunden")
```

---

## PTM.ALG.STRINGPROPERTY(propname)

**Parameter:**
- `propname` – Name der Dokumenteigenschaft (String)

**Rückgabe:** String (Fehlermeldung, wenn die Eigenschaft nicht vorhanden ist)

Liest einen Text-Konfigurationswert aus den Dokumenteigenschaften.

**Beispiel:**
```
=PTM.ALG.STRINGPROPERTY("TurnierName")
```

---

## PTM.ALG.DIREKTVERGLEICH(teamA; teamB; begegnungen; siege; spielpunkte)

**Parameter:**
- `teamA` – Team-ID von Team A (Integer)
- `teamB` – Team-ID von Team B (Integer)
- `begegnungen` – 2D-Array mit Spielpaarungen `[team1_id, team2_id]`
- `siege` – 2D-Array mit Siegen `[siege_team1, siege_team2]`
- `spielpunkte` – 2D-Array mit Punkten `[punkte_team1, punkte_team2]`

**Rückgabe:** Integer-Code

| Code | Bedeutung |
|---|---|
| `2` | Team A hat den Direktvergleich gewonnen |
| `1` | Team A hat den Direktvergleich verloren |
| `0` | Unentschieden |
| `3` | Kein Ergebnis (Teams haben nie gegeneinander gespielt) |
| `-1` | Fehler (ungültige Parameter) |

Berechnet den Direktvergleich zwischen zwei Teams nach Pétanque-Regeln:
1. Mehr Siege gewinnt
2. Bei Gleichstand der Siege: mehr Spielpunkte gewinnt
3. Sonst: Unentschieden

**Beispiel (Liga/JgJ):**
```
=PTM.ALG.DIREKTVERGLEICH(A2; B2; Paarungen; Siege; Punkte)
```
