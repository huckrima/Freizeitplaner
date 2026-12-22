# MVP-Varianten und Empfehlung

Stand: 2026-12-03 · REQ-001 nach Auftrag 004: fachliche Anforderungsbasis angenommen, MVP C (37 FR / 18 NFR) freigegeben. Neue P04-Detailregeln bleiben zur Prüfung; keine Implementierungsfreigabe.

Die drei Varianten bleiben als Vergleich dokumentiert; Auftrag 004 hat C als Ziel-MVP gewählt und A/B zu vorbereitenden internen Entwicklungsstufen erklärt. A ist bewusst eine Minimalreferenz und nicht die langfristige Produktdefinition. B ergänzt persönliche Angaben; C verbindet POS04 und POS05. Interessen entdecken bleibt langfristig ein zentraler Pfad, auch wenn fortgeschrittene Profil- und Erfahrungsfunktionen später kommen.

## Drei klar abgegrenzte Varianten

| Kriterium | A – Minimaler Aktivitätengenerator | B – Personalisierte Auswahl | C – Begrenzter integrierter Freizeitplaner |
| --- | --- | --- | --- |
| Umfang | Pool, Kategorien, Details, manuelle Grundbedingungen, passende Liste und optionaler Zufall | A plus Basisinteressen, eigene Ideen/Voraussetzungen, Favoriten, Ausschlüsse und persönliche Datenkontrolle | B plus einfache aktive Woche/Tagesansicht, Slots, manuelle Übernahme und direkte Planung, Austausch/Entfernen und bewusst freie Zeit |
| Nutzwert | Schnelle konkrete Idee | Eigene Situation und Inhalte wiederverwenden | Wahl und Wochenstruktur verbinden, ohne jeden Tag voll zu planen |
| Einstiegshürde | Aktive Bedingungen verstehen; kein Profil | Freiwillige persönliche Angaben und Pflege | Zweiter optionaler Planpfad; Auswahl darf ohne Plan nutzbar bleiben |
| Szenarioabdeckung | Vor allem spontane Wahl, harte Grenzen und Unbekanntes | Zusätzlich eigene Ideen/Daten; noch keine Slotplanung | 13 Szenarien vollständig im vorgeschlagenen Kern, sechs teilweise, zwei bewusst später |
| Abhängigkeiten | Pflegebarer Beispielpool; P04-Regeln und Qualitätsbasis | A plus Datenspeicherung/-sicherung und persönlicher Kontext | B plus Zeitkonflikte, Zieltagprüfung und klare Slotzustände |
| Funktionale Komplexität | Ein Auswahlpfad | Persönliche Daten und Abgleich ergänzen Zustände | Zwei getrennt nutzbare Pfade plus Zeitänderungen; deutlich enger als allgemeiner Kalender |
| Pflegeaufwand | Ideen und Voraussetzungen pflegen | Zusätzlich eigene Angaben aktuell halten | Zusätzlich Planänderungen; keine externe Kalender-/Serienpflege im Kern |
| Kostenrisiken | Inhalte und spätere Technik noch offen | Persistenz/Sicherung ohne automatische Cloud festzulegen | Zeitlogik/Qualität erhöhen Umfang; keine bezahlten APIs als Kernvoraussetzung vorgeschlagen |
| Erweiterbarkeit | Profil und Plan später möglich, aber Übergang muss konzipiert werden | Plan anschließbar; Datenkontrolle bereits mitdenken | Spätere Serien, Kontext und Erfahrung anschließbar; kein vorweggenommenes technisches Datenmodell |
| Persönliche Nutzung durch Projektinhaber | Deckt nur einen Teil seiner im Auftrag geäußerten Produktziele | Interessen und eigene Ideen besser berücksichtigt, Plan fehlt | Deckt die genannten Ziele Wahl plus lockere Woche am besten; tatsächliche Nutzung nicht getestet |
| Funktionale Must-have-IDs | 15 | 25 | 37 |
| Qualitäts-Must-have-IDs | 16 | 18 | 18 |

Die Anforderungszahl ist keine Aufwandsschätzung und keine Zahl unabhängiger Bildschirmfunktionen: viele IDs beschreiben fachliche Grenzen/Fehlerfälle desselben Auswahl- oder Planablaufs. Kein Summenscore, keine Stunden, Termine oder behaupteten Betriebspreise.

## Fachlich freigegebener Umfang durch Auftrag 004

**Variante C ist in der begrenzten Form mit Auftrag 004 als angestrebter MVP angenommen.** Sie bewahrt den eigenständigen Planungsnutzen und die Verbindung POS04/POS05. A/B können vorbereitende Inkremente sein, sollen aber nicht unbemerkt das langfristige Ziel ersetzen. huckrima hat C mit Auftrag 004 ausdrücklich gewählt (D015/O02). Diese fachliche Scope-Freigabe ist keine Freigabe der Implementierung oder der neu ausgearbeiteten Detailregeln.

Der festgelegte C-Kern besteht ausschließlich aus den 37 FR und 18 NFR mit C=Must have im Backlog. Should/Could sind Erweiterungskandidaten, nicht automatisch mitgeliefert. Der Scope lässt sich über alle IDs im [Backlog](product-backlog.md) und deren [Akzeptanzkriterien](acceptance-criteria.md) exakt prüfen.

### Begrenzung des C-Kerns

- Ein persönlicher Nutzungskontext; eine aktive Woche mit sieben Tagesansichten und innerhalb eines Tages liegenden Slots. Keine gemeinsame Echtzeitplanung.
- Konkrete kleine, kuratierte Auswahl als Inhaltspfad, keine vollständige produktive Bibliothek in diesem Auftrag. Basisinteressen können gesetzt/entfernt werden; keine fertige lernende Interessenanalyse.
- Zeit, Budget, Material und Umgebung manuell; weitere erforderliche unbekannte Voraussetzungen bleiben ungeklärt. Keine Wetter-, Routen-, Öffnungszeit- oder Kalenderabfrage.
- Eigene Ideen/Bestände/Favoriten/Ausschlüsse sowie manuelle passende Auswahl und optionaler Zufall. Favoriten bleiben bei aktivem hartem Ausschluss gesperrt.
- Nur bestätigte manuelle Planaktionen, direkte eigene Einträge und Zielslotprüfung. Keine automatische Optimierung, Vollplanung, Termineinladungen oder allgemeine To-do-/Projektverwaltung.
- Keine Serienautomatik, Datumswechsel-Slots, Zeitzonenplanung, Benachrichtigungsmaschine oder Kalender-Synchronisierung im Kern. Einträge können einzeln manuell geplant werden.
- Persönliche Daten erhalten, exportieren, nach Vorschau vollständig wiederherstellen und löschen; kein Import-Merge. Konkrete Speicherung/Format/Architektur bleiben offen.
- Bewusst freie Zeit ist geschützt. Der Benutzer kann Entdecken ohne Plan und Planen ohne Zufall nutzen. Rückmeldungen/Erfahrung, Streaks und tägliche Nutzung sind keine Voraussetzung.

Vorteil dieser Empfehlung ist konzeptionelle Passung zu den drei Produktpfaden. Gegenargumente: höherer Umfang als A/B, mögliche doppelte Einstiegshürde und unbewiesener Nutzen gegenüber einfachem Kalender plus Liste. Genau diese Zweifel müssen vor Implementierungsfreigabe behandelt werden; keine Marktannahme ist bestätigt.

## Szenarioabdeckung durch den jeweiligen Must-have-Kern

Voll = der definierte synthetische Ablauf ist durch Kernanforderungen konzeptionell abgedeckt. Teil = nur ein ausdrücklich benannter Ersatz-/Teilablauf. Nicht im Kern = wesentliche Funktion vertagt. Diese Einordnung ist **kein bestandenes Testergebnis**.

| Szenario | A | B | C | Eingrenzung |
| --- | --- | --- | --- | --- |
| [SZ01](use-cases.md#sz01) | Voll | Voll | Voll | Fachlicher C-Kern angenommen; neue Detailregeln und Implementierung ausstehend. |
| [SZ02](use-cases.md#sz02) | Voll | Voll | Voll | Fachlicher C-Kern angenommen; neue Detailregeln und Implementierung ausstehend. |
| [SZ03](use-cases.md#sz03) | Voll | Voll | Voll | Fachlicher C-Kern angenommen; neue Detailregeln und Implementierung ausstehend. |
| [SZ04](use-cases.md#sz04) | Teil | Teil | Teil | Kern: manuell innen wählen; keine vollständige Wetterprüfung. |
| [SZ05](use-cases.md#sz05) | Nicht im Kern | Nicht im Kern | Voll | Fachlicher C-Kern angenommen; neue Detailregeln und Implementierung ausstehend. |
| [SZ06](use-cases.md#sz06) | Nicht im Kern | Nicht im Kern | Voll | Fachlicher C-Kern angenommen; neue Detailregeln und Implementierung ausstehend. |
| [SZ07](use-cases.md#sz07) | Teil | Teil | Voll | A/B: nur momentane manuelle Auswahl; C: explizite Tagesdeaktivierung. |
| [SZ08](use-cases.md#sz08) | Nicht im Kern | Voll | Voll | Fachlicher C-Kern angenommen; neue Detailregeln und Implementierung ausstehend. |
| [SZ09](use-cases.md#sz09) | Teil | Teil | Teil | Basiskategorien/Interessen helfen, gezielte Neugierlogik bleibt Zusatz. |
| [SZ10](use-cases.md#sz10) | Voll | Voll | Voll | Fachlicher C-Kern angenommen; neue Detailregeln und Implementierung ausstehend. |
| [SZ11](use-cases.md#sz11) | Teil | Teil | Teil | Details manuell beurteilen; Energieauswahl ist Zusatz. |
| [SZ12](use-cases.md#sz12) | Teil | Teil | Voll | A/B prüfen Dauer, besitzen aber keine Slots. |
| [SZ13](use-cases.md#sz13) | Nicht im Kern | Nicht im Kern | Voll | Fachlicher C-Kern angenommen; neue Detailregeln und Implementierung ausstehend. |
| [SZ14](use-cases.md#sz14) | Voll | Voll | Voll | Fachlicher C-Kern angenommen; neue Detailregeln und Implementierung ausstehend. |
| [SZ15](use-cases.md#sz15) | Nicht im Kern | Nicht im Kern | Voll | Fachlicher C-Kern angenommen; neue Detailregeln und Implementierung ausstehend. |
| [SZ16](use-cases.md#sz16) | Teil | Teil | Teil | Zuhause wählen/Unbekanntes klären; erweiterte Mobilität/Distanz später. |
| [SZ17](use-cases.md#sz17) | Nicht im Kern | Voll | Voll | Fachlicher C-Kern angenommen; neue Detailregeln und Implementierung ausstehend. |
| [SZ18](use-cases.md#sz18) | Nicht im Kern | Nicht im Kern | Nicht im Kern | Serien bewusst vertagt; C kann Einzeltermine manuell setzen. |
| [SZ19](use-cases.md#sz19) | Nicht im Kern | Teil | Teil | B/C nur Basisinteresse; Erwartungs-/Erfahrungsprofil später. |
| [SZ20](use-cases.md#sz20) | Nicht im Kern | Nicht im Kern | Nicht im Kern | Erweiterter Kontext vertagt; unbekannte Voraussetzungen nicht als erfüllt ausgeben. |
| [SZ21](use-cases.md#sz21) | Teil | Teil | Teil | Basisänderungen und Favoriten in R2; eigene Kategorien und Standardfilter später. |

## Verbleibende Konkretisierung

O01 Zielgruppen/Positionierung und O02 Umfang sind durch Auftrag 004 entschieden. O05/O06/O08/O14 sind in ihren Grundsätzen teilweise entschieden; neue Fachregeln, Messgrößen und Prüfstrategie bleiben vor Umsetzung zu konkretisieren. Wie viele echte Ideen in die erste Bibliothek gehören und wie gut die Auswahl funktioniert, ist offen. Entscheidungsvorlage: [DP-O02](decision-proposals.md#dp-o02). Kein Framework, Hosting, Datenschema oder Lizenzmodell wird hier ausgewählt.
