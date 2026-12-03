# LIR Tester

Öffentliche, statische Ansicht aufgezeichneter Haltestellen-Suchanfragen:
https://to-mdv.github.io/datenvergleich/locationserver/

- Deutsch und Englisch stehen nebeneinander, jeweils mit einer einzigen Treffernspalte.
- **Hoch/Runter** wechselt einen Eingabeschritt, **Links/Rechts** den Testfall.
- Beide Sprachen verwenden immer denselben Testfall und Eingabeschritt.
- Alternativ stehen die kompakten Auswahlfelder in der Steuerzeile zur Verfügung.
- «Alle Treffer» zeigt die vollständigen aufgezeichneten OJP-Trefferlisten.
- Ein Treffer lässt sich aufklappen: globale Haltestellenkennung und EFA-Rang.
- Länderkennzeichen: CH grün, DE blau, AT rot, FR violett und weitere ISO-Ländercodes.
- Standardansicht: INT nach Bereinigung der Relevanzdatei gegenüber INT vorher (2.12.2026, gleicher SYS-Stand). Aktuelle DEV- und TEST-Profile stehen zusätzlich zur Verfügung.
- Deutsch und Englisch bilden je eine Gruppe; darin stehen INT neu und INT vorher nebeneinander. Pfeiltasten ändern alle vier Trefferlisten gemeinsam.
- Bei abweichendem Rang steht die Position im anderen System direkt am Treffer. «Nicht in dieser Trefferliste» bezeichnet nur die aufgezeichnete Antwort, nicht den gesamten Fahrplan.
- CH-/Nicht-CH-Zahlen, vollständige Trefferlisten, EFA-Reihenfolge und geprüfte Laufzeitkonfiguration sind verfügbar.
- Historische DEV-, TEST- und INT-Stände bleiben im Auswahlfeld «Ansicht» erhalten und sind ausdrücklich als historisch markiert.
- Die Adresszeile hält die Auswahl fest; der Link kann für einen konkreten Test geteilt werden.

Es werden keine Live-Anfragen an die Testsysteme gesendet. Die veröffentlichten
Daten enthalten ausschliesslich Haltestellennamen, öffentliche Kennungen,
Bewertungswerte, CH-Zuordnung und Testmetadaten. Keine Zugangsdaten,
internen Service-URLs oder Koordinaten werden veröffentlicht.

Für die Länderkennzeichen wird vorrangig `isoCountryCode` aus
[DiDok / SBB Open Data](https://data.sbb.ch/explore/dataset/dienststellen-gemass-opentransportdataswiss/)
verwendet. Ergänzend dienen eindeutige Global-ID-Namensräume und der geografische
Abgleich von SYS-Haltestellen mit
[Natural Earth Admin 0](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-admin-0-countries/).
Wenige verbleibende oder grenznahe Fälle wurden zusätzlich mit der eindeutigen
Ortssuche von [OpenStreetMap/Nominatim](https://nominatim.openstreetmap.org/) geprüft.
Die Quelle ist am Länderkennzeichen hinterlegt. «?» bedeutet, dass keine eindeutige
Zuordnung vorliegt. Die CH-Regionsprüfung der historischen Tests bleibt unverändert
an die damalige OMC-Zuordnung gebunden.

Aktueller Vergleich vom **2. Dezember 2026**: 23 bestehende Testfälle mit 134 Präfixen,
jeweils auf INT/PROD und in de/en. Insgesamt 1072 aufgezeichnete EFA-/OJP-Antworten.
OJP: Sprache explizit, `Type=stop`, `NumberOfResults=100`, keine Regionsvorgabe.
Der getrennte Top-5-Test mit 500 Schweizer und 200 ausländischen Haltestellen verwendet eine andere Anfragevorlage und ist unter ../lir-top500/ erreichbar.
Konfiguration und Datenbestand ändern sich gleichzeitig; der Vergleich ist kein isolierter Nachweis der Wirkung einer einzelnen Einstellung.

Die Statusprüfung der angezeigten Eingabe verwendet für alle Datenstände dieselben
aktuellen Erwartungen. Die Teststatistik zeigt zusätzlich die unveränderten
ursprünglichen Prüfungen der vollständigen Läufe. Die INT-SYS-Daten können vom
DEV-Datenstand abweichen; fehlende Kennungen sind deshalb nicht allein ein Beleg
für eine Konfigurationsregression.

Die Relevanzdatei und die Programmanpassungen gehören in das getrennte
Deployment-Repository; diese Seite dokumentiert nur deren beobachtete Ergebnisse.

Aktualisierung 3.12.2026: Je Stage (DEV/TEST/INT) und Sprache 268 EFA/OJP-Antworten aus 23 Testfällen sowie 47 LIR-Finetuning-Anfragen. Bestehende fachliche Soll-Abweichungen werden ausgewiesen. Alle vorherigen Messungen bleiben erhalten. Der Top-5-Benchmark enthält 500 CH- und 200 ausländische Ziele auf vier laufenden Systemen plus historischem INT-Vergleich.
