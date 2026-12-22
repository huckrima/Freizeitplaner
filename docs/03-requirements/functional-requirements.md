# Funktionale Anforderungen

Stand: 2026-12-03 · REQ-001 nach Auftrag 004: fachliche Anforderungsbasis angenommen, MVP C (37 FR / 18 NFR) freigegeben. Neue P04-Detailregeln bleiben zur Prüfung; keine Implementierungsfreigabe.

Der Katalog bildet die derzeitige Produktvision ab. Nicht jede Anforderung gehört ins MVP. Die Vision-Priorisierung bleibt eine Orientierung. Auftrag 004 hat den C-Must-have-Satz mit 37 FR als fachlichen MVP-Scope freigegeben; A/B sind vorbereitende Stufen. Should/Could sind nicht automatisch enthalten. Quelle ist der ausdrückliche Arbeitsauftrag bzw. eine gekennzeichnete konzeptionelle Ableitung aus synthetischen Szenarien, kein empirisch bestätigter Bedarf.

Jede Anforderung hat eine stabile ID, eine zentrale Akzeptanzreferenz und einen Releasevorschlag. A/B/C beziehen sich auf die [MVP-Varianten](mvp-options.md); R0–R6 auf die [vorgeschlagenen Inkremente](product-backlog.md). Should/Could sind nicht automatisch Teil des begrenzten C-Kerns. Die Scope-Freigabe ersetzt keine Implementierungsfreigabe; neue Detailregeln aus P04 bleiben gesondert prüfpflichtig. Vollständige Regel-, Bewertungs- und Datenmodellierung erfolgt erst in P04/P06.

## A – Aktivitätenverwaltung

### FR-001

| Feld | Inhalt |
| --- | --- |
| ID | FR-001 |
| Titel | Vorgegebener Aktivitätenpool |
| Beschreibung | Eine kuratierte Auswahl konkreter Handlungen bereitstellen; Katalogversion und Herkunft kenntlich machen. |
| Begründung | Ohne eigene Vorarbeit Ideen finden. |
| Quelle | Auftrag 003 §5 A; [Produktvision](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ02](use-cases.md#sz02), [SZ09](use-cases.md#sz09) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | Keine vorgelagerte Funktionsanforderung; fachliche Basis angenommen, Detailregeln zur Prüfung.; Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-001](acceptance-criteria.md#ac-fr-001); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-002

| Feld | Inhalt |
| --- | --- |
| ID | FR-002 |
| Titel | Kategorien und Mehrfachzuordnung |
| Beschreibung | Eine Aktivität einer oder mehreren Kategorien zuordnen, diese sichtbar machen und eine Kategorie zur manuellen Auswahl verwenden. |
| Begründung | Nach Lebensbereichen entdecken, ohne doppelte Datensätze zu benötigen. |
| Quelle | Auftrag 003 §5 A; [Produktvision](../01-initiation/product-vision.md); [SZ06](use-cases.md#sz06), [SZ07](use-cases.md#sz07), [SZ09](use-cases.md#sz09), [SZ21](use-cases.md#sz21) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-001](functional-requirements.md#fr-001); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-002](acceptance-criteria.md#ac-fr-002); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-003

| Feld | Inhalt |
| --- | --- |
| ID | FR-003 |
| Titel | Suche und Kategorienfilter |
| Beschreibung | Textsuche und Kategorienfilter auf denselben Pool anwenden und aktive Einschränkungen anzeigen. |
| Begründung | Eine bekannte Idee oder einen Lebensbereich gezielt finden. |
| Quelle | Auftrag 003 §5 A; [Produktvision](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ07](use-cases.md#sz07), [SZ08](use-cases.md#sz08) |
| Priorität (vorläufig) | Vision: Should have; A: Should have; B: Should have; C: Should have |
| Abhängigkeiten | [FR-001](functional-requirements.md#fr-001), [FR-002](functional-requirements.md#fr-002); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-003](acceptance-criteria.md#ac-fr-003); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-004

| Feld | Inhalt |
| --- | --- |
| ID | FR-004 |
| Titel | Eigene Aktivitäten erstellen, bearbeiten und löschen |
| Beschreibung | Eigene konkrete Ideen mit Voraussetzungen pflegen; fehlerhafte Eingaben zurückweisen und Auswirkungen auf Planverwendungen kenntlich machen. |
| Begründung | Individuelle Freizeit bleibt im Pool verfügbar. |
| Quelle | Auftrag 003 §5 A; [Produktvision](../01-initiation/product-vision.md); [SZ08](use-cases.md#sz08), [SZ13](use-cases.md#sz13), [SZ17](use-cases.md#sz17), [SZ21](use-cases.md#sz21) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Must have; C: Must have |
| Abhängigkeiten | [FR-002](functional-requirements.md#fr-002), [FR-007](functional-requirements.md#fr-007); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-004](acceptance-criteria.md#ac-fr-004); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R2; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-005

| Feld | Inhalt |
| --- | --- |
| ID | FR-005 |
| Titel | Favoriten |
| Beschreibung | Ideen freiwillig favorisieren, wieder entfavorisieren und als Auswahl anzeigen. |
| Begründung | Wiederfinden ohne Leistungswertung. |
| Quelle | Auftrag 003 §5 A; Auftrag 004 §1 (Releasekorrektur); [Produktvision](../01-initiation/product-vision.md); [SZ08](use-cases.md#sz08), [SZ21](use-cases.md#sz21) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Must have; C: Must have |
| Abhängigkeiten | [FR-001](functional-requirements.md#fr-001); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-005](acceptance-criteria.md#ac-fr-005); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R2; Korrektur ausdrücklich durch Auftrag 004; Favoriten bleiben B/C-Must-have |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-006

| Feld | Inhalt |
| --- | --- |
| ID | FR-006 |
| Titel | Aktivitäten ausschließen |
| Beschreibung | Einzelne Ideen aus Vorschlägen ausschließen und den Ausschluss ausdrücklich aufheben können. |
| Begründung | Unerwünschte Vorschläge vermeiden. |
| Quelle | Auftrag 003 §5 A; [Produktvision](../01-initiation/product-vision.md); [SZ07](use-cases.md#sz07), [SZ10](use-cases.md#sz10), [SZ21](use-cases.md#sz21) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Must have; C: Must have |
| Abhängigkeiten | [FR-001](functional-requirements.md#fr-001); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-006](acceptance-criteria.md#ac-fr-006); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R2; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-007

| Feld | Inhalt |
| --- | --- |
| ID | FR-007 |
| Titel | Aktivitätsdetails und Voraussetzungen |
| Beschreibung | Handlung, Dauer inklusive erforderlicher Nebenzeiten, notwendige Zusatzkosten, Material und weitere bekannte Voraussetzungen samt Unbekannt-Kennzeichnung erläutern. |
| Begründung | Eine Idee vor der Entscheidung beurteilen. |
| Quelle | Auftrag 003 §5 A; [Produktvision](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ02](use-cases.md#sz02), [SZ03](use-cases.md#sz03), [SZ14](use-cases.md#sz14), [SZ16](use-cases.md#sz16) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-001](functional-requirements.md#fr-001); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-007](acceptance-criteria.md#ac-fr-007); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R0; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

## B – Interessenprofil

### FR-008

| Feld | Inhalt |
| --- | --- |
| ID | FR-008 |
| Titel | Persönliche Interessen auswählen |
| Beschreibung | Freiwillig interessierende Kategorien/Tätigkeiten auswählen und ohne Profil weiter entdecken lassen. |
| Begründung | Interessen entdecken, ohne Onboarding-Zwang. |
| Quelle | Auftrag 003 §5 B; [Produktvision](../01-initiation/product-vision.md); [SZ09](use-cases.md#sz09), [SZ19](use-cases.md#sz19), [SZ21](use-cases.md#sz21) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Must have; C: Must have |
| Abhängigkeiten | [FR-002](functional-requirements.md#fr-002); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O01](decision-proposals.md#dp-o01), [DP-O05](decision-proposals.md#dp-o05) |
| Akzeptanzkriterien | [AC-FR-008](acceptance-criteria.md#ac-fr-008); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R2; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-009

| Feld | Inhalt |
| --- | --- |
| ID | FR-009 |
| Titel | Regelmäßige und gelegentliche Interessen |
| Beschreibung | Interessen als regelmäßig oder gelegentlich kennzeichnen, ohne daraus automatisch Termine zu erzeugen. |
| Begründung | Unterschiedliche Intensitäten ausdrücken. |
| Quelle | Auftrag 003 §5 B; [Produktvision](../01-initiation/product-vision.md); [SZ06](use-cases.md#sz06), [SZ09](use-cases.md#sz09), [SZ19](use-cases.md#sz19) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-008](functional-requirements.md#fr-008); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O01](decision-proposals.md#dp-o01), [DP-O05](decision-proposals.md#dp-o05) |
| Akzeptanzkriterien | [AC-FR-009](acceptance-criteria.md#ac-fr-009); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-010

| Feld | Inhalt |
| --- | --- |
| ID | FR-010 |
| Titel | Tätigkeitsfreude, Ergebnis und Wunschvorstellung |
| Beschreibung | Freiwillige, veränderbare Orientierung für Tätigkeit, Ergebnis und Wunschvorstellung erfassen; Kombinationen erlauben. |
| Begründung | Interessen differenziert erkunden. |
| Quelle | Auftrag 003 §5 B; [Produktvision](../01-initiation/product-vision.md); [SZ09](use-cases.md#sz09), [SZ19](use-cases.md#sz19) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-008](functional-requirements.md#fr-008); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O01](decision-proposals.md#dp-o01), [DP-O05](decision-proposals.md#dp-o05) |
| Akzeptanzkriterien | [AC-FR-010](acceptance-criteria.md#ac-fr-010); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R5; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-011

| Feld | Inhalt |
| --- | --- |
| ID | FR-011 |
| Titel | Neugier und neue Tätigkeiten |
| Beschreibung | Explizit neue/unbekannte Tätigkeiten erkunden lassen, ohne Pflicht zur langfristigen Profilzuordnung. |
| Begründung | Neue Interessen durch konkrete Probehandlungen entdecken. |
| Quelle | Auftrag 003 §5 B; [Produktvision](../01-initiation/product-vision.md); [SZ09](use-cases.md#sz09), [SZ19](use-cases.md#sz19) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Should have; C: Should have |
| Abhängigkeiten | [FR-008](functional-requirements.md#fr-008); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O01](decision-proposals.md#dp-o01), [DP-O05](decision-proposals.md#dp-o05) |
| Akzeptanzkriterien | [AC-FR-011](acceptance-criteria.md#ac-fr-011); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-012

| Feld | Inhalt |
| --- | --- |
| ID | FR-012 |
| Titel | Persönliche Präferenzen ändern |
| Beschreibung | Interessen und Vorlieben einzeln ändern, deaktivieren oder zurücksetzen; Folgen für aktuelle Vorschläge neu prüfen. |
| Begründung | Persönliche Entwicklung ohne starres Profil ermöglichen. |
| Quelle | Auftrag 003 §5 B; [Produktvision](../01-initiation/product-vision.md); [SZ09](use-cases.md#sz09), [SZ19](use-cases.md#sz19), [SZ21](use-cases.md#sz21) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Must have; C: Must have |
| Abhängigkeiten | [FR-008](functional-requirements.md#fr-008); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O01](decision-proposals.md#dp-o01), [DP-O05](decision-proposals.md#dp-o05) |
| Akzeptanzkriterien | [AC-FR-012](acceptance-criteria.md#ac-fr-012); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R2; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

## C – Spontaner Entdeckungsmodus

### FR-013

| Feld | Inhalt |
| --- | --- |
| ID | FR-013 |
| Titel | Manuellen Kontext festlegen |
| Beschreibung | Für die aktuelle Auswahl freiwillige Kontextangaben und deren Geltungsbereich sichtbar erfassen; ungefüllte Werte als unbekannt behandeln. |
| Begründung | Eine Idee auf die konkrete Situation beziehen. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ02](use-cases.md#sz02), [SZ03](use-cases.md#sz03), [SZ04](use-cases.md#sz04), [SZ11](use-cases.md#sz11), [SZ14](use-cases.md#sz14), [SZ16](use-cases.md#sz16) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-007](functional-requirements.md#fr-007); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-013](acceptance-criteria.md#ac-fr-013); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-014

| Feld | Inhalt |
| --- | --- |
| ID | FR-014 |
| Titel | Verfügbare Gesamtzeit |
| Beschreibung | Aktivitätsdauer plus erforderliche Vorbereitung, Anreise und Nachbereitung mit dem Zeitrahmen vergleichen. |
| Begründung | Keine zeitlich unpassende Handlung als passend ausgeben. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ02](use-cases.md#sz02), [SZ12](use-cases.md#sz12), [SZ16](use-cases.md#sz16) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-014](acceptance-criteria.md#ac-fr-014); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-015

| Feld | Inhalt |
| --- | --- |
| ID | FR-015 |
| Titel | Budget und erforderliche Gesamtkosten |
| Beschreibung | Bestätigte zusätzliche Ausgaben im aktuellen Kontext einschließlich notwendiger Neben-/Anreisekosten mit dem gewählten Budget vergleichen. |
| Begründung | Null-Budget-Situationen respektieren. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ02](use-cases.md#sz02), [SZ03](use-cases.md#sz03), [SZ10](use-cases.md#sz10), [SZ14](use-cases.md#sz14) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-015](acceptance-criteria.md#ac-fr-015); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-016

| Feld | Inhalt |
| --- | --- |
| ID | FR-016 |
| Titel | Vorhandene Ausrüstung berücksichtigen |
| Beschreibung | Erforderliche Mittel mit manuell bestätigtem Bestand vergleichen; Nichtvorhanden und Unbekannt unterscheiden. |
| Begründung | Keine nicht ausführbare Kreatividee als gesichert anbieten. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ03](use-cases.md#sz03), [SZ08](use-cases.md#sz08), [SZ14](use-cases.md#sz14) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-007](functional-requirements.md#fr-007), [FR-013](functional-requirements.md#fr-013); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-016](acceptance-criteria.md#ac-fr-016); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-017

| Feld | Inhalt |
| --- | --- |
| ID | FR-017 |
| Titel | Drinnen und draußen |
| Beschreibung | Umgebung als harte Bedingung oder weiche Präferenz verwenden; manuelle Umgebungsauswahl nicht als Live-Wetter ausgeben. |
| Begründung | Ungeeignete Umgebungen meiden. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ04](use-cases.md#sz04), [SZ11](use-cases.md#sz11) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-017](acceptance-criteria.md#ac-fr-017); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-018

| Feld | Inhalt |
| --- | --- |
| ID | FR-018 |
| Titel | Körperlichen und mentalen Energiebedarf wählen |
| Beschreibung | Subjektive Energieeinschätzungen getrennt berücksichtigen, ohne medizinische Eignung zu behaupten. |
| Begründung | Niedrigschwellige Freizeit passend zur eigenen Einschätzung wählen. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ11](use-cases.md#sz11) |
| Priorität (vorläufig) | Vision: Should have; A: Should have; B: Should have; C: Should have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-018](acceptance-criteria.md#ac-fr-018); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-019

| Feld | Inhalt |
| --- | --- |
| ID | FR-019 |
| Titel | Mobilitätsvoraussetzungen |
| Beschreibung | Manuell verfügbare Mobilität bzw. bestätigte Erreichbarkeit berücksichtigen; keine automatische Route oder Fahrzeit erfinden. |
| Begründung | Ortsgebundene Aktivitäten realistischer einschätzen. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ16](use-cases.md#sz16) |
| Priorität (vorläufig) | Vision: Should have; A: Should have; B: Should have; C: Should have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-019](acceptance-criteria.md#ac-fr-019); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-020

| Feld | Inhalt |
| --- | --- |
| ID | FR-020 |
| Titel | Vorbereitungsbedarf |
| Beschreibung | Notwendige Vorbereitung und spontane Verfügbarkeit explizit berücksichtigen. |
| Begründung | Kurzfristige Ideen von vorbereitungsbedürftigen unterscheiden. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ03](use-cases.md#sz03), [SZ12](use-cases.md#sz12) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-014](functional-requirements.md#fr-014); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-020](acceptance-criteria.md#ac-fr-020); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-021

| Feld | Inhalt |
| --- | --- |
| ID | FR-021 |
| Titel | Begleitung |
| Beschreibung | Alleine oder mit gewählter Begleitung geeignete Ideen filtern bzw. bevorzugen. |
| Begründung | Nicht auf eine erforderliche zweite Person angewiesen sein. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ16](use-cases.md#sz16) |
| Priorität (vorläufig) | Vision: Should have; A: Should have; B: Should have; C: Should have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-021](acceptance-criteria.md#ac-fr-021); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-022

| Feld | Inhalt |
| --- | --- |
| ID | FR-022 |
| Titel | Zufall aus der passenden Menge |
| Beschreibung | Optional zufällig aus der vorab zulässigen Kandidatenmenge wählen; keine neuen Bedingungen oder Termine erzeugen. |
| Begründung | Entscheidung erleichtern, ohne Selbstbestimmung aufzugeben. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ02](use-cases.md#sz02), [SZ07](use-cases.md#sz07), [SZ10](use-cases.md#sz10) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-027](functional-requirements.md#fr-027); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-022](acceptance-criteria.md#ac-fr-022); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-023

| Feld | Inhalt |
| --- | --- |
| ID | FR-023 |
| Titel | Unbekannte Voraussetzungen |
| Beschreibung | Bekannt erfüllt, bekannt verletzt und unbekannt fachlich trennen; unbekannte harte Voraussetzungen nicht als erfüllt ausgeben. |
| Begründung | Falsche Sicherheit vermeiden. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ03](use-cases.md#sz03), [SZ10](use-cases.md#sz10), [SZ14](use-cases.md#sz14), [SZ16](use-cases.md#sz16), [SZ20](use-cases.md#sz20) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-007](functional-requirements.md#fr-007); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-023](acceptance-criteria.md#ac-fr-023); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-024

| Feld | Inhalt |
| --- | --- |
| ID | FR-024 |
| Titel | Nulltreffer und widersprüchliche Angaben |
| Beschreibung | Nulltreffer bzw. widersprüchliche Eingaben erklären und explizite Korrektur ermöglichen. |
| Begründung | Handlungsfähigkeit ohne stillen Regelbruch erhalten. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ10](use-cases.md#sz10), [SZ12](use-cases.md#sz12), [SZ14](use-cases.md#sz14) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-025](functional-requirements.md#fr-025), [FR-023](functional-requirements.md#fr-023); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-024](acceptance-criteria.md#ac-fr-024); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-025

| Feld | Inhalt |
| --- | --- |
| ID | FR-025 |
| Titel | Harte Bedingungen und weiche Präferenzen |
| Beschreibung | Geeignete persönliche Vorgaben ausdrücklich als zwingend oder bevorzugt wählen; aktive Modi sichtbar machen. |
| Begründung | Selbst bestimmen, was ausschließt und was nur bevorzugt wird. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ02](use-cases.md#sz02), [SZ05](use-cases.md#sz05), [SZ07](use-cases.md#sz07), [SZ10](use-cases.md#sz10), [SZ21](use-cases.md#sz21) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-025](acceptance-criteria.md#ac-fr-025); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-026

| Feld | Inhalt |
| --- | --- |
| ID | FR-026 |
| Titel | Auswahl verständlich erklären |
| Beschreibung | Aktive Bedingungen, bekannte Angaben, Abweichungen und Unsicherheiten pro Empfehlung verständlich benennen. |
| Begründung | Vorschläge nachvollziehen statt einer Blackbox vertrauen. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ05](use-cases.md#sz05), [SZ10](use-cases.md#sz10), [SZ14](use-cases.md#sz14) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-023](functional-requirements.md#fr-023), [FR-025](functional-requirements.md#fr-025); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-026](acceptance-criteria.md#ac-fr-026); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-027

| Feld | Inhalt |
| --- | --- |
| ID | FR-027 |
| Titel | Manuelle passende Auswahl |
| Beschreibung | Eine passende Menge zum bewussten Auswählen anbieten; Zufall ist optional. |
| Begründung | Das Produkt nicht auf einen Knopf reduzieren. |
| Quelle | Auftrag 003 §5 C; [Produktvision](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ06](use-cases.md#sz06), [SZ09](use-cases.md#sz09) |
| Priorität (vorläufig) | Vision: Must have; A: Must have; B: Must have; C: Must have |
| Abhängigkeiten | [FR-001](functional-requirements.md#fr-001), [FR-013](functional-requirements.md#fr-013), [FR-023](functional-requirements.md#fr-023), [FR-025](functional-requirements.md#fr-025); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O05](decision-proposals.md#dp-o05), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-027](acceptance-criteria.md#ac-fr-027); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R1; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

## D – Tages- und Wochenplanung

### FR-028

| Feld | Inhalt |
| --- | --- |
| ID | FR-028 |
| Titel | Einfache Tages- und Wochenstruktur |
| Beschreibung | Eine persönliche aktive Woche mit sieben Tagen und Tagesansichten manuell strukturieren; keine Produktivitätsvorgaben erzwingen. |
| Begründung | Freizeit über einzelne Vorschläge hinaus gestalten. |
| Quelle | Auftrag 003 §5 D; [Produktvision](../01-initiation/product-vision.md); [SZ05](use-cases.md#sz05), [SZ06](use-cases.md#sz06), [SZ13](use-cases.md#sz13), [SZ15](use-cases.md#sz15) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Must have |
| Abhängigkeiten | Keine vorgelagerte Funktionsanforderung; fachliche Basis angenommen, Detailregeln zur Prüfung.; Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-028](acceptance-criteria.md#ac-fr-028); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R3; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-029

| Feld | Inhalt |
| --- | --- |
| ID | FR-029 |
| Titel | Individuelle Zeitslots |
| Beschreibung | Start und Ende eigener Slots erfassen und ungültige Intervalle zurückweisen. |
| Begründung | Eigene verfügbare Zeit ausdrücken. |
| Quelle | Auftrag 003 §5 D; [Produktvision](../01-initiation/product-vision.md); [SZ05](use-cases.md#sz05), [SZ06](use-cases.md#sz06), [SZ12](use-cases.md#sz12), [SZ15](use-cases.md#sz15) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Must have |
| Abhängigkeiten | [FR-028](functional-requirements.md#fr-028); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-029](acceptance-criteria.md#ac-fr-029); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R3; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-030

| Feld | Inhalt |
| --- | --- |
| ID | FR-030 |
| Titel | Freie, belegte und bewusst freie Zeit unterscheiden |
| Beschreibung | Verfügbarkeit, Belegung und bewusst freie Zeit getrennt darstellen. |
| Begründung | Offene Zeit ist nicht automatisch ein Vorschlagsauftrag. |
| Quelle | Auftrag 003 §5 D; [Produktvision](../01-initiation/product-vision.md); [SZ06](use-cases.md#sz06), [SZ12](use-cases.md#sz12), [SZ15](use-cases.md#sz15) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Must have |
| Abhängigkeiten | [FR-029](functional-requirements.md#fr-029); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-030](acceptance-criteria.md#ac-fr-030); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R3; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-031

| Feld | Inhalt |
| --- | --- |
| ID | FR-031 |
| Titel | Passende Aktivität manuell übernehmen |
| Beschreibung | Erst nach ausdrücklicher Bestätigung eine Idee in einen gewählten Slot übernehmen und am Ziel erneut prüfen. |
| Begründung | Entdecken und Planen kontrolliert verbinden. |
| Quelle | Auftrag 003 §5 D; [Produktvision](../01-initiation/product-vision.md); [SZ05](use-cases.md#sz05), [SZ06](use-cases.md#sz06), [SZ12](use-cases.md#sz12), [SZ13](use-cases.md#sz13) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Must have |
| Abhängigkeiten | [FR-027](functional-requirements.md#fr-027), [FR-029](functional-requirements.md#fr-029), [FR-030](functional-requirements.md#fr-030), [FR-038](functional-requirements.md#fr-038), [FR-033](functional-requirements.md#fr-033), [FR-034](functional-requirements.md#fr-034); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-031](acceptance-criteria.md#ac-fr-031); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R3; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-032

| Feld | Inhalt |
| --- | --- |
| ID | FR-032 |
| Titel | Planeinträge verschieben, ersetzen und entfernen |
| Beschreibung | Geplante Freizeit manuell ändern; Abbruch und Fehler lassen den vorherigen Stand bestehen. |
| Begründung | Der Plan bleibt flexibel. |
| Quelle | Auftrag 003 §5 D; [Produktvision](../01-initiation/product-vision.md); [SZ12](use-cases.md#sz12), [SZ13](use-cases.md#sz13) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Must have |
| Abhängigkeiten | [FR-031](functional-requirements.md#fr-031); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-032](acceptance-criteria.md#ac-fr-032); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R3; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-033

| Feld | Inhalt |
| --- | --- |
| ID | FR-033 |
| Titel | Kategorien zeitweise deaktivieren |
| Beschreibung | Kategorien für einen Tag oder Auswahlkontext deaktivieren, ohne globale Interessen zu löschen. |
| Begründung | An einem Tag keinen bestimmten Lebensbereich vorgeschlagen bekommen. |
| Quelle | Auftrag 003 §5 D; [Produktvision](../01-initiation/product-vision.md); [SZ07](use-cases.md#sz07), [SZ21](use-cases.md#sz21) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Must have |
| Abhängigkeiten | [FR-002](functional-requirements.md#fr-002), [FR-028](functional-requirements.md#fr-028); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-033](acceptance-criteria.md#ac-fr-033); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R3; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-034

| Feld | Inhalt |
| --- | --- |
| ID | FR-034 |
| Titel | Bevorzugte Zeitfenster |
| Beschreibung | Persönliche Uhrzeiten als Vorliebe behandeln; auf Wunsch zu einer zwingenden Bedingung machen. |
| Begründung | Eigene Präferenzen ohne vermeintlich objektive Auslastungsdaten nutzen. |
| Quelle | Auftrag 003 §5 D; [Produktvision](../01-initiation/product-vision.md); [SZ05](use-cases.md#sz05), [SZ21](use-cases.md#sz21) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Must have |
| Abhängigkeiten | [FR-029](functional-requirements.md#fr-029), [FR-025](functional-requirements.md#fr-025); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-034](acceptance-criteria.md#ac-fr-034); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R3; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-035

| Feld | Inhalt |
| --- | --- |
| ID | FR-035 |
| Titel | Nicht verfügbare Zeitfenster |
| Beschreibung | Explizit nicht verfügbare Zeiten von Vorschlägen und Belegungen ausnehmen. |
| Begründung | Freizeit nicht mit bestehenden Grenzen kollidieren lassen. |
| Quelle | Auftrag 003 §5 D; [Produktvision](../01-initiation/product-vision.md); [SZ05](use-cases.md#sz05), [SZ12](use-cases.md#sz12), [SZ15](use-cases.md#sz15), [SZ18](use-cases.md#sz18) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Must have |
| Abhängigkeiten | [FR-029](functional-requirements.md#fr-029); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-035](acceptance-criteria.md#ac-fr-035); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R3; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-036

| Feld | Inhalt |
| --- | --- |
| ID | FR-036 |
| Titel | Wiederkehrende Aktivitäten |
| Beschreibung | Wiederholungen mit Prüfung jeder betroffenen Instanz und kontrollierter Änderung einzelner/mehrerer Einträge vorbereiten. |
| Begründung | Regelmäßige Freizeit ohne manuelles Kopieren unterstützen. |
| Quelle | Auftrag 003 §5 D; [Produktvision](../01-initiation/product-vision.md); [SZ18](use-cases.md#sz18) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-029](functional-requirements.md#fr-029), [FR-035](functional-requirements.md#fr-035), [FR-038](functional-requirements.md#fr-038); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-036](acceptance-criteria.md#ac-fr-036); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-037

| Feld | Inhalt |
| --- | --- |
| ID | FR-037 |
| Titel | Vorschläge für freie Slots nur optional |
| Beschreibung | Nur nach expliziter Anforderung für einen verfügbaren Slot Vorschläge ermitteln. |
| Begründung | Unterstützung ohne automatische Tagesfüllung. |
| Quelle | Auftrag 003 §5 D; [Produktvision](../01-initiation/product-vision.md); [SZ06](use-cases.md#sz06), [SZ15](use-cases.md#sz15) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Must have |
| Abhängigkeiten | [FR-027](functional-requirements.md#fr-027), [FR-029](functional-requirements.md#fr-029), [FR-033](functional-requirements.md#fr-033), [FR-039](functional-requirements.md#fr-039); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-037](acceptance-criteria.md#ac-fr-037); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R3; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-038

| Feld | Inhalt |
| --- | --- |
| ID | FR-038 |
| Titel | Zeitkonflikte und vollständige Einpassung |
| Beschreibung | Gesamtdauer, Zielslot, gesperrte/bewusst freie Zeiten und Belegungen gemeinsam prüfen; keine automatische Kürzung. |
| Begründung | Überlappungen und unvollständig passende Ideen verhindern. |
| Quelle | Auftrag 003 §5 D; [Produktvision](../01-initiation/product-vision.md); [SZ05](use-cases.md#sz05), [SZ12](use-cases.md#sz12), [SZ13](use-cases.md#sz13), [SZ18](use-cases.md#sz18) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Must have |
| Abhängigkeiten | [FR-014](functional-requirements.md#fr-014), [FR-029](functional-requirements.md#fr-029), [FR-035](functional-requirements.md#fr-035), [FR-039](functional-requirements.md#fr-039); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06), [DP-O14](decision-proposals.md#dp-o14) |
| Akzeptanzkriterien | [AC-FR-038](acceptance-criteria.md#ac-fr-038); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R3; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-039

| Feld | Inhalt |
| --- | --- |
| ID | FR-039 |
| Titel | Bewusst unverplante Zeit schützen |
| Beschreibung | Zeiträume ausdrücklich unverplant lassen und Vorschläge dafür unterdrücken, bis die Markierung bewusst geändert wird. |
| Begründung | Erholung und offene Freizeit gleichberechtigt lassen. |
| Quelle | Auftrag 003 §5 D; [Produktvision](../01-initiation/product-vision.md); [SZ06](use-cases.md#sz06), [SZ15](use-cases.md#sz15) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Must have |
| Abhängigkeiten | [FR-030](functional-requirements.md#fr-030); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-039](acceptance-criteria.md#ac-fr-039); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R3; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-040

| Feld | Inhalt |
| --- | --- |
| ID | FR-040 |
| Titel | Bekannte eigene Aktivität direkt planen |
| Beschreibung | Eigene bekannte Freizeit auch ohne vorherige Zufalls-/Empfehlungswahl in einen Slot eintragen; aktive harte Bedingungen am Ziel trotzdem prüfen. |
| Begründung | Planung bleibt ein eigenständiger Nutzen. |
| Quelle | Auftrag 003 §5 D; [Produktvision](../01-initiation/product-vision.md); [SZ06](use-cases.md#sz06), [SZ08](use-cases.md#sz08), [SZ13](use-cases.md#sz13) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Must have |
| Abhängigkeiten | [FR-004](functional-requirements.md#fr-004), [FR-029](functional-requirements.md#fr-029), [FR-038](functional-requirements.md#fr-038); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-040](acceptance-criteria.md#ac-fr-040); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R3; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

## E – Kontextsystem

### FR-041

| Feld | Inhalt |
| --- | --- |
| ID | FR-041 |
| Titel | Jahreszeit |
| Beschreibung | Manuelle saisonale Eignung bzw. bestätigten Saisonkontext prüfen, statt ihn aus Interesse zu erfinden. |
| Begründung | Saisonabhängige Tätigkeiten realistischer behandeln. |
| Quelle | Auftrag 003 §5 E; [Produktvision](../01-initiation/product-vision.md); [SZ20](use-cases.md#sz20) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06); weitere offene Registerfragen: O07 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-FR-041](acceptance-criteria.md#ac-fr-041); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-042

| Feld | Inhalt |
| --- | --- |
| ID | FR-042 |
| Titel | Wetterkontext |
| Beschreibung | Manuelle Wetterangaben mit Herkunft und Bezug berücksichtigen; automatische Beschaffung ist gesonderte spätere Integration. |
| Begründung | Ungeeignete Outdoor-Vorschläge kennzeichnen. |
| Quelle | Auftrag 003 §5 E; [Produktvision](../01-initiation/product-vision.md); [SZ04](use-cases.md#sz04), [SZ14](use-cases.md#sz14), [SZ20](use-cases.md#sz20) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06); weitere offene Registerfragen: O07 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-FR-042](acceptance-criteria.md#ac-fr-042); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-043

| Feld | Inhalt |
| --- | --- |
| ID | FR-043 |
| Titel | Tageslicht |
| Beschreibung | Bestätigten Tageslichtbedarf mit bekanntem Kontext vergleichen; unbekanntes Tageslicht nicht als vorhanden ausgeben. |
| Begründung | Dunkelheit bei relevanten Ideen berücksichtigen. |
| Quelle | Auftrag 003 §5 E; [Produktvision](../01-initiation/product-vision.md); [SZ20](use-cases.md#sz20) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06); weitere offene Registerfragen: O07 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-FR-043](acceptance-criteria.md#ac-fr-043); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-044

| Feld | Inhalt |
| --- | --- |
| ID | FR-044 |
| Titel | Tageszeit als Aktivitätsvoraussetzung |
| Beschreibung | Tageszeitliche Eignung von persönlicher Uhrzeitvorliebe trennen. |
| Begründung | Sachliche Verfügbarkeit und individuelle Vorliebe nicht verwechseln. |
| Quelle | Auftrag 003 §5 E; [Produktvision](../01-initiation/product-vision.md); [SZ05](use-cases.md#sz05), [SZ20](use-cases.md#sz20) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06); weitere offene Registerfragen: O07 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-FR-044](acceptance-criteria.md#ac-fr-044); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-045

| Feld | Inhalt |
| --- | --- |
| ID | FR-045 |
| Titel | Entfernung und Anreise |
| Beschreibung | Bestätigte Entfernung/Anreisevoraussetzungen im gewählten Bezug berücksichtigen, ohne Streckenlänge mit Anreisezeit gleichzusetzen. |
| Begründung | Mobilität und Zeitbudget nachvollziehbar verbinden. |
| Quelle | Auftrag 003 §5 E; [Produktvision](../01-initiation/product-vision.md); [SZ16](use-cases.md#sz16), [SZ20](use-cases.md#sz20) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-019](functional-requirements.md#fr-019); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06); weitere offene Registerfragen: O07 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-FR-045](acceptance-criteria.md#ac-fr-045); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-046

| Feld | Inhalt |
| --- | --- |
| ID | FR-046 |
| Titel | Öffnungszeiten |
| Beschreibung | Datierte, ortsbezogene bestätigte Öffnungszeiten verwenden und Unsicherheit kenntlich machen. |
| Begründung | Geschlossene oder ungesicherte Angebote nicht als verfügbar behandeln. |
| Quelle | Auftrag 003 §5 E; [Produktvision](../01-initiation/product-vision.md); [SZ05](use-cases.md#sz05), [SZ20](use-cases.md#sz20) |
| Priorität (vorläufig) | Vision: Could have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-044](functional-requirements.md#fr-044); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06); weitere offene Registerfragen: O07 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-FR-046](acceptance-criteria.md#ac-fr-046); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-047

| Feld | Inhalt |
| --- | --- |
| ID | FR-047 |
| Titel | Kontextquelle und manuell/automatisch unterscheiden |
| Beschreibung | Herkunft, zeitlichen Bezug und ungesicherten Status von Kontextwerten sichtbar halten; automatische Quellen nur später nach Freigabe. |
| Begründung | Nicht mehr Verlässlichkeit suggerieren als die Daten bieten. |
| Quelle | Auftrag 003 §5 E; [Produktvision](../01-initiation/product-vision.md); [SZ04](use-cases.md#sz04), [SZ14](use-cases.md#sz14), [SZ20](use-cases.md#sz20) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06), [DP-O14](decision-proposals.md#dp-o14); weitere offene Registerfragen: O07 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-FR-047](acceptance-criteria.md#ac-fr-047); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

## F – Erfahrungsprofil

### FR-048

| Feld | Inhalt |
| --- | --- |
| ID | FR-048 |
| Titel | Freiwillige Durchführungsmeldung |
| Beschreibung | Ausüben/Nichtausüben einer Aktivität freiwillig erfassen, ohne Nutzung oder Planung davon abhängig zu machen. |
| Begründung | Erfahrungen freiwillig nutzbar machen. |
| Quelle | Auftrag 003 §5 F; [Produktvision](../01-initiation/product-vision.md); [SZ19](use-cases.md#sz19) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-001](functional-requirements.md#fr-001); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O01](decision-proposals.md#dp-o01), [DP-O05](decision-proposals.md#dp-o05) |
| Akzeptanzkriterien | [AC-FR-048](acceptance-criteria.md#ac-fr-048); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R5; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-049

| Feld | Inhalt |
| --- | --- |
| ID | FR-049 |
| Titel | Erwartete und tatsächliche Freude |
| Beschreibung | Freiwillige Erwartungen und spätere Erfahrung getrennt erfassen; fehlende Angaben nicht ersetzen. |
| Begründung | Unterschiede erkunden, ohne eine Person zu diagnostizieren. |
| Quelle | Auftrag 003 §5 F; [Produktvision](../01-initiation/product-vision.md); [SZ09](use-cases.md#sz09), [SZ19](use-cases.md#sz19) |
| Priorität (vorläufig) | Vision: Could have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-048](functional-requirements.md#fr-048); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O01](decision-proposals.md#dp-o01), [DP-O05](decision-proposals.md#dp-o05) |
| Akzeptanzkriterien | [AC-FR-049](acceptance-criteria.md#ac-fr-049); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R5; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-050

| Feld | Inhalt |
| --- | --- |
| ID | FR-050 |
| Titel | Wiederholungswunsch |
| Beschreibung | Wunsch nach Wiederholung getrennt von Freude und Durchführung erfassen. |
| Begründung | Eine individuelle Wiederholung selbst entscheiden. |
| Quelle | Auftrag 003 §5 F; [Produktvision](../01-initiation/product-vision.md); [SZ19](use-cases.md#sz19) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-048](functional-requirements.md#fr-048); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O01](decision-proposals.md#dp-o01), [DP-O05](decision-proposals.md#dp-o05) |
| Akzeptanzkriterien | [AC-FR-050](acceptance-criteria.md#ac-fr-050); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R5; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-051

| Feld | Inhalt |
| --- | --- |
| ID | FR-051 |
| Titel | Aktivitätsverlauf |
| Beschreibung | Freiwillig gemeldete Erfahrungen als nachvollziehbaren, löschbaren Verlauf anzeigen. |
| Begründung | Eigene Erfahrungen wiederfinden. |
| Quelle | Auftrag 003 §5 F; [Produktvision](../01-initiation/product-vision.md); [SZ17](use-cases.md#sz17), [SZ19](use-cases.md#sz19) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-048](functional-requirements.md#fr-048); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O01](decision-proposals.md#dp-o01), [DP-O05](decision-proposals.md#dp-o05) |
| Akzeptanzkriterien | [AC-FR-051](acceptance-criteria.md#ac-fr-051); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R5; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-052

| Feld | Inhalt |
| --- | --- |
| ID | FR-052 |
| Titel | Erfahrungen optional berücksichtigen |
| Beschreibung | Einfluss bisheriger Erfahrungen auf Empfehlungen separat aktivieren/deaktivieren und erklären. |
| Begründung | Lernen ermöglichen, ohne Profilkontrolle zu verlieren. |
| Quelle | Auftrag 003 §5 F; [Produktvision](../01-initiation/product-vision.md); [SZ19](use-cases.md#sz19), [SZ21](use-cases.md#sz21) |
| Priorität (vorläufig) | Vision: Could have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-008](functional-requirements.md#fr-008), [FR-049](functional-requirements.md#fr-049), [FR-050](functional-requirements.md#fr-050), [FR-051](functional-requirements.md#fr-051); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O01](decision-proposals.md#dp-o01), [DP-O05](decision-proposals.md#dp-o05) |
| Akzeptanzkriterien | [AC-FR-052](acceptance-criteria.md#ac-fr-052); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R5; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

## G – Persönliche Einstellungen und Daten

### FR-053

| Feld | Inhalt |
| --- | --- |
| ID | FR-053 |
| Titel | Eigene Kategorien |
| Beschreibung | Eigene Kategorien erstellen, umbenennen und ausblenden; Beziehungen beim Entfernen kontrolliert behandeln. |
| Begründung | Lebensbereiche individuell benennen. |
| Quelle | Auftrag 003 §5 G; [Produktvision](../01-initiation/product-vision.md); [SZ08](use-cases.md#sz08), [SZ21](use-cases.md#sz21) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Won't have in der betrachteten Version; C: Won't have in der betrachteten Version |
| Abhängigkeiten | [FR-002](functional-requirements.md#fr-002); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-053](acceptance-criteria.md#ac-fr-053); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-054

| Feld | Inhalt |
| --- | --- |
| ID | FR-054 |
| Titel | Persönliche Voraussetzungen speichern |
| Beschreibung | Freiwillig bestätigte Ausrüstung und Voraussetzungen verwalten und bei Verwendung kenntlich machen. |
| Begründung | Wiederholte Eingaben vermeiden, ohne Annahmen zu verstecken. |
| Quelle | Auftrag 003 §5 G; [Produktvision](../01-initiation/product-vision.md); [SZ03](use-cases.md#sz03), [SZ16](use-cases.md#sz16), [SZ21](use-cases.md#sz21) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Must have; C: Must have |
| Abhängigkeiten | [FR-016](functional-requirements.md#fr-016); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-054](acceptance-criteria.md#ac-fr-054); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R2; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-055

| Feld | Inhalt |
| --- | --- |
| ID | FR-055 |
| Titel | Änderbare Standardfilter |
| Beschreibung | Optionale Standardfilter speichern, laden und separat von der aktuellen Auswahl zurücksetzen. |
| Begründung | Wiederkehrende Wünsche mit wenig Aufwand nutzen. |
| Quelle | Auftrag 003 §5 G; [Produktvision](../01-initiation/product-vision.md); [SZ01](use-cases.md#sz01), [SZ21](use-cases.md#sz21) |
| Priorität (vorläufig) | Vision: Should have; A: Won't have in der betrachteten Version; B: Should have; C: Could have |
| Abhängigkeiten | [FR-013](functional-requirements.md#fr-013); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O06](decision-proposals.md#dp-o06) |
| Akzeptanzkriterien | [AC-FR-055](acceptance-criteria.md#ac-fr-055); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R4; Variante und Freigabe bestimmen den Umfang |
| Status | Als langfristige Anforderungsbasis angenommen; außerhalb des C-Must-have-Scope, keine automatische Umfangserweiterung |

### FR-056

| Feld | Inhalt |
| --- | --- |
| ID | FR-056 |
| Titel | Persönliche Daten speichern |
| Beschreibung | Bestätigte persönliche Einträge, Einstellungen und gegebenenfalls Planstände über erneutes Öffnen erhalten; Speicherfehler melden. |
| Begründung | Eigene Freizeitplanung nicht bei jeder Sitzung verlieren. |
| Quelle | Auftrag 003 §5 G; [Produktvision](../01-initiation/product-vision.md); [SZ08](use-cases.md#sz08), [SZ13](use-cases.md#sz13), [SZ17](use-cases.md#sz17) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Must have; C: Must have |
| Abhängigkeiten | [FR-004](functional-requirements.md#fr-004), [FR-008](functional-requirements.md#fr-008), [FR-054](functional-requirements.md#fr-054); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02); weitere offene Registerfragen: O04 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-FR-056](acceptance-criteria.md#ac-fr-056); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R2; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-057

| Feld | Inhalt |
| --- | --- |
| ID | FR-057 |
| Titel | Persönliche Daten exportieren |
| Beschreibung | Alle im freigegebenen Umfang gespeicherten persönlichen Daten in einem dokumentierten portablen Austauschbestand exportierbar machen. |
| Begründung | Eigene Daten sichern und weiterverwenden. |
| Quelle | Auftrag 003 §5 G; [Produktvision](../01-initiation/product-vision.md); [SZ17](use-cases.md#sz17) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Must have; C: Must have |
| Abhängigkeiten | [FR-056](functional-requirements.md#fr-056); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02); weitere offene Registerfragen: O04 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-FR-057](acceptance-criteria.md#ac-fr-057); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R2; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-058

| Feld | Inhalt |
| --- | --- |
| ID | FR-058 |
| Titel | Datenimport mit Vorschau und Bestätigung |
| Beschreibung | Unterstützte gültige Exporte prüfen und den vorgesehenen Umfang nach Vorschau ausdrücklich wiederherstellen lassen; unbekannte Versionen zurückweisen. |
| Begründung | Gesicherte Daten kontrolliert zurückholen. |
| Quelle | Auftrag 003 §5 G; [Produktvision](../01-initiation/product-vision.md); [SZ17](use-cases.md#sz17) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Must have; C: Must have |
| Abhängigkeiten | [FR-057](functional-requirements.md#fr-057); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02), [DP-O14](decision-proposals.md#dp-o14); weitere offene Registerfragen: O04 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-FR-058](acceptance-criteria.md#ac-fr-058); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R2; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |

### FR-059

| Feld | Inhalt |
| --- | --- |
| ID | FR-059 |
| Titel | Persönliche Daten löschen |
| Beschreibung | Gesamte persönliche Daten nach ausdrücklicher Bestätigung entfernen; produktseitigen Grundkatalog und externe Exportdateien klar abgrenzen. |
| Begründung | Kontrolle über eigene Angaben behalten. |
| Quelle | Auftrag 003 §5 G; [Produktvision](../01-initiation/product-vision.md); [SZ17](use-cases.md#sz17), [SZ19](use-cases.md#sz19) |
| Priorität (vorläufig) | Vision: Must have; A: Won't have in der betrachteten Version; B: Must have; C: Must have |
| Abhängigkeiten | [FR-056](functional-requirements.md#fr-056); Entscheidungsvorlagen: [DP-O02](decision-proposals.md#dp-o02); weitere offene Registerfragen: O04 ([Register](../decisions/open-decisions.md)) |
| Akzeptanzkriterien | [AC-FR-059](acceptance-criteria.md#ac-fr-059); zukünftige Prüfgrundlage, nicht ausgeführt |
| Release-Zuordnung (Vorschlag) | R2; Variante und Freigabe bestimmen den Umfang |
| Status | Fachliche Anforderungsbasis und C-MVP-Zugehörigkeit durch Auftrag 004 angenommen (D015); Detailregeln/Implementierung nicht automatisch freigegeben |
