# Entscheidungsvorlagen

Stand: 2026-12-03 · REQ-001 nach Auftrag 004: fachliche Anforderungsbasis angenommen, MVP C (37 FR / 18 NFR) freigegeben. Neue P04-Detailregeln bleiben zur Prüfung; keine Implementierungsfreigabe.

Aktueller Stand nach Auftrag 004: DP-O01 und DP-O02 sind entschieden. DP-O05/DP-O06/DP-O08/DP-O14 sind in ihren Grundsätzen teilweise entschieden; die nachfolgenden ursprünglichen Optionen bleiben als Entscheidungsgrundlage nachvollziehbar, neue P04-Detailregeln sind nicht automatisch angenommen. Entscheider ist huckrima. Die frühere Annahme von RES-001 war keine Positionierungsentscheidung; die ausdrücklichen Beschlüsse des Auftrags 004 entscheiden nun O01/O02. M02 ist konzeptionell angenommen; M03 ist für Anforderungsbasis und MVP-Scope unter Erhalt offener technischer/qualitativer Konkretisierung angenommen. Keine Implementierungsfreigabe.

## DP-O01

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage | Welche Nutzungssituationen sind primär, welche sekundär? |
| Status | Entschieden durch Auftrag 004; keine empirische Validierung/Implementierungsfreigabe |
| Entscheidungsträger | huckrima |

| Option | Vorteil | Nachteil / Risiko |
| --- | --- | --- |
| Alle Z01–Z06 gleichrangig | Breites Zukunftsbild bleibt sichtbar | Kein enger Prüfgegenstand, viele konkurrierende Einstiege |
| Nur spontane Kurzzeitwahl Z01/Z03 | Einfacher Einstieg und klare Randbedingungen | Wochenplanung und langfristige Interessen könnten zu stark zurückfallen |
| Z01/Z06 mit Budget-/Voraussetzungsprüfung Z03 primär; Z02/Z04/Z05 sekundär | Entspricht zwei eigenständigen Kernpfaden und POS04/POS05 | Nutzen der Kombination ungeprüft; Planpfad erhöht Umfang |

| Feld | Inhalt |
| --- | --- |
| Empfehlung | Dritte Option als R07 empfehlen. Interessen entdecken bleibt langfristig zentral, der fortgeschrittene Profilpfad wird nur zeitlich zurückgestellt. |
| Begründung | Der Auftrag nennt spontane Wahl und flexible Wochenstruktur ausdrücklich; situationsbezogene Anforderungen sind überprüfbarer als erfundene Demografie. |
| Auswirkungen | O01 ist durch D014 entschieden: Z01/Z06 primär, Budget/Ausrüstung übergreifender Kontext, Z02/Z04/Z05 sekundär, POS04+POS05. M02 ist konzeptionell angenommen; empirische Evidenz bleibt offen. |
| Noch fehlende Evidenz | Häufigkeit der Situationen, Nutzung vorhandener Ersatzlösungen, akzeptabler Eingabeaufwand und tatsächlicher Kombinationsnutzen sind nicht empirisch geprüft. |

## DP-O02

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage | Welche erste Version wird freigegeben und welche Anforderungen gehören dazu? |
| Status | Entschieden durch Auftrag 004; keine empirische Validierung/Implementierungsfreigabe |
| Entscheidungsträger | huckrima |

| Option | Vorteil | Nachteil / Risiko |
| --- | --- | --- |
| A: 15 funktionale Kernanforderungen | Enger Auswahlpfad; geringerer konzeptioneller Umfang | Kein persönlicher Pool/Plan; erfüllt langfristige Strategie nur teilweise |
| B: 25 funktionale Kernanforderungen | Eigene Ideen, Interessen, Voraussetzungen, Favoriten und Ausschlüsse | Keine persönliche Slot-/Wochenplanung |
| C begrenzt: 37 funktionale und 18 Qualitäts-Kernanforderungen | Verbindet passende Wahl und manuell flexible Woche | Größter der drei Umfänge; Zeit-/Datenintegrität erhöhen Prüfbedarf |

| Feld | Inhalt |
| --- | --- |
| Empfehlung | C in den Grenzen von mvp-options.md als R08 empfehlen. Should/Could bleiben außerhalb des festen Kerns, bis sie ausdrücklich aufgenommen werden. |
| Begründung | C bildet die im Auftrag bevorzugte Verbindung POS04/POS05 ab; direkte eigene Planung verhindert die Reduktion auf ein Roulette. |
| Auswirkungen | D015 setzt den C-Scope mit 37 FR und 18 NFR Must, einschließlich FR-005 in R2; A/B sind vorbereitende Stufen. Vor Implementierung sind Fachkonzeption, UX und Architektur in ihren Aufträgen nötig. Anforderungen dürfen nicht aus einem Dokumentationsmerge als implementierungsfreigegeben gelten. |
| Noch fehlende Evidenz | Tatsächlicher Nutzwert gegenüber Kalender plus Liste, Pflegeumfang und spätere technische Tragfähigkeit sind offen; keine Stunden- oder Kostenschätzung liegt vor. |

## DP-O05

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage | Wie werden Interessen, zwingende Bedingungen und persönliche Vorlieben zunächst verwendet? |
| Status | Teilentschieden durch Auftrag 004; Grundsätze angenommen, neue Detailausgestaltung zur Prüfung |
| Entscheidungsträger | huckrima |

| Option | Vorteil | Nachteil / Risiko |
| --- | --- | --- |
| Nur manuelle Kategorien und harte Filter | Transparent, wenig Profilbedarf | Differenzierte Vorlieben kaum nutzbar |
| Harte Bedingungen plus sichtbar getrennte weiche Vorlieben, dreiwertige Voraussetzung | Selbstbestimmt und nachvollziehbar; Unbekanntes wird nicht als erfüllt behandelt | Modus/Geltung müssen verständlich erklärt werden |
| Frühe Gewichtungs-/Lernlogik aus umfassendem Interessenprofil | Reiche Personalisierung als langfristige Möglichkeit | Fehlende Evidenz, mehr Eingaben und schwer erklärbare Ergebnisse |

| Feld | Inhalt |
| --- | --- |
| Empfehlung | Zweite Option als R09 empfehlen; keine Punktgewichte oder Lernlogik freigeben. Erwartete Freude, Ergebnisinteresse und Durchführung getrennt halten. |
| Begründung | Der Auftrag untersagt heimliches Lockern und verlangt veränderbare geeignete Vorgaben. Die vollständige Bewertung bleibt P04. |
| Auswirkungen | Modi, unbekannte Werte und Zielkontextprüfung müssen fachlich präzisiert werden; Erfahrungen bleiben optionales späteres Inkrement. D016 entscheidet die Grundsätze; detaillierte Regel-/Zufalls-/Scope-Ausgestaltung bleibt offen. |
| Noch fehlende Evidenz | Verständlichkeit der drei Zustände, Umgang mit weichen Abweichungen und Nutzwert differenzierter Interessenangaben ungeprüft. |

## DP-O06

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage | Welche Aktivitätsmerkmale und Planungsregeln gelten im begrenzten Umfang? |
| Status | Teilentschieden durch Auftrag 004; Grundsätze angenommen, neue Detailausgestaltung zur Prüfung |
| Entscheidungsträger | huckrima |

| Option | Vorteil | Nachteil / Risiko |
| --- | --- | --- |
| Nur Ideenliste ohne Zeitslots | Wenige Planungsregeln | Kein selbstständiger Wochenplanungsnutzen |
| Konkrete Voraussetzungen plus eine aktive Woche, Tages-Slots und geprüfte manuelle Änderungen | Prüfbarer begrenzter Plan; bewusst freie Zeit schützbar | Datumswechsel, Serien und komplexe Verfügbarkeit zunächst nicht abgedeckt |
| Vollständiger Kalender mit Serien, Zeitzonen und automatischer Optimierung | Breiter Funktionsumfang | Übersteigt den begrenzten MVP und nähert sich allgemeiner Produktivität |

| Feld | Inhalt |
| --- | --- |
| Empfehlung | Zweite Option empfehlen. Gesamtzeit/Gesamtkosten, strikte Tageskategoriesperren auch bei Mehrfachzuordnung und Schutz bewusst freier Zeit als Vorschlag fachlich ausarbeiten. |
| Begründung | Slotgrenzen und synthetische Randfälle können klar überprüft werden; eine vollständige Kalendernachbildung ist kein Ziel. |
| Auswirkungen | P04 klärt Pflichtmerkmale, Quellen-/Zeitbezug, Konflikte, Kategorieausnahmen und Tagesgrenzen. Kein produktives Schema oder technischer Datentyp wird in REQ-001 festgelegt. O04 Speicher-/Austauschformat bleibt gesondert offen. |
| Noch fehlende Evidenz | Gewünschte Slotgranularität, Tages-/Wochenbezug und Verständlichkeit strikter Mehrfachzuordnung sind nicht mit Nutzern geprüft. |

## DP-O08

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage | Welche Qualitätskriterien und offenen Messgrenzen werden als künftige Abnahmebasis angenommen? |
| Status | Teilentschieden durch Auftrag 004; Grundsätze angenommen, neue Detailausgestaltung zur Prüfung |
| Entscheidungsträger | huckrima |

| Option | Vorteil | Nachteil / Risiko |
| --- | --- | --- |
| Nur allgemeine Ziele wie einfach/schnell | Wenig Dokumentationsaufwand | Nicht hinreichend überprüfbar |
| 20 NFR mit konkreten Kernkriterien, WCAG-orientierter Prüfung und vor Abnahme festzulegender Performancegrenze | Prüfbare Richtung; noch offene Messbasis wird nicht erfunden | Referenzgeräte, vollständiger Zugänglichkeitsumfang und Messgrenze müssen ergänzt werden |
| Bereits jetzt vollständige Norm-/Leistungszusage | Würde ein klares Versprechen darstellen | Ohne Umsetzung und vollständigen Prüfrahmen unbelegt; keine zulässige Erfolgsaussage |

| Feld | Inhalt |
| --- | --- |
| Empfehlung | Zweite Option als R10 empfehlen. NFR-014 offen halten, bis Referenzumgebung, Datenumfang, Messmethode und begründeter Grenzwert ausdrücklich angenommen sind. |
| Begründung | Überprüfbare Kriterien werden benötigt, aber kein gemessener Leistungswert liegt vor. Die angeführten WCAG-Teilregeln begründen Entwurfsvorschläge, keine vollständige Konformitätszusage. |
| Auswirkungen | Qualitätsfreigabe und spätere Tests müssen vor betroffenen Implementierungsabnahmen konkretisiert werden. Es wurde kein Test bestanden; kein Framework/Hosting wird dadurch ausgewählt. |
| Noch fehlende Evidenz | Praktische Geräte-/Browserziele, vollständige Barrierefreiheits-Prüfmatrix und gemessene Leistung fehlen noch. |

## DP-O14

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage | Wie werden Nulltreffer, widersprüchliche Angaben und ungeklärte Voraussetzungen dargestellt? |
| Status | Teilentschieden durch Auftrag 004; Grundsätze angenommen, neue Detailausgestaltung zur Prüfung |
| Entscheidungsträger | huckrima |

| Option | Vorteil | Nachteil / Risiko |
| --- | --- | --- |
| Ungeklärte Ideen vollständig ausblenden | Einfache passende Liste | Nutzer sieht eventuell nicht, was klärbar wäre |
| Passende Menge und getrennten Klärungsbereich mit konkreten Gründen anbieten | Transparenz ohne Unbekanntes als erfüllt zu behandeln | Mehr Erklärungszustände müssen verständlich bleiben |

| Feld | Inhalt |
| --- | --- |
| Empfehlung | Zweite Option als R09 empfehlen, mit unterschiedlichen Meldungen für leere Menge, Eingabefehler und unbekannte harte Voraussetzungen. |
| Begründung | Unbekannt als erfüllt zu behandeln oder Bedingungen heimlich zu lockern ist durch den Auftrag bereits ausgeschlossen und keine Entscheidungsoption. |
| Auswirkungen | Klärungsbereich bleibt außerhalb passender Zufallswahl; Planübernahme darf keine Eignungszusage vortäuschen. P04 konkretisiert Statuspriorität und erneute Prüfung nach ausdrücklicher Änderung. |
| Noch fehlende Evidenz | Formulierung und Detailgrad der Erklärungen sowie Verständlichkeit kombinierter Konflikte wurden nicht praktisch getestet. |

## Abnahme und Dokumentationsfortschreibung

Eine spätere Entscheidung braucht explizite Frage/Option, Datum, Entscheidungsträger, Begründung und geprüften Stand. Erst dann wird sie als neue D-ID im [Entscheidungsprotokoll](../decisions/decision-log.md) geführt; die O-ID erhält einen Verweis. Die bloße Annahme oder der Merge dieses Anforderungspakets darf keine ungeklärte Option automatisch freigeben.

R11 wurde durch den ausdrücklichen Auftrag 004 aufgegriffen. Die neue P04-Ausarbeitung liegt zur Prüfung vor; offene Qualitäts- und Datenfragen bleiben sichtbar. Kein automatischer Beginn von Auftrag 005 und keine Implementierungsfreigabe.

## Beschlussfortschreibung aus Auftrag 004

D014: O01, primär Z01/Z06 mit Budget/Ausrüstung als übergreifendem Kontext; sekundär Z02/Z04/Z05, Positionierung POS04+POS05, Interessenfindung langfristig zentral. D015: O02, C=37 FR/18 NFR, A/B interne Stufen, FR-005 nach R2. D016/D017/D018/D019: Grundsätze O05/O06/O08/O14 angenommen; die verbleibenden Regeln/Messgrößen stehen weiterhin zur Prüfung. Frühere Formulierungen unter Empfehlung/Auswirkungen beschreiben den REQ-001-Vorschlag, nicht den aktuellen vollständigen Entscheidungsstatus. Siehe aktuelles Entscheidungsregister.
