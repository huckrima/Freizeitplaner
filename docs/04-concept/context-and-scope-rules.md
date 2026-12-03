# Kontext und Geltungsbereiche

Stand: 2026-12-03 · CON-001 / Auftrag 004 · **Fachlicher Vorschlag zur Prüfung**, keine Implementierungsfreigabe.

Die Produktbeschlüsse D014–D019 sind verbindliche Grundlage. Die hier neu ausgearbeiteten Detailregeln, Werte und Taxonomie sind noch nicht fachlich freigegeben (R12). Der MVP bleibt bei 37 FR und 18 NFR; Erweiterungsmodelle begründen keinen zusätzlichen Umfang.

## Anwendbare Einstellungen

| Bereich | Anwendbarkeit | Beispiele |
| --- | --- | --- |
| Global | Bei allen persönlichen Auswahlen und Zielplanungen | Ausrüstungsbestand, globaler Ausschluss, persönliche Einzelgrenze |
| Spontane Auswahl | Nur diese aktuelle Anfrage/Sitzung | 45 Minuten, jetzt innen, aktuelles Budgetlimit |
| Woche | Planung innerhalb der konkreten datierten Woche | Wochenbezogene Kategoriesperre |
| Tag | Planung/Auswahl für konkretes Datum | Heute keine Lernaktivitäten |
| Slot | Nur konkreter Zielslot | Verfügbarkeit und gewählter Zeitblock |
| Aktivitätsspezifisch | Nur diese Aktivitäts-ID im jeweils geltenden Zeitraum | Studioblock bevorzugt 10–14 Uhr |

Spontan: global + aktuelle Sitzung + anwendbare Aktivitätsvorgaben. Planung: global + Zielwoche + Zieltag + Zielslot + anwendbare Aktivitätsvorgaben. Beim Übergang aus spontaner Auswahl werden Sitzungswerte nur dann zu Zielvorgaben, wenn ausdrücklich übernommen und für den Zieldatumskontext bestätigt; nicht automatisch.

## Priorität

1. Strukturelle Gültigkeit und sachliche notwendige Voraussetzungen gelten immer.
2. Alle anwendbaren harten persönlichen Vorgaben gelten gemeinsam: Zahlenobergrenzen werden geschnitten, erlaubte Mengen geschnitten, Ausschlüsse vereinigt.
3. Unbekannte notwendige Fakten bleiben ungeklärt. Ein anderer Scope darf sie nicht als wahr behandeln.
4. Weiche Vorgaben werden erst danach erläutert. Bei derselben Dimension gilt der spezifischste **anwendbare weiche** Wunsch: Aktivität vor Slot vor Tag vor Woche vor Sitzung vor global. Eine in Planung unanwendbare Sitzung wird dabei übersprungen.
5. Mehrere gleich spezifische weiche Wünsche ohne eindeutige Auflösung werden gemeinsam als abweichend/konkurrierend gezeigt; keine verdeckte harte Entscheidung.

Eine spezifischere harte Grenze kann eine globale Grenze verschärfen, aber nicht lockern. Global 0 EUR plus Tag 5 EUR bleibt 0 EUR. Aufheben/Ändern erfolgt ausdrücklich am Ursprung mit sichtbarer Wirkung. Global zwingend innen plus Tag zwingend nur außen ergibt widersprüchliche Eingaben; kein Kandidat wird durch Auswahl eines Scopes „gerettet“.

## Fakten gegenüber Wünschen

Ausrüstung vorhanden ist eine bestätigte persönliche Aussage, keine Vorliebe. Ein neuer bestätigter Bestandsstand ersetzt seinen alten Revisionsstand; zwei gleichzeitig gültige widersprüchliche Angaben verlangen Klärung. Fehlende Aussagen sind unbekannt. Aktivitätsbedarf selbst bleibt von Besitz getrennt.

Eine Zeitpräferenz belegt weder Öffnungszeiten noch Auslastung. Eine aktive weiche Außenpräferenz ist kein zwingender Wetterfilter. Ein inaktiver Filter belegt keine Eignung, er prüft nur diese persönliche Grenze nicht.

## Änderungen und Rückwirkung

Vor Bestätigung wird die Geltung genannt und eine Auswirkung auf vorhandene Einträge kenntlich gemacht. Neue Auswahlergebnisse werden aktuell ermittelt; bestehende Einträge bleiben im bisherigen Stand mit Prüfbedarf. Rücknahme eines Entwurfs ändert weder globale Werte noch den Plan.

Gespeicherte Einzelgrenzen sind Bestandteil vorhandener Kernvorgaben. Ein Editor für benannte Standardfiltersätze (FR-055) bleibt später. Ebenso entstehen aus diesem Scope-Modell keine wiederkehrenden Ereignisse oder automatischen Datumsüberträge.

[Entscheidungstabellen DT-05](constraint-decision-tables.md) · [BR-003/012–016/024](recommendation-rules.md) · [TC-020–027/046/049](functional-test-cases.md).
