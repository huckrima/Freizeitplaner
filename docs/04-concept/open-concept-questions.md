# Fachliche Detailfragen

> **Fortschreibung 22.12.2026:** Die zehn Konzeptvarianten wurden durch delegierte fachliche Prüfung angenommen. Der folgende Text dokumentiert die ursprüngliche Entscheidungsvorlage; maßgeblich für den aktuellen Annahme- und Restfragenstand ist [D022](../decisions/CON-001-acceptance-2026-12-22.md). Keine technische Freigabe.

Stand: 2026-12-03 · CON-001 / Auftrag 004 · **Fachlicher Vorschlag zur Prüfung**, keine Implementierungsfreigabe.

Die Produktbeschlüsse D014–D019 sind verbindliche Grundlage. Die hier neu ausgearbeiteten Detailregeln, Werte und Taxonomie sind noch nicht fachlich freigegeben (R12). Der MVP bleibt bei 37 FR und 18 NFR; Erweiterungsmodelle begründen keinen zusätzlichen Umfang.

## Entscheidungsstand

O01 und O02 sind durch Auftrag 004 entschieden. O05, O06, O08 und O14 sind teilweise entschieden: ihre ausdrücklich vorgegebenen Prinzipien gelten, die hier ausgearbeiteten Detailregeln sind zur Abnahme gestellt. O03/O04/O07/O09–O13 bleiben nach ihrem jeweiligen Gegenstand offen. Keine Detailfrage öffnet den bereits freigegebenen 37-FR-/18-NFR-Scope automatisch.

Die folgenden CQ-IDs machen die gewählte Modellvariante überprüfbar. Die Dokumente verwenden jeweils die genannte **Empfehlung als Vorschlag**, damit die Trockenprüfung eindeutige Erwartungen hat; das ist keine eigenständige Freigabe. Eine alternative Entscheidung erfordert eine kontrollierte Anpassung der betroffenen Regeln/Fälle.

## CQ-001

**Taxonomie · O06 · offen zur Abnahme durch huckrima**

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage / Optionen | Zwei Ebenen mit neun Wurzeln und neun synthetischen Unterbereichen oder zunächst nur Wurzeln? |
| Vor- und Nachteile | Zwei Ebenen erlauben präzisere Zuordnung, erhöhen Inhaltsprüfung; nur Wurzeln sind einfacher, gröber. |
| Empfehlung / Begründung | Zwei Ebenen als begrenzten Referenzvorschlag prüfen; kein persönlicher Editor im C-Kern. |
| Auswirkungen / fehlende Evidenz | CAT-IDs, BR-005, TC-015/059; noch keine Verständlichkeitsprüfung mit Nutzern. |

## CQ-002

**Eintrag pro Slot · O06 · offen zur Abnahme durch huckrima**

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage / Optionen | Höchstens ein aktiver Eintrag pro Slot oder mehrere nicht überlappende Einträge? |
| Vor- und Nachteile | Ein Eintrag reduziert Konfliktfälle, verlangt mehr Slots; mehrere sind flexibler, komplexer. |
| Empfehlung / Begründung | Ein Eintrag pro Slot, Restzeit ohne Automatik; mehrere Tätigkeiten über getrennte Slots. |
| Auswirkungen / fehlende Evidenz | ENT-013/014, BR-021, Planungszustände; keine praktische Bedienprüfung. |

## CQ-003

**Unmittelbare Zufallswiederholung · O05 · offen zur Abnahme durch huckrima**

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage / Optionen | Reiner ungewichteter Zufall oder letzten Kandidaten bei mindestens zwei auslassen? |
| Vor- und Nachteile | Reiner Zufall ist einfacher; Auslassen vermeidet direkte Dopplung, verändert die jeweilige Ziehungsmenge. |
| Empfehlung / Begründung | BR-019 als sichtbare Sitzungsregel, keine Profilbildung oder Gewichtungsformel. |
| Auswirkungen / fehlende Evidenz | TC-031/032; technisches Zufallsverfahren und statistische Tests erst später. |

## CQ-004

**Explizite Hauptdauer · O06 · offen zur Abnahme durch huckrima**

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage / Optionen | Nur empfohlene Dauer oder ausdrückliche Wahl mindestens des bekannten Minimums? |
| Vor- und Nachteile | Fester Wert ist einfacher; explizite Wahl nutzt kürzere Fenster, braucht klare Grenzprüfung. |
| Empfehlung / Begründung | BR-007: Standard Empfehlung, explizite kürzere zulässige Wahl; niemals automatische Kürzung. |
| Auswirkungen / fehlende Evidenz | RA-027, TC-037–039; UI und Umgang mit Teilzielen noch nicht nutzergeprüft. |

## CQ-005

**Woche, Tagesgrenzen und Zeitumstellung · O06/O08 · offen zur Abnahme durch huckrima**

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage / Optionen | Montag–Sonntag und lokale taggleiche Blöcke beibehalten oder zusätzliche Kalenderflexibilität? |
| Vor- und Nachteile | Fester Rahmen begrenzt Umfang; flexible Woche/übernächtige Blöcke erhöhen Sonderfälle. |
| Empfehlung / Begründung | Montag–Sonntag, keine Datums-/Zeitzonenwechsel im MVP. Lokale Zeitumstellungs-Sonderfälle vor technischer Freigabe konkretisieren, nicht still umrechnen. |
| Auswirkungen / fehlende Evidenz | BR-021/023, TC-042/048; konkrete Referenzumgebung fehlt. |

## CQ-006

**Snapshot und Quelländerungen · O04/O06 · offen zur Abnahme durch huckrima**

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage / Optionen | Bestätigten Planstand halten und Prüfbedarf oder automatische Aktualisierung? |
| Vor- und Nachteile | Snapshot schützt Nachvollziehbarkeit, benötigt klaren Datenumfang; automatische Aktualisierung kann unbemerkt Konflikte schaffen. |
| Empfehlung / Begründung | Notwendige fachliche Planangaben erhalten, aktuellen Quellstand nur nach Prüfung/Bestätigung übernehmen. |
| Auswirkungen / fehlende Evidenz | BR-024, TC-049–051/057; technische Versionierung und Speicherformat offen. |

## CQ-007

**Importumfang · O04/O14 · offen zur Abnahme durch huckrima**

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage / Optionen | Vollständiges persönliches Ersetzen nach Vorschau oder zusätzlich Zusammenführen? |
| Vor- und Nachteile | Ersetzen ist klar prüfbar, benötigt Sicherungshinweis; Merge birgt Identitäts-/Versionskonflikte. |
| Empfehlung / Begründung | Nur vollständiges Ersetzen nach Vorschau; ungültig/inkompatibel/abgebrochen lässt Altbestand. |
| Auswirkungen / fehlende Evidenz | BR-025, TC-052–056; Austauschformat und technische Ausfallsicherheit offen. |

## CQ-008

**Qualitätsnachweise · O08 · offen zur Abnahme durch huckrima**

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage / Optionen | Welche Geräte/Browser, Messdatenmengen, Grenzwerte und Barrierefreiheits-Prüfstrategie gelten? |
| Vor- und Nachteile | Enger überprüfbarer Rahmen ist handhabbar; breiter Anspruch erfordert zusätzliche Evidenz. |
| Empfehlung / Begründung | In P05/P06 begründete Referenzumgebung und Prüfstrategie zur Freigabe vorlegen; jetzt keine gemessenen Zusagen. |
| Auswirkungen / fehlende Evidenz | Alle 20 NFR, besonders NFR-003–005/014; keine Referenzgeräte oder Messungen vorhanden. |

## CQ-009

**Überschneidende Scopes · O05/O06/O14 · offen zur Abnahme durch huckrima**

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage / Optionen | Alle harten Vorgaben schneiden oder spezifischste Grenze ersetzen lassen? |
| Vor- und Nachteile | Schnittmenge schützt harte Grenzen, kann Erklärung erfordern; Ersetzen kann unbemerkte Lockerung verursachen. |
| Empfehlung / Begründung | BR-013: schneiden/vereinigen, Lockerung ausdrücklich am Ursprung; weiche Wünsche nach anwendbarer Spezifität. |
| Auswirkungen / fehlende Evidenz | TC-024–026; konkrete Einstellungsführung in P05 zu prüfen. |

## CQ-010

**Unknown bei inaktivem Filter · O05/O14 · offen zur Abnahme durch huckrima**

| Feld | Inhalt |
| --- | --- |
| Entscheidungsfrage / Optionen | Notwendige unbekannte Kosten/Material trotz inaktivem persönlichen Grenzfilter klären oder nur ungeprüft listen? |
| Vor- und Nachteile | Konservative Klärung vermeidet sichere Eignungsbehauptung, kann viele unvollständige Katalogideen aus Zufall nehmen. |
| Empfehlung / Begründung | BR-015/016: ungeklärt getrennt sichtbar, nicht in sicher passender Zufallsmenge; nicht erforderliche spätere Merkmale brauchen keine Datenerhebung. |
| Auswirkungen / fehlende Evidenz | TC-004/010/036/058/065/068; Anteil unvollständiger realer Katalogdaten unbekannt. |

## Weitere sichtbar verbleibende Grenzen

Produktentscheidungen sind keine empirische Marktvalidierung. Tatsächlicher Mehrwert und Einstiegshürden bleiben ungetestet. Keine Implementierungs-, Architektur-, Hosting- oder Lizenzfreigabe. Automatische Wetter-/Öffnungskontexte, erweiterte Interessentypen und Erfahrungsprofil sind spätere getrennte Arbeiten. Persönliche Sonderfälle werden nicht aus privaten Informationen des Projektinhabers abgeleitet.

**Blocker:** Für die Bereitstellung dieses Konzept-PRs keiner nach erfolgreichem GitHub-Rücklesen. Vor einer Umsetzung sind die betroffenen Detailregeln, M04/M05/M06 und offenen technischen/qualitativen Voraussetzungen gesondert zu entscheiden. Nächster empfohlener Auftrag: P05 UX/UI mit Wireframes und interaktivem Prototyp nach fachlicher Annahme, ohne automatischen Start.

[Entscheidungsregister](../decisions/open-decisions.md) · [D013–D021 und R12/R13](../decisions/decision-log.md) · [Bericht 004](../reports/004-functional-concept.md).
