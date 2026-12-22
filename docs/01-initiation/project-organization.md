# Projektorganisation

Stand: 2026-12-03 · Hybrid organisierte Projektarbeit.

## Rollen und Zuständigkeiten

| Rolle | Zuständigkeit | Grenze |
| --- | --- | --- |
| Projektinhaber huckrima | Ziele, Prioritäten, neue Aufträge, Entscheidungen, fachliche Prüfung, Abnahme und Merge-Freigabe | Keine Freigabe wird aus Schweigen oder technischer Merge-Fähigkeit abgeleitet. |
| Work / KI-Unterstützung im beauftragten Umfang | Ausgangszustand prüfen, Arbeiten umsetzen, angemessen prüfen, Commits/PR vorbereiten, Ergebnisse und Grenzen berichten | Keine eigenständige fachliche Annahme, Identitätsänderung, Lizenzvergabe oder Fortsetzung in nicht beauftragte Phasen. |
| Spätere Mitwirkende | Abgestimmte Issues bearbeiten und prüfbare Beiträge einreichen | Rechte und konkrete Verantwortungen werden bei Bedarf festgelegt. |
| Spätere Nutzer / Erprobende | Freiwillige Rückmeldung in einem gesondert freigegebenen Rahmen | Es sind noch keine Erprobenden benannt oder Befragungen durchgeführt. |

Die fachliche Rolle ist von der technischen Kontozuordnung getrennt. Wenn GitHub einen durch KI-Unterstützung erstellten PR dem Konto huckrima zuordnet, bedeutet dies keine unabhängige Prüfung durch eine zweite Person. KI-Unterstützung wird im PR offengelegt; gemeinsame Autorenschaft wird nicht erfunden.

## Arbeitsweise

Die [Roadmap](roadmap.md) bildet den Phasenrahmen. Die spätere Entwicklung erfolgt iterativ und inkrementell. Je Arbeitspaket werden Ziel, Umfang, Grenzen, Abnahmekriterien und Abhängigkeiten im Issue festgehalten. Anforderungen und Releases werden erst in ihren Arbeitspaketen konkretisiert.

Empfohlene Statusfolge für Issues, zunächst ohne eingerichtete Automation: **Offen → In Bearbeitung → Zur Prüfung → Nacharbeit oder Freigegeben → Abgeschlossen**. Der Status wird im Issue-Text bzw. in Kommentaren dokumentiert. Zusätzliche Boards, Labels oder Dienste werden hier nicht eingerichtet.

## Freigabe und Nacharbeit

1. Die Umsetzung legt einen abgegrenzten PR mit tatsächlichen Prüfergebnissen vor.
2. huckrima prüft Änderungen und offene Punkte; bei Bedarf folgt Nacharbeit auf demselben Branch.
3. Die ausdrückliche fachliche Freigabe wird im PR oder mit eindeutigem Bezug auf den PR und seinen geprüften Stand dokumentiert. Nachträgliche inhaltliche Änderungen erfordern erneute Prüfung.
4. Ein Merge erfolgt erst nach dieser Freigabe und innerhalb eines entsprechenden Auftrags. **Arbeitsauftrag 001 endet vor dem Merge.** Auto-Merge wird für ihn nicht aktiviert.
5. Nach einem später genehmigten Merge werden Issue-Abschluss und Projektstatus dokumentiert. Bis zum jeweils genehmigten Abschluss bleibt das betreffende Arbeitspaket zur Prüfung. INIT-001/P01 sind inzwischen angenommen; der aktuelle Stand wird in der Roadmap und im Entscheidungsprotokoll fortgeschrieben.

Ein eigener PR kann nicht als unabhängige Zweitprüfung behandelt werden. GitHubs Möglichkeiten für formale Reviews ersetzen die fachliche Entscheidung nicht. Es werden keine Reviews simuliert und keine Prüfungsvorgaben umgangen.

## Entscheidungen und Änderungen

Das [Entscheidungsprotokoll](../decisions/decision-log.md) verwendet fortlaufende D-IDs für Vorgaben und ausdrücklich freigegebene Entscheidungen. Vorschläge werden als Empfehlungen Rxx geführt; [offene Entscheidungen](../decisions/open-decisions.md) haben Oxx-IDs. Ein Vorschlag erhält durch Aufnahme ins Dokument keine Freigabe.

Bei einer späteren Freigabe werden Datum, Entscheidungsträger, Begründung und Auswirkungen dokumentiert. Ersetzte Entscheidungen bleiben nachvollziehbar und verweisen auf ihre Nachfolger. Umfangsänderungen müssen Issue, betroffene Dokumente und Prüfplanung konsistent aktualisieren.

## Öffentliche Kommunikation und Kosten

Dateien, Commit-Nachrichten, Issues und PRs enthalten ausschließlich öffentliche Projektinformationen und synthetische oder abstrahierte Beispiele. Private Lebensumstände, Gesundheitsinformationen, Finanzdaten, Zugangsdaten und private Kommunikation werden nicht übernommen.

Es werden keine laufenden Kosten zugesagt. Kostenpflichtige Dienste, Werbung, Tracking und externe Integrationen benötigen bei entsprechender Planung eine ausdrückliche Freigabe. Technische Abhängigkeiten werden erst nach fachlicher und architektonischer Klärung begründet ausgewählt.

## Nachweise

Jedes Arbeitspaket endet mit Bericht oder angemessener Ergebnisdokumentation: Ausgangszustand, Umfang, Issue/Branch/PR, relevante vollständige SHAs, tatsächliche Prüfungen, Abnahmestand, offene Fragen und Einschränkungen. Der [Beitragsworkflow](../../CONTRIBUTING.md) beschreibt die technische Abfolge.
