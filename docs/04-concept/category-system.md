# Kategorien- und Interessentaxonomie

Stand: 2026-12-03 · CON-001 / Auftrag 004 · **Fachlicher Vorschlag zur Prüfung**, keine Implementierungsfreigabe.

Die Produktbeschlüsse D014–D019 sind verbindliche Grundlage. Die hier neu ausgearbeiteten Detailregeln, Werte und Taxonomie sind noch nicht fachlich freigegeben (R12). Der MVP bleibt bei 37 FR und 18 NFR; Erweiterungsmodelle begründen keinen zusätzlichen Umfang.

## Taxonomievorschlag

Die folgenden neun Wurzeln stammen aus der Produktvision. Namen und die hier ergänzten Unterbereiche sind eine verständliche **Taxonomie zur Abnahme**, keine endgültig entschiedene Inhaltsstruktur. Zwei Ebenen begrenzen den Pflegeaufwand; eigene Kategorien und ein Taxonomieeditor (FR-053) bleiben außerhalb des C-Must-Kerns.

| ID | Lebensbereich |
| --- | --- |
| CAT-001 | Sport und Bewegung |
| CAT-002 | Natur und Aufenthalt draußen |
| CAT-003 | Genuss und Lebensqualität |
| CAT-004 | Kreativität und Handwerk |
| CAT-005 | Wissen und persönliche Entwicklung |
| CAT-006 | Mobilität und Entdeckungen |
| CAT-007 | Kultur und Unterhaltung |
| CAT-008 | Zwischenmenschliches |
| CAT-009 | Erholung |

| ID | Unterbereich | Eltern-ID |
| --- | --- | --- |
| CAT-101 | Bewegungsformen | CAT-001 |
| CAT-201 | Naturbeobachtung | CAT-002 |
| CAT-301 | Zubereiten und Genießen | CAT-003 |
| CAT-401 | Bild und Gestaltung | CAT-004 |
| CAT-501 | Entdecken und Lernen | CAT-005 |
| CAT-601 | Unterwegs entdecken | CAT-006 |
| CAT-701 | Spiel und Kultur | CAT-007 |
| CAT-801 | Gemeinsamkeit | CAT-008 |
| CAT-901 | Ruhe | CAT-009 |

## Regeln der Zuordnung

Eine konkrete Aktivität besitzt mindestens eine Kategorie und kann mehreren Wurzeln/Unterbereichen angehören. Unterkategorie impliziert ihre Vorfahren für Regelprüfungen, ohne doppelte Kandidaten zu erzeugen. Eine Eltern-ID darf nicht zyklisch sein; Umbenennen erhält die ID. Ein späterer Kategorienwechsel führt bei betroffenen bestehenden Planungen zu Prüfbedarf.

Ein Ausschluss einer Wurzel gilt auch für alle Unterkategorien. Bei Mehrfachzuordnung gilt der Vorschlag **jede gesperrte Zuordnung sperrt die Aktivität insgesamt**. RA-008 gehört Kreativität und Wissen an; an einem Tag mit deaktiviertem Wissen wird sie nicht durch Kreativität oder Favorit wieder zulässig. Keine Umkategorisierung allein zum Umgehen eines Ausschlusses.

## Unterschiedliche persönliche Aktionen

| Aktion | Wirkung im Konzept | C-Kern |
| --- | --- | --- |
| Interesse auswählen | Weicher Themenbezug, ohne harte Eignung oder tägliche Routine | Basis FR-008/012 ja |
| Favorisieren | Konkrete Aktivität markieren/wiederfinden; kein Eignungsnachweis | FR-005 ja, R2 |
| Aktivität ausschließen | Harte persönliche Sperre mit sichtbarer Geltung | FR-006 ja |
| Kategorie für Zieltag deaktivieren | Harte Sperre einschließlich Nachfahren und Mehrfachzuordnungen | FR-033 ja |
| Zeitlich begrenzten Ausschluss setzen | Konkreten gültigen Wochen-/Tages-/Slotbezug speichern; kein Serienautomatismus | Im Rahmen vorhandener Kernvorgaben ja |
| Kategorie in Navigation ausblenden | Nur Darstellung, keine heimliche harte Sperre | Als allgemeine Kategorieverwaltung später FR-053; Gegenprobe grenzt Semantik ab |
| Eigene Kategorie anlegen | Neue persönliche Kategorie ohne Änderung des Grundkatalogs | Später FR-053 |
| Kein Interesse angeben | Keine positive Vorliebe, ohne automatischen Ausschluss | Basis ja |

Globale Aktivitätsausschlüsse und Tages-Kategoriesperren wirken gemeinsam. Temporäre Sperren enden mit ihrer expliziten datierten Geltung, nicht aufgrund automatischer Rückschlüsse. Frühere Pläne werden durch Ablauf einer Sperre weder gelöscht noch ergänzt.

## Abgrenzung Interesse / Aktivität

Fotografie ist ein Thema, Fotospaziergang eine konkrete Handlung. Ein Interesse kann mehreren Kategorien zugeordnet sein; es ist keine verdeckte Aktivitätskopie. Tätigkeit gern tun, Ergebnis wünschen, attraktive Vorstellung und Neugier bleiben langfristig unterscheidbar, sind aber kein erforderlicher umfangreicher Onboarding-Fragebogen im MVP.

Nachweise: [SZ07/SZ21](../03-requirements/use-cases.md) · [BR-004/005](recommendation-rules.md) · [TC-015/016/059/060](functional-test-cases.md) · [CQ-001](open-concept-questions.md#cq-001).
