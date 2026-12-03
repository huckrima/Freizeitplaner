# Vorläufiger Product Backlog und Releasefolge

Stand: 2026-12-03 · REQ-001 nach Auftrag 004: fachliche Anforderungsbasis angenommen, MVP C (37 FR / 18 NFR) freigegeben. Neue P04-Detailregeln bleiben zur Prüfung; keine Implementierungsfreigabe.

**Vision-MoSCoW ist getrennt von A/B/C-MoSCoW.** Must have/Should have/Could have/Won’t have beziehen sich auf die jeweilige betrachtete Variante. Auftrag 004 hat C mit exakt 37 FR und 18 NFR als angestrebten MVP freigegeben. A/B dienen als vorbereitende Entwicklungsstufen; die langfristige Vision und übrige Prioritäten erweitern den Scope nicht. C umfasst nur seine Must haves. Should/Could werden erst nach ausdrücklicher Aufnahme Teil einer Version. Won’t have bedeutet hier „nicht in dieser Version“, nicht „aus der Vision gestrichen“.

Abhängigkeiten und Status stehen im jeweiligen Katalog; Kriterien zentral im Akzeptanzdokument. Die folgende Reihenfolge ist fachlich, keine Aufwandsschätzung oder verbindlicher Terminplan.

## Inkremente als Vorschlag

| Inkrement | Fachlicher Schwerpunkt | Ergebnis / Abnahmegrundlage | Grenze |
| --- | --- | --- | --- |
| R0 | Bibliothek/Kategorien/Details und Qualitätsbasis | Kleine nachvollziehbare Inhaltsbasis, zugängliche Grundabläufe | Keine vollständige Bibliothek, keine behauptete fertige Software |
| R1 | Kontext, harte Grenzen, passende Liste, Zufall und Nulltreffer | Grundauswahl mit Kriterien für Unbekanntes und Erklärungen | A nur Referenz-/Zwischenstand, keine endgültige Produktreduktion |
| R2 | Basisinteressen, eigene Ideen/Voraussetzungen, Favoriten, Ausschlüsse, Speicherung/Export/Import/Löschen | Persönlicher nutzbarer Zwischenumfang B | Datenformat/Technik erst nach Freigabe, nicht in REQ-001 festgelegt |
| R3 | Einfache Woche/Slots, manuelle Übernahme und direkte Planung, freie Zeit | Begrenzter C-Kern mit Zeitkonfliktkriterien | Keine Wiederholungs-/Kalenderautomatik oder allgemeine Aufgabenverwaltung |
| R4 | Geprüfte Ergänzungen: Suche, Energie/Begleitung, Kontext, Serien, eigene Kategorien | Nur einzeln freigegebene Erweiterungen nach Nutzwertprüfung | Should/Could gehören nicht pauschal in C |
| R5 | Differenziertes Interessen- und freiwilliges Erfahrungsprofil | Getrennte Erwartung/Erfahrung, opt-in Berücksichtigung | Kein Diagnose-/Leistungsmodell oder Wirkungsversprechen |
| R6 | Spätere Integrationen, falls fachlich begründet | Gesonderte Anforderungen, Daten-/Kosten-/Lizenzprüfung nötig | Keine API/Hosting/Technikentscheidung hier; kein Implementierungsauftrag |

R0–R6 sind Arbeitsbezeichnungen möglicher Inkremente und keine existierenden Releases. R0–R3 bilden bei entsprechender Freigabe die vorgeschlagene erste Version C. Qualitätsanforderungen gelten früh und werden bei Erweiterungen erneut geprüft; sie warten nicht bis P09. Entscheidungen, Fachkonzeption, UX und Architektur müssen vor ihren betroffenen Implementierungsschritten vorliegen.

## Funktionaler Backlog

| Anforderung | Vision | A | B | C | Releasevorschlag | Akzeptanzreferenz |
| --- | --- | --- | --- | --- | --- | --- |
| [FR-001](functional-requirements.md#fr-001) Vorgegebener Aktivitätenpool | Must have | Must have | Must have | Must have | R0 | [AC-FR-001](acceptance-criteria.md#ac-fr-001) |
| [FR-002](functional-requirements.md#fr-002) Kategorien und Mehrfachzuordnung | Must have | Must have | Must have | Must have | R0 | [AC-FR-002](acceptance-criteria.md#ac-fr-002) |
| [FR-003](functional-requirements.md#fr-003) Suche und Kategorienfilter | Should have | Should have | Should have | Should have | R4 | [AC-FR-003](acceptance-criteria.md#ac-fr-003) |
| [FR-004](functional-requirements.md#fr-004) Eigene Aktivitäten erstellen, bearbeiten und löschen | Must have | Won't have in der betrachteten Version | Must have | Must have | R2 | [AC-FR-004](acceptance-criteria.md#ac-fr-004) |
| [FR-005](functional-requirements.md#fr-005) Favoriten | Should have | Won't have in der betrachteten Version | Must have | Must have | R2 | [AC-FR-005](acceptance-criteria.md#ac-fr-005) |
| [FR-006](functional-requirements.md#fr-006) Aktivitäten ausschließen | Must have | Won't have in der betrachteten Version | Must have | Must have | R2 | [AC-FR-006](acceptance-criteria.md#ac-fr-006) |
| [FR-007](functional-requirements.md#fr-007) Aktivitätsdetails und Voraussetzungen | Must have | Must have | Must have | Must have | R0 | [AC-FR-007](acceptance-criteria.md#ac-fr-007) |
| [FR-008](functional-requirements.md#fr-008) Persönliche Interessen auswählen | Must have | Won't have in der betrachteten Version | Must have | Must have | R2 | [AC-FR-008](acceptance-criteria.md#ac-fr-008) |
| [FR-009](functional-requirements.md#fr-009) Regelmäßige und gelegentliche Interessen | Should have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R4 | [AC-FR-009](acceptance-criteria.md#ac-fr-009) |
| [FR-010](functional-requirements.md#fr-010) Tätigkeitsfreude, Ergebnis und Wunschvorstellung | Should have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R5 | [AC-FR-010](acceptance-criteria.md#ac-fr-010) |
| [FR-011](functional-requirements.md#fr-011) Neugier und neue Tätigkeiten | Should have | Won't have in der betrachteten Version | Should have | Should have | R4 | [AC-FR-011](acceptance-criteria.md#ac-fr-011) |
| [FR-012](functional-requirements.md#fr-012) Persönliche Präferenzen ändern | Must have | Won't have in der betrachteten Version | Must have | Must have | R2 | [AC-FR-012](acceptance-criteria.md#ac-fr-012) |
| [FR-013](functional-requirements.md#fr-013) Manuellen Kontext festlegen | Must have | Must have | Must have | Must have | R1 | [AC-FR-013](acceptance-criteria.md#ac-fr-013) |
| [FR-014](functional-requirements.md#fr-014) Verfügbare Gesamtzeit | Must have | Must have | Must have | Must have | R1 | [AC-FR-014](acceptance-criteria.md#ac-fr-014) |
| [FR-015](functional-requirements.md#fr-015) Budget und erforderliche Gesamtkosten | Must have | Must have | Must have | Must have | R1 | [AC-FR-015](acceptance-criteria.md#ac-fr-015) |
| [FR-016](functional-requirements.md#fr-016) Vorhandene Ausrüstung berücksichtigen | Must have | Must have | Must have | Must have | R1 | [AC-FR-016](acceptance-criteria.md#ac-fr-016) |
| [FR-017](functional-requirements.md#fr-017) Drinnen und draußen | Must have | Must have | Must have | Must have | R1 | [AC-FR-017](acceptance-criteria.md#ac-fr-017) |
| [FR-018](functional-requirements.md#fr-018) Körperlichen und mentalen Energiebedarf wählen | Should have | Should have | Should have | Should have | R4 | [AC-FR-018](acceptance-criteria.md#ac-fr-018) |
| [FR-019](functional-requirements.md#fr-019) Mobilitätsvoraussetzungen | Should have | Should have | Should have | Should have | R4 | [AC-FR-019](acceptance-criteria.md#ac-fr-019) |
| [FR-020](functional-requirements.md#fr-020) Vorbereitungsbedarf | Must have | Must have | Must have | Must have | R1 | [AC-FR-020](acceptance-criteria.md#ac-fr-020) |
| [FR-021](functional-requirements.md#fr-021) Begleitung | Should have | Should have | Should have | Should have | R4 | [AC-FR-021](acceptance-criteria.md#ac-fr-021) |
| [FR-022](functional-requirements.md#fr-022) Zufall aus der passenden Menge | Must have | Must have | Must have | Must have | R1 | [AC-FR-022](acceptance-criteria.md#ac-fr-022) |
| [FR-023](functional-requirements.md#fr-023) Unbekannte Voraussetzungen | Must have | Must have | Must have | Must have | R1 | [AC-FR-023](acceptance-criteria.md#ac-fr-023) |
| [FR-024](functional-requirements.md#fr-024) Nulltreffer und widersprüchliche Angaben | Must have | Must have | Must have | Must have | R1 | [AC-FR-024](acceptance-criteria.md#ac-fr-024) |
| [FR-025](functional-requirements.md#fr-025) Harte Bedingungen und weiche Präferenzen | Must have | Must have | Must have | Must have | R1 | [AC-FR-025](acceptance-criteria.md#ac-fr-025) |
| [FR-026](functional-requirements.md#fr-026) Auswahl verständlich erklären | Must have | Must have | Must have | Must have | R1 | [AC-FR-026](acceptance-criteria.md#ac-fr-026) |
| [FR-027](functional-requirements.md#fr-027) Manuelle passende Auswahl | Must have | Must have | Must have | Must have | R1 | [AC-FR-027](acceptance-criteria.md#ac-fr-027) |
| [FR-028](functional-requirements.md#fr-028) Einfache Tages- und Wochenstruktur | Must have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Must have | R3 | [AC-FR-028](acceptance-criteria.md#ac-fr-028) |
| [FR-029](functional-requirements.md#fr-029) Individuelle Zeitslots | Must have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Must have | R3 | [AC-FR-029](acceptance-criteria.md#ac-fr-029) |
| [FR-030](functional-requirements.md#fr-030) Freie, belegte und bewusst freie Zeit unterscheiden | Must have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Must have | R3 | [AC-FR-030](acceptance-criteria.md#ac-fr-030) |
| [FR-031](functional-requirements.md#fr-031) Passende Aktivität manuell übernehmen | Must have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Must have | R3 | [AC-FR-031](acceptance-criteria.md#ac-fr-031) |
| [FR-032](functional-requirements.md#fr-032) Planeinträge verschieben, ersetzen und entfernen | Must have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Must have | R3 | [AC-FR-032](acceptance-criteria.md#ac-fr-032) |
| [FR-033](functional-requirements.md#fr-033) Kategorien zeitweise deaktivieren | Must have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Must have | R3 | [AC-FR-033](acceptance-criteria.md#ac-fr-033) |
| [FR-034](functional-requirements.md#fr-034) Bevorzugte Zeitfenster | Must have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Must have | R3 | [AC-FR-034](acceptance-criteria.md#ac-fr-034) |
| [FR-035](functional-requirements.md#fr-035) Nicht verfügbare Zeitfenster | Must have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Must have | R3 | [AC-FR-035](acceptance-criteria.md#ac-fr-035) |
| [FR-036](functional-requirements.md#fr-036) Wiederkehrende Aktivitäten | Should have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R4 | [AC-FR-036](acceptance-criteria.md#ac-fr-036) |
| [FR-037](functional-requirements.md#fr-037) Vorschläge für freie Slots nur optional | Must have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Must have | R3 | [AC-FR-037](acceptance-criteria.md#ac-fr-037) |
| [FR-038](functional-requirements.md#fr-038) Zeitkonflikte und vollständige Einpassung | Must have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Must have | R3 | [AC-FR-038](acceptance-criteria.md#ac-fr-038) |
| [FR-039](functional-requirements.md#fr-039) Bewusst unverplante Zeit schützen | Must have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Must have | R3 | [AC-FR-039](acceptance-criteria.md#ac-fr-039) |
| [FR-040](functional-requirements.md#fr-040) Bekannte eigene Aktivität direkt planen | Must have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Must have | R3 | [AC-FR-040](acceptance-criteria.md#ac-fr-040) |
| [FR-041](functional-requirements.md#fr-041) Jahreszeit | Should have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R4 | [AC-FR-041](acceptance-criteria.md#ac-fr-041) |
| [FR-042](functional-requirements.md#fr-042) Wetterkontext | Should have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R4 | [AC-FR-042](acceptance-criteria.md#ac-fr-042) |
| [FR-043](functional-requirements.md#fr-043) Tageslicht | Should have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R4 | [AC-FR-043](acceptance-criteria.md#ac-fr-043) |
| [FR-044](functional-requirements.md#fr-044) Tageszeit als Aktivitätsvoraussetzung | Should have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R4 | [AC-FR-044](acceptance-criteria.md#ac-fr-044) |
| [FR-045](functional-requirements.md#fr-045) Entfernung und Anreise | Should have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R4 | [AC-FR-045](acceptance-criteria.md#ac-fr-045) |
| [FR-046](functional-requirements.md#fr-046) Öffnungszeiten | Could have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R4 | [AC-FR-046](acceptance-criteria.md#ac-fr-046) |
| [FR-047](functional-requirements.md#fr-047) Kontextquelle und manuell/automatisch unterscheiden | Should have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R4 | [AC-FR-047](acceptance-criteria.md#ac-fr-047) |
| [FR-048](functional-requirements.md#fr-048) Freiwillige Durchführungsmeldung | Should have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R5 | [AC-FR-048](acceptance-criteria.md#ac-fr-048) |
| [FR-049](functional-requirements.md#fr-049) Erwartete und tatsächliche Freude | Could have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R5 | [AC-FR-049](acceptance-criteria.md#ac-fr-049) |
| [FR-050](functional-requirements.md#fr-050) Wiederholungswunsch | Should have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R5 | [AC-FR-050](acceptance-criteria.md#ac-fr-050) |
| [FR-051](functional-requirements.md#fr-051) Aktivitätsverlauf | Should have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R5 | [AC-FR-051](acceptance-criteria.md#ac-fr-051) |
| [FR-052](functional-requirements.md#fr-052) Erfahrungen optional berücksichtigen | Could have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R5 | [AC-FR-052](acceptance-criteria.md#ac-fr-052) |
| [FR-053](functional-requirements.md#fr-053) Eigene Kategorien | Should have | Won't have in der betrachteten Version | Won't have in der betrachteten Version | Won't have in der betrachteten Version | R4 | [AC-FR-053](acceptance-criteria.md#ac-fr-053) |
| [FR-054](functional-requirements.md#fr-054) Persönliche Voraussetzungen speichern | Must have | Won't have in der betrachteten Version | Must have | Must have | R2 | [AC-FR-054](acceptance-criteria.md#ac-fr-054) |
| [FR-055](functional-requirements.md#fr-055) Änderbare Standardfilter | Should have | Won't have in der betrachteten Version | Should have | Could have | R4 | [AC-FR-055](acceptance-criteria.md#ac-fr-055) |
| [FR-056](functional-requirements.md#fr-056) Persönliche Daten speichern | Must have | Won't have in der betrachteten Version | Must have | Must have | R2 | [AC-FR-056](acceptance-criteria.md#ac-fr-056) |
| [FR-057](functional-requirements.md#fr-057) Persönliche Daten exportieren | Must have | Won't have in der betrachteten Version | Must have | Must have | R2 | [AC-FR-057](acceptance-criteria.md#ac-fr-057) |
| [FR-058](functional-requirements.md#fr-058) Datenimport mit Vorschau und Bestätigung | Must have | Won't have in der betrachteten Version | Must have | Must have | R2 | [AC-FR-058](acceptance-criteria.md#ac-fr-058) |
| [FR-059](functional-requirements.md#fr-059) Persönliche Daten löschen | Must have | Won't have in der betrachteten Version | Must have | Must have | R2 | [AC-FR-059](acceptance-criteria.md#ac-fr-059) |

## Qualitätsbacklog

| Anforderung | Vision | A | B | C | Releasevorschlag | Akzeptanzreferenz |
| --- | --- | --- | --- | --- | --- | --- |
| [NFR-001](non-functional-requirements.md#nfr-001) Verständlicher Einstieg | Must have | Must have | Must have | Must have | R1 | [AC-NFR-001](acceptance-criteria.md#ac-nfr-001) |
| [NFR-002](non-functional-requirements.md#nfr-002) Geringer Eingabeaufwand | Must have | Must have | Must have | Must have | R1 | [AC-NFR-002](acceptance-criteria.md#ac-nfr-002) |
| [NFR-003](non-functional-requirements.md#nfr-003) Responsive Darstellung | Must have | Must have | Must have | Must have | R0 | [AC-NFR-003](acceptance-criteria.md#ac-nfr-003) |
| [NFR-004](non-functional-requirements.md#nfr-004) Tastaturbedienbarkeit | Must have | Must have | Must have | Must have | R0 | [AC-NFR-004](acceptance-criteria.md#ac-nfr-004) |
| [NFR-005](non-functional-requirements.md#nfr-005) Barrierefreiheit als prüfbare Grundlage | Must have | Must have | Must have | Must have | R0 | [AC-NFR-005](acceptance-criteria.md#ac-nfr-005) |
| [NFR-006](non-functional-requirements.md#nfr-006) Datenschutz und transparente Übertragung | Must have | Must have | Must have | Must have | R0 | [AC-NFR-006](acceptance-criteria.md#ac-nfr-006) |
| [NFR-007](non-functional-requirements.md#nfr-007) Datensparsamkeit | Must have | Must have | Must have | Must have | R0 | [AC-NFR-007](acceptance-criteria.md#ac-nfr-007) |
| [NFR-008](non-functional-requirements.md#nfr-008) Sichere Verarbeitung fremder Texte | Must have | Must have | Must have | Must have | R0 | [AC-NFR-008](acceptance-criteria.md#ac-nfr-008) |
| [NFR-009](non-functional-requirements.md#nfr-009) Datenintegrität beim Import | Must have | Won't have in der betrachteten Version | Must have | Must have | R2 | [AC-NFR-009](acceptance-criteria.md#ac-nfr-009) |
| [NFR-010](non-functional-requirements.md#nfr-010) Zuverlässige Speicherung | Must have | Won't have in der betrachteten Version | Must have | Must have | R2 | [AC-NFR-010](acceptance-criteria.md#ac-nfr-010) |
| [NFR-011](non-functional-requirements.md#nfr-011) Wartbarkeit und Nachvollziehbarkeit | Must have | Must have | Must have | Must have | R0 | [AC-NFR-011](acceptance-criteria.md#ac-nfr-011) |
| [NFR-012](non-functional-requirements.md#nfr-012) Verständliche Empfehlung | Must have | Must have | Must have | Must have | R1 | [AC-NFR-012](acceptance-criteria.md#ac-nfr-012) |
| [NFR-013](non-functional-requirements.md#nfr-013) Erweiterbarkeit persönlicher Daten | Should have | Won't have in der betrachteten Version | Should have | Should have | R2 | [AC-NFR-013](acceptance-criteria.md#ac-nfr-013) |
| [NFR-014](non-functional-requirements.md#nfr-014) Lade- und Antwortgeschwindigkeit | Should have | Should have | Should have | Should have | R0 | [AC-NFR-014](acceptance-criteria.md#ac-nfr-014) |
| [NFR-015](non-functional-requirements.md#nfr-015) Geringe Betriebskosten | Must have | Must have | Must have | Must have | R0 | [AC-NFR-015](acceptance-criteria.md#ac-nfr-015) |
| [NFR-016](non-functional-requirements.md#nfr-016) Unnötige Drittanbieter vermeiden | Must have | Must have | Must have | Must have | R0 | [AC-NFR-016](acceptance-criteria.md#ac-nfr-016) |
| [NFR-017](non-functional-requirements.md#nfr-017) Datenkontrolle ohne Produktkonto | Must have | Must have | Must have | Must have | R0 | [AC-NFR-017](acceptance-criteria.md#ac-nfr-017) |
| [NFR-018](non-functional-requirements.md#nfr-018) Eindeutige Einheiten und Zeitgrenzen | Must have | Must have | Must have | Must have | R1 | [AC-NFR-018](acceptance-criteria.md#ac-nfr-018) |
| [NFR-019](non-functional-requirements.md#nfr-019) Selbstbestimmung und geringe Nutzungspflicht | Must have | Must have | Must have | Must have | R0 | [AC-NFR-019](acceptance-criteria.md#ac-nfr-019) |
| [NFR-020](non-functional-requirements.md#nfr-020) Fehlertoleranz ohne stille Lockerung | Must have | Must have | Must have | Must have | R1 | [AC-NFR-020](acceptance-criteria.md#ac-nfr-020) |

## Bereits bekannte Abnahmevoraussetzungen

Der Kern ist erst nach fachlicher Auswahl und geklärten Regeln umsetzbar; die fachliche Basis und C-Zugehörigkeit sind angenommen, die neue P04-Ausgestaltung sowie technische/qualitative Detailfragen bleiben offen. Import erfordert ein gesondert festzulegendes Austauschformat, Planen die Zielkontext-/Intervallregeln. Erweiterte Kontext- und Erfahrungsfunktionen werden nicht als versteckte Abhängigkeiten des C-Kerns vorausgesetzt. Daten- und Qualitätsfragen bleiben vor betroffenen Abnahmen zu entscheiden.

## Nacharbeit aus Auftrag 004

FR-005 gehört als B/C-Must-have zu R2, nicht R4. Alle 55 C-Must-have-Anforderungen wurden auf eine Einordnung bis einschließlich R3 geprüft: weiterer verspäteter Must-have-Eintrag nicht gefunden. Scope unverändert 37 FR / 18 NFR; R0–R3 sind interne Stufen, keine bereits implementierten Releases.
