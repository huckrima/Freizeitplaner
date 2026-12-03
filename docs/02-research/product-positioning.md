# Positionierungsoptionen

Stand: 2026-12-03. Alle Optionen und Umfangsangaben sind **vorläufige Bewertungen**, keine Produkt-, Architektur- oder MVP-Entscheidung. Nachweise zu bestehenden Alternativen stehen in [Matrix](feature-matrix.md) und [Wettbewerbsanalyse](competitor-analysis.md).

| Option | Konkretes Problem | Abgrenzung / Gegenargument | Erwartbarer funktionaler Umfang | Einstiegshürden | Abhängigkeiten / Risiken | Eignung für kleinen günstigen MVP (Bewertung) |
| --- | --- | --- | --- | --- | --- | --- |
| POS01 – Freizeitideen-Generator | Gerade keine Idee | P01/P03/P04 lösen bereits ähnliche Wahlaufgaben; Zufall allein differenziert kaum. | Kleiner kuratierter Pool, wenige Filter, Zufall, verständliche Detailkarte | Inhalt muss ohne langes Onboarding passen | Austauschbare Ideen, ungeprüfte Voraussetzungen | Gut begrenzbar, aber Nutzen gegenüber Papierliste/Roulette fraglich. |
| POS02 – Persönlicher Freizeitplaner | Bekannte Aktivitäten flexibel verteilen | P05–P09 können bereits eigene Einträge/Zeiten verwalten. | Zeitslots, Verschieben, freie Zeit, eigene Aktivitäten; Wiederholungen als mögliche spätere Ergänzung | Plan vor Nutzung einrichten | Kalenderkonflikte, Wiederholungen, Funktionsumfang | Nur bei enger Begrenzung; Gefahr eines weiteren allgemeinen Planers. |
| POS03 – Interessen-/Hobby-Entdecker | Interesse in erste Erfahrungen übersetzen | P02 bietet Profil und Bewertungen; Unterschied eher an konkreten Probehandlungen zu prüfen. | Kleine Einstiegsaktivitäten, freiwillige Interessenangaben, Rückmeldung | Profilpflege, freiwillige Selbsteinschätzung | H05 unvalidiert; zu frühe oder starre Profilzuordnung | Kleiner Probekatalog denkbar; breites intelligentes Profil deutlich anspruchsvoller. |
| POS04 – Kontextbezogener Aktivitätsempfehler | Passende Idee unter realen Bedingungen wählen | P01/P04 berücksichtigen bereits Kontext; P11/P12 sind orts-/routenspezifisch stark. | Wenige transparente Bedingungen, nur passende Treffer, Nulltreffer erklären, eigene Ausschlüsse | Je mehr Bedingungen, desto mehr Eingaben | Datenqualität, unbekannte Ausrüstung/Anreise, Widersprüche | Gut begrenzbar bei manuellen Angaben; externe Echtzeitdaten würden Umfang erhöhen. |
| POS05 – Spontane Auswahl plus freiwillige Planung | Idee jetzt wählen oder locker vormerken | Kombination ist kein bewiesenes Alleinstellungsmerkmal; P15 verbindet im Reisekontext bereits Auswahl und Plan. | POS04-Kern mit optionalem Vormerken in wenige eigene Slots; bewusst unverplante Zeit | Zwei Modi können den Einstieg verkomplizieren | Filter- und Planungskomplexität addieren sich; Kombinationsbedarf unvalidiert | Bedingt geeignet, wenn Planung eng bleibt und keine externe Kalender-/Wetterintegration vorausgesetzt wird. |

## Vorläufige Empfehlung R03

**POS04 als einfachen Einstieg und POS05 als zu prüfende Erweiterungsrichtung untersuchen.** Eine Person sollte zunächst eine passende konkrete Handlung erhalten können; freiwilliges Vormerken darf den Einstieg nicht voraussetzen. Begründung: Kontextwahl passt zur Vision und ist enger begrenzbar als ein vollständiger Planer oder lernendes Interessenprofil. Bestehende Roulettes sind dabei ernsthafte Gegenangebote, keine übersehene Konkurrenz.

Ein möglicher Prüfgegenstand für P03 wäre ein kleiner handgepflegter Beispielpool mit manueller Zeit-/Budget-/Umgebungswahl, eigenen Einträgen und erklärbaren Treffern. Ob eine Planübernahme ins erste MVP gehört, ist ausdrücklich offen. Umfang, Kataloggröße und Erfolgskriterien werden hier nicht freigegeben. Keine Wahl von Framework, Speichertechnik, KI-Dienst, Lizenz oder Hosting.

## Was gegen die Empfehlung spricht

- Der Mehrwert gegenüber P01/P04 könnte zu klein sein.
- Nur wenige Aktivitäten könnten langweilig wirken; ein breiter Pool erhöht den Pflegebedarf.
- Manuelle Kontextangaben können mehr Aufwand erzeugen als eine schnelle Eigenentscheidung.
- Eine optionale Wochenplanung könnte der eigentliche Nutzen sein; dann wäre der vorgeschlagene Einstieg falsch.
- Ein Nischenfokus auf besondere lokale Angebote würde andere Daten und einen anderen Umfang verlangen.

## Monetarisierung vorbereiten, nicht entscheiden

Die beobachteten Modelle reichen von kostenlos/lokal (P10) über Werbung (P01/P03/P04), Freemium (P02/P05/P09), Abo (P07) bis zu Buchungs-/Ticketgeschäft (P14/P16). Daraus folgt keine Zahlungsbereitschaft für Freizeitplaner. Werbefreiheit ist als Grundsatz sinnvoll, aber nicht automatisch finanzierbar oder ein Alleinstellungsmerkmal.

R05: Für O10 zuerst tatsächlichen Pflege-/Betriebsbedarf und Nutzerwert klären; keine Werbung, Tracking- oder Bezahlfunktion aus den Vergleichsmodellen übernehmen. Möglichst geringe laufende Kosten bleiben Vorgabe; ob das Produkt kostenlos, durch Einmalkauf oder anders getragen wird, bleibt offen. Verweis: [Geschäftsmodellvergleich](feature-matrix.md).
