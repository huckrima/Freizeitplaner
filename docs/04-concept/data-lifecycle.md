# Persönliche Daten und Datenintegrität

Stand: 2026-12-03 · CON-001 / Auftrag 004 · **Fachlicher Vorschlag zur Prüfung**, keine Implementierungsfreigabe.

Die Produktbeschlüsse D014–D019 sind verbindliche Grundlage. Die hier neu ausgearbeiteten Detailregeln, Werte und Taxonomie sind noch nicht fachlich freigegeben (R12). Der MVP bleibt bei 37 FR und 18 NFR; Erweiterungsmodelle begründen keinen zusätzlichen Umfang.

## Datengrenze

Es wird fachlich zwischen vorgegebenem Grundkatalog und persönlichen Daten unterschieden. Das Modell richtet weder Konten noch Cloud-Speicherung, Übertragung oder Synchronisierung ein. Lokale Erstnutzung bleibt Produktvorgabe; konkrete Technik und Austauschformat bleiben O03/O04.

| Daten | Erhaltung / Freiwilligkeit | Exportumfang |
| --- | --- | --- |
| Grundkatalog mit Version/Herkunft | Vorgegebene Inhalte, getrennt vom persönlichen Bestand | Referenz und Version zur Auflösung, nicht als persönliche Eigentumsdaten ausgeben |
| Eigene Aktivitäten und Änderungen | Vom Benutzer angelegt; bis ausdrücklicher Änderung/Löschung erhalten | Vollständige aktuelle fachliche Aktivitätsdaten und Herkunft |
| Basisinteressen, Favoriten, Ausschlüsse | Freiwillig; ohne Interessenprofil nutzbar | Markierungen mit IDs, Geltung und auflösbaren oder gekennzeichnet verwaisten Bezügen |
| Bestandsaussagen und persönliche Voraussetzungen | Nur für gewünschte Empfehlungen nötige Angaben; unknown erlaubt | Werte, Status, Geltung und fachlicher Bestätigungs-/Änderungsbezug |
| Präferenzen und persönliche Einstellungen | Nur explizit gespeicherte Kernvorgaben | Harte/weiche Modi, Aktivstatus, Scopes und aktive Woche |
| Aktive und aufbewahrte Wochen | Alle bestätigten sieben-Tage-Pläne erhalten | Tage, Slotgrenzen/-zustände, aktive Einträge, Snapshot, ID-/Versionsbezug und Prüfbedarf |
| Unbestätigte Änderungsentwürfe | Kein dauerhafter bestätigter Datenbestand | Nicht als bestätigte Planung wiederherstellen |
| Flüchtiger Jetzt-Kontext, letzte Zufalls-ID | Sitzungsdaten; kein langfristiges Verhaltensprofil | Standardmäßig nicht exportieren; ausdrücklich gespeicherte persönliche Einzelvorgabe bleibt dagegen enthalten |
| Spätere Erfahrungen/Integrationen | Nicht Teil dieses MVP-Datenumfangs | Erst bei gesonderter Freigabe und kompatibler Erweiterung |

Es sind keine Namen, Kontaktdaten, Gesundheits- oder Finanzprofile erforderlich. Budget ist eine freiwillige konkrete Grenze, keine private Vermögensauskunft. Öffentliche Testdaten bleiben synthetisch.

## Vollständiger Export und Wiederherstellung

Vollständig bedeutet: alle bestätigten persönlichen Kernobjekte, ihre gültigen Beziehungen, sieben Tage jeder gespeicherten Woche, höchstens eine aktive Woche sowie der notwendige fachliche Stand bereits geplanter Aktivitäten lassen sich wiederherstellen. Nicht versprochen werden mitexportierte reale Verfügbarkeiten, externe Dateien oder ein beliebiger künftig inkompatibler Grundkatalog.

Der Export trägt fachlich eine **Austauschversionskennung** und einen Katalogbezug, ohne Dateiformat festzulegen. Eine fehlende aktuelle Katalogaktivität verhindert nicht die Bewahrung ihres Plan-Snapshots; sie wird nach Wiederherstellung als nicht auflösbar und prüfbedürftig markiert und erscheint nicht als aktuelle Katalogidee.

## Importvorschau

Vor jeder Übernahme zeigt die Vorschau:

- Austauschversion, Kompatibilitätsstatus und ggf. Katalogbezug.
- Anzahl eigener Aktivitäten, Interessen, Bestandsaussagen, Präferenzen/Markierungen, Wochen, Slots und Einträge.
- Aktive Woche, vorhandener persönlicher Umfang und Hinweis auf vollständiges **Ersetzen**, nicht Zusammenführen.
- Fehlende Pflichtobjekte, doppelte IDs, ungültige Werte/Referenzen, Slotüberschneidungen und widersprüchliche aktive Wochen.
- Nicht auflösbare Katalogreferenzen, erhaltene Snapshots und daraus folgenden Prüfbedarf.
- Erkennbare fachliche Verlust-/Überschreibungsfolgen und klare Aktionen Bestätigen oder Abbrechen.

## Übernahmeregeln

| Befund | Folge |
| --- | --- |
| Fehlende Pflichtfelder, ungültige Beziehungen oder unvollständige Woche | Import zurückweisen; keine Teilübernahme |
| Unbekannte/in-kompatible Austauschversion | Zurückweisen; nicht still konvertieren oder Felder verwerfen |
| Mehrere aktive Wochen oder kollidierende IDs | Zurückweisen und Gründe nennen |
| Unbekannter notwendiger Fakt mit gültigem Status | Zulässiger Datenwert, keine erfundene Bestätigung |
| Nicht auflösbarer Katalogbezug, vollständiger Plan-Snapshot | Erhalten, als Prüfbedarf kennzeichnen; keine aktuelle Eignung behaupten |
| Gültiger vollständiger persönlicher Umfang und ausdrückliche Bestätigung | Gesamten persönlichen Umfang zusammenhängend ersetzen; Grundkatalog unberührt |
| Abbruch oder Fehler vor Abschluss | Bisherigen bestätigten persönlichen Stand vollständig erhalten |

Das Zusammenführen zweier persönlicher Datenbestände wird nicht als zusätzliche MVP-Funktion eingeführt. Eine Sicherung des alten Standes kann vor Ersetzen ausdrücklich exportiert werden. Technische Crash-Sicherheit und konkrete Validierungsmechanismen werden in P06 anhand NFR-008–010 entschieden; hier gilt die fachliche Forderung keine teilweise bestätigte Übernahme.

## Löschen und Katalogpflege

„Alle persönlichen Daten löschen“ zeigt den Umfang und verlangt ausdrückliche Bestätigung. Es entfernt eigene Aktivitäten, Interessen, Markierungen, Bestandsaussagen, Präferenzen, persönliche Einstellungen und sämtliche gespeicherten Wochen. Danach darf keine persönliche aktive Woche übrig bleiben. Der vorgegebene Grundkatalog wird dadurch nicht gelöscht. Bereits außerhalb gespeicherte Exportdateien kann die Anwendung nicht als mitgelöscht ausgeben.

Einzelnes Löschen einer eigenen Aktivität entfernt sie aus aktueller Auswahl, erhält aber bereits bestätigte Planeinträge mit Snapshot und kennzeichnet verwaiste Favoriten-/Ausschlussbezüge. Keine stille Konvertierung in eine andere Aktivität. Katalogupdates ändern nicht unbemerkt persönliche Planungen, eigene Aktivitäten oder Markierungen. Gleichbleibende ID mit neuer Version löst eine fachliche Änderungsprüfung aus; entfernte IDs bleiben als historische Bezüge erkennbar.

[ENT-014–017](domain-model.md) · [BR-024/025](recommendation-rules.md) · [TC-049–057](functional-test-cases.md) · [FR-056–059](../03-requirements/functional-requirements.md).

## Speicher- und Verarbeitungsfehler

Erfolg einer Änderung darf erst nach tatsächlich bestätigter Speicherung angezeigt werden (NFR-010). Scheitert die Speicherung, darf die Oberfläche keinen dauerhaften Erfolg vortäuschen; der letzte bestätigte Stand und ein klarer Fehler-/Wiederholungsweg bleiben erkennbar. Diese technische Fähigkeit ist noch nicht implementiert oder praktisch geprüft.

Eigene und importierte Texte sind ausschließlich Daten. Darin enthaltene Befehle, aktive Inhalte oder Links werden nicht als auszuführende Anweisung interpretiert (NFR-008). Konkrete Schutzmaßnahmen gegen aktive Inhalte werden in P06 festgelegt; die Trockenprüfung ersetzt keinen Sicherheitstest.
