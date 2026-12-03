# Aktivitätenmodell

Stand: 2026-12-03 · CON-001 / Auftrag 004 · **Fachlicher Vorschlag zur Prüfung**, keine Implementierungsfreigabe.

Die Produktbeschlüsse D014–D019 sind verbindliche Grundlage. Die hier neu ausgearbeiteten Detailregeln, Werte und Taxonomie sind noch nicht fachlich freigegeben (R12). Der MVP bleibt bei 37 FR und 18 NFR; Erweiterungsmodelle begründen keinen zusätzlichen Umfang.

## Konkrete Handlung und Herkunft

Eine Aktivität benennt eine ausführbare Handlung, nicht nur ein Hobby. „Fotografie“ ist ein Interesse, „30 Minuten eine fiktive Runde mit Kamera fotografieren“ eine Aktivität. Gleichnamige eigene und vorgegebene Aktivitäten bleiben verschiedene IDs. Eine Bearbeitung erzeugt einen neuen fachlichen Versionsstand; historische Planeinträge behalten ihren damaligen Stand.

Pflicht **als Merkmalsfeld** bedeutet, dass auch ein expliziter unbekannt-Status zulässig sein kann. Pflicht **für passend** bedeutet dagegen, dass die notwendige Information vor der bestätigten Auswahl geklärt sein muss.

## Merkmale des C-Kerns

| Merkmal | Werte / Pflicht | Fachliche Regel |
| --- | --- | --- |
| ID, Version, Katalogversion | Nicht leere eindeutige ID, nachvollziehbare Version; eigene Aktivität mit eigenem Versionsbezug | Keine fremde Identität übernehmen; Version nicht still überschreiben. |
| Titel, Beschreibung, Handlungsanweisung | Titel und konkrete Handlung Pflicht; Beschreibung kann darin enthalten sein | Abstrakter Titel allein genügt nicht. |
| Kategorien | Mindestens eine gültige CAT-ID, mehrere möglich | Eine geltende harte Kategoriesperre reicht zum Ausschluss. |
| Herkunft | Vorgegeben oder eigene Aktivität; Quellen-/Erstellbezug Pflicht | Synthetische Inhalte ausdrücklich markieren; keine realen Quellen erfinden. |
| Mindestdauer, empfohlene Dauer | Minuten größer null oder explizit unbekannt; bekannt empfohlen mindestens bekanntes Minimum | Standard ist empfohlene Dauer; kürzer nur ausdrücklich und mindestens bekannte Mindestdauer. |
| Vorbereitungs-, Wege-, Nachbereitungszeit | Je notwendiger Zeitanteil Minuten mindestens null oder unbekannt | Bestätigt nicht erforderlich wird als bekannte null mit Begründung abgebildet. |
| Erforderliche Kosten | Notwendige Gesamtausgabe im konkreten Kontext mindestens null oder unbekannt; Währung benennen | Kein Schluss kostenlos aus fehlendem Preis; alle notwendigen Nebenausgaben einbeziehen. |
| Optionale Kosten | Getrennte bekannte Zahl oder unbekannt, ausdrücklich verzichtbar | Nur wirklich abwählbare Ausgaben; für ausgewählte kostenpflichtige Variante erneut Budget prüfen. |
| Umgebung | Innen, außen, beides bei unveränderten Voraussetzungen, unbekannt | Ändert eine Variante Dauer/Material/Kosten, wird sie als eigene konkrete Aktivität beschrieben. |
| Ausrüstungsbedarf | Bekannt leere Liste, bekannte UND-/ODER-Gruppen oder unbekannt | Leere bestätigte Liste ist ohne Material; unbekannte Liste ist nicht materialfrei. |
| Weitere Voraussetzungen | Bekannt keine, bekannte notwendige Aussagen/Gruppen oder unbekannt | Zugang, Begleitung, Anmeldung ggf. manuell bestätigen; Vorlieben sind keine Voraussetzungen. |
| Spontane Durchführbarkeit | Ja, nein, unbekannt mit Kontextbezug | Fehlende Vorbereitung oder Anmeldung nicht als ja auslegen; für spätere Planung am Zielkontext prüfen. |
| Persönliche Zeitpräferenz | Separate persönliche Vorgabe, optional und hart/weich explizit | Nicht als objektiv geringe Auslastung oder Öffnung im Katalog speichern. |

## Zeit und Kosten

Notwendige Gesamtzeit = gewählte Hauptdauer + notwendige Vorbereitung + notwendige Wegezeit + notwendige Nachbereitung. Der gesamte Block muss passen. Nebenzeiten werden nicht abgeschnitten; unbekannte Nebenzeit ergibt keine bestätigte Gesamtzeit. Beispiel REF-0.1 RA-006: 30 + 20 + 0 + 10 = 60 Minuten. Ein 59-Minuten-Fenster reicht nicht. RA-027 darf nach ausdrücklicher Wahl 20 statt empfohlenen 40 Minuten dauern, nicht weniger als das bekannte Minimum 20.

Erforderliche Kosten sind die für diese Durchführung zusätzlich notwendigen Ausgaben einschließlich Material-/Wege-/Zugangskosten, soweit erforderlich. Kostenanteile dürfen nicht doppelt gezählt werden. Im Referenzkatalog ist die notwendige **Gesamtsumme** bereits fixtureseitig bestätigt; Materialbestand allein würde im echten Modell keine unbekannten Zusatzkosten auflösen. Unbekannte Währung oder unvereinbare Währungen sind vor Budgetvergleich zu klären; keine Umrechnung im MVP. Der fachliche Referenzfall verwendet EUR.

## Unbekanntes und Integrität

Ein Datensatz mit gültiger ID und explizit unbekannten Kosten ist strukturell gültig, jedoch noch zu klären. Negative notwendige Kosten, negative Nebenzeiten, empfohlene Dauer unter bekanntem Minimum oder unbekannte Kategorie-IDs sind Struktur-/Wertfehler. Solche Katalogeinträge werden mit Grund zurückgestellt. Bei eigenen Bearbeitungen wird der fehlerhafte neue Stand nicht bestätigt; der bisherige Stand bleibt.

Eine bestätigte leere Ausrüstungsliste verlangt keine pauschale Besitzabfrage. Ein fehlender persönlicher Bestandseintrag zu einem tatsächlich erforderlichen Gegenstand ist unbekannt. „Fahrrad fehlt“ ist bekannt verletzt, nicht unbekannt. Alternative Stift **oder** Bleistift benötigt nur eine bestätigte Option; Papier kann zusätzlich per UND erforderlich sein.

## Spätere Merkmale ohne Scope-Erweiterung

| Merkmal | Abgrenzung |
| --- | --- |
| Wetter, Jahreszeit, Tageslicht | FR-041–043: strukturierte Spezialfilter später. Ein heute bereits als notwendig bekannter Tageslichtbezug darf generisch als ungeklärte Voraussetzung sichtbar sein. |
| Tageszeit, Entfernung, Öffnungszeiten | FR-044–046 später. Keine automatische Berechnung, Ortssuche oder Öffnungszusage im C-Kern. |
| Körperliche/mentale Energie, Personenanzahl, Mobilität | FR-018/019/021 später als gezielte Filter; notwendige konkrete Voraussetzung bleibt dennoch zu prüfen. |
| Erfahrungswerte | FR-048–052 später, freiwillig; keine automatische Freude-/Leistungsbewertung. |
| Automatische Kontextquellen | FR-047 später und gesondert zu genehmigen; keine API, Konto- oder Kostenanlage. |

Verknüpfungen: [ENT-001/006](domain-model.md) · [Katalog REF-0.1](reference-activities.md) · [BR-007–011](recommendation-rules.md) · [TC-001–014](functional-test-cases.md).
