# Zustände von Zeitslots und Planeinträgen

Stand: 2026-12-03 · CON-001 / Auftrag 004 · **Fachlicher Vorschlag zur Prüfung**, keine Implementierungsfreigabe.

Die Produktbeschlüsse D014–D019 sind verbindliche Grundlage. Die hier neu ausgearbeiteten Detailregeln, Werte und Taxonomie sind noch nicht fachlich freigegeben (R12). Der MVP bleibt bei 37 FR und 18 NFR; Erweiterungsmodelle begründen keinen zusätzlichen Umfang.

## Slot: Basis und abgeleiteter Zustand

Basiszustände sind verfügbar, bewusst frei und nicht verfügbar. Belegt ist der abgeleitete sichtbare Zustand eines verfügbaren Slots mit aktivem Eintrag. Ein Eintrag mit Prüfbedarf belegt seinen bisherigen Slot weiterhin. Ein Änderungsentwurf verändert keine bestätigten Zustände.

```mermaid
stateDiagram-v2
    [*] --> Verfuegbar
    Verfuegbar --> BewusstFrei: ausdruecklich schuetzen
    BewusstFrei --> Verfuegbar: ausdruecklich freigeben
    Verfuegbar --> NichtVerfuegbar: ausdruecklich sperren
    NichtVerfuegbar --> Verfuegbar: ausdruecklich freigeben
    Verfuegbar --> Belegt: gueltige Uebernahme bestaetigen
    Belegt --> Verfuegbar: Eintrag ausdruecklich entfernen
    Belegt --> Belegt: ersetzen oder Pruefbedarf
```

Das Diagramm zeigt nur zulässige bestätigte Übergänge. Wechsel von belegt zu geschützt ist ohne vorherige ausdrückliche Entfernung/Verschiebung unzulässig; Abbruch führt zu keinem Übergang. Geschützte Zeit wird nicht beim Vorschlagen automatisch freigegeben.

## Planeintrag

```mermaid
stateDiagram-v2
    [*] --> Entwurf
    Entwurf --> EingeplantGeprueft: Ziel passt und bestaetigt
    Entwurf --> [*]: abgebrochen oder ungueltig
    EingeplantGeprueft --> Pruefbedarf: relevante Daten geaendert
    Pruefbedarf --> EingeplantGeprueft: aktuell passend und bestaetigt
    Pruefbedarf --> Pruefbedarf: weiterhin ungeklaert oder abgelehnt
    EingeplantGeprueft --> Entfernt: ausdruecklich entfernen
    Pruefbedarf --> Entfernt: ausdruecklich entfernen
    Entfernt --> [*]
```

Entwurf ist ein Vorgang, kein bereits belegender Eintrag. Ein Entwurf zum Verschieben/Ersetzen referenziert den alten aktiven Eintrag; dieser bleibt während des Vorgangs bestehen. „Entfernt“ ist kein versprochenes dauerhaftes Änderungsjournal: es bedeutet, dass der Eintrag nicht mehr im aktiven Planbestand enthalten ist.

## Übergangstabelle

| Vorher | Ereignis | Bedingung | Nachher / Seiteneffekt |
| --- | --- | --- | --- |
| Verfügbarer Slot | Neue Planung | Ziel gültig, alle harten Fakten bekannt erfüllt, bestätigt | Belegt; Eintrag geprüft |
| Bewusst frei / nicht verfügbar | Neue Planung | Auch bei Favorit | Zurückweisen; ursprünglicher Zustand |
| Belegt | Verschieben | Ziel passend, frei und bestätigt | Quelle frei, Ziel belegt, genau ein verschobener Eintrag |
| Belegt | Verschieben abgebrochen/ungültig | Keine Bestätigung oder Zielverletzung | Quelle und Ziel unverändert |
| Belegt | Ersetzen | Neuer Kandidat passt und bestätigt | Eintrag ersetzt, Slot bleibt belegt |
| Geprüfter Eintrag | Quelle/Fakten/Scope geändert | Betrifft seine fachlichen Angaben | Prüfbedarf, Snapshot und Slot erhalten |
| Prüfbedarf | Erneut prüfen | Aktuell unpassend oder ungeklärt | Prüfbedarf bleibt; kein stilles Entfernen |
| Prüfbedarf | Aktuellen Stand übernehmen | Aktuell passend und bestätigt | Geprüft mit neuem bestätigtem Quellstand |
| Beliebige Woche | Andere Woche wählen | Gültig und bestätigt | Alte aufbewahrt; Ziel aktiv; Einträge nicht datiert verschoben |
| Beliebiger bestätigter Stand | Änderung abbrechen | Vor Übernahme | Identischer bestätigter Stand |

## Invarianten

Keine doppelte aktive Belegung, kein Belegen außerhalb des Slotintervalls, keine bestätigte Übernahme ungeklärter harter Voraussetzungen. Neue Konflikte im bestehenden Plan werden sichtbar und bewahren die Daten. Eine harte Sperre macht einen bestehenden Eintrag prüfbedürftig; sie erzwingt keine selbsttätige Löschung.

[Planungsmodell](planning-model.md) · [BR-020–024](recommendation-rules.md) · [TC-040–051](functional-test-cases.md).
