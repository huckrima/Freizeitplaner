# Nichtfunktionale Anforderungen

Stand: 2026-12-03 · REQ-001 nach Auftrag 004: fachliche Anforderungsbasis angenommen, MVP C (37 FR / 18 NFR) freigegeben. Neue P04-Detailregeln bleiben zur Prüfung; keine Implementierungsfreigabe.

Die 20 NFR sind mit Auftrag 004 als fachliche Qualitätsgrundlage angenommen; 18 C-Must-haves gelten für den MVP. Messgrößen, Referenzgeräte/Browserziele und vollständige Prüfstrategie bleiben zu konkretisieren. Es wurde weder eine Anwendung geprüft noch Geschwindigkeit, Barrierefreiheit oder Zuverlässigkeit gemessen. Der Umfang gilt jeweils nur für die in der betrachteten Variante freigegebenen Funktionen. Unnötige technische Festlegungen werden vermieden; O08 muss Qualitätsumfang und offene Messgrenzen vor Implementierungsabnahme entscheiden.

Für responsive Darstellung, Tastatur und Kontrast wurde die offizielle [WCAG 2.2](https://www.w3.org/TR/WCAG22/) am 2026-12-03 gelesen, insbesondere [1.4.10 Reflow](https://www.w3.org/TR/WCAG22/#reflow), [2.1.1 Keyboard](https://www.w3.org/TR/WCAG22/#keyboard) und [1.4.3 Contrast Minimum](https://www.w3.org/TR/WCAG22/#contrast-minimum). Die Zahlen/Prüfgrundlagen bei NFR-003/NFR-005 sind daraus begründete **Entwurfsvorschläge**, keine eigenmächtig verbindlichen Zielwerte oder vollständige Konformitätszusage. Eine rechtliche Bewertung ist nicht Bestandteil.

## NFR-001

| Feld | Inhalt |
| --- | --- |
| ID | NFR-001 |
| Titel | Verständlicher Einstieg |
| Beschreibung | Entdecken, persönliche Angaben und Planung als erkennbare, getrennt nutzbare Wege anbieten. |
| Begründung | Kein Pflichtfragebogen vor dem ersten Vorschlag. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ06](use-cases.md#sz06), [SZ09](use-cases.md#sz09) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013), [FR-027](functional-requirements.md#fr-027) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02) |
| Akzeptanzkriterien | [AC-NFR-001](acceptance-criteria.md#ac-nfr-001); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-002

| Feld | Inhalt |
| --- | --- |
| ID | NFR-002 |
| Titel | Geringer Eingabeaufwand |
| Beschreibung | Nur für aktiv gewählte Bedingungen nötige Angaben verlangen; vorhandene bestätigte Werte zur Prüfung anzeigen statt unbemerkt annehmen. |
| Begründung | Wenige notwendige Eingaben statt eines umfangreichen Onboardings. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ03](use-cases.md#sz03), [SZ21](use-cases.md#sz21) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02) |
| Akzeptanzkriterien | [AC-NFR-002](acceptance-criteria.md#ac-nfr-002); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-003

| Feld | Inhalt |
| --- | --- |
| ID | NFR-003 |
| Titel | Responsive Darstellung |
| Beschreibung | Kernabläufe auf schmalen und breiten Ansichten benutzbar halten; bei 320 CSS-Pixeln eine lineare Alternative für den Wochenplan vorsehen. |
| Begründung | Smartphone und Desktop ohne erzwungenes zweidimensionales Lesen bedienen. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ06](use-cases.md#sz06), [SZ13](use-cases.md#sz13); WCAG-Abschnitte siehe Einleitung |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-027](functional-requirements.md#fr-027) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02) |
| Akzeptanzkriterien | [AC-NFR-003](acceptance-criteria.md#ac-nfr-003); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-004

| Feld | Inhalt |
| --- | --- |
| ID | NFR-004 |
| Titel | Tastaturbedienbarkeit |
| Beschreibung | Alle Kernaktionen einschließlich Planänderungen per Tastatur mit sichtbarem Fokus und ohne Tastaturfalle ermöglichen. |
| Begründung | Bedienung darf nicht nur durch Ziehen mit der Maus funktionieren. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ08](use-cases.md#sz08), [SZ13](use-cases.md#sz13), [SZ17](use-cases.md#sz17); WCAG-Abschnitte siehe Einleitung |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-027](functional-requirements.md#fr-027) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02) |
| Akzeptanzkriterien | [AC-NFR-004](acceptance-criteria.md#ac-nfr-004); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-005

| Feld | Inhalt |
| --- | --- |
| ID | NFR-005 |
| Titel | Barrierefreiheit als prüfbare Grundlage |
| Beschreibung | Beschriftungen, Textstatus, Fokus und Kontraste prüfen; WCAG 2.2 als vorgeschlagenen Rahmen in O08 behandeln. |
| Begründung | Informationen wahrnehmen und steuern können. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ10](use-cases.md#sz10), [SZ13](use-cases.md#sz13), [SZ15](use-cases.md#sz15); WCAG-Abschnitte siehe Einleitung |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-007](functional-requirements.md#fr-007), [FR-026](functional-requirements.md#fr-026) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02) |
| Akzeptanzkriterien | [AC-NFR-005](acceptance-criteria.md#ac-nfr-005); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-006

| Feld | Inhalt |
| --- | --- |
| ID | NFR-006 |
| Titel | Datenschutz und transparente Übertragung |
| Beschreibung | Persönliche Angaben nicht ungefragt an Dritte übertragen und jede spätere Übertragung vorab begründen. |
| Begründung | Private Freizeitangaben kontrollieren. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ17](use-cases.md#sz17), [SZ19](use-cases.md#sz19) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02) |
| Akzeptanzkriterien | [AC-NFR-006](acceptance-criteria.md#ac-nfr-006); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-007

| Feld | Inhalt |
| --- | --- |
| ID | NFR-007 |
| Titel | Datensparsamkeit |
| Beschreibung | Nur für freiwillig gewählte Funktionen nötige Daten erfassen; keine Namen, Diagnosen, Geburtstage oder genaue Geolokation für Kernnutzung verlangen. |
| Begründung | Voraussetzungen ausdrücken, ohne unnötige Identitätsdaten. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ03](use-cases.md#sz03), [SZ16](use-cases.md#sz16), [SZ19](use-cases.md#sz19), [SZ11](use-cases.md#sz11) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02) |
| Akzeptanzkriterien | [AC-NFR-007](acceptance-criteria.md#ac-nfr-007); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-008

| Feld | Inhalt |
| --- | --- |
| ID | NFR-008 |
| Titel | Sichere Verarbeitung fremder Texte |
| Beschreibung | Aktivitätsnamen und importierte Inhalte als Daten behandeln; keine darin enthaltenen Befehle/aktiven Inhalte ausführen. |
| Begründung | Eigene oder fremde Einträge dürfen keine versteckte Ausführung auslösen. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ08](use-cases.md#sz08), [SZ17](use-cases.md#sz17) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-007](functional-requirements.md#fr-007) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02); weitere offene Registerfragen: O03 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-NFR-008](acceptance-criteria.md#ac-nfr-008); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-009

| Feld | Inhalt |
| --- | --- |
| ID | NFR-009 |
| Titel | Datenintegrität beim Import |
| Beschreibung | Wiederherstellung nur vollständig validiert und nach Bestätigung übernehmen; bei Fehler keinen Teilbestand schreiben. |
| Begründung | Sicherungen sollen vorhandene Daten nicht beschädigen. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ17](use-cases.md#sz17) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Must have; C: Must have |
| Abhängigkeiten | [FR-056](functional-requirements.md#fr-056), [FR-058](functional-requirements.md#fr-058) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02); weitere offene Registerfragen: O04 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-NFR-009](acceptance-criteria.md#ac-nfr-009); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R2; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-010

| Feld | Inhalt |
| --- | --- |
| ID | NFR-010 |
| Titel | Zuverlässige Speicherung |
| Beschreibung | Erfolg erst bei tatsächlicher Speicherung melden; Fehler verständlich und ohne falsche Persistenzzusage anzeigen. |
| Begründung | Planungen und eigene Ideen nicht scheinbar speichern. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ08](use-cases.md#sz08), [SZ13](use-cases.md#sz13), [SZ17](use-cases.md#sz17) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Must have; C: Must have |
| Abhängigkeiten | [FR-056](functional-requirements.md#fr-056) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02); weitere offene Registerfragen: O04 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-NFR-010](acceptance-criteria.md#ac-nfr-010); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R2; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-011

| Feld | Inhalt |
| --- | --- |
| ID | NFR-011 |
| Titel | Wartbarkeit und Nachvollziehbarkeit |
| Beschreibung | Für jede freigegebene Kernfunktion Anforderungen, fachliche Regeln und spätere Prüfnachweise rückverfolgbar halten. |
| Begründung | Änderungen nachvollziehbar überprüfen. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ12](use-cases.md#sz12), [SZ17](use-cases.md#sz17) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-001](functional-requirements.md#fr-001) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02) |
| Akzeptanzkriterien | [AC-NFR-011](acceptance-criteria.md#ac-nfr-011); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-012

| Feld | Inhalt |
| --- | --- |
| ID | NFR-012 |
| Titel | Verständliche Empfehlung |
| Beschreibung | Eignung nur auf bekannte aktive Angaben beziehen und Unsicherheit deutlich von Ausschluss trennen. |
| Begründung | Erklärbarkeit ohne erfundene Punktzahlen. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ10](use-cases.md#sz10), [SZ14](use-cases.md#sz14), [SZ07](use-cases.md#sz07), [SZ20](use-cases.md#sz20) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-026](functional-requirements.md#fr-026) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-NFR-012](acceptance-criteria.md#ac-nfr-012); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-013

| Feld | Inhalt |
| --- | --- |
| ID | NFR-013 |
| Titel | Erweiterbarkeit persönlicher Daten |
| Beschreibung | Austauschbestände versionieren und spätere Änderungen ohne stille Interpretation unbekannter Versionen ermöglichen. |
| Begründung | Spätere Funktionen dürfen alte Sicherungen nicht unbemerkt verfälschen. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ17](use-cases.md#sz17), [SZ19](use-cases.md#sz19) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Should have; C: Should have |
| Abhängigkeiten | [FR-057](functional-requirements.md#fr-057), [FR-058](functional-requirements.md#fr-058) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02); weitere offene Registerfragen: O04 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-NFR-013](acceptance-criteria.md#ac-nfr-013); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R2; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-014

| Feld | Inhalt |
| --- | --- |
| ID | NFR-014 |
| Titel | Lade- und Antwortgeschwindigkeit |
| Beschreibung | Ein Messverfahren vorsehen; verbindlichen Grenzwert, Referenzgeräte und Datenumfang über O08 vor Implementierungsabnahme festlegen. |
| Begründung | Wartezeiten prüfbar machen statt gemessene Leistung erfinden. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ06](use-cases.md#sz06) |
| Priorität (vorläufig) | Vision: Should have; A: Should have; B: Should have; C: Should have |
| Abhängigkeiten | [FR-001](functional-requirements.md#fr-001), [FR-027](functional-requirements.md#fr-027) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02) |
| Akzeptanzkriterien | [AC-NFR-014](acceptance-criteria.md#ac-nfr-014); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Grundlage angenommen; Messgrenze/Referenzumgebung weiterhin offen (O08-Teilfrage), kein C-Must-have |

## NFR-015

| Feld | Inhalt |
| --- | --- |
| ID | NFR-015 |
| Titel | Geringe Betriebskosten |
| Beschreibung | Den Kern ohne verpflichtende kostenpflichtige Drittanbieter-Abos oder bezahlte APIs konzipieren; tatsächlichen Betrieb später prüfen. |
| Begründung | Persönliche Nutzung mit geringem Kostenrisiko ermöglichen. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ06](use-cases.md#sz06), [SZ17](use-cases.md#sz17) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02); weitere offene Registerfragen: O03, O11 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-NFR-015](acceptance-criteria.md#ac-nfr-015); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-016

| Feld | Inhalt |
| --- | --- |
| ID | NFR-016 |
| Titel | Unnötige Drittanbieter vermeiden |
| Beschreibung | Kernwahl und einfache Planung ohne verpflichtenden Wetter-, Karten-, KI- oder externen Kalenderdienst nutzbar vorsehen. |
| Begründung | Kein externer Dienst soll ohne begründeten Bedarf Voraussetzung sein. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ04](use-cases.md#sz04), [SZ06](use-cases.md#sz06) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02); weitere offene Registerfragen: O03 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-NFR-016](acceptance-criteria.md#ac-nfr-016); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-017

| Feld | Inhalt |
| --- | --- |
| ID | NFR-017 |
| Titel | Datenkontrolle ohne Produktkonto |
| Beschreibung | Persönliche Kernnutzung ohne verpflichtende Registrierung empfehlen; Möglichkeiten und Grenzen lokaler Speicherung erklären. |
| Begründung | Keine unnötige Kontohürde oder falsche Sicherheitsannahme. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ08](use-cases.md#sz08), [SZ17](use-cases.md#sz17) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02); weitere offene Registerfragen: O04 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-NFR-017](acceptance-criteria.md#ac-nfr-017); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-018

| Feld | Inhalt |
| --- | --- |
| ID | NFR-018 |
| Titel | Eindeutige Einheiten und Zeitgrenzen |
| Beschreibung | Dauer, Zusatzkosten und Zeitfenster mit erkennbaren Einheiten anzeigen und widersprüchliche Werte zurückweisen. |
| Begründung | Fehlentscheidungen durch unklare Größen vermeiden. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ02](use-cases.md#sz02), [SZ05](use-cases.md#sz05), [SZ12](use-cases.md#sz12), [SZ18](use-cases.md#sz18) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-014](functional-requirements.md#fr-014), [FR-015](functional-requirements.md#fr-015) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02) |
| Akzeptanzkriterien | [AC-NFR-018](acceptance-criteria.md#ac-nfr-018); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-019

| Feld | Inhalt |
| --- | --- |
| ID | NFR-019 |
| Titel | Selbstbestimmung und geringe Nutzungspflicht |
| Beschreibung | Keine Streaks, Pflichtmeldungen oder automatische Vollplanung im vorgeschlagenen Kern verlangen. |
| Begründung | Freizeit ist keine Leistungskontrolle. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ06](use-cases.md#sz06), [SZ09](use-cases.md#sz09), [SZ15](use-cases.md#sz15), [SZ19](use-cases.md#sz19) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-022](functional-requirements.md#fr-022), [FR-027](functional-requirements.md#fr-027) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02) |
| Akzeptanzkriterien | [AC-NFR-019](acceptance-criteria.md#ac-nfr-019); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |

## NFR-020

| Feld | Inhalt |
| --- | --- |
| ID | NFR-020 |
| Titel | Fehlertoleranz ohne stille Lockerung |
| Beschreibung | Bei Eingabe-, Speicher- oder Auswahlproblemen Grenzen erhalten und Korrektur/Abbruch ermöglichen. |
| Begründung | Fehler dürfen nicht durch heimlich geänderte Vorgaben verdeckt werden. |
| Quelle | Auftrag 003 §7; [Produktgrundsätze](../01-initiation/product-vision.md); [SZ10](use-cases.md#sz10), [SZ12](use-cases.md#sz12), [SZ14](use-cases.md#sz14), [SZ17](use-cases.md#sz17), [SZ07](use-cases.md#sz07), [SZ18](use-cases.md#sz18), [SZ20](use-cases.md#sz20) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-024](functional-requirements.md#fr-024) (soweit in der Variante enthalten); [DP-O08](decision-proposals.md#dp-o08), [DP-O02](decision-proposals.md#dp-o02), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-NFR-020](acceptance-criteria.md#ac-nfr-020); zukünftige Prüfung, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; funktionsbezogen, bei jeder Erweiterung erneut prüfen |
| Status | Fachliche Qualitätsgrundlage durch Auftrag 004 angenommen (D018); Detailprüfstrategie und Implementierung ausstehend |
