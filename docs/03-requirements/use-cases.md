# Anwendungsszenarien

Stand: 2026-12-03 · REQ-001 nach Auftrag 004: fachliche Anforderungsbasis angenommen, MVP C (37 FR / 18 NFR) freigegeben. Neue P04-Detailregeln bleiben zur Prüfung; keine Implementierungsfreigabe.

**Alle 21 Szenarien sind synthetisch und konzeptionell analysiert. Keine Person wurde beobachtet oder befragt; kein Nutzertest wurde durchgeführt.** Werte wie 0 Euro, Minuten oder Uhrzeiten sind ausschließlich Beispiele aus dem Auftrag bzw. synthetische Randfälle. Sie sind keine verifizierten Angaben zu realen Angeboten oder privaten Lebensumständen.

Die IDs SZ01–SZ21 sind im Namensraum **REQ-001** definiert. Die älteren vier SZ-Beispiele aus RES-001 bleiben historisch unverändert und werden nicht als dieselben Szenarien ausgegeben. Links innerhalb dieses Pakets beziehen sich stets auf REQ-001.

Prüfgrundlagen können mit einem kleinen synthetischen Pool entstehen: eine Idee mit bestätigten Gesamtkosten 0, eine mit Zusatzkosten, eine mit unbekannten Kosten, eine mit fehlendem Material, eine mit 35+15 Minuten Gesamtzeit und eine mehrfach kategorisierte Idee. Das sind keine geprüften echten Aktivitäten und keine produktive Bibliothek. Der Pool und die spätere Softwareprüfung wurden hier nicht implementiert.

## SZ01

| Feld | Inhalt |
| --- | --- |
| Titel | Spontane Langeweile |
| Ausgangssituation | 45 Minuten frei, zuhause, keine konkrete Idee. |
| Nutzerabsicht | Eine jetzt ausführbare Tätigkeit bewusst auswählen können. |
| Voraussetzungen | Synthetischer Pool mit klar bekannten und unbekannten Voraussetzungen; kein Profil erforderlich. |
| Eingaben | 45 Minuten hart; zuhause/innen hart; weitere Werte nur bei Bestätigung. |
| Erwartetes Systemverhalten | Passende Liste erklären; auf Wunsch daraus Zufall; notwendige Nebenzeiten einrechnen. |
| Unzulässiges Systemverhalten | Nur einen ungeprüften Zufallsknopf liefern, fehlende Voraussetzungen als erfüllt behandeln oder sofort planen. |
| Alternative Abläufe | Eine Idee manuell auswählen; bei Nulltreffern Bedingungen bewusst prüfen. |
| Verknüpfte Anforderungen | [FR-001](functional-requirements.md#fr-001), [FR-003](functional-requirements.md#fr-003), [FR-007](functional-requirements.md#fr-007), [FR-013](functional-requirements.md#fr-013), [FR-014](functional-requirements.md#fr-014), [FR-017](functional-requirements.md#fr-017), [FR-020](functional-requirements.md#fr-020), [FR-021](functional-requirements.md#fr-021), [FR-022](functional-requirements.md#fr-022), [FR-026](functional-requirements.md#fr-026), [FR-027](functional-requirements.md#fr-027), [FR-055](functional-requirements.md#fr-055); [NFR-001](non-functional-requirements.md#nfr-001), [NFR-002](non-functional-requirements.md#nfr-002), [NFR-003](non-functional-requirements.md#nfr-003), [NFR-004](non-functional-requirements.md#nfr-004), [NFR-005](non-functional-requirements.md#nfr-005), [NFR-007](non-functional-requirements.md#nfr-007), [NFR-011](non-functional-requirements.md#nfr-011), [NFR-012](non-functional-requirements.md#nfr-012), [NFR-014](non-functional-requirements.md#nfr-014), [NFR-015](non-functional-requirements.md#nfr-015), [NFR-016](non-functional-requirements.md#nfr-016), [NFR-017](non-functional-requirements.md#nfr-017) |
| Offene Annahmen | Ob Kontextabfrage weniger Aufwand erzeugt als eine eigene Liste, ist nicht getestet. |

## SZ02

| Feld | Inhalt |
| --- | --- |
| Titel | Kein Budget |
| Ausgangssituation | Zwei Stunden frei; es soll kein Geld ausgegeben werden. |
| Nutzerabsicht | Nur unter bestätigten Bedingungen ohne zusätzliche Ausgaben wählen. |
| Voraussetzungen | Kosten des synthetischen Falls schließen notwendige Zusatz-/Anreisekosten ein; Besitz wird nicht unterstellt. |
| Eingaben | 120 Minuten hart; Budget 0 Euro hart. |
| Erwartetes Systemverhalten | Nur bestätigt kostenpassende Ideen als passend ausgeben; unbekannte Gesamtkosten separat ungeklärt lassen. |
| Unzulässiges Systemverhalten | Unbekannte Kosten als 0 einsetzen, Budget automatisch anheben oder Material-/Anreisekosten ausblenden. |
| Alternative Abläufe | Explizit eine Bedingung ändern oder eine bestätigte kostenlose Alternative wählen. |
| Verknüpfte Anforderungen | [FR-001](functional-requirements.md#fr-001), [FR-007](functional-requirements.md#fr-007), [FR-013](functional-requirements.md#fr-013), [FR-014](functional-requirements.md#fr-014), [FR-015](functional-requirements.md#fr-015), [FR-022](functional-requirements.md#fr-022), [FR-025](functional-requirements.md#fr-025); [NFR-018](non-functional-requirements.md#nfr-018) |
| Offene Annahmen | Echte Kosten und die Attraktivität solcher Vorschläge sind nicht erhoben. |

## SZ03

| Feld | Inhalt |
| --- | --- |
| Titel | Fehlende Ausrüstung |
| Ausgangssituation | Kreative Interessen, aber keine Bastel- oder Malmaterialien vorhanden. |
| Nutzerabsicht | Eine ohne fehlende Mittel mögliche kreative Tätigkeit finden. |
| Voraussetzungen | Nichtvorhanden und unbekannt sind verschiedene Angaben; Idee darf nicht stillschweigend Hilfsmittel voraussetzen. |
| Eingaben | Kreativität als Vorliebe; erforderliches Material nicht vorhanden; Budget optional 0. |
| Erwartetes Systemverhalten | Ideen mit notwendigen fehlenden Mitteln aus dem passenden Pool nehmen; materialfreie Kandidaten nur bei bestätigten übrigen Bedingungen zeigen. |
| Unzulässiges Systemverhalten | Papier, Handy oder Drucker als automatisch vorhanden annehmen oder Einkauf ohne Kosten-/Zeitprüfung empfehlen. |
| Alternative Abläufe | Besitz ausdrücklich ergänzen oder separat eine neue vorbereitungsbedürftige Idee prüfen. |
| Verknüpfte Anforderungen | [FR-007](functional-requirements.md#fr-007), [FR-013](functional-requirements.md#fr-013), [FR-015](functional-requirements.md#fr-015), [FR-016](functional-requirements.md#fr-016), [FR-020](functional-requirements.md#fr-020), [FR-023](functional-requirements.md#fr-023), [FR-054](functional-requirements.md#fr-054); [NFR-002](non-functional-requirements.md#nfr-002), [NFR-007](non-functional-requirements.md#nfr-007) |
| Offene Annahmen | Welche Hilfsmittel tatsächlich verbreitet sind, wurde nicht untersucht. |

## SZ04

| Feld | Inhalt |
| --- | --- |
| Titel | Schlechtes Wetter |
| Ausgangssituation | Eine gewünschte Outdoor-Idee ist unter dem manuell angegebenen Regen ungeeignet. |
| Nutzerabsicht | Eine geeignete Alternative für die aktuelle Situation wählen. |
| Voraussetzungen | Regen ist eine synthetische Nutzerangabe, keine Dienstabfrage. |
| Eingaben | Innen hart als einfache Kernalternative; später zusätzlich Wetter=Regen als Kontext. |
| Erwartetes Systemverhalten | Innen geeignete Ideen erlauben; vollständiger Wetterabgleich erst mit FR-042/FR-047. |
| Unzulässiges Systemverhalten | Live-Wetter vortäuschen oder eine nur bei Trockenheit mögliche Idee trotz unbekannter Voraussetzung als passend bestätigen. |
| Alternative Abläufe | Nutzer erklärt Innenwahl oder später Regenkontext neu; Unklarheit bleibt separat. |
| Verknüpfte Anforderungen | [FR-013](functional-requirements.md#fr-013), [FR-017](functional-requirements.md#fr-017), [FR-042](functional-requirements.md#fr-042), [FR-047](functional-requirements.md#fr-047); [NFR-016](non-functional-requirements.md#nfr-016) |
| Offene Annahmen | Manuelle Wetterangaben können ungenau sein; Wetterfunktion ist im C-Kern nur teilweise abgedeckt. |

## SZ05

| Feld | Inhalt |
| --- | --- |
| Titel | Persönliches Zeitfenster |
| Ausgangssituation | Fitnessstudio-Besuche werden persönlich zwischen 10 und 14 Uhr bevorzugt. |
| Nutzerabsicht | Eigene Uhrzeiten berücksichtigen, ohne eine Auslastung als Fakt zu behandeln. |
| Voraussetzungen | Synthetische Aktivitätsdauer 60 Minuten; notwendige Nebenzeit ist im Beispiel ausdrücklich enthalten. |
| Eingaben | Vorliebe 10–14 Uhr weich; Gegenprobe hart; Slot 13:30–14:30. |
| Erwartetes Systemverhalten | Weich Abweichung erklären und bewusste Auswahl zulassen; hart vollständige Einpassung verlangen. |
| Unzulässiges Systemverhalten | Aus der Vorliebe objektive Studioauslastung ableiten oder nur die Startzeit prüfen. |
| Alternative Abläufe | Geeigneten Slot 12–13 wählen oder Präferenz ausdrücklich ändern; Öffnungszeiten bleiben ungeklärt, sofern nötig. |
| Verknüpfte Anforderungen | [FR-025](functional-requirements.md#fr-025), [FR-026](functional-requirements.md#fr-026), [FR-028](functional-requirements.md#fr-028), [FR-029](functional-requirements.md#fr-029), [FR-031](functional-requirements.md#fr-031), [FR-034](functional-requirements.md#fr-034), [FR-035](functional-requirements.md#fr-035), [FR-038](functional-requirements.md#fr-038), [FR-044](functional-requirements.md#fr-044), [FR-046](functional-requirements.md#fr-046); [NFR-018](non-functional-requirements.md#nfr-018) |
| Offene Annahmen | Tatsächliche Wege/Öffnungszeiten sind nicht bekannt; keine konkrete Einrichtung wurde geprüft. |

## SZ06

| Feld | Inhalt |
| --- | --- |
| Titel | Flexible Wochenplanung |
| Ausgangssituation | Ein größerer unverplanter Nachmittag und weitere freie Zeit in einer Woche sollen Sport, Natur, Kreativität und Genuss ermöglichen; die Tage sollen trotzdem offen bleiben. |
| Nutzerabsicht | Bekannte und neue Ideen locker in eine Woche einfügen. |
| Voraussetzungen | Eine aktive synthetische Woche mit verfügbaren, belegten und bewusst freien Zeiten. |
| Eingaben | Einige selbst gewählte Slots und Interessen; keine Sollquote. |
| Erwartetes Systemverhalten | Manuelle Übernahme und direkte Planung ermöglichen; beim Öffnen nichts automatisch füllen. |
| Unzulässiges Systemverhalten | Eine ausgewogene Quote erzwingen oder freie Zeit als Defizit markieren. |
| Alternative Abläufe | Aktivität ersetzen/entfernen oder einen Slot bewusst frei halten. |
| Verknüpfte Anforderungen | [FR-002](functional-requirements.md#fr-002), [FR-009](functional-requirements.md#fr-009), [FR-027](functional-requirements.md#fr-027), [FR-028](functional-requirements.md#fr-028), [FR-029](functional-requirements.md#fr-029), [FR-030](functional-requirements.md#fr-030), [FR-031](functional-requirements.md#fr-031), [FR-037](functional-requirements.md#fr-037), [FR-039](functional-requirements.md#fr-039), [FR-040](functional-requirements.md#fr-040); [NFR-001](non-functional-requirements.md#nfr-001), [NFR-003](non-functional-requirements.md#nfr-003), [NFR-014](non-functional-requirements.md#nfr-014), [NFR-015](non-functional-requirements.md#nfr-015), [NFR-016](non-functional-requirements.md#nfr-016), [NFR-019](non-functional-requirements.md#nfr-019) |
| Offene Annahmen | Bedarf an Wochenplanung wird konzeptionell priorisiert, nicht durch Nutzertests bestätigt. |

## SZ07

| Feld | Inhalt |
| --- | --- |
| Titel | Kategorie deaktivieren |
| Ausgangssituation | Für einen ausgewählten Tag sollen keine Lernaktivitäten vorgeschlagen werden. |
| Nutzerabsicht | Tagesweise ausschließen, ohne eigenes Interesse global zu löschen. |
| Voraussetzungen | Eine synthetische Idee gehört zu Lernen und Kreativität zugleich. |
| Eingaben | Lernen für den Zieltag deaktiviert. |
| Erwartetes Systemverhalten | Auch mehrfach zugeordnete Lernideen für diesen Tag sperren; andere Tage unverändert lassen. |
| Unzulässiges Systemverhalten | Mehrfachzuordnung zum Umgehen der Sperre verwenden oder aus Favoriten trotzdem vorschlagen. |
| Alternative Abläufe | Tagessperre ausdrücklich aufheben oder eine andere Kategorie auswählen. |
| Verknüpfte Anforderungen | [FR-002](functional-requirements.md#fr-002), [FR-003](functional-requirements.md#fr-003), [FR-006](functional-requirements.md#fr-006), [FR-022](functional-requirements.md#fr-022), [FR-025](functional-requirements.md#fr-025), [FR-033](functional-requirements.md#fr-033); [NFR-012](non-functional-requirements.md#nfr-012), [NFR-020](non-functional-requirements.md#nfr-020) |
| Offene Annahmen | Die strikte Mehrfachzuordnungsregel ist ein Vorschlag für O06, kein bestätigter Nutzerwunsch. |

## SZ08

| Feld | Inhalt |
| --- | --- |
| Titel | Eigene Aktivitäten |
| Ausgangssituation | Eine persönliche Freizeitidee fehlt im Grundpool. |
| Nutzerabsicht | Eigene Idee mit Voraussetzungen erstellen, ändern und entfernen. |
| Voraussetzungen | Synthetische Texte; manche Angaben absichtlich unbekannt; ein vorhandener Planeintrag als Gegenprobe. |
| Eingaben | Titel, Kategorien und bekannte Voraussetzungen; später Bearbeiten/Löschen. |
| Erwartetes Systemverhalten | Eingaben prüfen, eigene Idee speichern; Planverwendungen kenntlich machen, ohne sie heimlich umzuschreiben. |
| Unzulässiges Systemverhalten | Grundpool unkontrolliert verändern, fehlende Werte erfinden oder andere Einträge löschen. |
| Alternative Abläufe | Abbrechen oder Idee zunächst mit ungeklärten Voraussetzungen speichern. |
| Verknüpfte Anforderungen | [FR-003](functional-requirements.md#fr-003), [FR-004](functional-requirements.md#fr-004), [FR-005](functional-requirements.md#fr-005), [FR-016](functional-requirements.md#fr-016), [FR-040](functional-requirements.md#fr-040), [FR-053](functional-requirements.md#fr-053), [FR-056](functional-requirements.md#fr-056); [NFR-004](non-functional-requirements.md#nfr-004), [NFR-008](non-functional-requirements.md#nfr-008), [NFR-010](non-functional-requirements.md#nfr-010), [NFR-017](non-functional-requirements.md#nfr-017) |
| Offene Annahmen | Welche Felder praktisch als Pflicht sinnvoll sind, bleibt P04/UX-Prüfung. |

## SZ09

| Feld | Inhalt |
| --- | --- |
| Titel | Neue Interessen |
| Ausgangssituation | Eine Person will eine bisher unbekannte Tätigkeit ausprobieren. |
| Nutzerabsicht | Kleine Probehandlung statt dauerhafter Selbstfestlegung finden. |
| Voraussetzungen | Keine vermeintlich bekannte Freude; alle Interessenangaben sind freiwillig. |
| Eingaben | Neue Kategorie erkunden; optional Neugier weich; Interessen bei Bedarf ändern. |
| Erwartetes Systemverhalten | Manuell passende unbekannte Ideen erkunden; spätere Neugierfunktion getrennt von Basiskategorien bewerten. |
| Unzulässiges Systemverhalten | Unbekannt als ungeeignet ausschließen oder daraus sofort ein dauerhaftes Profil/Diagnose erzeugen. |
| Alternative Abläufe | Tätigkeit verwerfen und weitere Idee suchen; Profil leer lassen. |
| Verknüpfte Anforderungen | [FR-001](functional-requirements.md#fr-001), [FR-002](functional-requirements.md#fr-002), [FR-008](functional-requirements.md#fr-008), [FR-009](functional-requirements.md#fr-009), [FR-010](functional-requirements.md#fr-010), [FR-011](functional-requirements.md#fr-011), [FR-012](functional-requirements.md#fr-012), [FR-027](functional-requirements.md#fr-027), [FR-049](functional-requirements.md#fr-049); [NFR-001](non-functional-requirements.md#nfr-001), [NFR-019](non-functional-requirements.md#nfr-019) |
| Offene Annahmen | C-Kern erlaubt Entdecken; gezielte Neuheitslogik bleibt Zusatz, tatsächliche Freude ungeprüft. |

## SZ10

| Feld | Inhalt |
| --- | --- |
| Titel | Kein passender Treffer |
| Ausgangssituation | Jede Idee verletzt mindestens eine zwingende Bedingung oder hat eine ungeklärte harte Voraussetzung. |
| Nutzerabsicht | Verstehen, warum aktuell nichts passend ist. |
| Voraussetzungen | Synthetischer Gegenbeispielpool mit Kosten-, Material- und Zeitkonflikten. |
| Eingaben | Harte Zeit/Budget/Kategoriesperre; keine Änderung genehmigt. |
| Erwartetes Systemverhalten | Nulltreffer samt relevanten Konflikten/Unbekanntem anzeigen; ausdrücklich änderbare Vorgaben nennen. |
| Unzulässiges Systemverhalten | Beliebige Ersatzidee zeigen, Budget erhöhen oder unbemerkt nur einen Filter anwenden. |
| Alternative Abläufe | Eine konkrete Bedingung ändern; bei ungültigen Eingaben erst Fehler korrigieren. |
| Verknüpfte Anforderungen | [FR-006](functional-requirements.md#fr-006), [FR-015](functional-requirements.md#fr-015), [FR-022](functional-requirements.md#fr-022), [FR-023](functional-requirements.md#fr-023), [FR-024](functional-requirements.md#fr-024), [FR-025](functional-requirements.md#fr-025), [FR-026](functional-requirements.md#fr-026); [NFR-005](non-functional-requirements.md#nfr-005), [NFR-012](non-functional-requirements.md#nfr-012), [NFR-020](non-functional-requirements.md#nfr-020) |
| Offene Annahmen | Art und Detailtiefe der Erklärung sind in P04/UX weiter zu bestimmen. |

## SZ11

| Feld | Inhalt |
| --- | --- |
| Titel | Wenig Energie |
| Ausgangssituation | Eine Person möchte wenig körperliche oder mentale Anstrengung investieren. |
| Nutzerabsicht | Eine subjektiv niedrigschwellige Freizeitidee auswählen. |
| Voraussetzungen | Energieangaben sind Einschätzungen, keine medizinische Bewertung. |
| Eingaben | Körperlich wenig und/oder mental wenig, jeweils bevorzugt oder zwingend. |
| Erwartetes Systemverhalten | Bei späterer Energieoption Dimensionen getrennt behandeln; unknown nicht als niedrig bestätigen. |
| Unzulässiges Systemverhalten | Freizeit als Therapie versprechen oder körperlich geringe Anstrengung mit mental geringer gleichsetzen. |
| Alternative Abläufe | Im C-Kern manuell anhand der Details entscheiden; automatisierte Energiewahl bleibt Zusatz. |
| Verknüpfte Anforderungen | [FR-013](functional-requirements.md#fr-013), [FR-017](functional-requirements.md#fr-017), [FR-018](functional-requirements.md#fr-018); [NFR-007](non-functional-requirements.md#nfr-007) |
| Offene Annahmen | Energieskalen und Nutzwert sind nicht empirisch festgelegt. |

## SZ12

| Feld | Inhalt |
| --- | --- |
| Titel | Zeitkonflikt |
| Ausgangssituation | Ein freier Slot von 60 Minuten trifft auf eine Idee mit 75 Minuten notwendiger Gesamtzeit. |
| Nutzerabsicht | Ohne stille Kürzung oder Überlappung planen. |
| Voraussetzungen | Nebendauer ist im synthetischen Fall bestätigt; weitere belegte Nachbarzeiten vorhanden. |
| Eingaben | Gewählter Slot und Kandidat; Versuch des Eintragens. |
| Erwartetes Systemverhalten | Übernahme verweigern und benötigte Zeit erklären; benachbarte Intervalle dürfen ohne Überschneidung aneinander grenzen. |
| Unzulässiges Systemverhalten | Tätigkeit automatisch kürzen, über belegte Zeit verlängern oder nur Hauptdauer betrachten. |
| Alternative Abläufe | Anderen Slot oder kürzere Idee ausdrücklich wählen und erneut prüfen. |
| Verknüpfte Anforderungen | [FR-014](functional-requirements.md#fr-014), [FR-020](functional-requirements.md#fr-020), [FR-024](functional-requirements.md#fr-024), [FR-029](functional-requirements.md#fr-029), [FR-030](functional-requirements.md#fr-030), [FR-031](functional-requirements.md#fr-031), [FR-032](functional-requirements.md#fr-032), [FR-035](functional-requirements.md#fr-035), [FR-038](functional-requirements.md#fr-038); [NFR-011](non-functional-requirements.md#nfr-011), [NFR-018](non-functional-requirements.md#nfr-018), [NFR-020](non-functional-requirements.md#nfr-020) |
| Offene Annahmen | Datumswechsel und Zeitzonen werden im ersten Umfang begrenzt; Details bleiben O06/P04. |

## SZ13

| Feld | Inhalt |
| --- | --- |
| Titel | Änderung des Tagesplans |
| Ausgangssituation | Eine vorhandene geplante Tätigkeit soll verschoben, ersetzt oder entfernt werden. |
| Nutzerabsicht | Die Woche flexibel verändern, ohne andere Einträge zu verlieren. |
| Voraussetzungen | Synthetischer Plan mit mindestens zwei Einträgen und einem freien Zielslot. |
| Eingaben | Änderung plus Bestätigung oder Abbruch; Gegenprobe Zielkonflikt. |
| Erwartetes Systemverhalten | Ziel neu prüfen, nur bestätigte gültige Änderung speichern; entfernte Zeit bleibt unverplant. |
| Unzulässiges Systemverhalten | Bei Abbruch ändern, andere Einträge überschreiben oder frei gewordene Zeit automatisch auffüllen. |
| Alternative Abläufe | Fehler korrigieren oder alten Stand beibehalten. |
| Verknüpfte Anforderungen | [FR-004](functional-requirements.md#fr-004), [FR-028](functional-requirements.md#fr-028), [FR-031](functional-requirements.md#fr-031), [FR-032](functional-requirements.md#fr-032), [FR-038](functional-requirements.md#fr-038), [FR-040](functional-requirements.md#fr-040), [FR-056](functional-requirements.md#fr-056); [NFR-003](non-functional-requirements.md#nfr-003), [NFR-004](non-functional-requirements.md#nfr-004), [NFR-005](non-functional-requirements.md#nfr-005), [NFR-010](non-functional-requirements.md#nfr-010) |
| Offene Annahmen | Ein allgemeines Undo-System ist noch kein MVP-Bestandteil; Bestätigen/Abbrechen wird gefordert. |

## SZ14

| Feld | Inhalt |
| --- | --- |
| Titel | Unbekannte Voraussetzungen |
| Ausgangssituation | Ausrüstung, Kosten oder Wetter einer Aktivität sind teilweise unbekannt. |
| Nutzerabsicht | Unklarheit sehen, ohne falsche Eignungszusage. |
| Voraussetzungen | Dreiwertige Fallunterscheidung; fehlende Werte sind bewusst gesetzt. |
| Eingaben | Aktive harte Bedingung mit unbekanntem erforderlichem Wert. |
| Erwartetes Systemverhalten | Separate Klärung anzeigen; nicht in passende Zufallswahl oder als geprüft geeignete Übernahme nehmen. |
| Unzulässiges Systemverhalten | Unknown zu null/vorhanden/gutem Wetter umwandeln oder nur einen allgemeingültigen Disclaimer zeigen. |
| Alternative Abläufe | Nutzer bestätigt konkrete Daten oder wählt andere Idee; ein nicht aktives Kriterium bleibt als ungeprüft erkennbar. |
| Verknüpfte Anforderungen | [FR-007](functional-requirements.md#fr-007), [FR-013](functional-requirements.md#fr-013), [FR-015](functional-requirements.md#fr-015), [FR-016](functional-requirements.md#fr-016), [FR-023](functional-requirements.md#fr-023), [FR-024](functional-requirements.md#fr-024), [FR-026](functional-requirements.md#fr-026), [FR-042](functional-requirements.md#fr-042), [FR-047](functional-requirements.md#fr-047); [NFR-012](non-functional-requirements.md#nfr-012), [NFR-020](non-functional-requirements.md#nfr-020) |
| Offene Annahmen | Datenqualität/Herkunft ist keine objektive Garantie; vollständige Kontextregeln erst P04. |

## SZ15

| Feld | Inhalt |
| --- | --- |
| Titel | Bewusst freie Zeit |
| Ausgangssituation | Ein bestimmter Zeitraum soll weder belegt noch mit automatischen Ideen bespielt werden. |
| Nutzerabsicht | Offene Zeit selbstbestimmt schützen. |
| Voraussetzungen | Synthetischer Slot mit Zustand bewusst frei. |
| Eingaben | Markierung bewusst frei; später Öffnen der Woche oder Versuch einer Übernahme. |
| Erwartetes Systemverhalten | Für diesen Zeitraum keine automatische Vorschlags- oder Belegungsaktion; vor manueller Belegung ausdrücklich Markierung ändern. |
| Unzulässiges Systemverhalten | Slot als optimierbare Lücke behandeln, Zufall automatisch starten oder Sperre übergehen. |
| Alternative Abläufe | Markierung ausdrücklich aufheben und dann separat auswählen/planen. |
| Verknüpfte Anforderungen | [FR-028](functional-requirements.md#fr-028), [FR-029](functional-requirements.md#fr-029), [FR-030](functional-requirements.md#fr-030), [FR-035](functional-requirements.md#fr-035), [FR-037](functional-requirements.md#fr-037), [FR-039](functional-requirements.md#fr-039); [NFR-005](non-functional-requirements.md#nfr-005), [NFR-019](non-functional-requirements.md#nfr-019) |
| Offene Annahmen | Wie die Unterscheidung sprachlich am verständlichsten ist, bleibt UX-Frage. |

## SZ16

| Feld | Inhalt |
| --- | --- |
| Titel | Eingeschränkte Mobilität |
| Ausgangssituation | Es ist keine Anreise möglich; oder Entfernung/Erreichbarkeit eines Ortes ist unbekannt. |
| Nutzerabsicht | Eine ohne unbestätigte Fahrt mögliche Tätigkeit finden. |
| Voraussetzungen | Keine echte Standortmessung oder Route; nur synthetische manuelle Angaben. |
| Eingaben | Zuhause hart; für spätere Mobilitätsfunktion: keine Anreise bzw. unbekannte Fahrzeit. |
| Erwartetes Systemverhalten | Kern nutzt zuhause/ungeklärte Voraussetzungen; erweiterte Mobilitäts-/Entfernungsprüfung bleibt späteres Inkrement. |
| Unzulässiges Systemverhalten | Aus Distanz eine Fahrzeit erfinden oder ein Verkehrsmittel als verfügbar annehmen. |
| Alternative Abläufe | Manuell Erreichbarkeit bestätigen und Zeit/Kosten neu prüfen oder zuhause bleiben. |
| Verknüpfte Anforderungen | [FR-007](functional-requirements.md#fr-007), [FR-013](functional-requirements.md#fr-013), [FR-014](functional-requirements.md#fr-014), [FR-019](functional-requirements.md#fr-019), [FR-021](functional-requirements.md#fr-021), [FR-023](functional-requirements.md#fr-023), [FR-045](functional-requirements.md#fr-045), [FR-054](functional-requirements.md#fr-054); [NFR-007](non-functional-requirements.md#nfr-007) |
| Offene Annahmen | Regionale Angebotsdichte und tatsächliche Mobilitätsbedürfnisse wurden nicht gemessen. |

## SZ17

| Feld | Inhalt |
| --- | --- |
| Titel | Persönliche Daten sichern und kontrollieren |
| Ausgangssituation | Eigene synthetische Ideen, Voraussetzungen und gegebenenfalls Planstände sollen erhalten, exportiert, wiederhergestellt oder gelöscht werden. |
| Nutzerabsicht | Datensouveränität und Verlustschutz verstehen. |
| Voraussetzungen | Ein alter bestätigter Bestand, ein gültiger Export und beschädigte/unbekannte Importgegenproben. |
| Eingaben | Speichern/erneut öffnen; Export; Importvorschau, Bestätigung/Abbruch; Löschbestätigung. |
| Erwartetes Systemverhalten | Erfolg nur nach Speicherung; gültige Wiederherstellung ersetzt nur den bestätigten Umfang; Fehler lassen Altbestand; Löschung grenzt externe Exportdateien ab. |
| Unzulässiges Systemverhalten | Teilimport nach Fehler, stilles Zusammenführen, ungefragter Upload oder Behauptung, externe Sicherungen seien mitgelöscht. |
| Alternative Abläufe | Import abbrechen, Daten erneut sichern oder bei Speicherfehler alten bestätigten Stand behalten. |
| Verknüpfte Anforderungen | [FR-004](functional-requirements.md#fr-004), [FR-051](functional-requirements.md#fr-051), [FR-056](functional-requirements.md#fr-056), [FR-057](functional-requirements.md#fr-057), [FR-058](functional-requirements.md#fr-058), [FR-059](functional-requirements.md#fr-059); [NFR-004](non-functional-requirements.md#nfr-004), [NFR-006](non-functional-requirements.md#nfr-006), [NFR-008](non-functional-requirements.md#nfr-008), [NFR-009](non-functional-requirements.md#nfr-009), [NFR-010](non-functional-requirements.md#nfr-010), [NFR-011](non-functional-requirements.md#nfr-011), [NFR-013](non-functional-requirements.md#nfr-013), [NFR-015](non-functional-requirements.md#nfr-015), [NFR-017](non-functional-requirements.md#nfr-017), [NFR-020](non-functional-requirements.md#nfr-020) |
| Offene Annahmen | Austauschformat und Speichertechnik bleiben O04/P04/P06; keine echte Sicherung wurde getestet. |

## SZ18

| Feld | Inhalt |
| --- | --- |
| Titel | Wiederholung mit gesperrtem Termin |
| Ausgangssituation | Eine spätere wöchentliche Aktivität trifft an einem Datum auf gesperrte Zeit. |
| Nutzerabsicht | Wiederholung ändern, ohne Ausnahmen zu übergehen. |
| Voraussetzungen | Synthetische Serie und mindestens eine Konfliktinstanz; kein C-Kernumfang. |
| Eingaben | Wiederholungswunsch und Instanz-/Serienänderung. |
| Erwartetes Systemverhalten | Jede betroffene Instanz prüfen; Konflikte benennen, keine stille rückwirkende Änderung. |
| Unzulässiges Systemverhalten | Einmalige Zeitfreigabe als dauerhafte Regel deuten oder Serie ungeprüft einfügen. |
| Alternative Abläufe | Im ersten C-Kern Einträge einzeln manuell setzen; spätere Serie erst nach Fachkonzeption. |
| Verknüpfte Anforderungen | [FR-035](functional-requirements.md#fr-035), [FR-036](functional-requirements.md#fr-036), [FR-038](functional-requirements.md#fr-038); [NFR-018](non-functional-requirements.md#nfr-018), [NFR-020](non-functional-requirements.md#nfr-020) |
| Offene Annahmen | Serienausnahmen und Datumslogik bleiben P04; es wurde keine Automatik implementiert. |

## SZ19

| Feld | Inhalt |
| --- | --- |
| Titel | Interesse und freiwillige Erfahrung unterscheiden |
| Ausgangssituation | Eine fiktive Person mag ein Ergebnis, ist auf die Tätigkeit neugierig und will später freiwillig über Freude berichten. |
| Nutzerabsicht | Interesse verändern und Erwartung von Erfahrung unterscheiden. |
| Voraussetzungen | Alle Angaben freiwillig; eine Durchführung ist nicht aus einem Planklick ableitbar. |
| Eingaben | Regelmäßig/gelegentlich, Ergebnis/Wunsch, erwartete/tatsächliche Freude, Wiederholungswunsch, optionaler Verlaufseinfluss. |
| Erwartetes Systemverhalten | Langfristig getrennt erfassen, ändern und löschen; ohne Rückmeldung uneingeschränkt nutzen; keine automatische Wiederholung. |
| Unzulässiges Systemverhalten | Nichtausfüllen sanktionieren, Planung als Durchführung zählen oder Diagnosen ableiten. |
| Alternative Abläufe | Im C-Kern nur Basisinteresse setzen/ändern; Erfahrungsprofil bewusst später. |
| Verknüpfte Anforderungen | [FR-008](functional-requirements.md#fr-008), [FR-009](functional-requirements.md#fr-009), [FR-010](functional-requirements.md#fr-010), [FR-011](functional-requirements.md#fr-011), [FR-012](functional-requirements.md#fr-012), [FR-048](functional-requirements.md#fr-048), [FR-049](functional-requirements.md#fr-049), [FR-050](functional-requirements.md#fr-050), [FR-051](functional-requirements.md#fr-051), [FR-052](functional-requirements.md#fr-052), [FR-059](functional-requirements.md#fr-059); [NFR-006](non-functional-requirements.md#nfr-006), [NFR-007](non-functional-requirements.md#nfr-007), [NFR-013](non-functional-requirements.md#nfr-013), [NFR-019](non-functional-requirements.md#nfr-019) |
| Offene Annahmen | H05 ist unvalidiert; Skalen und Wirkung des Erfahrungsprofils sind offen. |

## SZ20

| Feld | Inhalt |
| --- | --- |
| Titel | Jahreszeit, Tageslicht und Öffnungszeiten |
| Ausgangssituation | Eine ortsgebundene saisonale Tätigkeit benötigt Tageslicht und bestätigte Öffnung; Daten sind alt oder unbekannt. |
| Nutzerabsicht | Voraussetzungen des geplanten Tages erkennen. |
| Voraussetzungen | Nur synthetische kontextbezogene Angaben, keine Live-API; außerhalb des C-Kerns. |
| Eingaben | Gewählter Tag und manuelle Quellen-/Zeitangaben; Gegenprobe anderer Tag. |
| Erwartetes Systemverhalten | Langfristig Bedingungen getrennt prüfen; heute bestätigte Werte nicht automatisch auf anderen Tag übertragen. |
| Unzulässiges Systemverhalten | Öffnung oder Tageslicht berechnen/behaupten ohne freigegebene Quelle und Regel oder Vorlieben als Sachbeleg behandeln. |
| Alternative Abläufe | Klärung oder andere Idee; in erster Version keine unbelegte Verfügbarkeitszusage. |
| Verknüpfte Anforderungen | [FR-023](functional-requirements.md#fr-023), [FR-041](functional-requirements.md#fr-041), [FR-042](functional-requirements.md#fr-042), [FR-043](functional-requirements.md#fr-043), [FR-044](functional-requirements.md#fr-044), [FR-045](functional-requirements.md#fr-045), [FR-046](functional-requirements.md#fr-046), [FR-047](functional-requirements.md#fr-047); [NFR-012](non-functional-requirements.md#nfr-012), [NFR-020](non-functional-requirements.md#nfr-020) |
| Offene Annahmen | Aktualitätsregeln, Ortsbezug und optionale Automatik sind P04/O07; keine vollständige Datenmodellierung. |

## SZ21

| Feld | Inhalt |
| --- | --- |
| Titel | Präferenzen und Kategorien ändern |
| Ausgangssituation | Interessen, Tageskategorie, Favorit oder eigener Materialbestand ändern sich nach einer früheren Auswahl. |
| Nutzerabsicht | Aktuelle Wünsche nutzen, ohne vergangene Planung still zu verändern. |
| Voraussetzungen | Synthetische bisherige Auswahl und Planverwendung. |
| Eingaben | Änderung mit Geltung jetzt, ein Tag oder Standard; später eigene Kategorie/Standardfilter. |
| Erwartetes Systemverhalten | Geltungsbereich anzeigen; aktuelle Auswahl neu prüfen; betroffene Planeinträge kenntlich lassen. |
| Unzulässiges Systemverhalten | Favorit über harten Ausschluss stellen, Standards heimlich global ändern oder Planungen löschen. |
| Alternative Abläufe | Änderung abbrechen, Ausschluss explizit aufheben oder konkrete Planänderung separat bestätigen. |
| Verknüpfte Anforderungen | [FR-002](functional-requirements.md#fr-002), [FR-004](functional-requirements.md#fr-004), [FR-005](functional-requirements.md#fr-005), [FR-006](functional-requirements.md#fr-006), [FR-008](functional-requirements.md#fr-008), [FR-012](functional-requirements.md#fr-012), [FR-025](functional-requirements.md#fr-025), [FR-033](functional-requirements.md#fr-033), [FR-034](functional-requirements.md#fr-034), [FR-052](functional-requirements.md#fr-052), [FR-053](functional-requirements.md#fr-053), [FR-054](functional-requirements.md#fr-054), [FR-055](functional-requirements.md#fr-055); [NFR-002](non-functional-requirements.md#nfr-002) |
| Offene Annahmen | Favoriten sind B/C-Must-have in R2 (Korrektur Auftrag 004); eigene Kategorien und Standardfilter bleiben Zusatz. Kern deckt nur freigegebene Teilfunktionen. |
