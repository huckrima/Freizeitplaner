# Freizeitplaner

**Mehr erleben, statt Zeit totzuschlagen.**

Freizeitplaner ist ein Web-Anwendungsprojekt für persönliche Freizeitgestaltung, Interessenfindung und flexible Tages- und Wochenplanung. Aus passenden Ideen sollen konkrete, im eigenen Alltag umsetzbare Aktivitäten werden.

**Status: Konzeptionsphase · vorbereitende P03-Anforderungsanalyse · Arbeitsauftrag 003 zur Prüfung.**
Es gibt noch keine Anwendung, Installation oder veröffentlichte Produktversion. Die folgenden Möglichkeiten beschreiben die Produktvision, keine bereits verfügbaren Funktionen. P01/M01 sind abgeschlossen. RES-001 wurde mit Arbeitsauftrag 003 als konzeptionelle Grundlage angenommen und PR #4 kontrolliert gemergt. M02 für endgültige Positionierung und Zielgruppenpriorisierung bleibt offen; die vorbereitende Anforderungsanalyse ist ausdrücklich erlaubt. Es besteht keine Implementierungsfreigabe.

## Die Idee

| Bedürfnis | Geplante Unterstützung |
| --- | --- |
| Entdecken | Interessen erkunden und konkrete Aktivitäten aus einer Bibliothek auswählen. |
| Gestalten | Tage und Wochen mit eigenen Zeitslots, wiederkehrenden Aktivitäten und bewusst freier Zeit zusammenstellen. |
| Erleben | Spontan Vorschläge finden, die zu Zeit, Budget, Ausrüstung, Umgebung und persönlicher Energie passen. |

Eine synthetische Beispielsituation: Eine Person hat 30 Minuten Zeit, möchte nichts ausgeben und drinnen bleiben. Die Anwendung soll Vorschläge auf diese Bedingungen eingrenzen und auf Wunsch zufällig aus den passenden Aktivitäten auswählen. Vorläufige Empfehlung R01: Gibt es keine Treffer, soll sie dies verständlich anzeigen und Änderungen an den Filtern anbieten; Bedingungen werden nicht stillschweigend übergangen.

## Leitlinien

Freizeit braucht weder Leistungsbewertung noch tägliche Nutzung. Selbstbestimmung, realistische Vorschläge, Datenschutz und barrierearme Bedienung stehen im Mittelpunkt. Lokale Datenspeicherung ist für die erste Entwicklungsstufe bevorzugt. Responsive Nutzung auf Desktop, Tablet und Smartphone gehört zur Zielsetzung.

Technologie, MVP-Umfang, Lizenz, Monetarisierung und Veröffentlichung sind offen. Dieser Arbeitsauftrag richtet keine Dienste ein und installiert keine Abhängigkeiten.

## Projektdokumentation

| Dokument | Inhalt |
| --- | --- |
| [Projektauftrag](docs/01-initiation/project-charter.md) | Ziele, Umfang, Grenzen und Stakeholder |
| [Produktvision](docs/01-initiation/product-vision.md) | Problem, geplante Funktionen und Grundsätze |
| [Roadmap](docs/01-initiation/roadmap.md) | Phasen, Ergebnisse und Abnahmepunkte |
| [Projektorganisation](docs/01-initiation/project-organization.md) | Rollen, Arbeitsweise und Freigabe |
| [Entscheidungsprotokoll](docs/decisions/decision-log.md) | Verbindliche Vorgaben und Empfehlungen |
| [Offene Entscheidungen](docs/decisions/open-decisions.md) | Noch zu klärende Fragen |
| [Beitragsworkflow](CONTRIBUTING.md) | Issue, Branch, Prüfung und Pull Request |
| [Bericht 001](docs/reports/001-initiation.md) | Ausgangszustand und Umsetzung der Initiierung |

## Marktanalyse und Forschungsstand

Die [Marktübersicht](docs/02-research/market-overview.md) und [Vergleichsmatrix](docs/02-research/feature-matrix.md) untersuchen 16 veröffentlichte Produkte. Vorhandene Kontextfilter, Hobbyprofile und flexible Planer zeigen deutliche Überschneidungen; eine Marktlücke oder Nachfrage nach ihrer Kombination ist nicht nachgewiesen.

[Methodik](docs/02-research/research-methodology.md) · [Wettbewerber](docs/02-research/competitor-analysis.md) · [Problemprüfung](docs/02-research/problem-validation.md) · [Zielgruppenhypothesen](docs/02-research/target-group-hypotheses.md) · [Positionierungen](docs/02-research/product-positioning.md) · [SWOT](docs/02-research/swot-analysis.md) · [Quellen](docs/02-research/sources.md) · [Bericht 002](docs/reports/002-market-research.md).

Positionierung, Zielgruppenpriorität und MVP bleiben offen. Historische Initiierungsunterlagen beschreiben ihren damaligen Stand; der [Bericht 001](docs/reports/001-initiation.md) bleibt unverändert.

## Anforderungsstand

REQ-001 enthält 21 synthetische [Nutzungsszenarien](docs/03-requirements/use-cases.md), 59 [funktionale](docs/03-requirements/functional-requirements.md) und 20 [nichtfunktionale Anforderungen](docs/03-requirements/non-functional-requirements.md) sowie 79 zukünftige [Akzeptanzkriterien](docs/03-requirements/acceptance-criteria.md). Keine davon ist als bestandener Softwaretest zu verstehen.

[Situations-/Zielgruppenempfehlung](docs/03-requirements/target-group-recommendation.md) · [Bedingungen und Präferenzen](docs/03-requirements/constraint-requirements.md) · [Drei MVP-Varianten](docs/03-requirements/mvp-options.md) · [Backlog und Releasevorschläge](docs/03-requirements/product-backlog.md) · [Rückverfolgbarkeit](docs/03-requirements/traceability-matrix.md) · [Entscheidungsvorlagen](docs/03-requirements/decision-proposals.md) · [Bericht 003](docs/reports/003-product-requirements.md).

Empfehlung zur Prüfung: Variante C mit stark begrenzter manueller Tages-/Wochenstruktur zusätzlich zur kontextbezogenen Wahl. Der feste vorgeschlagene Kern umfasst 37 FR und 18 NFR; er ist nicht freigegeben. Die abschließende Zielgruppen-, Positionierungs- und MVP-Entscheidung liegt beim Projektinhaber. Historische Berichte bleiben unverändert.

## Mitarbeit

Änderungen beginnen mit einem abgegrenzten Issue und werden über einen Pull Request geprüft. Die fachliche Freigabe liegt bei **huckrima**. Siehe [CONTRIBUTING.md](CONTRIBUTING.md), [Aufgabenvorlage](.github/ISSUE_TEMPLATE/task.md) und [PR-Vorlage](.github/pull_request_template.md).

Das Repository ist öffentlich. Beispiele sind abstrahiert oder synthetisch; private Lebensumstände und sensible Daten gehören nicht in Dateien, Issues oder Pull Requests.

## Lizenzstatus

Es wurde noch keine Softwarelizenz vergeben. Die öffentliche Sichtbarkeit ist keine projektseitige Freigabe unter einer Open-Source-Lizenz. Die Lizenzentscheidung erfolgt gesondert durch den Projektinhaber.
