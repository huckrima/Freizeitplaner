# Beiträge und Arbeitsablauf

Das Projekt befindet sich in der Konzeptionsphase. Beiträge richten sich nach dem jeweils beauftragten Umfang. Eine Produktvision ist keine Implementierungsfreigabe. Projektinterne Dokumentation ist zunächst Deutsch; technische Datei- und Branch-Namen sind Englisch.

## Regelablauf

1. **Ausgangszustand prüfen:** Repository, authentifiziertes Konto, Lese-/Schreibrechte, Sichtbarkeit, Standardbranch, vorhandene Branches/Commits, Dateien, Issues/PRs und Merge-Methoden feststellen. Vorhandene Anweisungen und Inhalte lesen. Keine Identitäts- oder Rechteänderungen vornehmen.
2. **Issue verwenden oder anlegen:** Abgegrenztes Ziel, Phase, Umfang, Grenzen, Abhängigkeiten und Abnahmekriterien mit der [Aufgabenvorlage](.github/ISSUE_TEMPLATE/task.md) festhalten. Bestehende passende Issues nicht duplizieren.
3. **Arbeitsbranch erstellen:** Vom geprüften Ausgangscommit des Standardbranchs, zum Beispiel `docs/001-project-initiation`. Empfohlenes Namensschema für spätere Aufträge: `docs/<number>-<topic>`, `feat/<number>-<topic>` oder `fix/<number>-<topic>`; dies legt keinen Releaseumfang fest.
4. **Abgegrenzten Umfang umsetzen:** Vorhandene Inhalte kontrolliert integrieren. Keine fremden Änderungen überschreiben, keine Force-Pushes. Entscheidungen und offene Fragen sichtbar halten.
5. **Angemessen prüfen:** Dokumentationsumfang, Konsistenz, sensible Daten, relative Links und Diff prüfen. Bei späterer Software die relevanten tatsächlich ausgeführten Tests angeben. Nicht durchgeführte Prüfungen ausdrücklich kennzeichnen.
6. **Sinnvolle Commits erstellen:** Zusammenhängende Änderungen mit aussagekräftigen Nachrichten und Issue-Bezug, beispielsweise `docs: establish project initiation (refs #1)`. Keine Leeränderungen oder künstliche Aufteilung zur Erzeugung von Beiträgen.
7. **Pull Request eröffnen:** Zielbranch und Head prüfen, [PR-Vorlage](.github/pull_request_template.md) ausfüllen, Issue referenzieren und tatsächlichen PR-Autor zurücklesen. Inhalte nach dem Schreiben erneut aus GitHub lesen und mit dem vorgesehenen Stand vergleichen.
8. **Prüfung und Freigabe abwarten:** huckrima entscheidet über Annahme und Nacharbeit. Autorenzuordnung zum Konto ist keine unabhängige Prüfung. Keine Selbstfreigabe durch KI-Unterstützung.
9. **Nach ausdrücklicher Freigabe mergen:** Nur innerhalb eines dazu passenden Auftrags und mit geprüftem Stand. Arbeitsauftrag 001 erlaubt keinen Merge. Auto-Merge wird hierfür nicht aktiviert.
10. **Issue und Projektstatus pflegen:** Nach genehmigtem Merge Ergebnis, relevante SHAs und Status dokumentieren. Issues nicht vorzeitig schließen; unerledigte Punkte sichtbar halten.

## Sonderfall vollständig leeres Repository

Nur wenn weder gültiger Ausgangscommit noch Dateien vorhanden sind, erlaubt Arbeitsauftrag 001 genau einen minimalen Initialisierungscommit auf dem Standardbranch. Er schafft mit einer minimalen README die Git-Ausgangsbasis. Alle inhaltlichen Folgeänderungen gehen auf den vorgesehenen Branch und in den PR. Diese Ausnahme ist keine allgemeine Erlaubnis für Direktänderungen am Standardbranch.

## Prüfung, Freigabe und Referenzen

Für INIT-001 bleibt das Issue bis zum später genehmigten Abschluss offen. `Refs #1` beschreibt den Bezug, ohne sofort einen Abschluss auszulösen. Für spätere vollständig erledigte Issues kann nach abgestimmtem Workflow eine schließende Referenz wie `Closes #<number>` verwendet werden; dies ersetzt keine Abnahme.

Die konkrete Merge-Methode ist noch [offen (O12)](docs/decisions/open-decisions.md). Am 2026-12-03 erlaubte das Repository Merge-Commit, Squash und Rebase. Die Einstellungen wurden nicht verändert. Eine technisch erlaubte Methode ist keine fachliche Festlegung oder Merge-Freigabe.

## Identität und GitHub-Achievements

Der Projektinhaber möchte bei tatsächlicher Projektarbeit auch Achievements wie Pull Shark sammeln. Vorrang haben sinnvolle, unabhängig prüfbare Arbeitspakete und ehrliche Beiträge. Ein einzelner inhaltlich zusammengehöriger Auftrag rechtfertigt keine künstliche Serie kleiner PRs.

Vor dem Eröffnen wird der authentifizierte Benutzer geprüft; danach wird der tatsächliche Autor des PRs gelesen. Die Prüfung des Kontos vorab garantiert die Autorenschaft nicht, da GitHub-Integrationen unterschiedlich zuordnen können. Commit-Autorenschaft und PR-Autorenschaft sind getrennte Nachweise. Es werden weder Identitäten geändert noch gemeinsame Autorenschaft vorgetäuscht. KI-Unterstützung wird im PR offengelegt.

Falls der Zugang keinen PR unter `huckrima` erstellen kann: Branch vollständig vorbereiten und prüfen, unter `https://github.com/huckrima/Freizeitplaner/compare/main...docs/001-project-initiation?expand=1` die Vergleichsansicht bereitstellen. Der Projektinhaber meldet sich als `huckrima` an, prüft Basis `main` und Head `docs/001-project-initiation`, übernimmt den vorbereiteten Titel/Text und erstellt den PR selbst. Bestehende PRs zuvor prüfen; keine Duplikate eröffnen. Kein Zugriff oder Identitätswechsel wird improvisiert.

Es gibt keine Garantie für ein Achievement. GitHub beschreibt Achievements als Anerkennung bestimmter Ereignisse und Aktionen und kennzeichnet die Funktion als veränderliche öffentliche Vorschau. Die offizielle Referenz wird hier nicht als Nachweis bestimmter Pull-Shark-Schwellenwerte ausgelegt. Freigabe und Prüfungen werden dafür weder verkürzt noch umgangen; dieser Auftrag bleibt ungemergt.

Quellen, geprüft am 2026-12-03: [GitHub Profile reference – Earning Achievements](https://docs.github.com/en/account-and-profile/reference/profile-reference#earning-achievements) und [Sichtbarkeit von Beiträgen und Achievements](https://docs.github.com/en/account-and-profile/how-tos/contribution-settings/manage-visibility-settings-for-private-contributions-and-achievements). Profil- oder Kontoeinstellungen werden nicht verändert.

## Öffentliche Inhalte und Lizenz

Keine privaten Lebensumstände, Gesundheits-/Finanzdaten, Zugangsdaten oder privaten Korrespondenzen in Dateien, Commits, Issues und PRs übernehmen. Beispiele abstrahieren oder synthetisch gestalten. Falls sensible Informationen versehentlich auftauchen, die betroffene Veröffentlichung stoppen und den Vorfall klären, statt ihn durch weitere öffentliche Kopien zu verbreiten.

Eine Softwarelizenz ist noch nicht freigegeben. Keine Lizenzdatei oder Lizenzzusage hinzufügen und fremde Inhalte nicht ohne geklärte Grundlage übernehmen. Keine unnötigen Abhängigkeiten, Dienste oder Kosten einführen. Weitere Regeln stehen in [Projektorganisation](docs/01-initiation/project-organization.md) und [Entscheidungsprotokoll](docs/decisions/decision-log.md).
