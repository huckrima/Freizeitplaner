# Fachliche Prüffälle und dokumentierte Trockenprüfung

Stand: 2026-12-03 · CON-001 / Auftrag 004 · **Fachlicher Vorschlag zur Prüfung**, keine Implementierungsfreigabe.

Die Produktbeschlüsse D014–D019 sind verbindliche Grundlage. Die hier neu ausgearbeiteten Detailregeln, Werte und Taxonomie sind noch nicht fachlich freigegeben (R12). Der MVP bleibt bei 37 FR und 18 NFR; Erweiterungsmodelle begründen keinen zusätzlichen Umfang.

## Methode und tatsächliche Durchführung

Am 2026-12-03 wurden die unten aufgeführten **70 Fälle fachlich anhand der schriftlichen Regeln und REF-0.1 nachvollzogen**. Durchführung: Work / KI-Unterstützung; keine unabhängige menschliche Zweitprüfung. Pro Fall wurden die definierten Eingaben mit den genannten BR-Regeln abgeglichen und das erwartete Ergebnis samt konkreter Herleitung notiert. Dies ist eine dokumentierte fachliche Trockenprüfung, keine ausgeführte Anwendung, implementierte Empfehlungsfunktion oder automatisierter Softwaretest.

Die Spalte „Herleitung / beobachteter fachlicher Befund“ dokumentiert den tatsächlich vorgenommenen Abgleich. Ein übereinstimmender Befund bedeutet Konsistenz des vorgeschlagenen Modells mit dem synthetischen Fall, keine empirische Nutzer- oder Sicherheitsvalidierung. Importfälle prüfen schriftliche Objektannahmen, keine eingelesenen Austauschdateien. Zufallsfälle prüfen zulässige Mengen, keine tatsächlichen Ziehungen oder statistische Verteilung.

## Testbasis

[Referenzkatalog und PF-01](reference-activities.md), [BR-001–026](recommendation-rules.md), [Entscheidungstabellen](constraint-decision-tables.md), [Planungszustände](planning-state-model.md). Nicht genannte Werte erben PF-01; Planfälle benötigen ausdrücklich am Ziel bestätigte Fakten. Falländerungen ersetzen ihren alten Fixturewert. Neue Varianten in TC-069/070 sind lokale synthetische Gegenproben, keine Änderung des Basiskatalogs.

## Ergebnisübersicht

70 von 70 Fällen wurden im vorgeschlagenen schriftlichen Regelstand fachlich nachvollzogen; keine ungelöste interne Ergebnisabweichung in diesen Fällen. Alle 30 Referenzaktivitäten und alle 26 BR-IDs werden mindestens einmal verwendet. Die fachliche Freigabe und unabhängige Prüfung stehen aus. Keine Aussage zu tatsächlich gemessener Performance, Bedienbarkeit, Zufallsqualität, Datenwiederherstellung oder Normkonformität.

## TC-001

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | PF-01 unverändert. |
| Regeln | BR-007,BR-008,BR-009,BR-015 |
| Erwartetes Ergebnis | Nach Angaben passend. |
| Herleitung / beobachteter fachlicher Befund | 20 Minuten, erforderliche 0 EUR und bestätigter fehlender Materialbedarf erfüllen alle im Fixture notwendigen Bedingungen. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-002

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-023 |
| Ausgangslage / Eingaben | PF-01; optionaler Zusatz 4 EUR nicht gewählt. |
| Regeln | BR-008,BR-015 |
| Erwartetes Ergebnis | Nach Angaben passend; optionalen Zusatz getrennt zeigen. |
| Herleitung / beobachteter fachlicher Befund | 15 Minuten und erforderliche 0 EUR passen. Die tatsächlich verzichtbaren 4 EUR sind keine notwendige Ausgabe. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-003

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-003 |
| Ausgangslage / Eingaben | PF-01, verfügbare Zeit 120 Minuten. |
| Regeln | BR-008,BR-015 |
| Erwartetes Ergebnis | Nach Angaben nicht passend: Kosten. |
| Herleitung / beobachteter fachlicher Befund | 60+0+10+0=70 Minuten passen zeitlich, aber notwendige 5 EUR überschreiten das harte 0-EUR-Budget. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-004

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-004 |
| Ausgangslage / Eingaben | PF-01. |
| Regeln | BR-008,BR-015 |
| Erwartetes Ergebnis | Noch zu klären: erforderliche Kosten. |
| Herleitung / beobachteter fachlicher Befund | Die bestätigten 30 Minuten reichen; unbekannte Gesamtkosten bestätigen keine kostenlose Durchführung. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-005

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-005 |
| Ausgangslage / Eingaben | PF-01. |
| Regeln | BR-007,BR-015 |
| Erwartetes Ergebnis | Noch zu klären: Hauptdauer. |
| Herleitung / beobachteter fachlicher Befund | Unbekanntes Minimum und unbekannte empfohlene Dauer ergeben keinen belegbaren Gesamtzeitblock. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-006

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-006 |
| Ausgangslage / Eingaben | PF-01 mit genau 60 Minuten. |
| Regeln | BR-007,BR-015 |
| Erwartetes Ergebnis | Nach Angaben passend. |
| Herleitung / beobachteter fachlicher Befund | 30 Hauptzeit +20 Vorbereitung +0 Weg +10 Nachbereitung =60; Papier und Stift vorhanden, Kosten 0. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-007

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-006 |
| Ausgangslage / Eingaben | PF-01, Zeit 59 Minuten. |
| Regeln | BR-007,BR-015 |
| Erwartetes Ergebnis | Nach Angaben nicht passend: Gesamtzeit. |
| Herleitung / beobachteter fachlicher Befund | Die notwendige Gesamtzeit 60 wird nicht auf Hauptzeit 30 verkürzt und überschreitet 59. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-008

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-002 |
| Ausgangslage / Eingaben | PF-01. |
| Regeln | BR-006,BR-007,BR-009 |
| Erwartetes Ergebnis | Nach Angaben passend. |
| Herleitung / beobachteter fachlicher Befund | 30+5+0+5=40; Papier UND Stift beide vorhanden, erforderliche Kosten 0. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-009

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-018 |
| Ausgangslage / Eingaben | PF-01. |
| Regeln | BR-009,BR-015 |
| Erwartetes Ergebnis | Nach Angaben nicht passend: Material. |
| Herleitung / beobachteter fachlicher Befund | 35 Minuten reichen, aber notwendige Pinsel UND Farbe sind beide bestätigt nicht vorhanden. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-010

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-019 |
| Ausgangslage / Eingaben | PF-01. |
| Regeln | BR-009,BR-015 |
| Erwartetes Ergebnis | Noch zu klären: Materialbedarf. |
| Herleitung / beobachteter fachlicher Befund | Unbekannte Anforderungsliste ist keine bestätigte leere Liste; 20 Minuten und 0 EUR genügen allein nicht. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-011

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-013 |
| Ausgangslage / Eingaben | PF-01; neue Bestandsrevision EQ-06 unbekannt statt bestätigt fehlend. |
| Regeln | BR-009,BR-015,BR-024 |
| Erwartetes Ergebnis | Noch zu klären: Instrumentbestand. |
| Herleitung / beobachteter fachlicher Befund | Die neue unbekannte Aussage ersetzt die alte; es besteht kein gleichzeitig behauptetes Fehlen. Notwendiger Besitz ist ungeklärt. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-012

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-028 |
| Ausgangslage / Eingaben | PF-01. |
| Regeln | BR-006,BR-009 |
| Erwartetes Ergebnis | Nach Angaben passend. |
| Herleitung / beobachteter fachlicher Befund | Papier vorhanden UND (Stift vorhanden ODER Bleistift fehlt) ergibt erfüllt. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-013

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-028 |
| Ausgangslage / Eingaben | PF-01; EQ-02 fehlt, EQ-16 fehlt, Papier vorhanden. |
| Regeln | BR-006,BR-009 |
| Erwartetes Ergebnis | Nach Angaben nicht passend. |
| Herleitung / beobachteter fachlicher Befund | Beide erlaubten Zeichenmittel fehlen bestätigt, daher ist die notwendige Alternativgruppe verletzt. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-014

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-028 |
| Ausgangslage / Eingaben | PF-01; EQ-02 fehlt, EQ-16 unbekannt, Papier vorhanden. |
| Regeln | BR-006,BR-009 |
| Erwartetes Ergebnis | Noch zu klären. |
| Herleitung / beobachteter fachlicher Befund | Fehlend ODER unbekannt ergibt unbekannt; vorhandenes Papier allein reicht nicht. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-015

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-008 |
| Ausgangslage / Eingaben | PF-01 als Zielauswahl für Tag mit deaktivierter CAT-005. |
| Regeln | BR-004,BR-005 |
| Erwartetes Ergebnis | Nach Angaben nicht passend: Kategorie. |
| Herleitung / beobachteter fachlicher Befund | Eine von zwei Zuordnungen ist gesperrt. CAT-004 ist kein Ausweichweg um die Wissenssperre. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-016

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-008 |
| Ausgangslage / Eingaben | Wie TC-015, zusätzlich favorisiert und Interesse Kreativität aktiv. |
| Regeln | BR-004,BR-005,BR-014 |
| Erwartetes Ergebnis | Weiterhin nach Angaben nicht passend. |
| Herleitung / beobachteter fachlicher Befund | Positive Markierungen wirken erst nach harten Prüfungen und überstimmen die Tagessperre nicht. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-017

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | PF-01, gleichzeitig Favorit und globaler Aktivitätsausschluss. |
| Regeln | BR-004,BR-014,BR-015 |
| Erwartetes Ergebnis | Nach Angaben nicht passend; Anfrage selbst gültig. |
| Herleitung / beobachteter fachlicher Befund | Favorit plus Ausschluss ist eine zulässige persönliche Wunschlage mit klarer Priorität des Ausschlusses. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-018

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-009 |
| Ausgangslage / Eingaben | PF-01 mit hart innen. |
| Regeln | BR-011,BR-015 |
| Erwartetes Ergebnis | Nach Angaben nicht passend: Umgebung. |
| Herleitung / beobachteter fachlicher Befund | Die Aktivität ist bestätigt außen, der erlaubte Modus ist ausschließlich innen. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-019

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-009 |
| Ausgangslage / Eingaben | PF-01; einzige Umgebungsvorgabe der Anfrage ausdrücklich auf außen geändert. |
| Regeln | BR-011,BR-015 |
| Erwartetes Ergebnis | Nach Angaben passend. |
| Herleitung / beobachteter fachlicher Befund | 30 Minuten, 0 EUR, keine nötige Ausrüstung und bestätigte Außenumgebung erfüllen den geänderten Kontext. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-020

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-020 |
| Ausgangslage / Eingaben | Plan W1, Slot 14–15 Uhr frei; 10–14 Uhr nur weich bevorzugt; übrige PF-01-Fakten gelten am Zieltag bestätigt. |
| Regeln | BR-003,BR-007,BR-012 |
| Erwartetes Ergebnis | Planung möglich, Zeitabweichung sichtbar; erst nach Bestätigung belegen. |
| Herleitung / beobachteter fachlicher Befund | 40+5+10+5=60 Minuten passen in den Slot. Die Uhrzeitvorliebe ist kein harter Ausschluss oder Öffnungsbeleg. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-021

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-020 |
| Ausgangslage / Eingaben | Wie TC-020, aber 10–14 Uhr hart. |
| Regeln | BR-012,BR-015 |
| Erwartetes Ergebnis | Keine neue bestätigte Planung: nicht passend. |
| Herleitung / beobachteter fachlicher Befund | Der gesamte Block 14–15 liegt außerhalb der harten zulässigen Zeit. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-022

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-020 |
| Ausgangslage / Eingaben | Plan W1, Slot 13–14 Uhr; 10–14 Uhr hart; alle anderen Fakten erfüllt. |
| Regeln | BR-007,BR-012,BR-021 |
| Erwartetes Ergebnis | Nach Angaben passend; bestätigte Übernahme zulässig. |
| Herleitung / beobachteter fachlicher Befund | Der notwendige 60-Minuten-Block endet exakt an der erlaubten Endgrenze. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-023

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-020 |
| Ausgangslage / Eingaben | Plan W1, Slot 13:30–14:30 Uhr; 10–14 Uhr hart. |
| Regeln | BR-012,BR-015 |
| Erwartetes Ergebnis | Keine neue bestätigte Planung: nicht passend. |
| Herleitung / beobachteter fachlicher Befund | Der Beginn liegt im Fenster, das Ende 14:30 jedoch nicht; ein teilweise passender Block genügt nicht. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-024

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-003 |
| Ausgangslage / Eingaben | Zeit 120; globale harte Budgetgrenze 0 EUR, Tagesgrenze 5 EUR; übriger Zielkontext bestätigt. |
| Regeln | BR-008,BR-013 |
| Erwartetes Ergebnis | Nach Angaben nicht passend. |
| Herleitung / beobachteter fachlicher Befund | Die Schnittmenge der Obergrenzen bleibt 0 EUR; der spezifischere Tag darf sie nicht auf 5 lockern. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-025

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-003 |
| Ausgangslage / Eingaben | Zeit 120; global 5 EUR, Tag 0 EUR hart. |
| Regeln | BR-008,BR-013 |
| Erwartetes Ergebnis | Nach Angaben nicht passend. |
| Herleitung / beobachteter fachlicher Befund | Auch in umgekehrter Scoperichtung ist die strengere wirksame Grenze 0 EUR. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-026

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-009 |
| Ausgangslage / Eingaben | Global ausschließlich innen hart, Zieltag ausschließlich außen hart. |
| Regeln | BR-001,BR-006,BR-013 |
| Erwartetes Ergebnis | Ungültige/widersprüchliche Anfrage; keine normale Nulltrefferausgabe. |
| Herleitung / beobachteter fachlicher Befund | Die erlaubte Umgebungsmenge ist leer. Es wird kein Scope ausgewählt, um den Konflikt zu verschweigen. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-027

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | PF-01, aktive Budgetgrenze -1 EUR. |
| Regeln | BR-001,BR-008 |
| Erwartetes Ergebnis | Ungültige Eingabe; keine Kandidatenauswahl. |
| Herleitung / beobachteter fachlicher Befund | Ein negatives maximales Budget ist kein gültiger Grenzwert; nicht still auf 0 korrigieren. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-028

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-021 |
| Ausgangslage / Eingaben | PF-01, Anmeldung nicht geklärt. |
| Regeln | BR-010,BR-015 |
| Erwartetes Ergebnis | Noch zu klären. |
| Herleitung / beobachteter fachlicher Befund | Notwendige Anmeldung und spontane Durchführbarkeit sind unbekannt, nicht automatisch erfüllt. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-029

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-022 |
| Ausgangslage / Eingaben | PF-01 mit spontaner Durchführung jetzt zwingend. |
| Regeln | BR-010,BR-015 |
| Erwartetes Ergebnis | Nach Angaben nicht passend. |
| Herleitung / beobachteter fachlicher Befund | Notwendige Vorabvereinbarung ist bestätigt nicht erfolgt; Spontanstatus nein ist eine bekannte Verletzung. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-030

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-026 |
| Ausgangslage / Eingaben | PF-01; Umgebung außen. |
| Regeln | BR-007,BR-015 |
| Erwartetes Ergebnis | Noch zu klären: Wegezeit. |
| Herleitung / beobachteter fachlicher Befund | 30 Minuten Hauptzeit ergeben bei unbekannter notwendiger Wegezeit keine bestätigte Gesamtzeit. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-031

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001,RA-002,RA-023 |
| Ausgangslage / Eingaben | Explizit auf diese drei passenden Kandidaten begrenzt; letzte vorgeschlagene ID RA-002. |
| Regeln | BR-018,BR-019 |
| Erwartetes Ergebnis | Nächste Zufalls-Kandidatenmenge genau RA-001 und RA-023. |
| Herleitung / beobachteter fachlicher Befund | Mindestens zwei zulässige Kandidaten erlauben Weglassen nur der letzten ID. Keine Ziehung durchgeführt; nur die vorgeschriebene Menge nachvollzogen. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-032

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | Einziger aktuell passender Kandidat, zuletzt ebenfalls RA-001. |
| Regeln | BR-018,BR-019 |
| Erwartetes Ergebnis | RA-001 bleibt mit Wiederholungshinweis zulässig. |
| Herleitung / beobachteter fachlicher Befund | Unterdrückung des einzigen Kandidaten würde künstlich null Treffer erzeugen. Keine tatsächliche Ziehung behauptet. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-033

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-003,RA-018 |
| Ausgangslage / Eingaben | Nur diese beiden im Pool; 120 Minuten, Budget 0, fehlender Pinsel/Farbe wie PF-01. |
| Regeln | BR-008,BR-009,BR-017,BR-018 |
| Erwartetes Ergebnis | 0 passend, beide nicht passend; kein Zufall/Fallback. |
| Herleitung / beobachteter fachlicher Befund | RA-003 verletzt Kosten, RA-018 Material. Es werden explizite Änderungen angeboten, keine Grenze gelockert. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-034

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-004,RA-005 |
| Ausgangslage / Eingaben | Nur diese beiden im Pool, PF-01. |
| Regeln | BR-015,BR-017,BR-018 |
| Erwartetes Ergebnis | 0 passend, 2 noch zu klären; Anfrage gültig. |
| Herleitung / beobachteter fachlicher Befund | Kosten bzw. Dauer ungeklärt. Das ist weder Eingabefehler noch ein sicher passender Zufallspool. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-035

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-003 |
| Ausgangslage / Eingaben | 120 Minuten; Budgetfilter ausdrücklich inaktiv, innen und übrige Bedingungen erfüllt. |
| Regeln | BR-008,BR-016 |
| Erwartetes Ergebnis | Nach Angaben passend, bekannte erforderliche 5 EUR anzeigen. |
| Herleitung / beobachteter fachlicher Befund | Es besteht keine aktive Budgetgrenze; die bekannte Ausgabe bleibt sichtbar und wird nicht als kostenlos bezeichnet. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-036

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-004 |
| Ausgangslage / Eingaben | PF-01, Budgetfilter inaktiv. |
| Regeln | BR-008,BR-015,BR-016 |
| Erwartetes Ergebnis | Noch zu klären. |
| Herleitung / beobachteter fachlicher Befund | Die fehlende persönliche Grenze ersetzt nicht den ungeklärten notwendigen Kostenfakt. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-037

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-027 |
| Ausgangslage / Eingaben | 30 Minuten verfügbar; keine ausdrückliche Hauptdauerwahl. |
| Regeln | BR-007,BR-015 |
| Erwartetes Ergebnis | Nach Angaben nicht passend. |
| Herleitung / beobachteter fachlicher Befund | Standard ist empfohlene Hauptdauer 40, nicht automatisch Minimum 20. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-038

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-027 |
| Ausgangslage / Eingaben | 30 Minuten verfügbar; Hauptdauer ausdrücklich 20 gewählt. |
| Regeln | BR-007,BR-015 |
| Erwartetes Ergebnis | Nach Angaben passend. |
| Herleitung / beobachteter fachlicher Befund | 20 erreicht das bekannte Minimum; alle Nebenzeiten sind bestätigt 0. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-039

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-027 |
| Ausgangslage / Eingaben | Hauptdauer ausdrücklich 15 gewählt, Minimum bekannt 20. |
| Regeln | BR-001,BR-007 |
| Erwartetes Ergebnis | Ungültige Dauerwahl, keine Übernahme. |
| Herleitung / beobachteter fachlicher Befund | Die Benutzerwahl unterschreitet eine notwendige bekannte Grenze; nicht automatisch auf 20 ändern. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-040

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-007 |
| Ausgangslage / Eingaben | Plan W1, freier Slot 10–11 Uhr, übrige Voraussetzungen am Ziel bestätigt. |
| Regeln | BR-007,BR-020,BR-021 |
| Erwartetes Ergebnis | Übernahme zurückweisen; Slot bleibt frei. |
| Herleitung / beobachteter fachlicher Befund | 75 Minuten Gesamtzeit überschreiten 60. Es wird kein abgeschnittener Eintrag erzeugt. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-041

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-006 |
| Ausgangslage / Eingaben | Plan W1, freier Slot 10–11 Uhr, alle Zielvoraussetzungen erfüllt, Übernahme bestätigt. |
| Regeln | BR-020,BR-021 |
| Erwartetes Ergebnis | Slot belegt, Eintrag eingeplant geprüft. |
| Herleitung / beobachteter fachlicher Befund | Genau 60 Minuten Gesamtblock liegen vollständig im Slot; Änderung erfolgt nach Bestätigung. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-042

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | Tag W1 mit zwei freien Slots 10–11 und 11–12 Uhr. |
| Regeln | BR-001,BR-021 |
| Erwartetes Ergebnis | Slotstruktur gültig. |
| Herleitung / beobachteter fachlicher Befund | Gemeinsamer End-/Startpunkt ist keine positive zeitliche Überschneidung. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-043

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | Bestehender Slot 10–11 Uhr; neuen Slot 10:30–11:30 Uhr anlegen. |
| Regeln | BR-001,BR-020,BR-021 |
| Erwartetes Ergebnis | Neue Slotänderung zurückweisen; alter Stand unverändert. |
| Herleitung / beobachteter fachlicher Befund | Die Intervalle überschneiden sich 30 Minuten; strukturelle Gültigkeit kann nicht weich übergangen werden. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-044

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | Slot 10–11 Uhr bewusst frei; Aktivität sonst passend. |
| Regeln | BR-022 |
| Erwartetes Ergebnis | Keine automatische Empfehlung/Belegung; direkte Übernahme erst nach separater Freigabe. |
| Herleitung / beobachteter fachlicher Befund | Die bewusste Freihaltung wird nicht durch einen verfügbaren passenden Kandidaten aufgehoben. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-045

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | Slot nicht verfügbar; Aktivität favorisiert; direkte Übernahme versucht. |
| Regeln | BR-004,BR-020,BR-022 |
| Erwartetes Ergebnis | Übernahme zurückweisen, Sperre und bisheriger Plan bleiben. |
| Herleitung / beobachteter fachlicher Befund | Favoritenstatus hebt nicht verfügbare Zeit nicht auf. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-046

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-008 |
| Ausgangslage / Eingaben | Gültig am Montag W1 geplant; Verschieben auf Dienstag mit CAT-005 deaktiviert. |
| Regeln | BR-003,BR-005,BR-020 |
| Erwartetes Ergebnis | Verschieben zurückweisen; Montagseintrag erhalten, Ziel unverändert. |
| Herleitung / beobachteter fachlicher Befund | Zielprüfung ergibt harte Kategoriesperre trotz alter Eignung am Quelltag. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-047

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | Gültiges Verschieben vorbereitet, dann vor Bestätigung abgebrochen. |
| Regeln | BR-020 |
| Erwartetes Ergebnis | Quell- und Zielslot unverändert. |
| Herleitung / beobachteter fachlicher Befund | Ein Änderungsentwurf entfernt keinen alten Eintrag und erzeugt keinen neuen bestätigten. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-048

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | In W1 eingeplant; bestätigter Wechsel zur noch nicht vorhandenen W2, danach Rückkehr. |
| Regeln | BR-023 |
| Erwartetes Ergebnis | W1 bleibt aufbewahrt mit Eintrag; W2 sieben leere Tage und allein aktiv; Rückkehr zeigt W1-Eintrag. |
| Herleitung / beobachteter fachlicher Befund | Aktive Markierung wird gewechselt, keine Einträge kopiert, gelöscht oder auf neue Daten verschoben. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-049

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-002 |
| Ausgangslage / Eingaben | Bestehender geprüfter Eintrag; persönliche Papier-Aussage danach auf fehlt geändert. |
| Regeln | BR-024 |
| Erwartetes Ergebnis | Eintrag bleibt belegt mit Prüfbedarf und Grund. |
| Herleitung / beobachteter fachlicher Befund | Neue harte Verletzung ändert den bestätigten alten Plan nicht still; weitere neue Übernahme wäre unzulässig. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-050

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-002 |
| Ausgangslage / Eingaben | Version 1 mit Gesamtzeit 40 im 60-Minuten-Slot; Quelle Version 2 setzt Hauptminimum/-empfehlung 60 und Nebenzeiten zusammen 10. |
| Regeln | BR-007,BR-024 |
| Erwartetes Ergebnis | Alter Snapshot 40 bleibt mit Prüfbedarf; neuer 70-Minuten-Stand wird nicht automatisch übernommen. |
| Herleitung / beobachteter fachlicher Befund | 70 passt nicht in 60. Version und Zeit des ursprünglichen Eintrags werden nicht verdeckt umgeschrieben. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-051

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-028 |
| Ausgangslage / Eingaben | Eigene Quelle mit geplantem Eintrag und Favorit; Quellenlöschung ausdrücklich bestätigt. |
| Regeln | BR-002,BR-024,BR-025 |
| Erwartetes Ergebnis | Aus aktuellem Pool entfernt; Plan-Snapshot erhalten mit Prüfbedarf; Favoritenbezug als verwaist erkennbar. |
| Herleitung / beobachteter fachlicher Befund | Löschen der Quelle ist keine Genehmigung zur Planlöschung oder zum Erfinden einer Ersatzaktivität. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-052

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | Import I01 mit Planeintrag, dessen Zielslot-ID fehlt. |
| Regeln | BR-021,BR-025 |
| Erwartetes Ergebnis | Import zurückweisen; gesamter alter persönlicher Bestand bleibt. |
| Herleitung / beobachteter fachlicher Befund | Die Pflichtbeziehung ist ungültig. Auch sonst gültige importierte Objekte werden nicht teilweise übernommen. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-053

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | Import I02 mit nicht unterstützter Austauschversion. |
| Regeln | BR-025 |
| Erwartetes Ergebnis | Import zurückweisen; bestehende Daten unverändert. |
| Herleitung / beobachteter fachlicher Befund | Fachliche Kompatibilität ist nicht belegt; keine stille Feldverwerfung oder automatische Konvertierung. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-054

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | Import I03 vollständig: gültige IDs/Beziehungen, sieben Tage je Woche, höchstens eine aktive Woche, vollständige Snapshots; Vorschau und Ersetzen bestätigt. |
| Regeln | BR-023,BR-025 |
| Erwartetes Ergebnis | Persönlichen Umfang vollständig ersetzen, nicht zusammenführen; Grundkatalog bleibt. |
| Herleitung / beobachteter fachlicher Befund | Alle expliziten fachlichen Vorbedingungen sind erfüllt. Keine technische Datei eingelesen: I03 ist eine definierte synthetische Importannahme. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-055

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | Gültige Vorschau I04 wie I03, dann Abbruch. |
| Regeln | BR-020,BR-025 |
| Erwartetes Ergebnis | Identischer bisheriger persönlicher Bestand. |
| Herleitung / beobachteter fachlicher Befund | Vorschau ist keine Bestätigung, auch eine gültige Vorlage berechtigt noch nicht zum Ersetzen. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-056

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-028 |
| Ausgangslage / Eingaben | Alle persönlichen Daten löschen bestätigt; separater zuvor heruntergeladener Export vorhanden. |
| Regeln | BR-025 |
| Erwartetes Ergebnis | Eigene Quelle/Plan/Markierungen und persönliche Wochen entfernt; Grundkatalog und externe Exportdatei nicht als mitgelöscht ausgeben. |
| Herleitung / beobachteter fachlicher Befund | Die Löschgrenze umfasst bestätigte persönliche Anwendungsdaten, nicht die außerhalb liegende Datei. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-057

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001 |
| Ausgangslage / Eingaben | Katalogupdate entfernt ID einer bereits geplanten Aktivität; Plan-Snapshot vollständig. |
| Regeln | BR-002,BR-024,BR-025 |
| Erwartetes Ergebnis | Historischer Eintrag mit Prüfbedarf bleibt; ID nicht mehr als aktuelle Katalogidee auswählbar. |
| Herleitung / beobachteter fachlicher Befund | Ein erhaltener Snapshot ist kein gültiger aktueller Katalogkandidat und wird nicht automatisch zur eigenen Aktivität. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-058

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-029 |
| Ausgangslage / Eingaben | PF-01 mit außen; Tageslicht unbekannt, kein spezieller Tageslichtfilter aktiv. |
| Regeln | BR-010,BR-015,BR-016 |
| Erwartetes Ergebnis | Noch zu klären. |
| Herleitung / beobachteter fachlicher Befund | Die konkret notwendige Tageslichtbestätigung bleibt als generische Voraussetzung offen; kein inaktiver Filter beweist sie. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-059

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-015 |
| Ausgangslage / Eingaben | PF-01; CAT-003 hart deaktiviert; zusätzliche Gegenprobe Aktivität auf CAT-301-Unterkategorie zuordnen. |
| Regeln | BR-004,BR-005 |
| Erwartetes Ergebnis | Nach Angaben nicht passend in beiden Zuordnungen. |
| Herleitung / beobachteter fachlicher Befund | Die Wurzelsperre gilt direkt und für Nachfahren; bekannte 45 Minuten und 0 EUR heben sie nicht auf. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-060

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-014 |
| Ausgangslage / Eingaben | PF-01; CAT-005 nur in Navigation ausgeblendet, keine fachliche Sperre. |
| Regeln | BR-005,BR-015,BR-026 |
| Erwartetes Ergebnis | Nach Angaben passend im fachlichen Pool. |
| Herleitung / beobachteter fachlicher Befund | 20 Minuten, vorhandenes Buch und 0 EUR passen. Reines Ausblenden ist keine Sperre, aber diese spätere Darstellungsaktion wird dadurch nicht zum C-Kern; keine Freude-/Sicherheitsgarantie. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-061

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-010 |
| Ausgangslage / Eingaben | PF-01 mit ausdrücklich außen. |
| Regeln | BR-007,BR-009,BR-011 |
| Erwartetes Ergebnis | Nach Angaben passend. |
| Herleitung / beobachteter fachlicher Befund | 30+5+10+0=45 Minuten, Kamera vorhanden und erforderliche 0 EUR; im synthetischen Fixture keine weiteren Voraussetzungen. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-062

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-011 |
| Ausgangslage / Eingaben | PF-01 mit außen. |
| Regeln | BR-009,BR-015 |
| Erwartetes Ergebnis | Nach Angaben nicht passend. |
| Herleitung / beobachteter fachlicher Befund | 45+5+0+5=55 Minuten reichen, aber notwendiges Fahrrad fehlt bestätigt. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-063

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-012 |
| Ausgangslage / Eingaben | PF-01. |
| Regeln | BR-007,BR-009 |
| Erwartetes Ergebnis | Nach Angaben passend. |
| Herleitung / beobachteter fachlicher Befund | 20+5+0+0=25 Minuten, Matte vorhanden und Kosten 0 erfüllen das Fixture. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-064

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-016 |
| Ausgangslage / Eingaben | PF-01; Budget ausdrücklich auf 8 EUR geändert, optionale 2 EUR nicht gewählt. |
| Regeln | BR-008,BR-015 |
| Erwartetes Ergebnis | Nach Angaben passend. |
| Herleitung / beobachteter fachlicher Befund | 50 Minuten, notwendige Gesamtsumme 8 EUR und vorhandene Zutaten/Topf passen; optionale Ausgaben nicht heimlich addieren oder aus Pflichtkosten ausgliedern. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-065

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-017 |
| Ausgangslage / Eingaben | PF-01; zweite Person unbekannt. |
| Regeln | BR-010,BR-015 |
| Erwartetes Ergebnis | Noch zu klären. |
| Herleitung / beobachteter fachlicher Befund | 30 Minuten, Karten und 0 EUR sind geklärt; notwendige Begleitung bleibt unbekannt, obwohl kein spezialisierter Personenanzahlfilter zum C-Kern gehört. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-066

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-024 |
| Ausgangslage / Eingaben | PF-01; Kontaktperson wie Fixture bestätigt verfügbar. |
| Regeln | BR-009,BR-010,BR-015 |
| Erwartetes Ergebnis | Nach Angaben passend. |
| Herleitung / beobachteter fachlicher Befund | 30 Minuten, Gerät vorhanden, 0 EUR und bestätigte Kontaktperson erfüllen die notwendigen Bedingungen. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-067

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-025 |
| Ausgangslage / Eingaben | PF-01 mit außen. |
| Regeln | BR-009,BR-015 |
| Erwartetes Ergebnis | Nach Angaben nicht passend. |
| Herleitung / beobachteter fachlicher Befund | 25 Minuten und 0 EUR reichen, notwendiger Ball fehlt jedoch bestätigt. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-068

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-030 |
| Ausgangslage / Eingaben | PF-01 als Zielplanung; Öffnung am Zieltag unbekannt. |
| Regeln | BR-003,BR-010,BR-015 |
| Erwartetes Ergebnis | Noch zu klären; keine neue bestätigte Planung. |
| Herleitung / beobachteter fachlicher Befund | 40 Minuten passen, aber der notwendige Zugang ist ungeklärt. Keine Anbieteröffnung oder technische Integration wird erfunden. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-069

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-019 |
| Ausgangslage / Eingaben | Synthetische Gegenvariante Version 2: erforderliche Kosten bestätigt 5 EUR, Materialbedarf weiterhin unbekannt; PF-01. |
| Regeln | BR-008,BR-015 |
| Erwartetes Ergebnis | Nach Angaben nicht passend; Materialunklarheit zusätzlich nennen. |
| Herleitung / beobachteter fachlicher Befund | Bekannte Budgetverletzung gewinnt bei gültiger Anfrage gegenüber weiterem unknown; Zustand wird nicht nur noch zu klären. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## TC-070

| Feld | Dokumentierter Abgleich |
| --- | --- |
| Referenzaktivitäten | RA-001,RA-002,RA-004 |
| Ausgangslage / Eingaben | Pool nur diese drei; Gegenvariante RA-002 empfohlen 10 unter Minimum 30, übrige PF-01. |
| Regeln | BR-001,BR-002,BR-015 |
| Erwartetes Ergebnis | RA-002 separat als defekter Katalogeintrag zurückstellen; RA-001 passend, RA-004 noch zu klären. |
| Herleitung / beobachteter fachlicher Befund | Lokaler Strukturfehler im Katalog ist kein global ungültiger Anfragekontext. Die zwei gültigen Einträge werden unabhängig geprüft. |
| Methode / Ergebnis | Schriftlicher fachlicher Abgleich durch Work / KI-Unterstützung; im vorgeschlagenen Regelstand nachvollzogen, kein Softwaretest. |

## Grenzen und Übertragung auf spätere Prüfungen

Die zugrunde gelegten Werte sind absichtlich synthetisch und geschlossen; reale Aktivitäten können weitere Bedingungen haben. Fachlich passend ist keine Garantie für tatsächliche Freude, reale Öffnung oder allgemeine Eignung. Offene Festlegungen aus [CQ-001–010](open-concept-questions.md) können nach Freigabe einzelne Erwartungen ändern und müssen dann nachvollziehbar fortgeschrieben werden.

Für spätere Umsetzung sind insbesondere reale Speicherausfälle, Wiederherstellung, Tastatur-/Touch-Abläufe, Barrierearmut, Referenzbrowser und Zufallsverfahren separat praktisch zu prüfen. Dokumentprüfungen von IDs und Links sind von diesen fachlichen Fällen getrennt im [Bericht 004](../reports/004-functional-concept.md) dokumentiert.
