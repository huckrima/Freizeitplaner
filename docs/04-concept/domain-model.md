# Fachliches Domänenmodell

Stand: 2026-12-03 · CON-001 / Auftrag 004 · **Fachlicher Vorschlag zur Prüfung**, keine Implementierungsfreigabe.

Die Produktbeschlüsse D014–D019 sind verbindliche Grundlage. Die hier neu ausgearbeiteten Detailregeln, Werte und Taxonomie sind noch nicht fachlich freigegeben (R12). Der MVP bleibt bei 37 FR und 18 NFR; Erweiterungsmodelle begründen keinen zusätzlichen Umfang.

## Umfang und Wertsemantik

Ein persönlicher Datenbestand ohne Konten ist die fachliche Grenze. IDs sind innerhalb ihres Objekttyps eindeutig; Referenzen enthalten Typ und ID. Aktivitäts-ID bleibt bei Bearbeitung stabil, ihre Version ändert sich. Eine Katalogversion bezeichnet eine nachvollziehbare Zusammenstellung, keine technische Dateistruktur.

Fakten tragen einen expliziten Status: **bekannt** mit Wert, **unbekannt** mit Klärungsgrund oder **nicht anwendbar** mit sachlicher Begründung. Bekannte Null, bestätigte leere Liste und unbekannt sind verschieden. „Nicht anwendbar“ ersetzt keine fehlende Pflichtinformation. Strukturelle Pflichtfelder müssen vorhanden sein; fachliche Fakten dürfen explizit unbekannt sein. Eine gültige Hülle garantiert keine Eignung.

## Entitätenregister

### ENT-001

**Aktivität**

| Feld | Festlegung |
| --- | --- |
| Definition | Versionierte konkrete ausführbare Freizeit-Handlung. |
| Zweck | Ideen auswählen und planen. |
| Pflichtmerkmale | ID, Version, Titel, Handlung, gültige Kategorien, Herkunft sowie Faktenstatus für Dauer/Nebenzeiten, notwendige Kosten, Umgebung, Ausrüstung, Durchführbarkeit. |
| Optionale Merkmale | Optionale Kosten, Hinweise, spätere Kontextmerkmale. |
| Zulässige Werte | ID/Version stabil; Text nicht leer; Fakten gemäß Aktivitätsmodell. |
| Unbekannt / nicht anwendbar | Unknown bei Fakten erlaubt; bestätigte leere Material-/Voraussetzungsliste ist bekannt kein Bedarf. |
| Beziehungen | Kategorien n:m; Voraussetzungen 0:n; Favoriten/Ausschlüsse und Planeinträge referenzieren Aktivität. |
| Integritätsregeln | Keine ID-Kollision; strukturell defekte Einträge separat melden, nicht auswählen; keine stille Versionsüberschreibung. |
| MVP-Zugehörigkeit | MVP: ja, FR-001/004/007. |

### ENT-002

**Kategorie**

| Feld | Festlegung |
| --- | --- |
| Definition | Lebensbereich oder vorgegebener Unterbereich. |
| Zweck | Navigation und Regelbezug. |
| Pflichtmerkmale | Stabile ID, Name, Grundkategorie-Kennzeichnung. |
| Optionale Merkmale | Elternkategorie und Beschreibung. |
| Zulässige Werte | Vorschlag: zwei Ebenen im ersten Katalog. |
| Unbekannt / nicht anwendbar | Wurzel hat keinen Elternbezug (nicht anwendbar); unbekannte Kategorie-ID ist kein gültiger Ersatz. |
| Beziehungen | Aktivität n:m; Interessen/Präferenzen/Ausschlüsse referenzieren Kategorie. |
| Integritätsregeln | Keine Zyklen/Selbstreferenz; jede Aktivität mindestens eine gültige Kategorie. |
| MVP-Zugehörigkeit | Vorgegeben ja FR-002; eigener Editor FR-053 später. |

### ENT-003

**Persönliches Interesse**

| Feld | Festlegung |
| --- | --- |
| Definition | Freiwilliger Bezug zu Thema oder Lebensbereich, nicht zu einem Termin. |
| Zweck | Interessen erkunden. |
| Pflichtmerkmale | ID, Thema/Kategoriebezug, vom Benutzer gewählter Aktivstatus. |
| Optionale Merkmale | Regelmäßig/gelegentlich; Tätigkeit/Ergebnis/Vorstellung/Neugier später. |
| Zulässige Werte | Aktiv/inaktiv; Thema nicht leer. |
| Unbekannt / nicht anwendbar | Fehlende Angaben sind kein Profilbeleg; fehlende Vertiefung ungewertet. |
| Beziehungen | Kategorie 0:n, persönliche Präferenz 0:n. |
| Integritätsregeln | Kein automatisches Anlegen nach Klick oder Planung; keine Diagnose. |
| MVP-Zugehörigkeit | Basis ja FR-008/012; Vertiefung später. |

### ENT-004

**Ausrüstungsgegenstand**

| Feld | Festlegung |
| --- | --- |
| Definition | Benanntes Mittel unabhängig vom persönlichen Besitz. |
| Zweck | Materialbedarf eindeutig vergleichen. |
| Pflichtmerkmale | ID und Bezeichnung. |
| Optionale Merkmale | Erläuterung/äquivalente Bezeichnung. |
| Zulässige Werte | Fachlich eindeutiger Gegenstand. |
| Unbekannt / nicht anwendbar | Unbekannter Gegenstand/Bedarf wird nicht als vorhanden behandelt. |
| Beziehungen | Aktivitäts- und persönliche Voraussetzungen referenzieren Gegenstand. |
| Integritätsregeln | Namensähnlichkeit bestätigt keinen Besitz; Umbenennen behält ID. |
| MVP-Zugehörigkeit | Ja FR-016/054. |

### ENT-005

**Persönliche Voraussetzung**

| Feld | Festlegung |
| --- | --- |
| Definition | Bestätigte oder ungeklärte Aussage über verfügbare Mittel/Bedingungen. |
| Zweck | Persönlichen Kontext belegen. |
| Pflichtmerkmale | ID, Bezug/Art, Status, Bestätigungs-/Änderungsbezug. |
| Optionale Merkmale | Geltungszeitraum/Erläuterung. |
| Zulässige Werte | Erfüllt/vorhanden; verletzt/fehlt; unbekannt. |
| Unbekannt / nicht anwendbar | Fehlender Bestandseintrag ist unbekannt. Nicht anwendbar nur sachlich begründet. |
| Beziehungen | Ausrüstung 0:1 oder anderer fachlicher Bezug; Kontext nutzt gültige Aussagen. |
| Integritätsregeln | Gleichzeitige widersprüchliche Eigenangaben erst klären; neue Revision markiert betroffene Planung. |
| MVP-Zugehörigkeit | Ja FR-054; keine Pflicht zu Identitäts-/Gesundheitsdaten. |

### ENT-006

**Aktivitätsvoraussetzung**

| Feld | Festlegung |
| --- | --- |
| Definition | Notwendige Bedingung für die konkrete Aktivität. |
| Zweck | Sachliche Erfordernisse von Vorlieben trennen. |
| Pflichtmerkmale | ID, Aktivitäts-ID/Version, Art, Erfordernis, Faktenstatus. |
| Optionale Merkmale | Alternativgruppe, Erklärung, Quellen-/Zeitbezug. |
| Zulässige Werte | UND zwischen notwendigen Gruppen, explizites ODER innerhalb einer Alternativgruppe. |
| Unbekannt / nicht anwendbar | Bestätigt leer bedeutet keine weitere Voraussetzung; unknown ist nicht leer. |
| Beziehungen | Aktivität; Ausrüstung/anderer Kontextbezug. |
| Integritätsregeln | Keine positive Vorliebe hebt Erfordernisse auf; optionales Mittel nicht als notwendig verkaufen. |
| MVP-Zugehörigkeit | Ja generisch; automatische Wetter-/Ortsprüfung später. |

### ENT-007

**Persönliche Präferenz**

| Feld | Festlegung |
| --- | --- |
| Definition | Explizite persönliche Vorgabe mit Modus und Geltung. |
| Zweck | Harte Grenzen und weiche Vorlieben kontrollieren. |
| Pflichtmerkmale | ID, Dimension, hart/weich, Geltung, Aktivstatus, bei aktiv gültiger Wert. |
| Optionale Merkmale | Aktivitätsbezug/Erläuterung/Änderungsbezug. |
| Zulässige Werte | Definierte Dimensionen wie Zeit, Budget, Kategorie, Umgebung. |
| Unbekannt / nicht anwendbar | Inaktiv ist ungeprüft; aktiv ohne notwendigen Grenzwert ist ungültig. |
| Beziehungen | Einstellung/Interesse, Kontext, Zeitfenster. |
| Integritätsregeln | Harte Vorgaben aller zutreffenden Bereiche gemeinsam; weich überstimmt nie hart. |
| MVP-Zugehörigkeit | Ja FR-025/034; keine komplexe Lernlogik. |

### ENT-008

**Kontext**

| Feld | Festlegung |
| --- | --- |
| Definition | Für eine Auswahl oder Zielplanung gültige Fakten und Vorgaben. |
| Zweck | Eignung auf Situation/Datum beziehen. |
| Pflichtmerkmale | ID/Prüfbezug, Modus jetzt oder Plan, Datum, aktive Vorgaben/Faktenstatus. |
| Optionale Merkmale | Zielslot und manuelle Quellenhinweise. |
| Zulässige Werte | Auswahlkontext oder Zielkontext. |
| Unbekannt / nicht anwendbar | Fehlende Fakten unknown; inaktive Filter bestätigen keine Fakten. |
| Beziehungen | Filter, Präferenzen, persönliche Voraussetzungen, Tag/Slot. |
| Integritätsregeln | Heute nicht automatisch morgen bestätigt; Sitzung nicht ungefragt auf Zielplanung übertragen. |
| MVP-Zugehörigkeit | Ja manuell FR-013/031; externe Live-Kontexte später. |

### ENT-009

**Filter**

| Feld | Festlegung |
| --- | --- |
| Definition | Angefordertes Auswahlkriterium im Kontext. |
| Zweck | Prüfauftrag sichtbar machen. |
| Pflichtmerkmale | Dimension, aktiv/inaktiv, hart/weich soweit geeignet, gültiger Wert/Auswahlmenge. |
| Optionale Merkmale | Such-/Anzeigehilfen nur im freigegebenen Umfang. |
| Zulässige Werte | UND zwischen harten Filtern; explizite Alternativen innerhalb eines Filters ODER. |
| Unbekannt / nicht anwendbar | Inaktiv heißt ungeprüft; notwendige unbekannte Aktivitätsfakten bleiben ungeklärt. |
| Beziehungen | Kontext 1:n; Präferenz kann Filter begründen. |
| Integritätsregeln | Keine automatische Lockerung; keine benannten Filtervorlagen im MVP. |
| MVP-Zugehörigkeit | Ja Grundfilter; Standardfilter-Editor FR-055 später. |

### ENT-010

**Zeitfenster**

| Feld | Festlegung |
| --- | --- |
| Definition | Datierter Bereich mit Start/Ende und Bedeutung. |
| Zweck | Verfügbarkeit, Sperren, Vorlieben beschreiben. |
| Pflichtmerkmale | Datum/Tag, Start, Ende, Bedeutung und ggf. Modus. |
| Optionale Merkmale | Aktivitätsbezug/Begründung. |
| Zulässige Werte | Start kleiner Ende; Endpunkt darf an nächsten Beginn grenzen; 24:00 nur Tages-Endmarke. |
| Unbekannt / nicht anwendbar | Erforderliche Zeit unknown; aktiv ohne Grenzen ungültig. |
| Beziehungen | Tagesplan/Slot/Präferenz. |
| Integritätsregeln | Kein Datumswechsel im MVP; strukturelle Grenzen nicht weich überschreiben. |
| MVP-Zugehörigkeit | Ja FR-029/034/035. |

### ENT-011

**Tagesplan**

| Feld | Festlegung |
| --- | --- |
| Definition | Persönliche Struktur eines datierten Tages innerhalb einer Woche. |
| Zweck | Zeitbereiche und Tagessperren verbinden. |
| Pflichtmerkmale | ID, Datum, Woche, Tagesbeginn/-ende, Slotliste (darf leer sein). |
| Optionale Merkmale | Tageseinstellungen/Kategoriesperren. |
| Zulässige Werte | Ein eindeutiger Tag innerhalb der Woche. |
| Unbekannt / nicht anwendbar | Keine Slots bedeutet unstrukturiert, nicht automatisch gesperrt oder zu füllen. |
| Beziehungen | Woche 1:7 Tage; Slots 0:n. |
| Integritätsregeln | Slots innerhalb Tagesgrenzen, ohne Überschneidung. |
| MVP-Zugehörigkeit | Ja FR-028/029/033. |

### ENT-012

**Wochenplan**

| Feld | Festlegung |
| --- | --- |
| Definition | Sieben datierte Tagespläne, aktiv oder aufbewahrt. |
| Zweck | Aktive Woche führen, frühere Planung erhalten. |
| Pflichtmerkmale | ID, Startdatum, sieben Tage, Status. |
| Optionale Merkmale | Wocheneinstellungen/Bezeichnung. |
| Zulässige Werte | Vorschlag Montag–Sonntag; höchstens eine aktive Woche. |
| Unbekannt / nicht anwendbar | Noch kein Plan ist zulässig; unvollständiger Import ungültig. |
| Beziehungen | Tage genau sieben; Einstellung referenziert aktive Woche. |
| Integritätsregeln | Wechsel ändert aktive Markierung; kein Löschen/Kopieren. |
| MVP-Zugehörigkeit | Ja FR-028/056, keine externe Kalenderverwaltung. |

### ENT-013

**Zeitslot**

| Feld | Festlegung |
| --- | --- |
| Definition | Individueller Bereich eines Tages für Freizeitplanung. |
| Zweck | Verfügbare/geschützte Zeit ausdrücken. |
| Pflichtmerkmale | ID, Tag, Zeitfenster, Basiszustand verfügbar/bewusst frei/nicht verfügbar. |
| Optionale Merkmale | Bezeichnung/slotbezogene Vorgaben. |
| Zulässige Werte | Abgeleitet belegt, wenn aktiver Planeintrag existiert; Vorschlag höchstens ein Eintrag pro Slot. |
| Unbekannt / nicht anwendbar | Unbekannte Grenzen nicht speicherbar; Restzeit erzeugt keinen Vorschlagsauftrag. |
| Beziehungen | Tag n:1; Planeintrag 0:1 aktiv. |
| Integritätsregeln | Slots nicht überlappend; belegten Slot nicht still entfernen/sperren. |
| MVP-Zugehörigkeit | Ja FR-029/030/039; Mehrfachbelegung nicht neu beauftragt. |

### ENT-014

**Planeintrag**

| Feld | Festlegung |
| --- | --- |
| Definition | Bestätigte Planung einer konkreten Aktivität im Zielslot. |
| Zweck | Entdecken und direkte eigene Planung verbinden. |
| Pflichtmerkmale | ID, Zielslot, Aktivitäts-ID/Version, notwendiger fachlicher Snapshot, gewählte Dauer/Gesamtblock, Prüfstatus/Bezug. |
| Optionale Merkmale | Notiz/Prüfgründe. |
| Zulässige Werte | Eingeplant geprüft; eingeplant mit Prüfbedarf; entfernt nicht aktiv. Änderungsentwurf noch nicht bestätigt. |
| Unbekannt / nicht anwendbar | Ungeklärtes Hartes sperrt neue bestätigte Übernahme; bestehender Eintrag bei neuer Unsicherheit bleibt sichtbar. |
| Beziehungen | Slot n:1; Aktivitätsreferenz und Snapshot. |
| Integritätsregeln | Block im Slot; kein stilles Überschreiben/Löschen; Quelländerungen markieren Prüfbedarf. |
| MVP-Zugehörigkeit | Ja FR-031/032/038/040. |

### ENT-015

**Favorit**

| Feld | Festlegung |
| --- | --- |
| Definition | Freiwillige Markierung einer konkreten Aktivität. |
| Zweck | Wiederfinden. |
| Pflichtmerkmale | Aktivitäts-ID und persönliche Markierung. |
| Optionale Merkmale | Markierungsbezug. |
| Zulässige Werte | Favorisiert/nicht favorisiert; keine Eignungsbewertung. |
| Unbekannt / nicht anwendbar | Keine Markierung ist nicht favorisiert; verwaiste Referenz kenntlich statt neue Idee erfinden. |
| Beziehungen | Aktivität n:1; persönliche Datenverwaltung. |
| Integritätsregeln | Je Aktivität höchstens eine Markierung; Ausschluss hat Vorrang. |
| MVP-Zugehörigkeit | Ja FR-005, B/C-Must-have, korrigiert R2. |

### ENT-016

**Ausschluss**

| Feld | Festlegung |
| --- | --- |
| Definition | Explizite harte Sperre für Aktivität, Kategorie oder Zeit. |
| Zweck | Unerwünschtes oder nicht Verfügbares meiden. |
| Pflichtmerkmale | ID, Zielbezug, Geltung, aktiv/inaktiv. |
| Optionale Merkmale | Zeitbegrenzung/Begründung. |
| Zulässige Werte | Global, Woche, Tag, Slot, aktuelle Auswahl; Zeitbezüge gültig. |
| Unbekannt / nicht anwendbar | Kein Ausschluss bestätigt keine anderen Fakten; unaufgelöste Referenz nicht ungefragt entfernen. |
| Beziehungen | Aktivität/Kategorie/Zeitfenster und Kontext. |
| Integritätsregeln | Alle geltenden Sperren gemeinsam; nur explizite Änderung am Ursprung hebt auf. |
| MVP-Zugehörigkeit | Ja FR-006/033/035; keine allgemeine Serien-Engine. |

### ENT-017

**Persönliche Einstellung**

| Feld | Festlegung |
| --- | --- |
| Definition | Gespeicherte Konfiguration freigegebener Kernfunktionen. |
| Zweck | Eigene Grenzen/aktive Woche behalten. |
| Pflichtmerkmale | ID/Schlüssel, Bedeutung, gültiger Wert, Geltung, Änderungsbezug. |
| Optionale Merkmale | Erläuterung. |
| Zulässige Werte | Fachlich definierte Werte, unbekannte Schlüssel nicht still interpretieren. |
| Unbekannt / nicht anwendbar | Nicht gesetzt bleibt ungesetzt; kein implizites Profil/Budget 0. |
| Beziehungen | Aktive Woche, Präferenzen, persönliche Voraussetzungen. |
| Integritätsregeln | Globale Einzelvorgabe nicht mit späteren benannten Standardfilter-Sätzen verwechseln. |
| MVP-Zugehörigkeit | Ja FR-025/054/056; FR-055 nicht automatisch enthalten. |

## Fachliche Beziehungen

Das Diagramm zeigt Kardinalitäten, keine Tabellen oder Speicherformate. Die Genau-sieben-Regel wird zusätzlich textlich festgelegt.

```mermaid
erDiagram
    Activity }o--|{ Category : "ist zugeordnet"
    Category o|--o{ Category : "gliedert"
    Activity ||--o{ ActivityRequirement : "benoetigt"
    Equipment o|--o{ ActivityRequirement : "bezeichnet"
    Equipment o|--o{ PersonalPrerequisite : "belegt Bestand"
    PersonalInterest }o--o{ Category : "betrifft"
    PersonalSetting ||--o{ PersonalPreference : "haelt Vorgaben"
    Context }o--o{ PersonalPrerequisite : "verwendet Fakten"
    Context ||--o{ Filter : "prueft"
    Context }o--o{ PersonalPreference : "beruecksichtigt"
    TimeWindow ||--o| Slot : "begrenzt"
    WeekPlan ||--|{ DayPlan : "enthaelt sieben"
    DayPlan ||--o{ Slot : "strukturiert"
    Slot ||--o| PlanEntry : "enthaelt aktiv"
    Activity ||--o{ PlanEntry : "referenziert mit Snapshot"
    Activity ||--o{ Favorite : "ist markiert"
    Exclusion }o--o| Activity : "sperrt"
    Exclusion }o--o| Category : "sperrt"
```

Der letzte Aktivitätsbezug kann nach Löschen oder Katalogwechsel **nicht mehr auflösbar** sein; das ist ein gekennzeichneter historischer Bezug mit erhaltenem Snapshot, keine neue aktive Katalogaktivität. Ein Ausschluss hat genau einen typisierten Zielbezug (Aktivität, Kategorie oder Zeitfenster); die beiden optionalen Diagrammbeziehungen sind keine Pflicht zur Doppelbelegung. Ein Zeitslot hat genau einen Tag und ein begrenzendes Zeitfenster; Präferenz-Zeitfenster können unabhängig davon existieren.

## Übergreifende Invarianten

- Höchstens eine aktive Woche; jede vorhandene Woche besitzt genau sieben eindeutige datierte Tage. Vor erstmaligem Anlegen darf keine Woche bestehen.
- Pro Slot höchstens ein aktiver Planeintrag im begrenzten Modell. Seine notwendige Gesamtzeit liegt vollständig in diesem Slot. Slots eines Tages überschneiden sich nicht.
- Ein Eintrag bewahrt bei Quelländerungen ID-/Versionsbezug und den fachlichen Stand seiner Planung. Ein ungeklärter Eintrag wird nicht still entfernt.
- Jede harte Aktivitätsvoraussetzung muss vor neuer bestätigter Übernahme erfüllt sein; weiche Vorlieben ändern diesen Nachweis nicht.
- Strukturfehler im Import verhindern die Übernahme des persönlichen Gesamtbestands. Ein defekter Katalogeintrag wird dagegen separat zurückgestellt, ohne gültige andere Ideen zu blockieren.
- Typen/IDs, Pflichtstatus und Beziehungen sind fachlich vorgegeben; Format, Datenbank und technische Migration bleiben O03/O04.

## Abgegrenzte Erweiterungen

Erfahrungsbewertung (FR-048–052), eigene Kategorien (FR-053), benannte Standardfilter (FR-055), detaillierte Interessenarten (FR-009–011), Serien (FR-036) und externe Kontextbeschaffung (FR-047) gehören nicht automatisch zum C-Kern. Eine spätere Erfahrungsbewertung würde eine konkrete Aktivität und freiwillige Rückmeldung referenzieren; sie ist weder Leistungsbewertung noch Nachweis einer Durchführung allein durch Planung.

## Rückverfolgung

[Anforderungen](../03-requirements/functional-requirements.md) · [Aktivitätsmerkmale](activity-model.md) · [Planungszustände](planning-state-model.md) · [Datenlebenszyklus](data-lifecycle.md) · [offene Detailfragen](open-concept-questions.md).
