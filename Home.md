# Pétanque-Turnier-Manager

Die kostenfreie Open-Source Boule-Turnierverwaltung – gebaut von einem Informatiker und Bouler für Bouler.

Einfache Erstellung und Verwaltung von Turnieren, komplett offline.
Eine kostenfreie [LibreOffice Calc](https://de.libreoffice.org/discover/calc/) Erweiterung/Extension.

- Voller Zugriff auf alle generierten Tabellen
- Keine gesperrten Felder oder Tabellen
- Beliebig erweiterbar mit eigenen Auswertungen/Makros
- Plattformunabhängig: Linux / Windows / macOS
- Komplett kostenfrei

[Installation](Installation) | [Download](https://github.com/michaelmassee/Petanque-Turnier-Manager/releases)

## Anforderungen

- **Java 25** (Temurin/Adoptium empfohlen)
- **LibreOffice 25.x** (ab 7.x funktioniert ebenfalls)
- Windows, Linux oder macOS

## Turniersysteme

| System | Status | Beschreibung |
|---|---|---|
| [Supermêlée](Supermelee) | ✓ vollständig | Spieler melden sich einzeln an; für jede Runde werden die Teams neu ausgelost (Triplette, bei ungerader Zahl mit Doublettes). Bei mehreren Spieltagen wird der schlechteste gestrichen. |
| [Schweizer System](Schweizer-System) | ✓ vollständig | Feste Teams, keine Ausscheidung – alle spielen alle Runden. Ab Runde 2 trifft Sieger auf Sieger und Verlierer auf Verlierer; sortiert nach Siegen und Buchholz. |
| [Liga](Liga) | ✓ vollständig | Feste Teams mit komplett vorab generiertem Rundenspielplan; jedes Team spielt gegen jedes andere, optional in mehreren Gruppen/Ligen. |
| [Jeder gegen Jeden](Jeder-gegen-Jeden) | ✓ vollständig | Round-Robin – jedes Team spielt genau einmal gegen jedes andere. Der vollständige Spielplan wird einmalig vorab erzeugt. |
| [K.-O.-System](KO-System) | ✓ vollständig | Direktausscheidung im Turnierbaum – eine Niederlage bedeutet das Aus. Krumme Teilnehmerzahlen werden per Cadrage-Vorrunde auf eine Zweierpotenz gebracht. |
| [Maastrichter System](Maastrichter-System) | ✓ vollständig | Drei Schweizer Vorrunden, danach Aufteilung der Gesamtrangliste in leistungsbasierte K.O.-Felder (A, B, C, D …), die jeweils separat im K.-O.-Modus ausgespielt werden. |
| [Poule-A/B](Poule-AB) | ✓ vollständig | Strukturierte Vorrunde in 4er-Poules (Double-Elimination-Light), anschließend getrenntes A- und B-K.O.-Turnier nach Vorrundenplatzierung. |
| [Kaskaden-K.O.](Kaskaden-KO) | ✓ vollständig | Erweitertes ABCD-K.O.: Verlierer scheiden nicht aus, sondern fallen in tiefere Consolante-Felder (bis zu A–H) – viele garantierte Spiele. |
| [Formule X](Formule-X) | ✓ vollständig | Rundensystem ohne Ausscheiden; alle spielen gleich viele Runden, ab Runde 2 nach Ranglistenplatz gepaart. Die Rangliste entsteht über eine eigene Wertungsformel (Siegaufschlag + Punkte + Differenz). |
| [Trip-Tête / Trio](Trip-Tete) | ✓ vollständig | Dreier-Teams treten je Begegnung in drei Disziplinen gegeneinander an – Triplette (3:3), Doublette (2:2) und Tête-à-tête (1:1); eine Begegnung umfasst drei Spiele. |

## Alle Wiki-Seiten

**Einstieg**
- [Installation](Installation)

**Weitere Turniersysteme** (siehe Tabelle oben für die vollständig dokumentierten Systeme)
- [Kölner Sextet](Koelner-Sextet)
- [Dänisches System](Daenisches-System)
- [Monrad-System](Monrad-System)
- [Tête-Series](Tete-Series)
- [Crazy-Mêlée](Crazy-Melee)
- [Arena-Pétanque](Arena-Petanque)
- [Systemvergleich](Systemvergleich)

**Referenz**
- [Turnieransicht](Turnieransicht)
- [Sidebar](Sidebar)
- [Konfiguration](Konfiguration)
- [Webserver](Webserver)
- [Formeln](Formeln)
- [Makros & Formeln](Makros-und-Formeln)
- [Entwicklungsumgebung](Entwicklungsumgebung)
