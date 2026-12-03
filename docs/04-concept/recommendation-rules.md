# Filter- und Empfehlungsregeln

Stand: 2026-12-03 · CON-001 / Auftrag 004 · **Fachlicher Vorschlag zur Prüfung**, keine Implementierungsfreigabe.

Die Produktbeschlüsse D014–D019 sind verbindliche Grundlage. Die hier neu ausgearbeiteten Detailregeln, Werte und Taxonomie sind noch nicht fachlich freigegeben (R12). Der MVP bleibt bei 37 FR und 18 NFR; Erweiterungsmodelle begründen keinen zusätzlichen Umfang.

## Prozess und Priorität

Die Anfrage bezieht sich entweder auf **jetzt** oder auf einen konkreten **Zieltag/Slot**. Zuerst wird die Anfrage validiert und der geltende Kontext zusammengestellt. Strukturell defekte Katalogeinträge werden separat gemeldet. Danach werden sämtliche harten Prüfungen für jeden gültigen Kandidaten ausgewertet; die Reihenfolge dient der Erklärung, nicht dem Überschreiben früherer Verletzungen.

1. Eingabegültigkeit und anwendbare Geltungsbereiche.
2. Aktueller gültiger Aktivitätenpool ohne doppelte IDs.
3. Persönliche Aktivitäts-/Zeit-Ausschlüsse und aktive Kategorien.
4. Gesamtdauer, Budget, Ausrüstung, Umgebung und weitere zwingende Voraussetzungen.
5. Zieldatum, zulässige Zeitfenster und spontane Durchführbarkeit im jeweiligen Kontext.
6. Ableitung der drei fachlichen Kandidatenzustände und nachvollziehbare Gründe.
7. Weiche Präferenzen kennzeichnen; explizite Ansichtsbegrenzung auf passende IDs.
8. Manuelle Auswahl oder Zufall nur aus dieser zulässigen Menge; vor Planung Zielprüfung.

**Bekannte harte Verletzung hat Vorrang vor ungeklärten weiteren Fakten.** Trotzdem bleiben zusätzliche ungeklärte Gründe in den Details sichtbar. Eine ungültige Anfrage liefert keine vermeintliche Menge „0 passend“, sondern einen Eingabekonflikt. Ein defekter einzelner Katalogeintrag blockiert andere gültige Kandidaten nicht.

## Regelregister

### BR-001

**Eingaben zuerst.** Aktive Grenzwerte/Intervalle müssen gültig und gleichrangige eigene Angaben widerspruchsfrei sein. Fehler stoppt die betroffene Anfrage, nicht als normale leere Menge tarnen.

Rückbezug: FR-013/024/025; NFR-018/020.

### BR-002

**Katalog und Version.** Strukturell nötig: ID, Version, Handlung, gültige Kategorien. Defekter Eintrag separat melden und nicht auswählen; andere gültige Einträge weiter prüfen. Unknown-Fakt in gültiger Hülle ist kein Strukturfehler.

Rückbezug: FR-001/007.

### BR-003

**Zielkontext.** Jetzt und Plan verwenden unterschiedliche Kontexte. Für Planung Zieltag/Slot neu prüfen; heutige Sitzungswerte nicht automatisch für morgen bestätigen.

Rückbezug: FR-013/031/032.

### BR-004

**Harte Ausschlüsse.** Jeder geltende Aktivitäts-/Kategorie-/Zeit-Ausschluss wirkt hart. Favorit und Interesse heben ihn nicht auf.

Rückbezug: FR-005/006/033/035.

### BR-005

**Kategoriehierarchie.** Sperre erfasst Kategorie und Unterkategorien. Bei Mehrfachzuordnung reicht eine gesperrte Kategorie. Reines Ausblenden der Navigation ist keine Sperre.

Rückbezug: FR-002/033; FR-053 später.

### BR-006

**UND und ODER.** Alle zutreffenden harten Bedingungen gelten gemeinsam (UND). Nur innerhalb ausdrücklich definierter Alternativen ODER. Leere Schnittmengen zwingender Umgebungs-/Zeitvorgaben sind Eingabekonflikte.

Rückbezug: FR-025.

### BR-007

**Notwendige Gesamtzeit.** Gewählte Hauptdauer plus notwendige Vor-, Wege- und Nachzeit zählen. Standard bekannte empfohlene Dauer. Kürzer nur nach ausdrücklicher zulässiger Wahl mindestens der bekannten Mindestdauer, nie automatisch passend kürzen.

Rückbezug: FR-014/020/038.

### BR-008

**Erforderliche Gesamtkosten.** Notwendige zusätzliche Ausgaben im Kontext zählen genau einmal; wirklich verzichtbare optionale Kosten separat. Unknown ist nicht null. Materialbesitz bestätigt keine anderen Kosten.

Rückbezug: FR-015.

### BR-009

**Ausrüstung.** Bekannt leere Bedarfsliste benötigt keine Bestandsabfrage; unknown-Bedarf bleibt ungeklärt. Notwendige Gruppen sind UND. Alternativgruppe: erfüllt bei mindestens einer bestätigten Alternative, verletzt wenn alle fehlen, sonst unknown.

Rückbezug: FR-016/023/054.

### BR-010

**Durchführbarkeit.** Vorbereitung, Anmeldung und andere notwendige Voraussetzungen prüfen. Spontan ja/nein/unknown trennen. Wetter-/Öffnungserfordernisse dürfen als manuelle ungeklärte Voraussetzung vorliegen, ohne automatische Dienste zu behaupten.

Rückbezug: FR-020/023.

### BR-011

**Umgebung.** Bestätigte Innen-/Außeneignung mit zugelassenem Modus vergleichen. Beides nur bei gleicher Handlung und gleichen notwendigen Werten; sonst getrennte Aktivitäten. Unknown bestätigt keinen Modus.

Rückbezug: FR-017.

### BR-012

**Voller Zeitblock.** Harter Zeitbereich enthält den gesamten notwendigen Block. Weiche Uhrzeitvorliebe ergibt sichtbare Abweichung, keinen Ausschluss. Nicht verfügbare Zeit bleibt unabhängig hart.

Rückbezug: FR-034/035/038.

### BR-013

**Scopegrenzen.** Zutreffende harte Grenzen schneiden, nicht durch spezifischere lockerere Werte ersetzen. Global 0 Euro plus Tag 5 Euro bleibt 0. Aufheben nur ausdrücklich am Ursprung.

Rückbezug: FR-025/033/035.

### BR-014

**Vorlieben ohne Gewichtungsformel.** Weiche Übereinstimmung/Abweichung erläutern. Explizites Nur Favoriten schneidet die passende Menge, erweitert sie nie. Keine implizite Lernlogik; Standardliste stabil.

Rückbezug: FR-005/008/012/026.

### BR-015

**Ergebnisstatus.** Bei gültiger Anfrage: bekannte harte Verletzung ergibt nicht passend, auch bei weiterem unknown. Ohne Verletzung, aber notwendiges unknown: noch zu klären. Nur geklärte notwendige Fakten und erfüllte harte Bedingungen: nach Angaben passend.

Rückbezug: FR-023/024/026.

### BR-016

**Inaktive Filter.** Inaktives Kostenlimit prüft keine Budgetgrenze; bekannte Kosten 5 können dann passen. Unbekannte erforderliche Gesamtkosten/Materialbedarf bleiben ungeklärt. Nicht erforderliche Erweiterungsmerkmale ausdrücklich abgrenzen.

Rückbezug: FR-007/013/023.

### BR-017

**Nulltreffer.** Leere passende Menge, ungeklärte Ideen und Eingabefehler unterscheiden. Gründe und mögliche Änderungen nennen; erst nach ausdrücklicher Änderung neu prüfen. Keine stille Lockerung.

Rückbezug: FR-024/026.

### BR-018

**Auswahl und Zufall.** Manuelle Liste und Zufall nutzen dieselbe zulässige ID-Menge ohne Duplikate. Zufall gleichberechtigt über aktuelle Kandidaten, ohne Interessen-/Favoritengewicht. Kein getesteter Zufallsmechanismus behauptet.

Rückbezug: FR-022/027.

### BR-019

**Direkte Wiederholung.** Vorschlag: letzten Kandidaten bei mindestens zwei aktuellen Kandidaten nur für nächste Ziehung auslassen. Bei einem Wiederholung offen benennen. Nur Sitzung, kein Verhaltensprofil.

Rückbezug: FR-022/026.

### BR-020

**Manuelle Planänderung.** Übernahme/Verschieben/Ersetzen erst nach Zielprüfung und ausdrücklicher Bestätigung. Fehler/Abbruch erhält alten Stand; keine Teiländerung. Direkte eigene Einträge unterliegen denselben Zielbedingungen.

Rückbezug: FR-031/032/040.

### BR-021

**Zeitintegrität.** Slots im Tag und untereinander ohne Überschneidung; Block im Slot. Ende gleich nächstem Beginn ist zulässig. Detailvorschlag ein aktiver Eintrag pro Slot; Restzeit nicht automatisch bespielen.

Rückbezug: FR-029/030/038.

### BR-022

**Geschützte Zeit.** Keine automatische Belegung/Vorschläge für bewusst freie oder nicht verfügbare Zeit. Erst freigeben, danach eigenständig auswählen/planen. Belegte Zeit nicht durch neue Sperre still löschen.

Rückbezug: FR-035/037/039.

### BR-023

**Wochenwechsel.** Bisherige Woche aufbewahren, Zielwoche neu leer anlegen oder vorhandene aktivieren. Keine Kopie/Löschung, Wiederholung oder Datumsmigration; höchstens eine aktive Woche.

Rückbezug: FR-028/032/056.

### BR-024

**Geänderte Quellen.** Aktivitäts-/Katalog-/Bestands-/Präferenzänderungen markieren betroffene bestehende Einträge mit Prüfbedarf. Snapshot/Slot erhalten. Neue bestätigte Übernahme nur nach aktueller Prüfung.

Rückbezug: FR-004/012/031/054/056.

### BR-025

**Datenkontrolle.** Importvorschau, Prüfung, Bestätigung vor vollständigem Ersetzen des persönlichen Umfangs. Ungültig/inkompatibel/abgebrochen lässt Altbestand. Grundkatalog und externe Exportdateien nicht ungefragt löschen.

Rückbezug: FR-057/058/059; NFR-009/010.

### BR-026

**Status ist keine Garantie.** Nach Angaben passend garantiert weder Freude noch allgemeine Sicherheit. Produktbeschlüsse gelten; neue Detailregeln bleiben Entwurf. Keine Softwaretests/Integrationen/Scope-Erweiterung aus Modellbeschreibung ableiten.

Rückbezug: FR-026; NFR-012/019.

## Entscheidungsablauf

```mermaid
flowchart TD
    A["Anfrage und Zielkontext"] --> B{"Eingaben gültig?"}
    B -->|Nein| X["Eingabekonflikt erklären"]
    B -->|Ja| C["Gültige Katalogkandidaten prüfen"]
    C --> D{"Harte Verletzung bekannt?"}
    D -->|Ja| N["Nicht passend mit Gründen"]
    D -->|Nein| E{"Notwendige Angaben ungeklärt?"}
    E -->|Ja| U["Noch zu klären"]
    E -->|Nein| P["Nach Angaben passend"]
    P --> F["Explizite Ansicht und Vorlieben"]
    F --> G{"Kandidaten vorhanden?"}
    G -->|Nein| Z["Nulltreffer ohne Lockerung"]
    G -->|Ja| S["Manuelle Wahl oder Zufall"]
```

Defekte Katalogeinträge werden vor C getrennt zurückgestellt und erklärt; sie sind keine vierte Art gültiger Aktivität. Für den einzelnen gültigen Kandidaten gilt dreiwertiges Prüfen (erfüllt/verletzt/unbekannt). Die vierte Systemreaktion ist die ungültige/widersprüchliche Anfrage.

## Inaktive Kriterien und unbekannte Informationen

Ein ausgeschaltetes Budgetlimit bedeutet, dass keine persönliche Budgetgrenze geprüft wird. Es bedeutet weder Budget unendlich noch kostenlos. Bekannte Kosten werden angezeigt; unbekannte **notwendige** Gesamtkosten bleiben eine Klärung. Gleiches gilt für notwendigen Materialbedarf und notwendige Nebenzeiten. Unbenötigte spätere Merkmale müssen nicht künstlich erhoben werden: Tageslicht ist nur dann harte Voraussetzung, wenn die konkrete Aktivität es tatsächlich benötigt.

## Zufall und Wiederholung

Vorschlag: alle aktuellen zulässigen IDs ohne Duplikate gleichberechtigt auswählen. Keine positive Bewertung kann eine harte Sperre überstimmen. Zur Vermeidung unmittelbar identischer Vorschläge wird bei mindestens zwei Kandidaten nur für den nächsten Durchgang die zuletzt vorgeschlagene ID ausgelassen; bei einem Kandidaten ist Wiederholung zulässig und wird erklärt. Ändert sich die Menge und ist die letzte ID nicht mehr enthalten, bleibt die neue Menge unverändert.

Diese sitzungsbezogene Strategie erzeugt kein langfristiges Verhaltensprofil, keine Garantie gleich verteilter kurzer Folgen und keine Aufforderung zur Dauernutzung. Ein geeignetes technisches Zufallsverfahren wird hier nicht implementiert oder getestet. Die Unterdrückungsregel ist als CQ-003 noch zur Abnahme gestellt.

## Auswahl und Planung

Die spontane passende Menge ist kein Blankoschein für spätere Termine. Vor Übernahme werden Zieltag/Slot, Fakten und harte Vorgaben neu geprüft. Ungeklärte Ideen sind sichtbar, gehören aber nicht zur sicheren Zufallsmenge und werden nicht als bereits geprüft eingeplant. Direkte eigene Planeinträge erhalten ebenfalls konkrete Pflichtangaben und Zielprüfung.

[Entscheidungstabellen](constraint-decision-tables.md) · [Geltungsbereiche](context-and-scope-rules.md) · [Planung](planning-model.md) · [fachliche Gegenproben](functional-test-cases.md).
