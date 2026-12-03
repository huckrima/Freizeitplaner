# Offene Entscheidungen

Stand: 2026-12-03. Alle Einträge sind **offen**, keine getroffenen Entscheidungen. Fachlicher Entscheidungsträger ist huckrima; Work / KI-Unterstützung kann Entscheidungsgrundlagen im jeweils beauftragten Umfang vorbereiten. Phasen sind Klärungspunkte, keine Termine oder Startfreigaben.

| ID | Frage | Benötigte Grundlage | Vorgesehener Klärungspunkt | Entscheidungsträger |
| --- | --- | --- | --- | --- |
| O01 | Welche Zielgruppen und Nutzungssituationen werden priorisiert? | P02-Untersuchung; belegte Bedürfnisse und gekennzeichnete Hypothesen | P02, vor Anforderungsfreigabe | huckrima |
| O02 | Welcher begrenzte Funktionsumfang gehört ins MVP? | Priorisierte Anforderungen, Akzeptanzkriterien, Risiken und Abhängigkeiten | P03, vor Implementierung | huckrima |
| O03 | Welche Technologien und Architektur werden verwendet? | Anforderungen, UX-Bedarf, Kosten-/Wartungs-/Abhängigkeitsvergleich | P06, vor Frameworkinstallation und Entwicklung | huckrima |
| O04 | Wie werden Daten lokal gespeichert, gesichert, exportiert, gelöscht oder gegebenenfalls synchronisiert? Sind Konten nötig? | Datensparsame Nutzungsszenarien, Datenmodell und Architekturvergleich | Fachlich P04, technisch P06 | huckrima |
| O05 | Wie wirken Interessen, Ausschlüsse, Favoriten, Energie und Erfahrungen auf Empfehlungen? | Fachmodell; freiwillige Angaben; Trennung harter Bedingungen und weicher Präferenzen | P03/P04 | huckrima |
| O06 | Welche Aktivitätsmerkmale, Kategorien und Planungsregeln werden benötigt? | Konkrete Szenarien, Mehrfachzuordnung, Zeitkonflikte, Wiederholungen und unverplante Zeit | P03/P04 | huckrima |
| O07 | Werden Wetter, Tageslicht, Orte und Öffnungszeiten manuell oder über externe Quellen berücksichtigt? | Nutzen, Datenqualität, Aktualität, Zugriffsrechte, Datenschutz und mögliche Kosten | Fachlich P04; technische Integration nur nach gesonderter Freigabe | huckrima |
| O08 | Welche konkreten Kriterien gelten für Barrierearmut, Responsivität und Qualität? | Kernabläufe, Zielgeräte/-browser, überprüfbare Anforderungen und Prüfverfahren | P03/P05/P06; Gesamtnachweis P09 | huckrima |
| O09 | Welche Softwarelizenz und Regeln für fremde Inhalte sollen gelten? | Begründete Optionen und geplante Weiterverwendung; noch keine Lizenzdatei | Vor lizenzabhängiger Übernahme/Freigabe, spätestens vor Veröffentlichung | huckrima |
| O10 | Gibt es eine Monetarisierung und in welchem Rahmen? | Produktgrundsätze, Nutzen, Betriebskosten; keine vorweggenommene Werbe-/Trackingfreigabe | Gesonderte Produktentscheidung vor betroffener Umsetzung | huckrima |
| O11 | Wie sollen Beta, Hosting, Veröffentlichung und Pflege erfolgen? | Reifegrad, Lizenz, Kosten, Datenschutz und Verantwortlichkeiten | Vorbereitung P06/P09; Freigabe vor jeweiligem externen Betrieb | huckrima |
| O12 | Welche Merge-Methode und gegebenenfalls Repository-Regeln sollen verbindlich verwendet werden? | Prüfbedarf und gewünschte Historie; derzeit Merge-Commit, Squash und Rebase verfügbar | Vor erstem genehmigten Merge | huckrima |
| O13 | Welcher visuelle Auftritt und welche optionalen Planungsinteraktionen sind geeignet? | Informationsarchitektur, Wireframes, Tastatur-/Touch-Nutzung und Rückmeldung | P05 | huckrima |
| O14 | Wie sollen Nulltreffer, fehlende oder widersprüchliche Angaben behandelt werden? | Beispiele, Regelprioritäten und Prüfung von R01 | P04 | huckrima |

## Abschluss einer offenen Entscheidung

Bei Klärung werden Ergebnis, Datum und Begründung unter einer neuen D-ID im [Entscheidungsprotokoll](decision-log.md) festgehalten. Der O-Eintrag erhält Status und Verweis; Abhängigkeiten, Anforderungen und betroffene Dokumente werden aktualisiert. Ein PR-Merge schließt offene Sachentscheidungen nicht automatisch.

## Erkenntnisfortschreibung durch RES-001 (2026-12-03)

Alle O01–O14 bleiben offen. Die folgenden Rechercheergebnisse bereiten Entscheidungen lediglich vor:

| Entscheidung | Erkenntnis / Grenze | Weiterer Klärungsbedarf |
| --- | --- | --- |
| O01 – Zielgruppen | Sechs überlappende Situations-/Zielgruppenhypothesen; keine eigene Nutzererhebung | Bedarf und bestehende Ersatzlösung anhand konkreter Situationen prüfen; keine Priorisierung getroffen |
| O02 – MVP | Kontextwahl ist bereits am Markt; POS04/POS05 nur Empfehlungen | Zusatznutzen, minimale Kriterien und mögliche Planübernahme fachlich abgrenzen |
| O05 – Empfehlungs-/Interessenlogik | Profile/Feedback existieren bei Hobby Finder; persönliche Freude wird nicht aus Erledigung abgeleitet | Bedingungen, unbekannte Werte, Ausschlüsse und freiwillige Erfahrung getrennt definieren |
| O10 – Monetarisierung | Kostenlose, werbliche, Freemium-, Abo- und Buchungsmodelle beobachtet | Betrieb/Pflege und Zahlungsbereitschaft unbekannt; keine Modellfreigabe |
| O12 – Merge-Methode | Reguläre Merge-Commits für PR #2 bzw. PR #4 jeweils als Einzelfall in Auftrag 002 bzw. 003 autorisiert | Allgemeiner Projektstandard bleibt gesondert offen |

Grundlagen: [Marktanalyse](../02-research/market-overview.md), [Problemprüfung](../02-research/problem-validation.md), [Zielgruppenhypothesen](../02-research/target-group-hypotheses.md), [Positionierungsoptionen](../02-research/product-positioning.md), [Empfehlungen R03–R06](decision-log.md). Keine Framework-, Architektur-, Lizenz- oder Hostingentscheidung getroffen.

## Entscheidungsgrundlagen aus REQ-001 (2026-12-03)

O01–O14 bleiben offen. RES-001 ist als Recherchegrundlage angenommen, M02 zu finaler Positionierung/Zielgruppenpriorität bleibt ausdrücklich offen. P03-Vorbereitung ist mit Auftrag 003 erlaubt, keine Implementierung. Vollständige Frage/Optionen/Vor-/Nachteile/Empfehlung/Auswirkungen/Evidenzlücken stehen in den [Entscheidungsvorlagen](../03-requirements/decision-proposals.md).

| Entscheidung | Vorbereitete Grundlage | Noch nicht entschieden |
| --- | --- | --- |
| O01 | DP-O01: priorisierte Nutzungssituationen Z01/Z06 mit Kontext Z03, synthetische Vergleiche | Endgültige Priorität und empirischer Bedarf |
| O02 | DP-O02: drei Varianten, C begrenzt mit exakt ausgewiesenem Kern empfohlen | Finale Variante, Scope und Implementierungsfreigabe |
| O05 | DP-O05: Basisinteressen, harte/weiche Vorgaben, Unbekanntes und freiwillige Erfahrung getrennt | Vollständige Empfehlungs-/Bewertungs-/Gewichtungslogik |
| O06 | DP-O06: aktive Woche, Slots, Gesamtzeit, Kategorie-/Konfliktregeln als Vorschlag | Pflichtmerkmale, genaue Fachregeln und Datenmodell |
| O08 | DP-O08: 20 Qualitätsanforderungen und zukünftige Kriterien | Voller Qualitätsumfang, Referenzumgebung und Leistungsgrenzwerte |
| O14 | DP-O14: Nulltreffer/Fehler/Unbekanntes unterscheidbar, Klärung separat | Vollständige Zustands-/Prioritätslogik und UX-Ausgestaltung |

O03/O04/O07/O09/O10/O11/O12/O13 sind dadurch ebenfalls nicht entschieden. Austauschformat, lokale Speicherung, Technik, Lizenz, Hosting oder Monetarisierung wurden nicht ausgewählt. Eigene Empfehlungen R07–R11 sind keine Beschlüsse.
