# Vorläufige Roadmap

Stand: 2026-12-03 · Phasenrahmen aus Arbeitsauftrag 001; Statusfortschreibung durch Arbeitsaufträge 002/003.

Die Phasen strukturieren die Projektierung. Ihre Ergebnisse werden geprüft und bei neuen Erkenntnissen aktualisiert. Spätere Entwicklung erfolgt iterativ und inkrementell in kleinen, getesteten Releases. Die Tabelle enthält weder verbindliche Termine noch Aufwands- oder Budgetschätzungen. Ein Phasenübergang erfordert die fachliche Freigabe durch huckrima; eine Empfehlung oder das Ende eines Arbeitspakets startet keine Folgephase automatisch.

| Phase | Ziel | Vorgesehene Ergebnisse | Abhängigkeiten | Abnahmepunkt |
| --- | --- | --- | --- | --- |
| P01 – Projektinitiierung | Gemeinsames Verständnis und Arbeitsbasis | Projektauftrag, Vision, Roadmap, Organisation, Entscheidungsregister, Workflow, Bericht | Arbeitsauftrag 001; zugängliches Repository | M01: Dokumentation vollständig, konsistent und geprüft; Projektinhaber nimmt Initiierung an. |
| P02 – Marktanalyse und Zielgruppen | Bedürfnisse und Alternativen untersuchen | Quellenbelegte Markt-/Wettbewerbsübersicht, Zielgruppenhypothesen, Nutzungssituationen, offene Forschungsfragen | M01 und gesonderter Auftrag | M02: Quellen und Annahmen getrennt; relevante Zielgruppen und Problemfelder freigegeben. |
| P03 – Anforderungsanalyse | Abnehmbaren Umfang bestimmen | Funktionale und nichtfunktionale Anforderungen, Prioritäten, begrenzter MVP-Vorschlag, Akzeptanzkriterien, Rückverfolgbarkeit | M02 vor endgültiger Anforderungsfreigabe; vorbereitende REQ-001-Analyse mit Auftrag 003 ausdrücklich erlaubt; Vision und offene Entscheidungen | M03: Anforderungen, MVP-Grenzen und messbare Abnahmekriterien freigegeben. |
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

P01 und M01 sind abgeschlossen: huckrima hat INIT-001 in Arbeitsauftrag 002 ausdrücklich angenommen. PR #2 wurde am 2026-12-03 als regulärer Merge-Commit `dc2f609239bc576c60a7d5ee98d33421c801d61c` nach Prüfung des freigegebenen Heads übernommen; Issue #1 ist geschlossen.

RES-001 wurde mit Arbeitsauftrag 003 als konzeptionelle Recherchegrundlage ausdrücklich angenommen. PR #4 wurde am 2026-12-03 regulär mit Merge-Commit `2e8f9f25bdacd370c39ec6c738a4122b5f60a9c5` übernommen; Issue #3 ist geschlossen. Der [historische Bericht 002](../reports/002-market-research.md) bleibt unverändert. Damit sind weder Marktannahmen empirisch bestätigt noch endgültige Zielgruppen/Positionierung entschieden.

M02 bleibt für endgültige fachliche Positionierung und Zielgruppenpriorisierung offen. Der Projektinhaber erlaubt ausdrücklich die vorbereitende Anforderungsanalyse REQ-001 im Übergang P02 → P03. Das [Anforderungspaket](../03-requirements/functional-requirements.md) liegt zur Prüfung vor; M03 ist nicht abgenommen. P04–P10 sind nicht begonnen. Empfehlung R11: erst die relevanten Entscheidungsvorlagen annehmen, anschließend gesondert P04-Fachkonzeption beauftragen. Kein Implementierungsauftrag und kein automatischer Beginn von 004. Aktueller Nachweis: [Bericht 003](../reports/003-product-requirements.md).
