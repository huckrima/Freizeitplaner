# Vorläufige Roadmap

Stand: 2026-12-03 · Phasenrahmen aus Arbeitsauftrag 001; Statusfortschreibung durch Arbeitsaufträge 002–004.

Die Phasen strukturieren die Projektierung. Ihre Ergebnisse werden geprüft und bei neuen Erkenntnissen aktualisiert. Spätere Entwicklung erfolgt iterativ und inkrementell in kleinen, getesteten Releases. Die Tabelle enthält weder verbindliche Termine noch Aufwands- oder Budgetschätzungen. Ein Phasenübergang erfordert die fachliche Freigabe durch huckrima; eine Empfehlung oder das Ende eines Arbeitspakets startet keine Folgephase automatisch.

| Phase | Ziel | Vorgesehene Ergebnisse | Abhängigkeiten | Abnahmepunkt |
| --- | --- | --- | --- | --- |
| P01 – Projektinitiierung | Gemeinsames Verständnis und Arbeitsbasis | Projektauftrag, Vision, Roadmap, Organisation, Entscheidungsregister, Workflow, Bericht | Arbeitsauftrag 001; zugängliches Repository | M01: Dokumentation vollständig, konsistent und geprüft; Projektinhaber nimmt Initiierung an. |
| P02 – Marktanalyse und Zielgruppen | Bedürfnisse und Alternativen untersuchen | Quellenbelegte Markt-/Wettbewerbsübersicht, Zielgruppenhypothesen, Nutzungssituationen, offene Forschungsfragen | M01 und gesonderter Auftrag | M02: Quellen und Annahmen getrennt; relevante Zielgruppen und Problemfelder freigegeben. |
| P03 – Anforderungsanalyse | Abnehmbaren Umfang bestimmen | Funktionale und nichtfunktionale Anforderungen, Prioritäten, begrenzter MVP-Vorschlag, Akzeptanzkriterien, Rückverfolgbarkeit | M02 und Vision; historische Vorbereitung mit Auftrag 003 erlaubt, fachliche Basis mit Auftrag 004 angenommen | M03: Anforderungen, MVP-Grenzen und messbare Abnahmekriterien freigegeben. |
| P04 – Fachkonzeption | Fachliches Verhalten eindeutig beschreiben | Aktivitäts-/Kategorienmodell, Interessen- und Erfahrungslogik, Filterregeln, Planungsregeln, Konflikt- und Leerzustände | M03 | M04: Fachmodell und repräsentative Szenarien einschließlich Ausnahmen freigegeben. |
| P05 – UX/UI-Design | Verständliche und zugängliche Bedienung entwerfen | Informationsarchitektur, Nutzerabläufe, Wireframes/Prototyp, responsive Zustände und Barrierearmutskriterien | M04; freigegebene Anforderungen | M05: Kernabläufe und kritische Zustände überprüft; Designumfang freigegeben. |
| P06 – Technische Architektur | Wartbare, kostengünstige Lösung festlegen | Begründeter Technologievergleich, Architekturentscheidung, Speicher-/Sicherungsansatz, Abhängigkeits- und Teststrategie | M03–M05; Klärung relevanter Lizenz-/Datenfragen | M06: Architektur und Voraussetzungen für die Implementierung ausdrücklich freigegeben. |
| P07 – MVP-Entwicklung | Freigegebenen Kernumfang funktionsfähig umsetzen | Kleine Inkremente, geprüfte Kernabläufe, versionierte interne Releases, aktualisierte Dokumentation | M06; freigegebener MVP; bei Nutzung fremder Inhalte/Libraries geklärte Nutzungsbedingungen | M07: MVP-Kriterien erfüllt, dokumentierte Prüfungen bestanden; interner MVP angenommen. |
| P08 – Funktionserweiterungen | Gezielte Ergänzungen aus Erkenntnissen umsetzen | Priorisierte Erweiterungen, inkrementelle Releases, jeweils passende Tests und Dokumentation | M07; gesondert freigegebener Erweiterungsumfang | M08: Beauftragte Erweiterungen angenommen oder ausdrücklich zurückgestellt; kein Zwang zum gesamten Zukunftsbild. |
| P09 – Qualitätssicherung und Beta | Gesamtnutzung und Betriebsbereitschaft prüfen | System-/Nutzungsprüfungen, Barrierearmuts-/Datenschutzprüfung im festgelegten Umfang, Fehlerbehandlung, Beta-Rückmeldungen | M07 und freigegebener bzw. zurückgestellter P08-Umfang; genehmigter Beta-Rahmen | M09: Vereinbarte Qualitätskriterien erfüllt; Restmängel bewertet; Veröffentlichungsreife fachlich entschieden. |
| P10 – Veröffentlichung und Weiterentwicklung | Kontrolliert veröffentlichen und pflegen | Freigegebener Veröffentlichungsweg, Lizenz-/Betriebsdokumentation, Release-Hinweise, Pflege- und Feedbackprozess | M09; ausdrückliche Lizenz-, Veröffentlichungs- und gegebenenfalls Kostenfreigabe | M10: Veröffentlichung ausdrücklich genehmigt und überprüft; Pflegeverantwortung geklärt. |

## Iteration und Qualität

Prüfungen beginnen mit dem ersten Arbeitspaket und begleiten alle späteren Inkremente. P09 bündelt die übergreifende Qualitätssicherung und Beta; sie ersetzt keine vorherigen Prüfungen. Erkenntnisse dürfen zu einer Rückkehr in frühere Phasen führen. Geänderte Anforderungen und Entscheidungen werden mit Wirkung auf bereits freigegebene Ergebnisse dokumentiert und erneut vorgelegt.

Die spätere Umsetzung eines Funktionsbereichs setzt konkrete Anforderungen voraus. Die Reihenfolge innerhalb P07/P08 wird nicht durch die Reihenfolge der Vision festgelegt. Kleine Releases folgen jeweils dem Ablauf Issue → Branch → Umsetzung → Prüfung → PR → Freigabe → Merge → Statuspflege.

## Aktueller Stand

| Meilenstein / Phase | Verifizierter Stand | Verbleibende Grenze |
| --- | --- | --- |
| P01 / M01 | INIT-001 durch Auftrag 002 angenommen; PR #2 regulär gemergt, Issue #1 geschlossen | Historischer Bericht 001 unverändert |
| P02 / M02 | RES-001 durch Auftrag 003 als Recherchegrundlage angenommen; Zielgruppenpriorität und POS04+POS05 durch Auftrag 004 entschieden; M02 konzeptionell angenommen (D014/D021) | Keine empirische Marktvalidierung |
| P03 / M03 | REQ-001 einschließlich FR-005-Korrektur durch Auftrag 004 fachlich angenommen; begrenzter C-Kern 37 FR /18 NFR und zukünftige Kriterien angenommen (D015/D021) | Offene Qualitätsmessgrößen/Referenzumgebung unter O08; kein vollständiger praktischer Qualitätsnachweis |
| P04 / M04 | CON-001 beauftragt und als Fachkonzept zur Prüfung vorgelegt | Neue Detailregeln und CQ-001–010 nicht eigenständig angenommen; M04 offen |
| P05–P10 | Nicht begonnen | Gesonderte Aufträge und Freigaben erforderlich, keine Implementierungsfreigabe |

## Übernahmen und historische Nachweise

- PR #2: Merge `dc2f609239bc576c60a7d5ee98d33421c801d61c`.
- PR #4: Merge `2e8f9f25bdacd370c39ec6c738a4122b5f60a9c5`.
- PR #6: nach Prüfung des freigegebenen Heads `e712311f18abb3408c30c3ebe3e8085ba09c7d2d` und der erwarteten Basis regulär übernommen mit `24d73969a4d2fafea43cc08296b3227d4ba5e228`; Dateibaum geprüft, Issue #5 geschlossen.
- [Berichte 001](../reports/001-initiation.md), [002](../reports/002-market-research.md) und [003](../reports/003-product-requirements.md) bleiben unverändert. Spätere Annahmen/Korrekturen stehen ausschließlich in aktuellen Dokumenten und [Bericht 004](../reports/004-functional-concept.md).

R13 empfiehlt nach fachlicher Annahme der P04-Ergebnisse einen gesonderten Auftrag für UX/UI mit Wireframes und interaktivem Prototyp. Das startet P05 nicht automatisch. Keine Termine, Aufwandsschätzungen oder Budgetberechnungen wurden ergänzt.
