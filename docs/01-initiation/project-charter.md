# Projektauftrag – Freizeitplaner

Stand: 2026-12-03 · INIT-001 durch Auftrag 002 angenommen; aktuelle fachliche Fortschreibung durch Auftrag 004.

## Auftrag und Verantwortung

Projektinhaber und fachlicher Entscheidungsträger: **huckrima**. Repository: [huckrima/Freizeitplaner](https://github.com/huckrima/Freizeitplaner). Arbeitsauftrag 001 autorisiert die organisatorische und konzeptionelle Initialisierung. Die Umsetzung erfolgt im [Issue #1](https://github.com/huckrima/Freizeitplaner/issues/1) auf `docs/001-project-initiation`.

## Problem und Nutzen

Freie Zeit führt nicht automatisch zu einer passenden Idee. Allgemeine Freizeittipps übergehen häufig Zeit, Budget, Ausrüstung, Vorbereitung, Mobilität und persönliche Interessen. Kalender und Aufgabenlisten helfen beim Eintragen, beantworten aber nur teilweise, was jemand gerade gerne tun könnte.

Das Projekt soll eine eigenständige responsive Web-Anwendung vorbereiten, die Entdecken, Gestalten und Erleben verbindet. Nutzen ist die selbstbestimmte Auswahl realistisch umsetzbarer Freizeitaktivitäten. Eine Steigerung von Produktivität oder Nutzungsdauer ist kein Projektziel. Details stehen in der [Produktvision](product-vision.md).

## Ziele und erkennbare Ergebnisse

| Ziel | Nachweis in INIT-001 |
| --- | --- |
| Gemeinsames Produktverständnis | Problem, Nutzen, geplante Funktionsbereiche und Grundsätze sind dokumentiert. |
| Kontrollierbarer Projektumfang | Zukunftsbild, aktueller Auftrag und ausgeschlossene Arbeiten sind getrennt. |
| Nachvollziehbare Projektsteuerung | Phasen mit Ergebnissen, Abhängigkeiten und Abnahmepunkten liegen vor. |
| Prüffähige Zusammenarbeit | Issue-/PR-Workflow, Vorlagen und Zuständigkeiten sind beschrieben. |
| Sichtbare Entscheidungslage | Vorgaben, Empfehlungen und offene Fragen sind getrennt protokolliert. |
| Sichere öffentliche Dokumentation | Ausschließlich abstrahierte oder synthetische Beispiele werden verwendet. |

Für spätere Produktziele werden in P03 geeignete Abnahmekriterien festgelegt. Nutzungs-, Zufriedenheits- oder Erfolgskennzahlen werden hier nicht erfunden.

## Umfang von Arbeitsauftrag 001

Repository-Ausgangszustand und Zugang prüfen; elf vorgegebene Dokumente erstellen; deutsche Dokumentation und englische technische Pfad-/Branch-Namen verwenden; Inhalte, Datenschutz und relative Links prüfen; sinnvolle Commits und einen PR zur Prüfung bereitstellen; Dateien nach dem Schreiben aus dem Repository erneut lesen; tatsächliche Ergebnisse berichten.

Die vorgeschlagenen Funktionsbereiche werden konzeptionell erfasst: Aktivitätenbibliothek, Interessenprofil, spontaner Entdeckungsmodus, Tages-/Wochenplanung, anpassbare Lebensbereiche und langfristig ein freiwilliges Erfahrungsprofil. Die aktuelle fachliche C-MVP-Auswahl umfasst nach D015 genau 37 FR und 18 NFR Must-have; weitere Visionsteile erweitern diesen Umfang nicht. Die Inkremente im [Backlog](../03-requirements/product-backlog.md) bleiben fachliche Planung, keine implementierten Releases.

## Abgrenzung

Nicht beauftragt sind Frontend, Backend, Frameworkauswahl oder -installation, externe Bibliotheken, produktive Datenbank, vollständige Aktivitätenbibliothek, API-/Wetterintegration, Hosting, Deployment, kostenpflichtige Dienste, Lizenzvergabe, abschließendes visuelles Design und Markt-/Wettbewerbsanalyse. Es gibt keine automatische Fortsetzung mit Arbeitsauftrag 002 und keinen Merge ohne Freigabe.

## Stakeholder und Rollen

| Stakeholder | Interesse / Verantwortung | Status |
| --- | --- | --- |
| Projektinhaber huckrima | Prioritäten, Umfang, Entscheidungen, fachliche Abnahme und Merge-Freigabe | Benannt |
| Umsetzung durch Work / KI-Unterstützung | Autorisierte Arbeitspakete umsetzen, prüfen, dokumentieren und zur Prüfung vorlegen | Jeweils ausdrücklich beauftragter Umfang; keine eigene Freigabeinstanz |
| Potenzielle Nutzer | Passende Freizeitideen und selbstbestimmte Planung | Annahme; Zielgruppen in P02 zu untersuchen |
| Spätere Mitwirkende / Prüfende | Verständliche Dokumentation und prüfbare Änderungen | Noch nicht benannt; keine Teilnahme behauptet |

## Rahmenbedingungen und Risiken

- Das Repository bleibt öffentlich; sensible Daten und private Beispiele werden nicht übernommen.
- Betriebskosten sollen möglichst gering oder null bleiben; es sind keine Budgets, Termine oder Aufwände freigegeben.
- Lokale Speicherung ist bevorzugt; konkrete Architektur, Sicherung und mögliche Synchronisierung werden erst entschieden.
- Ein zu breites Funktionsbild kann das MVP überladen. D015 begrenzt den C-MVP; neue Should-/Could-haves benötigen gesonderte Aufnahme.
- Unvollständige Angaben können unpassende Empfehlungen verursachen. Umgang mit unbekannten Daten und Konflikten wird fachlich definiert.
- Externe Wetter-, Orts- oder Öffnungszeitdaten können Kosten und Datenschutzfolgen haben; keine Integration ist freigegeben.
- Eine ausstehende Lizenzentscheidung begrenzt die planbare Weiterverwendung; sie bleibt vor entsprechenden Freigaben zu klären.

## Abnahme und Änderungen

Die [Abnahmekriterien im Bericht](../reports/001-initiation.md) bilden den Prüfumfang ab. Bereitstellung zur Prüfung ist keine fachliche Annahme. Der Projektinhaber entscheidet über Annahme oder Nacharbeit. Scope-Änderungen werden im Issue und gegebenenfalls im [Entscheidungsprotokoll](../decisions/decision-log.md) festgehalten. Ein Merge setzt die ausdrückliche Freigabe voraus.

Nächster möglicher Schritt ist ein gesondert beauftragtes P02-Arbeitspaket. Seine Empfehlung stellt keine Startfreigabe dar.

Aktueller Phasen-/Abnahmestand: [Roadmap](roadmap.md). Dieser Projektauftrag bewahrt die Initiierungsgrundlage; die Produktpriorisierung O01/O02 ist durch Auftrag 004 entschieden, neue Fachdetails und Implementierung sind nicht automatisch freigegeben.
