# Akzeptanzkriterien

Stand: 2026-12-03 · REQ-001 nach Auftrag 004: fachliche Anforderungsbasis angenommen, MVP C (37 FR / 18 NFR) freigegeben. Neue P04-Detailregeln bleiben zur Prüfung; keine Implementierungsfreigabe.

Die folgenden 79 Kriterien sind **zukünftige Prüfgrundlagen, keine bestandenen Softwaretests**. Für alle 59 FR und 20 NFR ist ein Given-When-Then-Fall vorgesehen; damit sind auch alle vorgeschlagenen MVP-Kernanforderungen abgedeckt. Bei Anforderungen mit mehreren Aktionen müssen sämtliche genannten Zweige und Gegenproben später geprüft werden, nicht nur ein erfolgreicher Durchlauf.

Der C-Scope ist mit Auftrag 004 fachlich freigegeben; ausführbare Softwaretests setzen weiterhin eine vorhandene und beauftragte Umsetzung voraus. Datenformat, Regelprioritäten und offene Qualitätsgrenzen sind vor betroffenen Abnahmen festzulegen. NFR-014 ist bis zur Entscheidung über Messgrenze und Referenzumgebung ausdrücklich offen. Alle verwendeten Daten sind synthetisch; keine realen Preise, Gerätebestände oder Öffnungszeiten werden unterstellt.

## AC-FR-001

Anforderung: [FR-001](functional-requirements.md#fr-001) – Vorgegebener Aktivitätenpool. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** ein gekennzeichneter synthetischer Beispielpool vorliegt.
- **When:** der Pool geöffnet wird.
- **Then:** werden konkrete Handlungen mit Detailzugang gezeigt; ein leerer Pool führt zu einer verständlichen Meldung, nicht zu erfundenen Einträgen.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ02](use-cases.md#sz02), [SZ09](use-cases.md#sz09); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-002

Anforderung: [FR-002](functional-requirements.md#fr-002) – Kategorien und Mehrfachzuordnung. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Idee zwei Kategorien angehört.
- **When:** nach einer davon gefiltert wird.
- **Then:** ist sie auffindbar, erscheint aber nicht doppelt. In Varianten mit Tagesdeaktivierung gilt zusätzlich FR-033; A/B müssen diese nicht bereitstellen.
- **Bezug:** [SZ06](use-cases.md#sz06), [SZ07](use-cases.md#sz07), [SZ09](use-cases.md#sz09), [SZ21](use-cases.md#sz21); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-003

Anforderung: [FR-003](functional-requirements.md#fr-003) – Suche und Kategorienfilter. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** Titel und Kategorie einer Idee bekannt sind.
- **When:** Text und Kategorie gesucht werden.
- **Then:** werden nur passende Einträge gezeigt; eine erfolglose Suche erzeugt keine erfundenen Treffer und lässt sich zurücksetzen.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ07](use-cases.md#sz07), [SZ08](use-cases.md#sz08); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-004

Anforderung: [FR-004](functional-requirements.md#fr-004) – Eigene Aktivitäten erstellen, bearbeiten und löschen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine eigene Idee und ein damit verknüpfter Planeintrag vorliegen.
- **When:** die Idee geändert oder gelöscht wird.
- **Then:** wird die Änderung bestätigt; andere Daten bleiben erhalten; betroffene Planeinträge werden kenntlich, nicht unbemerkt verändert oder entfernt; Abbruch verändert nichts.
- **And:** Aus leerem persönlichen Bestand wird eine gültige eigene Idee angelegt und danach wiedergefunden; ungültige Eingaben werden ohne Teilanlage zurückgewiesen.
- **Bezug:** [SZ08](use-cases.md#sz08), [SZ13](use-cases.md#sz13), [SZ17](use-cases.md#sz17), [SZ21](use-cases.md#sz21); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-005

Anforderung: [FR-005](functional-requirements.md#fr-005) – Favoriten. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Idee nicht favorisiert ist.
- **When:** Favorit gesetzt und danach entfernt wird.
- **Then:** ändert sich nur die Favoritenmarkierung; Favoriten überwinden keine harten Ausschlüsse.
- **Bezug:** [SZ08](use-cases.md#sz08), [SZ21](use-cases.md#sz21); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-006

Anforderung: [FR-006](functional-requirements.md#fr-006) – Aktivitäten ausschließen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Idee ausgeschlossen ist.
- **When:** Liste oder Zufallswahl erzeugt wird.
- **Then:** wird sie nicht als passend gewählt; nur das ausdrückliche Aufheben erlaubt eine erneute Berücksichtigung.
- **Bezug:** [SZ07](use-cases.md#sz07), [SZ10](use-cases.md#sz10), [SZ21](use-cases.md#sz21); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-007

Anforderung: [FR-007](functional-requirements.md#fr-007) – Aktivitätsdetails und Voraussetzungen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** Dauer bekannt, Material oder Kosten jedoch unbekannt sind.
- **When:** die Detailansicht geöffnet wird.
- **Then:** werden bekannte Werte und unbekannte Angaben getrennt gezeigt; unbekannt wird weder zu null noch zu vorhanden umgedeutet; Herkunft und Situationsbezug sind erkennbar.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ02](use-cases.md#sz02), [SZ03](use-cases.md#sz03), [SZ14](use-cases.md#sz14), [SZ16](use-cases.md#sz16); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-008

Anforderung: [FR-008](functional-requirements.md#fr-008) – Persönliche Interessen auswählen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** kein Interessenprofil ausgefüllt ist.
- **When:** Entdecken geöffnet oder ein Interesse gewählt wird.
- **Then:** bleibt der Zugang ohne Profil möglich; gewählte Interessen werden sichtbar und sind keine Diagnose oder Leistungswertung.
- **Bezug:** [SZ09](use-cases.md#sz09), [SZ19](use-cases.md#sz19), [SZ21](use-cases.md#sz21); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-009

Anforderung: [FR-009](functional-requirements.md#fr-009) – Regelmäßige und gelegentliche Interessen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** ein Interesse als gelegentlich markiert ist.
- **When:** die Kennzeichnung geändert wird.
- **Then:** ändert sich das Profil, aber keine Aktivität wird ohne Bestätigung in den Plan übernommen.
- **Bezug:** [SZ06](use-cases.md#sz06), [SZ09](use-cases.md#sz09), [SZ19](use-cases.md#sz19); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-010

Anforderung: [FR-010](functional-requirements.md#fr-010) – Tätigkeitsfreude, Ergebnis und Wunschvorstellung. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine fiktive Person nur das Ergebnis interessant findet.
- **When:** sie ihre Orientierung ergänzt oder entfernt.
- **Then:** bleiben die Angaben freiwillig und änderbar; das System leitet daraus keine psychologische Eigenschaft oder sichere Freude ab.
- **Bezug:** [SZ09](use-cases.md#sz09), [SZ19](use-cases.md#sz19); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-011

Anforderung: [FR-011](functional-requirements.md#fr-011) – Neugier und neue Tätigkeiten. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** Neugier als weiche Präferenz gesetzt ist.
- **When:** passende Vorschläge betrachtet werden.
- **Then:** werden neue Tätigkeiten kenntlich; harte Bedingungen bleiben gültig und nichts wird automatisch als dauerhaftes Interesse gespeichert.
- **Bezug:** [SZ09](use-cases.md#sz09), [SZ19](use-cases.md#sz19); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-012

Anforderung: [FR-012](functional-requirements.md#fr-012) – Persönliche Präferenzen ändern. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** ein Interesse oder eine Vorliebe geändert wurde.
- **When:** die nächste Auswahl erfolgt.
- **Then:** gelten die aktuellen Angaben; vorhandene Planeinträge werden nicht stillschweigend neu geschrieben.
- **Bezug:** [SZ09](use-cases.md#sz09), [SZ19](use-cases.md#sz19), [SZ21](use-cases.md#sz21); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-013

Anforderung: [FR-013](functional-requirements.md#fr-013) – Manuellen Kontext festlegen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** kein gespeichertes Profil vorliegt.
- **When:** Zeit/Budget/Umgebung für jetzt gesetzt werden.
- **Then:** werden die aktiven Werte gezeigt; nicht gesetzte Werte sind unbekannt und keine vermeintlich bestätigten Voraussetzungen.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ02](use-cases.md#sz02), [SZ03](use-cases.md#sz03), [SZ04](use-cases.md#sz04), [SZ11](use-cases.md#sz11), [SZ14](use-cases.md#sz14), [SZ16](use-cases.md#sz16); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-014

Anforderung: [FR-014](functional-requirements.md#fr-014) – Verfügbare Gesamtzeit. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** 45 Minuten frei und eine Idee mit 35 Minuten Tätigkeit plus 15 Minuten Nebenzeit bekannt sind.
- **When:** das Zeitlimit hart angewendet wird.
- **Then:** ist diese Idee nicht passend; insgesamt 45 Minuten sind zulässig; unbekannte erforderliche Nebenzeit bleibt klärungsbedürftig.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ02](use-cases.md#sz02), [SZ12](use-cases.md#sz12), [SZ16](use-cases.md#sz16); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-015

Anforderung: [FR-015](functional-requirements.md#fr-015) – Budget und erforderliche Gesamtkosten. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** Budget hart 0 Euro beträgt und Gesamtkosten 0, größer 0 oder unbekannt sind.
- **When:** Vorschläge ermittelt werden.
- **Then:** kann nur bestätigt 0 als budgetpassend gelten; unbekannte Kosten sind nicht kostenlos; keine stille Lockerung und keine ungesicherte Preisbehauptung.
- **Bezug:** [SZ02](use-cases.md#sz02), [SZ03](use-cases.md#sz03), [SZ10](use-cases.md#sz10), [SZ14](use-cases.md#sz14); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-016

Anforderung: [FR-016](functional-requirements.md#fr-016) – Vorhandene Ausrüstung berücksichtigen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Idee Material benötigt, das nicht vorhanden oder unbekannt ist.
- **When:** nach sicher passenden Ideen gefiltert wird.
- **Then:** ist sie nicht in der passenden Menge; erst bestätigtes Vorhandensein oder eine neu geprüfte materialfreie Alternative ermöglicht die Aufnahme.
- **Bezug:** [SZ03](use-cases.md#sz03), [SZ08](use-cases.md#sz08), [SZ14](use-cases.md#sz14); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-017

Anforderung: [FR-017](functional-requirements.md#fr-017) – Drinnen und draußen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** drinnen als harte Bedingung gilt.
- **When:** Ideen ausgewählt werden.
- **Then:** kommen nur bestätigt innen geeignete Ideen in die passende Menge; bei weicher Vorliebe wird Abweichung sichtbar statt heimlich ausgefiltert.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ04](use-cases.md#sz04), [SZ11](use-cases.md#sz11); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-018

Anforderung: [FR-018](functional-requirements.md#fr-018) – Körperlichen und mentalen Energiebedarf wählen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** körperlich wenig, mental aber offen gewählt ist.
- **When:** eine Auswahl angefordert wird.
- **Then:** werden beide Kriterien getrennt behandelt; unbekannter Bedarf wird nicht als gering bestätigt und es wird keine Gesundheitswirkung behauptet.
- **Bezug:** [SZ11](use-cases.md#sz11); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-019

Anforderung: [FR-019](functional-requirements.md#fr-019) – Mobilitätsvoraussetzungen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** keine Anreise möglich ist oder ein Ort nicht bestätigt erreichbar ist.
- **When:** Mobilität zwingend geprüft wird.
- **Then:** gelten notwendige unbestätigte Fahrten nicht als erfüllt; fehlende Daten erscheinen als Klärungsbedarf.
- **Bezug:** [SZ16](use-cases.md#sz16); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-020

Anforderung: [FR-020](functional-requirements.md#fr-020) – Vorbereitungsbedarf. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Idee vorherige Anmeldung oder Vorbereitung verlangt.
- **When:** spontane Verfügbarkeit hart gewählt ist.
- **Then:** wird fehlende Bestätigung nicht als sofort verfügbar behandelt; notwendige Zeit und Kosten bleiben in FR-014/FR-015 enthalten.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ03](use-cases.md#sz03), [SZ12](use-cases.md#sz12); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-021

Anforderung: [FR-021](functional-requirements.md#fr-021) – Begleitung. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** alleine zwingend gewählt ist.
- **When:** Vorschläge erzeugt werden.
- **Then:** wird eine zwingend gemeinschaftliche Idee nicht als passend ausgegeben; unbekannte Begleitungseignung bleibt sichtbar unbestätigt.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ16](use-cases.md#sz16); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-022

Anforderung: [FR-022](functional-requirements.md#fr-022) – Zufall aus der passenden Menge. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine endliche Menge nach harten Prüfungen passend ist.
- **When:** Zufall ausgelöst wird.
- **Then:** stammt das Ergebnis ausschließlich aus dieser Menge; bei null Kandidaten greift FR-024 statt einer ungeprüften Ersatzidee. Verteilungsdetails bleiben P04.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ02](use-cases.md#sz02), [SZ07](use-cases.md#sz07), [SZ10](use-cases.md#sz10); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-023

Anforderung: [FR-023](functional-requirements.md#fr-023) – Unbekannte Voraussetzungen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine aktive zwingende Voraussetzung unbekannt ist.
- **When:** eine Idee bewertet wird.
- **Then:** erscheint sie höchstens separat als noch zu klären, nicht als nach Angaben passend und nicht im passenden Zufallspool.
- **Bezug:** [SZ03](use-cases.md#sz03), [SZ10](use-cases.md#sz10), [SZ14](use-cases.md#sz14), [SZ16](use-cases.md#sz16), [SZ20](use-cases.md#sz20); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-024

Anforderung: [FR-024](functional-requirements.md#fr-024) – Nulltreffer und widersprüchliche Angaben. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** kein Kandidat alle harten Bedingungen erfüllt oder Eingaben ungültig sind.
- **When:** Ermittlung gestartet wird.
- **Then:** bleiben die Vorgaben erhalten; die Meldung unterscheidet leere Menge, Unbekanntes und Eingabefehler; kein automatisches Erhöhen von Zeit/Budget.
- **Bezug:** [SZ10](use-cases.md#sz10), [SZ12](use-cases.md#sz12), [SZ14](use-cases.md#sz14); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-025

Anforderung: [FR-025](functional-requirements.md#fr-025) – Harte Bedingungen und weiche Präferenzen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** Budget oder Umgebung als hart markiert ist.
- **When:** eine Vorliebe geändert oder ein Konflikt angezeigt wird.
- **Then:** ändert sich der Modus nur nach ausdrücklicher Nutzeraktion; harte Bedingungen gelten gemeinsam, weiche Vorlieben heben sie nicht auf.
- **Bezug:** [SZ02](use-cases.md#sz02), [SZ05](use-cases.md#sz05), [SZ07](use-cases.md#sz07), [SZ10](use-cases.md#sz10), [SZ21](use-cases.md#sz21); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-026

Anforderung: [FR-026](functional-requirements.md#fr-026) – Auswahl verständlich erklären. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Idee unter aktuellen Angaben passend ist.
- **When:** die Erklärung aufgerufen wird.
- **Then:** sind die entscheidenden Angaben und Grenzen erkennbar; es wird weder objektive Freude noch umfassende Sicherheit behauptet.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ05](use-cases.md#sz05), [SZ10](use-cases.md#sz10), [SZ14](use-cases.md#sz14); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-027

Anforderung: [FR-027](functional-requirements.md#fr-027) – Manuelle passende Auswahl. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** mehrere passende Ideen existieren.
- **When:** Entdecken geöffnet wird.
- **Then:** kann eine Person ohne Zufall eine Idee auswählen; Auswählen alleine plant sie noch nicht ein.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ06](use-cases.md#sz06), [SZ09](use-cases.md#sz09); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-028

Anforderung: [FR-028](functional-requirements.md#fr-028) – Einfache Tages- und Wochenstruktur. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** noch kein Wochenplan vorliegt.
- **When:** eine fiktive Woche angelegt wird.
- **Then:** stehen Tagesansichten und unverplante Zeit zur Verfügung; keine festen Routinen, Aufstehzeiten oder Vollbelegung werden vorgegeben.
- **Bezug:** [SZ05](use-cases.md#sz05), [SZ06](use-cases.md#sz06), [SZ13](use-cases.md#sz13), [SZ15](use-cases.md#sz15); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-029

Anforderung: [FR-029](functional-requirements.md#fr-029) – Individuelle Zeitslots. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** Start und Ende eines Tagesfensters eingegeben werden.
- **When:** ein Slot gespeichert wird.
- **Then:** wird nur Start vor Ende akzeptiert; die Grenze eines Tages überschreitende Slots sind im begrenzten MVP zurückzuweisen statt still aufzuteilen.
- **Bezug:** [SZ05](use-cases.md#sz05), [SZ06](use-cases.md#sz06), [SZ12](use-cases.md#sz12), [SZ15](use-cases.md#sz15); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-030

Anforderung: [FR-030](functional-requirements.md#fr-030) – Freie, belegte und bewusst freie Zeit unterscheiden. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** ein Slot frei, ein anderer belegt und einer bewusst frei ist.
- **When:** die Tagesansicht geöffnet wird.
- **Then:** sind die Zustände verständlich unterscheidbar und nicht nur durch Farbe; bewusst frei wird nicht als Lücke zur Optimierung bezeichnet.
- **Bezug:** [SZ06](use-cases.md#sz06), [SZ12](use-cases.md#sz12), [SZ15](use-cases.md#sz15); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-031

Anforderung: [FR-031](functional-requirements.md#fr-031) – Passende Aktivität manuell übernehmen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine jetzt passende Idee für einen anderen Tag übernommen werden soll.
- **When:** die Übernahme bestätigt wird.
- **Then:** werden Zeit und aktive Zieltag-Bedingungen neu geprüft; unpassende/unklare Voraussetzungen führen zu sichtbarer Klärung, keiner stillen Buchung.
- **Bezug:** [SZ05](use-cases.md#sz05), [SZ06](use-cases.md#sz06), [SZ12](use-cases.md#sz12), [SZ13](use-cases.md#sz13); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-032

Anforderung: [FR-032](functional-requirements.md#fr-032) – Planeinträge verschieben, ersetzen und entfernen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** ein geplanter Eintrag vorhanden ist.
- **When:** Verschieben/Ersetzen/Entfernen bestätigt oder abgebrochen wird.
- **Then:** wird nur bei gültiger bestätigter Änderung gespeichert; andere Einträge bleiben unverändert und frei gewordene Zeit wird nicht automatisch gefüllt.
- **Bezug:** [SZ12](use-cases.md#sz12), [SZ13](use-cases.md#sz13); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-033

Anforderung: [FR-033](functional-requirements.md#fr-033) – Kategorien zeitweise deaktivieren. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** Lernen für einen Tag deaktiviert und eine Idee Lernen plus Kreativität zugeordnet ist.
- **When:** für diesen Tag vorgeschlagen wird.
- **Then:** ist die Idee ausgeschlossen; andere Tage und das Interessenprofil bleiben unverändert. Mehrfachzuordnung umgeht die Sperre nicht.
- **Bezug:** [SZ07](use-cases.md#sz07), [SZ21](use-cases.md#sz21); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-034

Anforderung: [FR-034](functional-requirements.md#fr-034) – Bevorzugte Zeitfenster. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** Fitness 10–14 Uhr bevorzugt und eine Stunde Dauer bekannt ist.
- **When:** 13:30 oder außerhalb des Vorzugsfensters geplant wird.
- **Then:** wird die Überschreitung sichtbar; weich lässt eine ausdrückliche Auswahl zu, hart verbietet fehlende vollständige Einpassung. Keine Behauptung über Studioauslastung.
- **Bezug:** [SZ05](use-cases.md#sz05), [SZ21](use-cases.md#sz21); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-035

Anforderung: [FR-035](functional-requirements.md#fr-035) – Nicht verfügbare Zeitfenster. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** ein Zeitfenster nicht verfügbar ist.
- **When:** ein überlappender Eintrag geplant oder verschoben wird.
- **Then:** wird er abgelehnt, bis das Fenster ausdrücklich geändert wird; benachbarte Intervalle dürfen ohne Überschneidung aneinander grenzen.
- **Bezug:** [SZ05](use-cases.md#sz05), [SZ12](use-cases.md#sz12), [SZ15](use-cases.md#sz15), [SZ18](use-cases.md#sz18); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-036

Anforderung: [FR-036](functional-requirements.md#fr-036) – Wiederkehrende Aktivitäten. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Wiederholung einen gesperrten Termin trifft.
- **When:** die Serie vorgeschlagen wird.
- **Then:** wird der Konflikt für diese Instanz gezeigt; es erfolgt kein stiller Override oder rückwirkendes Ändern anderer Instanzen. Nicht im begrenzten MVP.
- **Bezug:** [SZ18](use-cases.md#sz18); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-037

Anforderung: [FR-037](functional-requirements.md#fr-037) – Vorschläge für freie Slots nur optional. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Woche freie Zeit enthält.
- **When:** die Ansicht geöffnet bzw. ausdrücklich Vorschläge für einen Slot angefordert werden.
- **Then:** bleibt der Plan beim Öffnen unverändert; eine explizite Anfrage erzeugt nur Vorschläge und noch keinen Eintrag.
- **Bezug:** [SZ06](use-cases.md#sz06), [SZ15](use-cases.md#sz15); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-038

Anforderung: [FR-038](functional-requirements.md#fr-038) – Zeitkonflikte und vollständige Einpassung. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** ein Slot 60 Minuten frei ist und die notwendige Gesamtzeit 75 Minuten beträgt.
- **When:** die Idee eingetragen werden soll.
- **Then:** wird die Übernahme abgelehnt; keine Kürzung oder heimliche Slot-Verlängerung; eine explizit vergrößerte, erneut geprüfte Alternative ist möglich.
- **And:** Eine 60-Minuten-Idee passt exakt in einen freien 60-Minuten-Slot; eine unmittelbare Nachbarbelegung ohne zeitliche Überschneidung ist kein Konflikt.
- **Bezug:** [SZ05](use-cases.md#sz05), [SZ12](use-cases.md#sz12), [SZ13](use-cases.md#sz13), [SZ18](use-cases.md#sz18); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-039

Anforderung: [FR-039](functional-requirements.md#fr-039) – Bewusst unverplante Zeit schützen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** ein Zeitraum bewusst frei markiert ist.
- **When:** Plan oder Vorschlagsfunktion geöffnet wird.
- **Then:** erfolgt dafür kein automatischer Vorschlag oder Eintrag; ohne explizites Aufheben der Markierung wird auch eine Planübernahme nicht durchgeführt.
- **Bezug:** [SZ06](use-cases.md#sz06), [SZ15](use-cases.md#sz15); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-040

Anforderung: [FR-040](functional-requirements.md#fr-040) – Bekannte eigene Aktivität direkt planen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine eigene Idee bekannt ist.
- **When:** sie direkt für einen verfügbaren Slot gewählt wird.
- **Then:** ist kein Zufall oder Interessenfragebogen nötig; alle aktiven harten Zielbedingungen werden dennoch geprüft. Verletzte oder ungeklärte harte Voraussetzungen sperren die bestätigte Übernahme; die eigene Idee darf zur späteren Klärung im Pool bleiben.
- **Bezug:** [SZ06](use-cases.md#sz06), [SZ08](use-cases.md#sz08), [SZ13](use-cases.md#sz13); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-041

Anforderung: [FR-041](functional-requirements.md#fr-041) – Jahreszeit. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Idee nur für eine Saison geeignet dokumentiert ist.
- **When:** eine andere Saison zwingend gewählt wird.
- **Then:** wird sie nicht als saisonpassend ausgegeben; unbestätigte Saisonregeln bleiben unbekannt.
- **Bezug:** [SZ20](use-cases.md#sz20); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-042

Anforderung: [FR-042](functional-requirements.md#fr-042) – Wetterkontext. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Idee trockenes Wetter erfordert und Regen manuell bestätigt ist.
- **When:** Wetter zwingend geprüft wird.
- **Then:** ist sie nicht passend; fehlende Wetterinformation gilt nicht als trocken; es wird keine Wetterabfrage behauptet.
- **Bezug:** [SZ04](use-cases.md#sz04), [SZ14](use-cases.md#sz14), [SZ20](use-cases.md#sz20); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-043

Anforderung: [FR-043](functional-requirements.md#fr-043) – Tageslicht. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Idee Tageslicht benötigt, dessen Verfügbarkeit unbekannt ist.
- **When:** die Auswahl erfolgt.
- **Then:** bleibt die harte Voraussetzung ungeklärt; es werden keine astronomischen Werte erfunden.
- **Bezug:** [SZ20](use-cases.md#sz20); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-044

Anforderung: [FR-044](functional-requirements.md#fr-044) – Tageszeit als Aktivitätsvoraussetzung. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Idee sachlich nur tagsüber möglich dokumentiert ist.
- **When:** eine andere Uhrzeit gewählt wird.
- **Then:** ersetzt eine persönliche Vorliebe die sachliche Voraussetzung nicht; unbekannte Angaben bleiben erkennbar.
- **Bezug:** [SZ05](use-cases.md#sz05), [SZ20](use-cases.md#sz20); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-045

Anforderung: [FR-045](functional-requirements.md#fr-045) – Entfernung und Anreise. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Entfernung bekannt, die Anreisedauer aber unbekannt ist.
- **When:** ein hartes Gesamtzeitlimit gilt.
- **Then:** wird die Anreisezeit nicht aus einer unbelegten Geschwindigkeit geschätzt; passende Reichweite und passende Gesamtzeit bleiben getrennte Aussagen.
- **Bezug:** [SZ16](use-cases.md#sz16), [SZ20](use-cases.md#sz20); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-046

Anforderung: [FR-046](functional-requirements.md#fr-046) – Öffnungszeiten. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** Öffnungsdaten unbekannt oder nicht für den geplanten Tag bestätigt sind.
- **When:** Verfügbarkeit beurteilt wird.
- **Then:** wird offen nicht bestätigt; eine alte Angabe wird nicht ungeprüft übernommen und keine Buchung ausgelöst.
- **Bezug:** [SZ05](use-cases.md#sz05), [SZ20](use-cases.md#sz20); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-047

Anforderung: [FR-047](functional-requirements.md#fr-047) – Kontextquelle und manuell/automatisch unterscheiden. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** ein Kontextwert manuell für heute angegeben wurde.
- **When:** für einen anderen Tag geplant wird.
- **Then:** wird er nicht ohne erneute Bestätigung als aktueller objektiver Wert weiterverwendet; Live-Daten werden ohne Integration nicht behauptet.
- **Bezug:** [SZ04](use-cases.md#sz04), [SZ14](use-cases.md#sz14), [SZ20](use-cases.md#sz20); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-048

Anforderung: [FR-048](functional-requirements.md#fr-048) – Freiwillige Durchführungsmeldung. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Aktivität vorgeschlagen oder geplant war.
- **When:** Rückmeldung übersprungen oder eine Ausführung eingetragen wird.
- **Then:** bleibt Nutzung ohne Rückmeldung möglich; bloßes Planen oder Klicken gilt nicht als Durchführung.
- **Bezug:** [SZ19](use-cases.md#sz19); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-049

Anforderung: [FR-049](functional-requirements.md#fr-049) – Erwartete und tatsächliche Freude. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** nur erwartete Freude eingetragen ist.
- **When:** eine Erfahrung betrachtet wird.
- **Then:** wird keine tatsächliche Freude ergänzt; Erwartung und Realität bleiben unterscheidbar und einzeln korrigierbar.
- **Bezug:** [SZ09](use-cases.md#sz09), [SZ19](use-cases.md#sz19); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-050

Anforderung: [FR-050](functional-requirements.md#fr-050) – Wiederholungswunsch. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Erfahrung positiv war, Wiederholung aber nicht gewünscht ist.
- **When:** Rückmeldung gespeichert wird.
- **Then:** bleiben beide Angaben erhalten; es wird kein Termin oder Wiederholungszwang erzeugt.
- **Bezug:** [SZ19](use-cases.md#sz19); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-051

Anforderung: [FR-051](functional-requirements.md#fr-051) – Aktivitätsverlauf. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** zwei freiwillige Durchführungsmeldungen bestehen.
- **When:** eine davon gelöscht wird.
- **Then:** verschwindet genau diese Meldung; Plan-/Vorschlagshistorie wird nicht nachträglich als Durchführung umgedeutet.
- **Bezug:** [SZ17](use-cases.md#sz17), [SZ19](use-cases.md#sz19); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-052

Anforderung: [FR-052](functional-requirements.md#fr-052) – Erfahrungen optional berücksichtigen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** Erfahrungseinfluss deaktiviert ist.
- **When:** eine Auswahl erfolgt.
- **Then:** darf er die Auswahl nicht beeinflussen; Aktivierung bleibt freiwillig, harte Bedingungen gehen vor. Gewichtung bleibt P04.
- **Bezug:** [SZ19](use-cases.md#sz19), [SZ21](use-cases.md#sz21); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-053

Anforderung: [FR-053](functional-requirements.md#fr-053) – Eigene Kategorien. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine eigene Kategorie einer Idee zugeordnet ist.
- **When:** die Kategorie ausgeblendet oder entfernt wird.
- **Then:** wird die Idee nicht still gelöscht; Zuordnung/Anzeige werden verständlich behandelt, andere Kategorien bleiben bestehen.
- **Bezug:** [SZ08](use-cases.md#sz08), [SZ21](use-cases.md#sz21); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-054

Anforderung: [FR-054](functional-requirements.md#fr-054) – Persönliche Voraussetzungen speichern. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** ein Gerät als vorhanden bestätigt und später entfernt wird.
- **When:** erneut ausgewählt oder ein betroffener Plan geprüft wird.
- **Then:** gilt die aktuelle Bestandsangabe; alte Vorschläge erhalten keine unbemerkte Eignungsgarantie.
- **Bezug:** [SZ03](use-cases.md#sz03), [SZ16](use-cases.md#sz16), [SZ21](use-cases.md#sz21); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-055

Anforderung: [FR-055](functional-requirements.md#fr-055) – Änderbare Standardfilter. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** Standards geladen und für heute geändert wurden.
- **When:** nur heutige Werte oder die Standards zurückgesetzt werden.
- **Then:** wird der gewählte Geltungsbereich beachtet; harte Werte ändern sich nicht ohne ausdrückliche Aktion.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ21](use-cases.md#sz21); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-056

Anforderung: [FR-056](functional-requirements.md#fr-056) – Persönliche Daten speichern. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine bestätigte Änderung gespeichert werden soll.
- **When:** Speichern gelingt oder fehlschlägt und später erneut geöffnet wird.
- **Then:** ist bei Erfolg der bestätigte Stand wieder vorhanden; bei Fehler wird kein Erfolg behauptet. Konkrete Speichertechnik bleibt offen.
- **Bezug:** [SZ08](use-cases.md#sz08), [SZ13](use-cases.md#sz13), [SZ17](use-cases.md#sz17); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-057

Anforderung: [FR-057](functional-requirements.md#fr-057) – Persönliche Daten exportieren. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** synthetische persönliche Daten vorliegen.
- **When:** Export ausdrücklich angefordert wird.
- **Then:** enthält er die unterstützten persönlichen Daten und eine erkennbare Formatversion; kein ungefragter Upload. Formatwahl erst P04/P06.
- **Bezug:** [SZ17](use-cases.md#sz17); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-058

Anforderung: [FR-058](functional-requirements.md#fr-058) – Datenimport mit Vorschau und Bestätigung. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** gültiger Export sowie beschädigte/unbekannte Version als Gegenprobe vorliegen.
- **When:** Import geprüft und bestätigt oder abgebrochen wird.
- **Then:** ersetzt nur ein gültiger bestätigter Wiederherstellungsimport den angezeigten persönlichen Umfang vollständig; Fehler/Abbruch lassen den Altbestand unverändert. Zusammenführen ist zunächst ausgeschlossen.
- **And:** Vor bestätigter Wiederherstellung wird der betroffene persönliche Datenumfang angezeigt; es findet kein stiller Merge mit bestehenden Daten statt.
- **Bezug:** [SZ17](use-cases.md#sz17); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-FR-059

Anforderung: [FR-059](functional-requirements.md#fr-059) – Persönliche Daten löschen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** persönliche Einträge und eine extern gespeicherte Exportdatei bestehen.
- **When:** Löschen bestätigt wird.
- **Then:** sind die persönlichen App-Daten entfernt; der Grundkatalog bleibt, bereits heruntergeladene Exportdateien werden nicht als mitgelöscht behauptet; Abbruch erhält den Altbestand.
- **Bezug:** [SZ17](use-cases.md#sz17), [SZ19](use-cases.md#sz19); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-001

Anforderung: [NFR-001](non-functional-requirements.md#nfr-001) – Verständlicher Einstieg. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** ein neuer Zustand ohne Profil vorliegt.
- **When:** Entdecken geöffnet wird.
- **Then:** ist eine manuelle Auswahl ohne Profil möglich; optionale Angaben sind als solche erkennbar, Unsicherheiten bleiben sichtbar.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ06](use-cases.md#sz06), [SZ09](use-cases.md#sz09); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-002

Anforderung: [NFR-002](non-functional-requirements.md#nfr-002) – Geringer Eingabeaufwand. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** ein Auswahlkontext und optionale weitere Angaben vorliegen.
- **When:** eine Idee gesucht wird.
- **Then:** sind nicht relevante Profilfelder keine Zugangshürde; fehlende harte Voraussetzungen werden jedoch nicht durch vermeintliche Standardwerte ersetzt.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ03](use-cases.md#sz03), [SZ21](use-cases.md#sz21); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-003

Anforderung: [NFR-003](non-functional-requirements.md#nfr-003) – Responsive Darstellung. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** die Kernansichten bei 320 CSS-Pixeln und einer Desktopansicht geprüft werden.
- **When:** Pool, Details und freigegebene Planfunktionen bedient werden.
- **Then:** bleiben Inhalt und Funktionen zugänglich; eine linear bedienbare Tages-/Listenalternative vermeidet die notwendige Nutzung einer breiten Wochentabelle.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ06](use-cases.md#sz06), [SZ13](use-cases.md#sz13); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-004

Anforderung: [NFR-004](non-functional-requirements.md#nfr-004) – Tastaturbedienbarkeit. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** nur Tastatur als Eingabemittel verwendet wird.
- **When:** Kernabläufe durchlaufen und Dialoge geöffnet/geschlossen werden.
- **Then:** sind alle freigegebenen Aktionen erreichbar, Fokus nachvollziehbar und Dialoge ohne Tastaturfalle verlassbar; Drag-and-drop ist nie der einzige Weg.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ08](use-cases.md#sz08), [SZ13](use-cases.md#sz13), [SZ17](use-cases.md#sz17); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-005

Anforderung: [NFR-005](non-functional-requirements.md#nfr-005) – Barrierefreiheit als prüfbare Grundlage. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** die späteren Kernansichten auf Beschriftungen und Kontraste geprüft werden.
- **When:** Eingaben, Fehler und Status betrachtet werden.
- **Then:** haben Bedienelemente verständliche Namen; Bedeutung hängt nicht nur an Farbe; Textkontrast folgt vorgeschlagen 4,5:1 bzw. 3:1 bei großem Text mit den normativen Ausnahmen. Vollständige Konformität wird nicht durch diese Teilprüfung behauptet.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ10](use-cases.md#sz10), [SZ13](use-cases.md#sz13), [SZ15](use-cases.md#sz15); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-006

Anforderung: [NFR-006](non-functional-requirements.md#nfr-006) – Datenschutz und transparente Übertragung. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** der vorgeschlagene Kern ohne externe Integration verwendet wird.
- **When:** persönliche Angaben eingegeben oder exportiert werden.
- **Then:** erfolgt kein ungefragter Upload/Trackingtransfer; Export ist eine ausdrückliche lokale Herausgabe, keine Freigabe an einen Dienst.
- **Bezug:** [SZ17](use-cases.md#sz17), [SZ19](use-cases.md#sz19); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-007

Anforderung: [NFR-007](non-functional-requirements.md#nfr-007) – Datensparsamkeit. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** nur Zeit/Budget/Umgebung zur Wahl nötig sind.
- **When:** ein neuer Kontext entsteht.
- **Then:** werden keine zusätzlichen sensiblen oder identifizierenden Pflichtangaben verlangt; fehlendes Profil blockiert den Kern nicht.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ03](use-cases.md#sz03), [SZ16](use-cases.md#sz16), [SZ19](use-cases.md#sz19), [SZ11](use-cases.md#sz11); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-008

Anforderung: [NFR-008](non-functional-requirements.md#nfr-008) – Sichere Verarbeitung fremder Texte. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** synthetische Titel mit HTML-/Skriptzeichen vorliegen.
- **When:** sie angezeigt oder im unterstützten Umfang importiert werden.
- **Then:** werden sie nur als sichere Daten dargestellt/verarbeitet, niemals ausgeführt; die technische Ausgestaltung folgt P06.
- **Bezug:** [SZ08](use-cases.md#sz08), [SZ17](use-cases.md#sz17); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-009

Anforderung: [NFR-009](non-functional-requirements.md#nfr-009) – Datenintegrität beim Import. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** ein bestehender Bestand und ein ungültiger/abgebrochener Import vorliegen.
- **When:** Import durchgeführt werden soll.
- **Then:** bleibt der alte Bestand vollständig unverändert; ein gültiger bestätigter Import ersetzt nur den zuvor angezeigten Umfang.
- **Bezug:** [SZ17](use-cases.md#sz17); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-010

Anforderung: [NFR-010](non-functional-requirements.md#nfr-010) – Zuverlässige Speicherung. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** Speicherung im späteren Prüffall absichtlich fehlschlägt.
- **When:** eine Änderung bestätigt wird.
- **Then:** ist der Fehler erkennbar; es wird kein dauerhaft gespeicherter Stand behauptet und der vorher bestätigte Bestand bleibt erhalten.
- **Bezug:** [SZ08](use-cases.md#sz08), [SZ13](use-cases.md#sz13), [SZ17](use-cases.md#sz17); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-011

Anforderung: [NFR-011](non-functional-requirements.md#nfr-011) – Wartbarkeit und Nachvollziehbarkeit. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Kernfunktion später geändert wird.
- **When:** ihr Prüfnachweis zusammengestellt wird.
- **Then:** sind betroffene FR/NFR, Akzeptanzkriterien und Regeländerungen benannt; kein bestimmtes Framework oder Entwurfsmuster wird vorausgesetzt.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ12](use-cases.md#sz12), [SZ17](use-cases.md#sz17); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-012

Anforderung: [NFR-012](non-functional-requirements.md#nfr-012) – Verständliche Empfehlung. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Idee nur unter den manuell bestätigten Angaben passt.
- **When:** die Erklärung gelesen wird.
- **Then:** werden bekannte Kriterien und offene Angaben genannt; kein Satz behauptet garantierte Freude oder universelle Sicherheit.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ10](use-cases.md#sz10), [SZ14](use-cases.md#sz14), [SZ07](use-cases.md#sz07), [SZ20](use-cases.md#sz20); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-013

Anforderung: [NFR-013](non-functional-requirements.md#nfr-013) – Erweiterbarkeit persönlicher Daten. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine unbekannte Formatversion vorliegt.
- **When:** ein Import geprüft wird.
- **Then:** wird sie verständlich zurückgewiesen, nicht geraten; bei späterer Änderung sind unterstützte Versionen und Migration gesondert dokumentiert.
- **Bezug:** [SZ17](use-cases.md#sz17), [SZ19](use-cases.md#sz19); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-014

Anforderung: [NFR-014](non-functional-requirements.md#nfr-014) – Lade- und Antwortgeschwindigkeit. Status: Offen: Messgrenze und Referenzumgebung über O08 festzulegen.

- **Given:** eine spätere prüfbare Umsetzung und ein vereinbarter synthetischer Datenumfang vorliegen.
- **When:** Start und Auswahl auf benannten Referenzgeräten gemessen werden.
- **Then:** dokumentiert das Protokoll Messbeginn/-ende, Umgebung und Ergebnisse; ohne freigegebenen Grenzwert ist keine Leistungsabnahme möglich. Hier wurden keine Zeiten gemessen.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ06](use-cases.md#sz06); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-015

Anforderung: [NFR-015](non-functional-requirements.md#nfr-015) – Geringe Betriebskosten. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** die spätere technische Lösung zur Freigabe vorliegt.
- **When:** Kernfunktionen und Abhängigkeiten geprüft werden.
- **Then:** ist ein vollständiger Betriebs-/Kostenüberblick vorhanden und für jede verpflichtende Zahlung eine gesonderte Freigabe nötig; Kostenfreiheit von Hosting wird nicht erfunden.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ06](use-cases.md#sz06), [SZ17](use-cases.md#sz17); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-016

Anforderung: [NFR-016](non-functional-requirements.md#nfr-016) – Unnötige Drittanbieter vermeiden. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** keine optionalen Integrationen eingerichtet sind.
- **When:** die freigegebenen Kernabläufe benutzt werden.
- **Then:** sind diese ohne solche Dienste möglich; jede spätere Abhängigkeit benötigt Nutzenbegründung und Freigabe, ohne schon eine Architektur zu wählen.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ04](use-cases.md#sz04), [SZ06](use-cases.md#sz06); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-017

Anforderung: [NFR-017](non-functional-requirements.md#nfr-017) – Datenkontrolle ohne Produktkonto. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** keine Anmeldung bei einem Produktdienst vorliegt.
- **When:** Kernwahl bzw. unterstützte persönliche Funktionen genutzt werden.
- **Then:** ist kein Produktkonto erforderlich; lokale Daten werden nicht als automatisch gesichert, synchronisiert oder vor Gerätezugriff geschützt behauptet. Speichertechnik bleibt offen.
- **Bezug:** [SZ01](use-cases.md#sz01), [SZ08](use-cases.md#sz08), [SZ17](use-cases.md#sz17); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-018

Anforderung: [NFR-018](non-functional-requirements.md#nfr-018) – Eindeutige Einheiten und Zeitgrenzen. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** Minuten, Euro und lokale Uhrzeiten in synthetischen Fällen verwendet werden.
- **When:** zwei Werte verglichen oder ein ungültiges Intervall eingegeben werden.
- **Then:** werden keine Einheiten vermischt; Endpunkt-Gleichheit ist zulässig, negative Kosten/Dauern oder Start gleich/nach Ende nicht. Zeitzonen/Datumswechsel werden in P04 begrenzt.
- **Bezug:** [SZ02](use-cases.md#sz02), [SZ05](use-cases.md#sz05), [SZ12](use-cases.md#sz12), [SZ18](use-cases.md#sz18); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-019

Anforderung: [NFR-019](non-functional-requirements.md#nfr-019) – Selbstbestimmung und geringe Nutzungspflicht. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine Person keine Rückmeldung gibt oder Zeit frei lässt.
- **When:** sie die App später wieder öffnet.
- **Then:** gibt es keine Sanktion, abwertende Meldung oder automatisch gefüllte Zeit; unverplante Zeit bleibt erlaubt.
- **Bezug:** [SZ06](use-cases.md#sz06), [SZ09](use-cases.md#sz09), [SZ15](use-cases.md#sz15), [SZ19](use-cases.md#sz19); A/B/C-Einordnung im [Backlog](product-backlog.md).

## AC-NFR-020

Anforderung: [NFR-020](non-functional-requirements.md#nfr-020) – Fehlertoleranz ohne stille Lockerung. Status: Fachliche Anforderungsbasis mit Auftrag 004 angenommen; Softwareprüfung nicht ausgeführt.

- **Given:** eine ungültige Eingabe oder leere passende Menge vorliegt.
- **When:** das System reagieren soll.
- **Then:** bleiben aktive Bedingungen bestehen; die Meldung unterscheidet Fehler und Nulltreffer, Änderungen benötigen Bestätigung und erzeugen keine unbelegten Erfolgsaussagen.
- **Bezug:** [SZ10](use-cases.md#sz10), [SZ12](use-cases.md#sz12), [SZ14](use-cases.md#sz14), [SZ17](use-cases.md#sz17), [SZ07](use-cases.md#sz07), [SZ18](use-cases.md#sz18), [SZ20](use-cases.md#sz20); A/B/C-Einordnung im [Backlog](product-backlog.md).
