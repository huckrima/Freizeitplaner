# Fachkonzept für Tages- und Wochenplanung

Stand: 2026-12-03 · CON-001 / Auftrag 004 · **Fachlicher Vorschlag zur Prüfung**, keine Implementierungsfreigabe.

Die Produktbeschlüsse D014–D019 sind verbindliche Grundlage. Die hier neu ausgearbeiteten Detailregeln, Werte und Taxonomie sind noch nicht fachlich freigegeben (R12). Der MVP bleibt bei 37 FR und 18 NFR; Erweiterungsmodelle begründen keinen zusätzlichen Umfang.

## Begrenzter Planungsumfang

C besitzt eine aktive datierte Woche mit sieben Tagesansichten und frei definierbaren Slots. Es ist kein allgemeiner Kalender oder Aufgabenmanager. Vorgeschlagen wird Montag–Sonntag; der Benutzer entscheidet Tagesbeginn/-ende und Slotstruktur. Anfangs dürfen keine Woche oder leere Tage bestehen. Ein leerer Tag löst keine Vollplanung aus.

Aufbewahrte Wochen werden zur Erhaltung bestehender eigener Daten benötigt, nicht als Auftrag zu einer Mehrkalender-, Such- oder Serienverwaltung. Keine automatischen Terminserien (FR-036), Zeitzonenwechsel, Datumsgrenzen überschreitenden Einträge oder externe Synchronisierung.

## Zeitstruktur

Ein Tag hat ein Datum und einen gültigen Bereich innerhalb dieses Datums. Start liegt vor Ende; 24:00 ist nur Endmarke. Slots liegen vollständig darin und überschneiden sich nicht. Angrenzende Slots 10–11 und 11–12 sind zulässig; 10–11 und 10:30–11:30 nicht. Die manuell eingegebene lokale Uhrzeit wird nicht still aufgrund eines Zeitzonenwechsels umgerechnet. Zeitumstellungs-Sonderfälle bleiben CQ-005 vor technischer Freigabe zu konkretisieren.

Ein Slot besitzt den Basiszustand verfügbar, bewusst frei oder nicht verfügbar. Mit einem aktiven Eintrag ist er abgeleitet belegt. Vorschlag: ein aktiver Eintrag pro Slot; dessen Start und Gesamtblock sind explizit, können innerhalb des Slots liegen, aber nicht hinausreichen. Nicht genutzte Restzeit wird nicht automatisch ergänzt. Bei Wunsch nach mehreren Aktivitäten sind getrennte nicht überlappende Slots anzulegen.

## Unterschiede der Zeitbedeutungen

| Begriff | Verhalten |
| --- | --- |
| Verfügbar, ohne Eintrag | Manuelle Auswahl möglich; optionale Vorschläge nur auf ausdrückliche Anforderung FR-037 |
| Belegt | Eintrag verhindert zweite gleichzeitige Belegung; gezieltes Ersetzen bleibt möglich |
| Bewusst frei | Keine automatische Planung oder Vorschläge; Benutzer muss zuerst explizit freigeben |
| Nicht verfügbar | Harte zeitliche Sperre; keine Freizeitbelegung |
| Bevorzugtes Zeitfenster | Weicher Wunsch mit sichtbarer Abweichung oder ausdrücklich harte persönliche Grenze |
| Ausgeschlossenes Zeitfenster | Harte Sperre unabhängig von Favoriten und Interessen |

Bewusst frei und nicht verfügbar werden nicht synonym dargestellt: beide schützen Zeit, aber benennen unterschiedliche Absichten. Das Sperren, Verkürzen oder Entfernen eines belegten Slots verlangt vorher eine ausdrückliche zulässige Verschiebung/Entfernung des Eintrags; keine implizite Löschfreigabe durch Slotänderung.

## Manuelle Vorgänge

| Vorgang | Prüfung vor Bestätigung | Ergebnis / Abbruch |
| --- | --- | --- |
| Aus Entdeckungsmodus übernehmen | Zielwoche/-tag/-slot wählen, neue Kontextprüfung, gewählte Gesamtzeit und Kosten | Nur bestätigte passende Aktivität als geprüfter Eintrag; sonst Gründe, alte Daten unverändert |
| Direkten eigenen Eintrag erstellen | Konkrete eigene Aktivität mit Pflichtangaben erfassen, gleiche Zielprüfung | Keine ungeprüfte Textnotiz als scheinbar passende Aktivität |
| Verschieben | Zielscope, Kategorie, Fakten, Zeit und Slotfreiheit prüfen | Quelle erst mit bestätigtem gültigem Ziel gemeinsam ändern |
| Ersetzen | Neuen Kandidaten und Gesamtblock vollständig prüfen; ursprünglichen Eintrag bis Bestätigung halten | Ersetzt atomar im fachlichen Sinn, kein kurzzeitig verlorener Alterseintrag |
| Entfernen | Konkreten Eintrag und Konsequenz bestätigen | Slot wieder verfügbar; keine automatische Ersatzwahl |
| Slot/Tag ändern | Belegte Einträge und neue Grenzen vorab prüfen | Bei Konflikt Änderung zurückweisen oder zuerst explizite Umplanung |
| Vorgang abbrechen | Keine weitere Prüfung als Zustimmung werten | Gesamter vorheriger bestätigter Zustand bleibt |

„Atomar“ bedeutet fachlich zusammenhängende Übernahme oder gar keine Änderung, ohne eine technische Transaktionslösung festzulegen. Freitext-Notizen ohne notwendige Aktivitätsmerkmale sind kein neuer allgemeiner Aufgabenmodus. Direkte persönliche Freizeitideen werden über FR-040/FR-004 zu prüfbaren eigenen Aktivitäten; eine Übernahme in die gemeinsame persönliche Bibliothek ist sichtbar.

## Gesamter Zeitblock und Zielkontext

Vorbereitung, Hauptdauer, Wege- und Nachzeit zählen. Ein freier 60-Minuten-Slot kann RA-006 mit 60 Minuten aufnehmen, RA-007 mit 75 nicht. Ein bevorzugter Studioblock 10–14 Uhr ist subjektiv; als harte Grenze muss der **gesamte** Block darin liegen. 13–14 Uhr passt, 13:30–14:30 nicht. Es werden weder Anbieteröffnungen noch Auslastungen erfunden.

Tages-Kategoriesperren und persönliche Voraussetzungen des Zieldatums gelten auch für verschobene Favoriten. Die heutigen spontanen Sitzungsangaben werden nicht ungefragt zu Zukunftsfakten. Ein ungeklärter Zielkontext sperrt neue bestätigte Übernahme; der Benutzer kann Angaben bewusst klären oder eine andere Idee wählen.

## Änderungen nach der Planung

Eigene Aktivität bearbeitet, Ausrüstung geändert, Präferenz angepasst oder Katalog aktualisiert: betroffene Einträge bleiben mit ihrem bisherigen Snapshot sichtbar und belegt, erhalten Prüfbedarf mit Grund. Keine automatische neue Dauer, Quelle oder Platzierung. Nach bewusster Übernahme des aktuellen Standes ist erneut zu prüfen; unpassender neuer Stand ersetzt den alten nicht. Quellenlöschung erhält die Planhistorie als nicht auflösbaren Bezug.

## Wochenwechsel

1. Zielstartdatum anzeigen und bestätigen lassen; bisherigen Wochenstand halten.
2. Bestehende Zielwoche reaktivieren oder neue Woche mit sieben leeren Tagesansichten anlegen.
3. Bisherige Woche als aufbewahrt markieren und genau die Zielwoche aktivieren.
4. Bei Abbruch oder ungültiger Zielwahl bleibt alles unverändert.

Keine automatische Kopie von Slots oder Einträgen, keine stillen Datumsverschiebungen und keine Löschung. Rückkehr zur vorherigen Woche zeigt ihre erhaltenen Einträge. Export umfasst auch aufbewahrte Wochen; ein Import mit mehreren aktiven Wochen ist ungültig. Ein später ausdrücklich gewünschter Kopiermechanismus wäre eine separate Umfangsentscheidung.

[Zustandsmodell](planning-state-model.md) · [Scopes](context-and-scope-rules.md) · [TC-040–051](functional-test-cases.md) · [FR-028–040](../03-requirements/functional-requirements.md).
