# 700 Haltestellen · erster Top-5-Treffer

Öffentliches Dashboard: https://to-mdv.github.io/datenvergleich/lir-top500/

- 500 Schweizer Bahnhöfe: unveränderte SBB-DTV-Auswahl des bisherigen Benchmarks.
- 200 ausländische Haltestellen: höchste Fahrplanbedienung (`tripCountService`) im aktuellen INT-SYS, alle Länder und Verkehrsmittel. Generierte Stops sowie doppelte Global-IDs und normalisierte Namen pro Land werden ausgeschlossen. Dies ist keine weltweite Passagierrangliste.
- Ausland: Österreich 92, Deutschland 84, Frankreich 14, Liechtenstein 10. Landeszuordnung vorrangig DiDok und SYS/OMC, ergänzend SYS-Geografie.
- Frischer Lauf vom 3.12.2026: DEV, TEST, INT und PROD. Links und rechts frei auswählbar; Standard INT nach Bereinigung gegenüber INT vor Bereinigung (2.12.2026, gleicher SYS-Stand). DEV und PROD haben ältere Daten ohne DELFI.
- Deutsch und Englisch getrennt umschaltbar; je 2800 frische Haltestellen-/Systemfälle plus 700 historische INT-Fälle. Alle Präfixe bis zum ersten Top-5-Treffer, ansonsten bis zum vollständigen Namen.
- Request: `NumberOfResults=10`, `IncludePtModes=true`, kein Typfilter. Tatsächliche Antworten können mehr Objekte enthalten. Orte und Adressen belegen ebenfalls Rangplätze.
- Ziel-ID pro System: Global-ID direkt oder eindeutiger normalisierter Name im selben Land. Fehlende/mehrdeutige Zuordnungen sind separat klassifiziert. Für sie werden trotzdem alle Präfixe abgefragt.
- Weniger Zeichen ist besser. Mittelwerte berücksichtigen nur gefundene Ziele; fehlende IDs sind keine Rangierungsfehler.
- Jede Spalte kann gefiltert, sortiert und ausgeblendet werden. Einstellungen bleiben lokal im Browser erhalten; die Ansicht lässt sich zurücksetzen.
- Details: Eingabeschritte sowie die tatsächlichen Top 5 beider Systeme; Pfeiltasten wechseln Schritt bzw. Haltestelle in der gefilterten Liste.
- 64 frische und 16 historische Kontrollanfragen für kurze Eingaben in de/en.
- JSON, CSV und Request-Vorlage stehen als Download bereit. Der bisherige 700er-Lauf bleibt unter `previous-top5-700-20261202.json` erhalten. Der letzte 600er-Lauf bleibt unter `previous-top5-600-20261126.json` erhalten.

Datenstand und Messzeit werden in der Seite ausgewiesen. Die SYS-Daten blieben während der Messung unverändert. Die Relevanzdateien von DEV, TEST und INT wurden bereinigt und mit aktuellen Stop-IDs ausgerollt. 200 ausländische Testziele erhalten mindestens 100; wichtige zusätzliche Knoten 350, zentrale Hauptbahnhöfe 400. Bestehende höhere Werte bleiben erhalten. QUALITY bleibt vor REGION. PROD wurde nicht geändert. INT vorher/nachher nutzt denselben SYS-Stand; Vergleiche mit DEV/PROD enthalten zusätzlich Datenunterschiede.

Die Seite nutzt ausschliesslich aufgezeichnete Antworten. Es werden keine Live-Anfragen an die Systeme gesendet. Öffentliche Exporte enthalten Haltestellennamen, Kennungen, Länder, Kennzahlen und Messergebnisse, keine Zugangsdaten, internen Service-URLs oder Rohkoordinaten. Das JSON nutzt `packed-top5-700-v1`: Die `top`-Einträge verweisen auf den gemeinsamen Haltestellenkatalog und werden beim Laden durch den Controller aufgelöst.

Relevanz und Zuordnung: Alle erzeugten Zeilen wurden auf eindeutige, aktuelle Stop-IDs, Namen und OMCs der jeweiligen Stage geprüft. Keine inaktive Fremd-ID wird vorsorglich eingetragen. 25 alte IDs und die falsche Bremen-Zuordnung wurden bereinigt. Die zusätzlich ausgewählten Knoten sind unter `relevance-hubs.json` dokumentiert.

Gezielte Korrektur: Wien Hbf hatte auf einem alten, nicht bedienten Alias Relevanz 1000. Bei der Zuordnung auf den bedienten DELFI-Eintrag wurde dies in der abschliessenden Datei auf 400 korrigiert, um Winterthur bei «wi» zuerst zu erhalten. Andere bestehende höhere Werte wurden nicht abgesenkt.
