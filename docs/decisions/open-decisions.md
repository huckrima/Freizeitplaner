# Entscheidungsstand und offene Fragen

Stand: 2026-12-03 · Fortschreibung durch Auftrag 004. Entscheidungsträger: **huckrima**. Ein fachlicher Beschluss ist keine Implementierungsfreigabe und keine empirische Marktvalidierung.

| ID | Status | Beschluss | Gegenstand / entschiedener Teil | Verbleibender Klärungsbedarf |
| --- | --- | --- | --- | --- |
| O01 | Entschieden | D014 | Nutzungssituationen und POS04+POS05 | Keine empirische Marktvalidierung; Bedarf bleibt Forschungsfrage. |
| O02 | Entschieden | D015 | C mit exakt 37 FR /18 NFR Must; FR-005 R2; A/B Stufen | Jede Erweiterung gesondert; keine technische Umsetzung freigegeben. |
| O03 | Offen | — | Technologien und Architektur | P06: Kosten, Wartung, Abhängigkeiten, Teststrategie begründet vergleichen. |
| O04 | Offen | — | Lokale Speicherung, Sicherung und Austausch | Fachlicher Lebenszyklus R12 vorbereitet; Format, Speichertechnik, technische Migration/Ausfallsicherheit nicht gewählt. |
| O05 | Teilentschieden | D016 | Hart/weich getrennt, Unknown nicht erfüllt, keine KI-Lernlogik im MVP | BR-001–019 und CQ-003/009/010 zur Abnahme; spätere Erfahrungslogik separat. |
| O06 | Teilentschieden | D017 | Aktivitätsmerkmale, persönliche Voraussetzungen, aktive Woche/Slots und manuelle Änderungen | Konkretes Modell, Taxonomie, Slot-/Zeit-/Versionsregeln und CQ-001/002/004–006 zur Abnahme. |
| O07 | Offen | — | Spätere Wetter-/Tageslicht-/Orts-/Öffnungskontexte | Nur generische notwendige Voraussetzung im C-Kern; keine API oder automatische Quelle freigegeben. |
| O08 | Teilentschieden | D018 | 20 NFR Qualitätsbasis, 18 Must MVP | Referenzgeräte/-browser, Messgrößen, Performancegrenzen und Barrierefreiheits-Prüfstrategie offen (CQ-008). |
| O09 | Offen | — | Softwarelizenz und fremde Inhalte | Keine Lizenz vergeben; vor betroffener Übernahme/Veröffentlichung klären. |
| O10 | Offen | — | Monetarisierung | Recherche belegt keine Zahlungsbereitschaft; keine Werbung, Tracking- oder Bezahlfunktion freigegeben. |
| O11 | Offen | — | Beta, Hosting, Veröffentlichung und Pflege | Keine Dienste eingerichtet; später ausdrückliche Betriebs-/Kostenfreigabe. |
| O12 | Offen als allgemeiner Standard | D009/D011/D013 nur Einzelfälle | Projektweite Merge-Methode und Repository-Regeln | PR #2/#4/#6 jeweils regulär autorisiert; kein genereller Standard daraus abgeleitet. |
| O13 | Offen | — | Visueller Auftritt und Planungsinteraktionen | P05 gesondert: Informationsarchitektur, Wireframes, Tastatur/Touch und responsive Zustände. |
| O14 | Teilentschieden | D019 | Vier Ergebniszustände, Unknown außerhalb sicherem Zufall, keine stille Lockerung | Konkrete Prioritäts-/Fehler-/Importregeln und CQ-007/009/010 zur Abnahme. |

## Fortschreibung und Historie

O-IDs bleiben stabil, auch wenn Fragen entschieden oder geteilt sind. Neue ausdrückliche Beschlüsse erhalten eine D-ID mit Datum, Begründung und Auswirkungen im [Entscheidungsprotokoll](decision-log.md). Empfehlungen werden nicht durch bloßes Vorliegen eines Dokuments verbindlich. Das [CQ-Register](../04-concept/open-concept-questions.md) bereitet verbleibende Fachdetails vor.

Die Recherche- und REQ-Vorlagen behalten ihre gekennzeichnete Herleitung. Historische Abschlussberichte [001](../reports/001-initiation.md), [002](../reports/002-market-research.md) und [003](../reports/003-product-requirements.md) bleiben unverändert und dokumentieren damalige Offenstände. M02 ist konzeptionell angenommen; M03 im ausdrücklich entschiedenen fachlichen Umfang angenommen, offene Messfragen bleiben sichtbar. M04 und Implementierung sind nicht freigegeben.
