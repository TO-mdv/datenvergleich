# 700 Haltestellen · erster Top-5-Treffer

Öffentliches Dashboard: https://to-mdv.github.io/datenvergleich/lir-top500/

- 500 Schweizer Bahnhöfe: unveränderte SBB-DTV-Auswahl des bisherigen Benchmarks.
- 200 ausländische Haltestellen: höchste Fahrplanbedienung (`tripCountService`) im aktuellen INT-SYS, alle Länder und Verkehrsmittel. Generierte Stops sowie doppelte Global-IDs und normalisierte Namen pro Land werden ausgeschlossen. Dies ist keine weltweite Passagierrangliste.
- Ausland: Österreich 92, Deutschland 84, Frankreich 14, Liechtenstein 10. Landeszuordnung vorrangig DiDok und SYS/OMC, ergänzend SYS-Geografie.
- INT mit neuer Konfiguration und DELFI gegen PROD mit bisheriger Konfiguration ohne DELFI.
- Deutsch und Englisch getrennt umschaltbar; je 1400 Haltestellen-/Systemfälle. Alle Präfixe bis zum ersten Top-5-Treffer, ansonsten bis zum vollständigen Namen.
- Request: `NumberOfResults=10`, `IncludePtModes=true`, kein Typfilter. Tatsächliche Antworten können mehr Objekte enthalten. Orte und Adressen belegen ebenfalls Rangplätze.
- Ziel-ID pro System: Global-ID direkt oder eindeutiger normalisierter Name im selben Land. Fehlende/mehrdeutige Zuordnungen sind separat klassifiziert. Für sie werden trotzdem alle Präfixe abgefragt.
- Weniger Zeichen ist besser. Mittelwerte berücksichtigen nur gefundene Ziele; fehlende IDs sind keine Rangierungsfehler.
- Jede Spalte kann gefiltert, sortiert und ausgeblendet werden. Einstellungen bleiben lokal im Browser erhalten; die Ansicht lässt sich zurücksetzen.
- Details: Eingabeschritte sowie die tatsächlichen Top 5 beider Systeme; Pfeiltasten wechseln Schritt bzw. Haltestelle in der gefilterten Liste.
- 32 zusätzliche Kontrollanfragen für kurze Eingaben in de/en.
- JSON, CSV und Request-Vorlage stehen als Download bereit. Der letzte 600er-Lauf bleibt unter `previous-top5-600-20261126.json` erhalten.

Datenstand und Messzeit werden in der Seite ausgewiesen. Die SYS-Daten blieben während der Messung unverändert. Konfiguration, Datenumfang und Programmversionen unterscheiden sich zwischen INT und PROD; der Vergleich isoliert keine einzelne Einstellung. Es wurden keine Serverkonfigurationen geändert.

Die Seite nutzt ausschliesslich aufgezeichnete Antworten. Es werden keine Live-Anfragen an die Systeme gesendet. Öffentliche Exporte enthalten Haltestellennamen, Kennungen, Länder, Kennzahlen und Messergebnisse, keine Zugangsdaten, internen Service-URLs oder Rohkoordinaten. Das JSON nutzt `packed-top5-700-v1`: Die `top`-Einträge verweisen auf den gemeinsamen Haltestellenkatalog und werden beim Laden durch den Controller aufgelöst.
