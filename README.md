# Freizeitplaner

**Mehr erleben, statt Zeit totzuschlagen.**

Freizeitplaner ist ein Web-Anwendungsprojekt für persönliche Freizeitgestaltung, Interessenfindung und flexible Tages- und Wochenplanung. Aus Ideen sollen konkrete Aktivitäten werden, die zu den eigenen Möglichkeiten passen.

**Status: Konzeptionsphase · P04 Fachkonzeption angenommen · P05 UX/UI noch nicht beauftragt.**
Es gibt noch keine Anwendung, Installation oder veröffentlichte Produktversion. REQ-001 wurde durch Auftrag 004 angenommen und PR #6 kontrolliert übernommen. CON-001 wurde nach delegierter fachlicher Prüfung als Konzeptgrundlage angenommen (PR #8, Issue #7 abgeschlossen). [Annahme und verbleibende Grenzen (D022)](docs/decisions/CON-001-acceptance-2026-12-22.md). Es besteht keine Implementierungsfreigabe.

## Die Produktidee

| Bedürfnis | Geplante Unterstützung |
| --- | --- |
| Entdecken | Persönliche Interessen erkunden und konkrete Freizeitideen finden. |
| Erleben | Aktivitäten anhand verfügbarer Gesamtzeit, Budget, Ausrüstung und weiterer Voraussetzungen auswählen. |
| Gestalten | Tage und Wochen mit eigenen Zeitslots manuell zusammenstellen und bewusst freie Zeit schützen. |

Primär sind spontane Freizeit ohne Ideen und flexible Tages-/Wochenplanung. Budget und Ausrüstung sind übergreifende Kontextmerkmale. Größere freie Tagesabschnitte, neue Interessen und mehr Abwechslung sind sekundäre Situationen. Die Positionierung verbindet POS04 und POS05; sie ist eine Produktentscheidung, keine empirisch bestätigte Marktlücke.

Eine synthetische Beispielsituation: Eine Person hat 45 Minuten Zeit, möchte nichts ausgeben und drinnen bleiben. Die geplante Anwendung soll passende Ideen verständlich eingrenzen und auf Wunsch zufällig aus den geklärten passenden Aktivitäten auswählen. Unbekannte Voraussetzungen gelten nicht als erfüllt; harte Grenzen werden nicht unbemerkt gelockert.

## Freigegebener fachlicher MVP-Umfang

Die begrenzte Variante C umfasst genau **37 funktionale und 18 nichtfunktionale Must-haves** des angenommenen REQ-001-Stands. A und B sind vorbereitende Entwicklungsstufen. Favoriten gehören zu B/C und sind R2 zugeordnet. Should-/Could-haves erweitern den MVP nur nach ausdrücklicher Freigabe.

Zum Kern gehören konkrete Aktivitäten, einfache Kontextwahl, persönliche Basisinteressen/Voraussetzungen, eigene Aktivitäten und eine begrenzte manuelle Wochenplanung. Serien, automatische Vollplanung, komplexe KI-Personalisierung, Wetter-/Kalenderintegrationen und das spätere Erfahrungsprofil gehören nicht automatisch dazu.

## Leitlinien

Freizeit braucht weder Leistungsbewertung noch tägliche Nutzung. Selbstbestimmung, realistische Vorschläge, Datenschutz und barrierearme Bedienung stehen im Mittelpunkt. Die erste Stufe soll möglichst lokal und ohne unnötige Drittanbieter oder laufende Kosten nutzbar sein. Responsive Nutzung auf Desktop, Tablet und Smartphone gehört zur Qualitätsgrundlage; Nachweise sind erst später zu erbringen.

Technologie, Architektur, konkretes Speicher-/Austauschformat, Lizenz, Monetarisierung und Veröffentlichung bleiben offen.

## Dokumentation und Projektstand

| Bereich | Einstieg |
| --- | --- |
| Initiierung | [Projektauftrag](docs/01-initiation/project-charter.md), [Vision](docs/01-initiation/product-vision.md), [Roadmap](docs/01-initiation/roadmap.md), [Organisation](docs/01-initiation/project-organization.md) |
| Forschung | [Marktübersicht](docs/02-research/market-overview.md), [16 Wettbewerber](docs/02-research/competitor-analysis.md), [Matrix](docs/02-research/feature-matrix.md), [Quellen](docs/02-research/sources.md) |
| Anforderungen | [59 FR](docs/03-requirements/functional-requirements.md), [20 NFR](docs/03-requirements/non-functional-requirements.md), [21 synthetische Szenarien](docs/03-requirements/use-cases.md), [79 zukünftige Akzeptanzkriterien](docs/03-requirements/acceptance-criteria.md) |
| Umfang / Nachverfolgung | [MVP-Varianten](docs/03-requirements/mvp-options.md), [Backlog](docs/03-requirements/product-backlog.md), [Traceability](docs/03-requirements/traceability-matrix.md) |
| Beschlüsse | [Entscheidungsprotokoll](docs/decisions/decision-log.md), [offene und teilweise entschiedene Fragen](docs/decisions/open-decisions.md) |
| Historische Nachweise | [Bericht 001](docs/reports/001-initiation.md), [002](docs/reports/002-market-research.md), [003](docs/reports/003-product-requirements.md) |
| Aktuelles Arbeitspaket | [Bericht 004](docs/reports/004-functional-concept.md), [Issue #7](https://github.com/huckrima/Freizeitplaner/issues/7) |

M01 ist abgeschlossen, M02 konzeptionell angenommen und M03 im ausdrücklich entschiedenen fachlichen Umfang angenommen. Qualitätsmessgrößen bleiben offen. M04 und spätere Entwicklungsfreigaben sind noch nicht angenommen.

## Fachkonzept zur Prüfung

[Domänenmodell mit 17 Entitäten](docs/04-concept/domain-model.md) · [Glossar](docs/04-concept/domain-glossary.md) · [Aktivitätsmodell](docs/04-concept/activity-model.md) · [Kategorien](docs/04-concept/category-system.md) · [Interessen und Präferenzen](docs/04-concept/interest-and-preference-model.md) · [26 Fachregeln](docs/04-concept/recommendation-rules.md) · [Entscheidungstabellen](docs/04-concept/constraint-decision-tables.md) · [Planung](docs/04-concept/planning-model.md) · [Zustände](docs/04-concept/planning-state-model.md) · [Geltungsbereiche](docs/04-concept/context-and-scope-rules.md) · [Datenlebenszyklus](docs/04-concept/data-lifecycle.md).

Die fachliche Trockenprüfung verwendet [30 synthetische Referenzaktivitäten](docs/04-concept/reference-activities.md) und [70 schriftlich nachvollzogene Prüffälle](docs/04-concept/functional-test-cases.md). Es wurden keine Softwaretests ausgeführt. [Zehn offene Detailfragen](docs/04-concept/open-concept-questions.md) kennzeichnen vorgeschlagene Festlegungen und fehlende Evidenz.

## Mitarbeit und Lizenzstatus

Änderungen werden über Issue, Branch und Pull Request geprüft. Die fachliche Freigabe liegt bei **huckrima**. Siehe [CONTRIBUTING.md](CONTRIBUTING.md), [Aufgabenvorlage](.github/ISSUE_TEMPLATE/task.md) und [PR-Vorlage](.github/pull_request_template.md).

Das Repository ist öffentlich. Beispiele sind abstrahiert oder synthetisch; private und sensible Informationen gehören nicht in Dateien, Issues oder Pull Requests. Es wurde noch keine Softwarelizenz vergeben. Die öffentliche Sichtbarkeit ist keine projektseitige Freigabe unter einer Open-Source-Lizenz.
