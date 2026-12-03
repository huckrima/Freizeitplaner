# Abschlussbericht 004 – Fachliche Systemkonzeption

Stand: 2026-12-03 · CON-001 · P04 · **zur fachlichen Prüfung**, keine eigenständige Freigabe.

## 1. Abschluss von Arbeitsauftrag 003

PR [#6](https://github.com/huckrima/Freizeitplaner/pull/6) wurde vor Übernahme auf offen/mergefähig, Autor huckrima, exakten Head `e712311f18abb3408c30c3ebe3e8085ba09c7d2d` und erwartete main-Basis `2e8f9f25bdacd370c39ec6c738a4122b5f60a9c5` geprüft. Es lagen keine unberücksichtigten Änderungen gegenüber diesem freigegebenen Stand vor. Der reguläre Merge wurde mit dem erwarteten Head ausgeführt und anschließend über GitHub zurückgelesen.

Merge-Commit / neuer main: **`24d73969a4d2fafea43cc08296b3227d4ba5e228`**. Beide Eltern entsprechen der erwarteten Basis und dem geprüften PR-Head. Der vollständige übernommene Baum mit 32 Dateien entsprach dem geprüften Head. Issue [#5](https://github.com/huckrima/Freizeitplaner/issues/5) wurde danach als abgeschlossen geschlossen; Freigabe und bekannte Nacharbeit wurden dokumentiert.

## 2. Ausgangsbasis und Vorgehen

Branch `docs/004-functional-concept` wurde vom verifizierten neuen main angelegt. Alle 32 vorhandenen Dateien wurden aus GitHub gelesen. Das Repository bleibt öffentlich, Standardbranch main; der authentifizierte Zugang ist huckrima mit Schreibrecht. Keine Änderung von Identität, Sichtbarkeit, Berechtigungen oder Merge-Einstellungen.

Auf die Scope-/Releaseprüfung folgten Fachmodell, Regeln, synthetische Fixtures und schriftliche Gegenproben. Dokumente wurden mit den bisherigen FR/NFR/AC/SZ/O-IDs verknüpft. Keine Markt- oder Nutzervalidierung durchgeführt.

## 3. Produktentscheidungen und Meilensteine

D013–D021 dokumentieren Annahme/Merge, O01/O02, Teilentscheidungen O05/O06/O08/O14, CON-001-Rahmen sowie den erfüllten fachlichen Umfang von M02/M03. O01/O02 sind entschieden; die übrigen genannten Fragen bleiben teilweise offen. M02 ist konzeptionell angenommen; M03 für Anforderungsbasis, MVP-Grenzen und zukünftige Kriterien angenommen, offene Qualitätsmessgrößen bleiben O08. M04 und spätere Entwicklung sind nicht freigegeben.

C bleibt exakt **37 FR und 18 NFR Must-have**. A/B sind vorbereitende Stufen, keine drei separaten Produkte. Should/Could sind nicht automatisch enthalten. Die neuen ENT-/BR-/Taxonomie-/Planungsdetails sind R12 zur Abnahme, keine bereits genehmigten Produktbeschlüsse.

## 4. Korrektur des Anforderungsstands

FR-005 ist weiterhin B/C-Must-have, jetzt konsistent **R2** statt R4. Functional Requirements, Backlog, MVP-Optionen, SZ21 und Traceability wurden kontrolliert fortgeschrieben. Alle 55 C-Musts wurden gegen die vorgeschlagene Fertigstellung bis R3 geprüft: vor Korrektur war nur FR-005 zu spät zugeordnet; danach kein weiterer Must hinter R3. Der Scope wurde nicht erweitert.

Alle zehn aktuellen REQ-Dokumente kennzeichnen ihren Annahme-/Entscheidungsstand. Historische Berichte 001–003 bleiben unverändert.

## 5. Fachliches Datenmodell

17 Entitäten ENT-001–017 mit Definition, Zweck, Pflicht-/optionalen Merkmalen, Werten, Unknown-/NA-Behandlung, Beziehungen, Integrität und MVP-Abgrenzung. Ein Mermaid-ER-Diagramm ergänzt das Modell. Keine Datenbank, SQL-Struktur oder technische Speicherung gewählt.

## 6. Aktivitäten und Kategorien

Konkrete Handlung, Version/Herkunft, Kategorien, Dauer und notwendige Nebenzeiten, erforderliche/optionale Kosten, Umgebung, Ausrüstung und weitere Voraussetzungen sind getrennt. Unbekannt ist weder null noch bestätigt keine Ausrüstung. Vorschlag: neun Lebensbereiche mit neun Unterbereichen; Mehrfachzuordnung und geerbte Sperren sind geregelt. Eigene Kategorieverwaltung, detaillierte Interessenarten und Erfahrungsprofil bleiben spätere Erweiterungen.

## 7. Auswahl- und Empfehlungslogik

26 BR-Regeln und sechs Entscheidungstabellenblöcke beschreiben Gültigkeit, UND/ODER, dreiwertige Bedingungen und vier Systemreaktionen. Harte Bedingungen vor Vorlieben; unbekannte notwendige Angaben außerhalb sicher passender Zufallswahl; Nulltreffer mit Gründen und ausdrücklich wählbaren Änderungen. Keine stillen Lockerungen, KI oder willkürlichen Scores. Zufall gleichberechtigt über zulässige IDs; direkte Wiederholungsunterdrückung bleibt prüfpflichtiger Detailvorschlag.

## 8. Tages-/Wochenplanung und Datenkontrolle

Aktive Woche mit sieben Tagen, individuelle Slots und explizite manuelle Vorgänge. Gesamtblock inklusive Nebenzeiten muss passen. Bewusst freie und nicht verfügbare Zeit werden geschützt. Verschieben/Ersetzen prüft das Ziel vor Bestätigung; Fehler/Abbruch erhält alten Stand. Wochenwechsel bewahrt bestehende Einträge ohne Kopieren oder automatische Datumsverschiebung.

Quell-/Präferenz-/Bestandsänderungen erhalten bestehende Snapshots mit Prüfbedarf. Export/Importvorschau, vollständiges persönliches Ersetzen und Löschgrenzen sind fachlich beschrieben; Format und Technik offen.

## 9. Referenzkatalog

REF-0.1 enthält 30 synthetische Aktivitäten RA-001–030, 16 Ausrüstungsreferenzen und PF-01. Kosten, Zeiten, Herkunft und Unsicherheiten sind explizite Fixtures, keine realen Angebote oder Preise. 27 vorgegebene und drei eigene synthetische Aktivitäten erlauben Quellen-/Löschgegenproben.

## 10. Fachliche Trockenprüfung

70 schriftliche Fälle TC-001–070 wurden durch Work / KI-Unterstützung anhand REF-0.1 und BR-001–026 fachlich nachvollzogen. Jeder Fall dokumentiert Eingaben, Regeln, Erwartung und konkrete Herleitung. Alle 30 Aktivitäten und alle 26 Regeln werden verwendet. 70 fachlich konsistente Herleitungen im gewählten Vorschlag, keine ungelöste interne Ergebnisabweichung in diesen Fällen.

Das ist keine unabhängige menschliche Zweitprüfung, keine implementierte Empfehlungsfunktion und kein ausgeführter Softwaretest. Zufallsfälle prüfen Kandidatenmengen, Importfälle schriftliche Objektannahmen. Die 79 zukünftigen AC wurden nicht als Softwaretests ausgeführt.

## 11. Offene Fragen

CQ-001–010 betreffen Taxonomie, Eintrag pro Slot, Zufallswiederholung, explizite Dauerwahl, Wochen-/Tagesgrenzen und Zeitumstellung, Snapshots, Vollimport, Qualitätsnachweise, Scope-Konflikte und notwendiges Unknown bei inaktiven Filtern. O03/O04/O07/O09–O13 bleiben nach ihrem Gegenstand offen. Keine Technologie-, Architektur-, Hosting-, Lizenz- oder Monetarisierungsentscheidung.

## 12. Dateien

15 neue Dokumente (14 Fachkonzeptdateien und dieser Bericht), 14 kontrolliert fortgeschriebene Dateien, insgesamt 29 geänderte Dateien bei 47 Repository-Dateien. Die Bestandsdateien außerhalb dieses Änderungssatzes bleiben erhalten.

- `README.md` — aktualisiert.
- `docs/01-initiation/roadmap.md` — aktualisiert.
- `docs/03-requirements/acceptance-criteria.md` — aktualisiert.
- `docs/03-requirements/constraint-requirements.md` — aktualisiert.
- `docs/03-requirements/decision-proposals.md` — aktualisiert.
- `docs/03-requirements/functional-requirements.md` — aktualisiert.
- `docs/03-requirements/mvp-options.md` — aktualisiert.
- `docs/03-requirements/non-functional-requirements.md` — aktualisiert.
- `docs/03-requirements/product-backlog.md` — aktualisiert.
- `docs/03-requirements/target-group-recommendation.md` — aktualisiert.
- `docs/03-requirements/traceability-matrix.md` — aktualisiert.
- `docs/03-requirements/use-cases.md` — aktualisiert.
- `docs/04-concept/activity-model.md` — neu.
- `docs/04-concept/category-system.md` — neu.
- `docs/04-concept/constraint-decision-tables.md` — neu.
- `docs/04-concept/context-and-scope-rules.md` — neu.
- `docs/04-concept/data-lifecycle.md` — neu.
- `docs/04-concept/domain-glossary.md` — neu.
- `docs/04-concept/domain-model.md` — neu.
- `docs/04-concept/functional-test-cases.md` — neu.
- `docs/04-concept/interest-and-preference-model.md` — neu.
- `docs/04-concept/open-concept-questions.md` — neu.
- `docs/04-concept/planning-model.md` — neu.
- `docs/04-concept/planning-state-model.md` — neu.
- `docs/04-concept/recommendation-rules.md` — neu.
- `docs/04-concept/reference-activities.md` — neu.
- `docs/decisions/decision-log.md` — aktualisiert.
- `docs/decisions/open-decisions.md` — aktualisiert.
- `docs/reports/004-functional-concept.md` — neu.

## 13. GitHub-Nachweise

- Issue: [#7 – CON-001](https://github.com/huckrima/Freizeitplaner/issues/7), bleibt für fachliche Prüfung offen.
- Arbeitsbranch: `docs/004-functional-concept`.
- Erwartete vorherige main-Basis: `2e8f9f25bdacd370c39ec6c738a4122b5f60a9c5`.
- Geprüfter PR-#6-Head: `e712311f18abb3408c30c3ebe3e8085ba09c7d2d`.
- Neuer main / regulärer Merge: `24d73969a4d2fafea43cc08296b3227d4ba5e228`.
- CON-001-Inhaltscommit und neuer PR: werden nach Anlage aus GitHub zurückgelesen und hier ergänzt.
- Autor des neuen PR: noch nicht behauptet, Verifikation nach Anlage.

## 14. Dokument- und Repositoryprüfungen

Die fachliche Trockenprüfung ist in Abschnitt 10 dokumentiert. Zusätzlich tatsächlich durchgeführt: 3.139 relative Datei-/Ankerverweise ohne fehlendes Ziel; eindeutige 59 FR, 20 NFR, 79 AC, 17 ENT, 26 BR, 30 RA, 70 TC und zehn CQ; vollständige zusätzliche Rückverfolgung aller 37 FR /18 NFR des C-Kerns; alle RA-/BR-Referenzen der Fälle gültig. Der C-Must-Satz stimmt exakt mit dem geprüften REQ-001-Satz überein. Alle 55 Musts sind R0–R3 zugeordnet; FR-005 in R2. Die Berichte 001–003 sind textgleich erhalten. Nur Markdown-Dateien wurden geändert. Vier Mermaid-Quellblöcke sind strukturell/fachlich geprüft; kein grafischer Rendernachweis.

main und der neue Branch wurden unmittelbar vor Schreiben erneut mit dem verifizierten Merge-Commit abgeglichen. Der Remote-Commitvergleich und das vollständige Rücklesen des neuen Heads folgen vor Abschluss und werden unten nachgetragen.

## 15. Einschränkungen und Abweichungen

Die lokale Ausführungsumgebung fiel während der Bearbeitung aus. Fortsetzung erfolgt über GitHub-Werkzeuge und speicherinterne Dokumentprüfungen; kein lokaler Build oder Mermaid-Renderer verfügbar. Diagrammquelltexte werden strukturell und fachlich geprüft, nicht grafisch gerendert. Keine Anwendung wurde gebaut, keine Abhängigkeiten installiert und keine kostenpflichtigen Dienste eingerichtet.

## 16. Blocker und Abnahmestand

Vor Abschluss sind Remote-Commit, PR-Anlage, Autorenprüfung und Rücklesen notwendig. Inhaltliche Detailentscheidungen bleiben bewusst zur Prüfung. Technische Entscheidungen und Qualitätsnachweise blockieren später gegebenenfalls Implementierung, nicht die fachliche Review dieses Pakets.

## 17. Abnahmeempfehlung

Nach bestätigter Dokumentprüfung und Remote-Verifikation als vollständige Fachkonzeption zur Prüfung vorlegen. Neue Regeln nicht selbst freigeben. Änderungen am vorgeschlagenen Modell müssen auf BR-/TC-/FR-Bezüge zurückgeführt werden.

## 18. Empfehlung für Auftrag 005

Nach fachlicher Annahme und Klärung relevanter CQ-Fragen: UX/UI-Design mit Informationsarchitektur, Wireframes und interaktivem Prototyp. Kernpfade, Unknown/Nulltreffer, harte/weiche Vorgaben, geschützte Zeit und sichere Planänderungen auch auf schmaler Ansicht und per Tastatur entwerfen. Kein automatischer Beginn, kein Merge des neuen Konzept-PRs.
