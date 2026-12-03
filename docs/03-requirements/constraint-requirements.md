# Harte Bedingungen, Präferenzen und unbekannte Angaben

Stand: 2026-12-03 · REQ-001 nach Auftrag 004: fachliche Anforderungsbasis angenommen, MVP C (37 FR / 18 NFR) freigegeben. Neue P04-Detailregeln bleiben zur Prüfung; keine Implementierungsfreigabe.

Dieses Dokument beschreibt die mit Auftrag 004 angenommenen fachlichen Grundsätze zu O05/O06/O14. Neu ausgearbeitete Detailregeln stehen im P04-Paket zur Prüfung; dies ist keine Implementierung oder automatische Annahme der vollständigen Regel-/Bewertungslogik. Zugehörige Anforderungen: [FR-014](functional-requirements.md#fr-014), [FR-015](functional-requirements.md#fr-015), [FR-016](functional-requirements.md#fr-016), [FR-023](functional-requirements.md#fr-023), [FR-024](functional-requirements.md#fr-024), [FR-025](functional-requirements.md#fr-025), [FR-026](functional-requirements.md#fr-026), [FR-033](functional-requirements.md#fr-033), [FR-034](functional-requirements.md#fr-034), [FR-035](functional-requirements.md#fr-035), [FR-038](functional-requirements.md#fr-038), [FR-039](functional-requirements.md#fr-039).

## Drei Zustände statt stiller Annahmen

| Prüfung einer konkreten Voraussetzung | Bedeutung bei aktiver harter Bedingung | Behandlungsvorschlag |
| --- | --- | --- |
| Bekannt erfüllt | Der Wert ist im angegebenen Situationsbezug bestätigt und passt. | Darf zur passenden Menge beitragen. |
| Bekannt verletzt | Bestätigter Wert widerspricht der Bedingung. | Aus der passenden Menge ausschließen und Grund erklären. |
| Unbekannt | Daten fehlen, widersprechen sich oder sind nicht für den Zielkontext bestätigt. | Nicht als erfüllt behandeln; höchstens getrennt „noch zu klären“, außerhalb passender Zufallswahl. |

Als „nach Angaben passend“ darf eine Idee nur gelten, wenn **alle aktiven harten Bedingungen** bekannt erfüllt sind. Diese Aussage bezieht sich auf die sichtbaren Angaben, nicht auf garantierte Freude oder universelle Sicherheit. Bei einem nicht aktiv gewählten Filter darf keine dessen Prüfung behauptet werden; bekannte notwendige Voraussetzungen mit ungeklärter Erfüllung bleiben trotzdem sichtbar und werden nicht weginterpretiert. Welche Pflichtmerkmale eine Katalogidee vollständig beschreiben, bleibt P04.

## Vorschlag für Modus und Geltung

| Vorgabe | Vorgeschlagener Ausgangsmodus, wenn gesetzt | Kontrollierte Veränderung / Grenze |
| --- | --- | --- |
| Verfügbare Gesamtzeit / Budgetobergrenze | Hart | Explizit ändern; Gesamtzeit inklusive Nebenzeiten, Budget inklusive erforderlicher Zusatzkosten. Keine global unterstellten 0-Euro-Werte. |
| Erforderliche Ausrüstung | Tatsächliche Voraussetzung hart prüfen | „Nicht vorhanden“ wird nicht durch einen Vorzug in „vorhanden“ verwandelt. Beschaffung wäre eine neue Tätigkeit mit erneut zu prüfenden Kosten/Zeit. |
| Kategorien-/Aktivitätsausschluss | Hart | Nur ausdrücklich aufheben; ein Favorit überstimmt ihn nicht. |
| Nicht verfügbare / bewusst freie Zeit | Hart / geschützter Zustand | Erst ausdrücklich freigeben, danach gesondert planen. Keine Einstellung kann eine Überlappung still zulassen. |
| Bevorzugte Uhrzeit | Weich | Nutzer kann daraus ausdrücklich ein hartes Fenster machen; dann muss die volle notwendige Dauer passen. |
| Lieblingskategorie / Abwechslung / Neugier | Weich | Prioritätswunsch, keine Eignungszusage; kein Pflichtprofil. Gewichtung erst P04. |
| Umgebung, Energie, geeignete Mobilitätsvorgaben | Vom Nutzer sichtbar hart oder weich wählbar | Soft-Abweichung wird kenntlich; unbekannte faktische Voraussetzungen werden dadurch nicht bestätigt. |
| Ungültige Intervalle / beschädigte Eingaben | Keine weiche Präferenz | Erst korrigieren; technische/strukturelle Gültigkeit kann nicht als Wunsch überschrieben werden. |

Globale persönliche Voraussetzungen, Auswahl „jetzt“, konkreter Tag und Zielslot sind unterschiedliche Geltungsbereiche. Vorschlag: Tagesausschlüsse verändern nicht globale Interessen. Beim Planen werden Zieltag/Slot und tatsächliche Angaben erneut geprüft. Löschen/Bearbeiten einer Poolidee ändert vorhandene Planungen nicht still; betroffene Einträge benötigen sichtbare Prüfung.

## Nachvollziehbare Grenzfälle (nicht ausgeführt)

| Synthetischer Fall | Erwartete fachliche Einordnung | Bezug |
| --- | --- | --- |
| 0 Euro Limit, Kosten unbekannt | Nicht als nachweislich kostenlos behandeln. | FR-015 / SZ02, SZ14 |
| 45 Minuten, Tätigkeit 35 plus Vorbereitung 15 | Gesamt 50; nicht passend. | FR-014 / SZ01 |
| Material fehlt, Lieblingskategorie passt | Kategorie überstimmt die fehlende Voraussetzung nicht. | FR-016 / SZ03 |
| Lernen deaktiviert, Idee gehört Lernen und Kreativität an | Vorschlag: gesperrt, weil mindestens eine zugeordnete Kategorie deaktiviert ist. | FR-033 / SZ07 |
| Fitness bevorzugt 10–14, Dauer 60 Minuten, Start 13:30 | Weich: Abweichung sichtbar; hart: nicht vollständig passend. Verfügbarkeit am Ziel bleibt separat zu prüfen. | FR-034 / SZ05 |
| Frei 10–11, Belegung 11–12 | Keine Überschneidung; Intervalle dürfen unmittelbar aneinander grenzen. | FR-035/FR-038 / SZ12 |
| Heute Wetter manuell angegeben, Planung für morgen | Keine automatische Bestätigung für den neuen Tag. | FR-047 / SZ20 |
| Bewusst freier Slot und passender Favorit | Kein Vorschlag/Eintrag ohne ausdrückliches Aufheben und separate Planentscheidung. | FR-039 / SZ15 |

## Nulltreffer, Konflikte und weiche Vorlieben

Leere passende Menge, ungültige Eingaben und ungeklärte Voraussetzungen sind unterschiedliche Zustände. Die Erklärung darf konkrete änderbare Vorgaben nennen; das System ändert sie nicht selbst. Eine explizite spätere Änderung gilt nur im angezeigten Geltungsbereich. Nach Änderung ist erneut zu prüfen, nicht nur der vorher bevorzugte Treffer durchzureichen.

Weiche Präferenzen dürfen Auswahl/Sortierung später beeinflussen, aber nie die harte Zulässigkeit ersetzen. Es wird hier kein Punktesystem, keine Gewichtung, keine Lernfunktion und keine Zufallsverteilung endgültig festgelegt. Ein Wunsch nach neuen Tätigkeiten darf auch manuell über Kategorien unterstützt werden. Die optionalen Erfahrungsfunktionen setzen keine implizite Zustimmung zu Profilberechnung voraus.

Im vorgeschlagenen C-Kern sind Dauer, Budget, Material, Umgebung, Ausschlüsse und die einfache Planung vorrangig. Energie, Begleitung, erweiterte Mobilität, saisonale/zeitliche Kontextdaten und Öffnungszeiten bleiben ergänzende Anforderungen. Ihre Nichtaufnahme bedeutet nicht, dass die App unbekannte Bedingungen als erfüllt ausgeben darf. Vor der Implementierung muss P04 festlegen, welche Aktivitätsmerkmale unter welchen bestätigten Kontexten eine passende Ausgabe erlauben.
