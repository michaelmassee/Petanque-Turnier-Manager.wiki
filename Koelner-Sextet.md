# Kölner Sextet

> **Hinweis:** Dieses Turniersystem ist in der aktuellen Version des Petanque-Turnier-Managers noch nicht implementiert. Die Beschreibung dient als fachliche Referenz.

## Grundkonzept

Das Kölner Sextet ist ein traditionsreiches Boule-Turniersystem, das seit **1989** jährlich an Fronleichnam im Kölner Friedenspark ausgetragen wird. Es wurde von Hartmut Zänder entwickelt.

Kernprinzip: **Teams aus 6 Spielern** absolvieren jeweils **6 Spiele** in drei verschiedenen Disziplinen:
- 3× Triplette
- 2× Doublette
- 1× Tête-à-tête

Die Teamzusammenstellungen pro Runde werden **computergestützt** bestimmt.

## Teamstruktur

Jedes Sextet bekommt bei der Anmeldung:
- eine **Teamnummer**
- jedem Spieler wird ein **Buchstabe A–F** zugewiesen (muss sichtbar getragen werden)

Beispiel:
```
Team 42: A=Ben, B=Sara, C=Armin, D=Leo, E=Mona, F=Jule
```

## Computerprogramm-Ausgabe

Das Programm legt für jede Runde fest:
- wer mit wem spielt (z. B. ACF → Triplette, BE → Doublette, D → Tête)
- gegen welche Teamnummer

Beispielausgabe:
```
ACF – Triplette  vs  Team 19
BE  – Doublette  vs  Team 47
D   – Tête       vs  Team 53
```

## Turnierablauf

- 6 Runden, jede Runde enthält: 1 Triplette + 1 Doublette + 1 Tête-à-tête
- Alle Spieler sind in jeder Runde aktiv
- **Keine K.O.-Phase** — die Gesamttabelle entscheidet

## Wertungssystem

- Sieg = 1 Punkt pro Partie
- Rangliste nach Gesamtpunkten über alle 6 Runden

## Menü-Workflow

| Menüpunkt | Beschreibung |
|---|---|
| Start | Neues Turnier anlegen |
| Neue Meldeliste | Meldeliste anlegen (Teams à 6 Spieler) |
| Neue Spielrunde | Nächste Runde generieren |
| Rangliste | Rangliste erstellen |
