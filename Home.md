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
- Windows, Linux oder macOS 11 (Big Sur) oder neuer

## Turniersysteme

| System | Status | Beschreibung |
|---|---|---|
| [Supermêlée](Supermelee) | ✓ vollständig | Ideal für lockere Turniere. Spieler werden in jeder Runde (oder für das gesamte Turnier) neuen Teams und Gegnern zugelost. |
| [Schweizer System](Schweizer-System) | ✓ vollständig | Das fairste System für Turniere mit vielen Teilnehmern und begrenzter Zeit. Inklusive automatischer Berechnung von Siegen, Kugeldifferenz und (Fein-)Buchholz-Punkten zur exakten Ranglistenermittlung. |
| [Liga](Liga) | ✓ vollständig | Für die Organisation einer Vereins- oder Regionalliga mit festen Teams. Der Spielplan wird vorab generiert und legt fest, wer wann gegeneinander spielt. Die Rangliste wird nach Siegen, Kugeldifferenz und direktem Vergleich berechnet. Unterstützt HTML-Export der Ergebnisse und des Spielplans. |
| [Jeder gegen Jeden](Jeder-gegen-Jeden) | ✓ vollständig | Das klassische Ligasystem, bei dem jedes Team im Laufe des Turniers gegen jedes andere Team antritt. |
| [K.-O.-System](KO-System) | ✓ vollständig | Für klassische Finalrunden und reine K.-o.-Turniere. Ein Sieg bedeutet Weiterkommen, eine Niederlage das sofortige Ausscheiden. Die Paarungen folgen dem Überkreuz-System (1 vs. Letzter, 2 vs. Vorletzter …), sodass Top-Teams erst spät aufeinandertreffen. Bei Teilnehmerzahlen, die keine Zweierpotenz ergeben, wird automatisch eine Cadrage (Vorrunde) berechnet. |
| [Maastrichter System](Maastrichter-System) | ✓ vollständig | Kombiniert das Schweizer System mit K.-o.-Finalrunden. In mehreren Vorrunden (2–5) werden die Teams nach dem Schweizer Algorithmus ausgeglichen gepaart. Anschließend werden die Teams nach Siegen in Leistungsklassen (A, B, C, D) eingeteilt – jede Klasse trägt ihr eigenes K.-o.-Finale aus. Ergebnis: vier Turniersieger, faire Gruppenaufteilung, spannende Finalrunden. |
| [Poule-A/B](Poule-AB) | ✓ vollständig | Klassischer Modus mit Gruppenphase (Poules) im Double-Elimination-Light-Verfahren und anschließender Aufteilung in A-Turnier (Hauptturnier) und B-Turnier (Consolante). |
| [Kaskaden-K.O.](Kaskaden-KO) | ✓ vollständig | Erweitert das klassische ABCD-KO-System um beliebig viele Ebenen (E, F, G, H …). Anstatt früh auszuscheiden, kaskadieren unterlegene Teams schrittweise in tieferliegende Consolante-Turniere. Nach einer konfigurierbaren Mindestanzahl von Runden wechselt jede Ebene in den reinen K.-o.-Modus – mit eigener Cadrage falls nötig. Geeignet für mittlere bis große Turniere (ab 16 Teams). |
| [Formule X](Formule-X) | ✓ vollständig | Modernes Rundensystem aus dem französischen Pétanque-Turnierbetrieb – ideal für große Teilnehmerfelder und Turniere mit Zeitlimit. Alle Teams spielen gleich viele Runden, niemand scheidet aus. Die Rangliste entsteht durch eine klare Summenwertung (Siegaufschlag + eigene Punkte + Differenzpunkte) – ganz ohne Buchholz. Runde 1 wird frei gelost, danach werden jeweils Platz 1 vs. 2, 3 vs. 4 usw. gepaart. |
| [Trip-Tête / Trio](Trip-Tete) | ✓ vollständig | Teamformat für Dreiermannschaften, bei dem jede Begegnung aus Triplette, Doublette und Tête-à-tête besteht. Nach dem gemeinsamen Triplette teilt sich das Team taktisch auf: zwei Spieler bestreiten das Doublette, ein Spieler das Tête-à-tête. Geeignet für kompakte Mannschaftsturniere mit viel Abwechslung und klarer Begegnungswertung. |

## Alle Wiki-Seiten

**Einstieg**
- [Installation](Installation)
- [Update und Version zurücksetzen](Update-und-Version-zuruecksetzen)

**Weitere Turniersysteme** (siehe Tabelle oben für die vollständig dokumentierten Systeme)
- [Kölner Sextet](Koelner-Sextet)
- [Dänisches System](Daenisches-System)
- [Monrad-System](Monrad-System)
- [Tête-Series](Tete-Series)
- [Crazy-Mêlée](Crazy-Melee)
- [Arena-Pétanque](Arena-Petanque)
- [Systemvergleich](Systemvergleich)

**Vereinstraining**
- [PTM-Training](Training) – Spiele für den Trainingsabend zusammenstellen, ohne Ergebnisse und Rangliste

**Referenz**
- [Turnieransicht](Turnieransicht)
- [Sidebar](Sidebar)
- [Konfiguration](Konfiguration)
- [WhatsApp](WhatsApp)
- [Webserver](Webserver)
- [Composite Views](Composite-Views)
- [Webserver-Regie](Webserver-Regie)
- [Turnier-Startseite](Turnier-Startseite)
- [Mêlée-Anmeldung](Melee-Anmeldung)
- [PTM-Online](PTM-Online)
- [FTP-Server](FTP-Server)
- [KI-Assistent](KI-Assistent)
- [Siegergeld](Siegergeld)
- [Planungsrechner](Planungsrechner)
- [Formeln](Formeln)
- [Makros & Formeln](Makros-und-Formeln)
- [Zeitplan-Feature](Zeitplan-Feature)

**Für Entwickler**
- [Entwicklungsumgebung](Entwicklungsumgebung)
- [Architektur: Threading](Architektur-Threading)
- [Architektur: Blattschutz](Architektur-Blattschutz)
