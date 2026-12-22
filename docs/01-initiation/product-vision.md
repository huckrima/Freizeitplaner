# Produktvision

Stand: 2026-12-03 · Produktvision aus Auftrag 001; Produktbeschlüsse aus Auftrag 004 fortgeschrieben. Keine empirische Validierung.

## Problemstellung

Viele Menschen haben freie Zeit und dennoch keine passende Idee. Vorschläge scheitern etwa am Budget, fehlender Ausrüstung, ungünstiger Tageszeit, Wetter, Entfernung oder notwendiger Vorbereitung. Andere Aktivitäten klingen gut, entsprechen aber nicht der Freude an der Tätigkeit selbst. Das sind Ausgangsannahmen des Auftrags, keine Ergebnisse einer bereits durchgeführten Markt- oder Nutzerstudie.

Kalender, To-do-Listen und Produktivitätsanwendungen unterstützen vor allem Verwaltung und Planung. Freizeitplaner soll zusätzlich die Auswahl passender Erlebnisse unterstützen. Die Abgrenzung zu konkreten Wettbewerbern wird erst in P02 untersucht.

## Vision und Nutzen

**Mehr erleben, statt Zeit totzuschlagen.**

Eine eigenständige responsive Web-Anwendung soll persönliche Freizeitgestaltung, Interessenfindung und flexible Tages- und Wochenplanung verbinden:

1. **Entdecken:** Interessen erkunden und konkrete Freizeitmöglichkeiten finden.
2. **Gestalten:** Tage und Wochen entsprechend eigener Wünsche zusammenstellen.
3. **Erleben:** Eine spontan und realistisch umsetzbare Aktivität auswählen.

Freizeit darf zweckfrei sein. Erholung, Unterhaltung und Genuss sind gleichberechtigte Möglichkeiten. Die Anwendung soll weder psychologische Diagnosen stellen noch die Leistungsfähigkeit bewerten.

## Vorgesehene Funktionsbereiche

Alle folgenden Funktionen sind Teil des Zukunftsbilds. Es gibt noch keine Umsetzung. Auftrag 004 hat den begrenzten C-MVP mit 37 FR und 18 NFR Must-have gewählt; übrige Zukunftsfunktionen sind damit nicht automatisch freigegeben.

### Aktivitätenbibliothek

Ein strukturierter Aktivitätenpool soll Kategorien mit Mehrfachzuordnung, Suche und Filter bieten. Eigene Aktivitäten sollen erstellt, bearbeitet und entfernt sowie Aktivitäten favorisiert oder ausgeschlossen werden können. Ein Vorschlag beschreibt eine konkrete Handlung, beispielsweise „15 Minuten eine Tasse zeichnen“, statt nur „Zeichnen“ als Hobby zu nennen. Eine vollständige Bibliothek wird in INIT-001 nicht erstellt.

### Interessenprofil

Das Profil soll folgende Blickwinkel unterscheiden können:

- Freude an der Tätigkeit selbst.
- Interesse am Ergebnis.
- Angenehme Wunschvorstellung.
- Neugier auf neue Tätigkeiten.
- Fehlendes Interesse.
- Regelmäßige oder gelegentliche Interessen.

Diese Einordnungen dienen der Orientierung und sind keine Diagnosen. Ob sie kombiniert werden können und wie sie Empfehlungen beeinflussen, bleibt für P03/P04 zu klären. Änderungen persönlicher Interessen müssen im späteren Konzept berücksichtigt werden.

### Spontaner Entdeckungsmodus

Vorschläge sollen die aktuelle Situation berücksichtigen. Mögliche Filter sind:

| Bereich | Vorgesehene Kriterien |
| --- | --- |
| Zeit | Verfügbare Dauer, Tageszeit, Tageslicht, Jahreszeit |
| Geld | Budget |
| Umgebung | Drinnen/draußen, Wetter |
| Voraussetzungen | Ausrüstung, Vorbereitung, spontane Verfügbarkeit, gegebenenfalls Öffnungszeiten |
| Erreichbarkeit | Mobilität, Entfernung |
| Persönliche Situation | Körperlicher und mentaler Energiebedarf, alleine/gemeinsam, Interessen |

Eine Zufallsauswahl soll nur aus tatsächlich passenden Aktivitäten erfolgen. Herkunft und Aktualität von Angaben sowie der Umgang mit fehlenden Informationen werden in P04 definiert. Automatische Wetter-, Standort- oder Öffnungszeitabfragen sind damit nicht freigegeben.

**Vorläufige Empfehlung R01:** Bei null Treffern eine verständliche Rückmeldung geben und Änderungen an Filtern anbieten. Harte Bedingungen sollen nicht stillschweigend gelockert werden. Die Unterscheidung zwischen zwingenden Bedingungen und weichen Präferenzen ist noch fachlich festzulegen.

### Tages- und Wochenplanung

Geplant sind individuelle Zeitslots, frei definierbare Tagesstrukturen und eine manuelle Zusammenstellung von Tagen und Wochen. Aktivitäten sollen verschoben und ausgetauscht werden können; wiederkehrende Aktivitäten, bevorzugte und ausgeschlossene Zeitfenster, zeitweise deaktivierte Kategorien und optionale Vorschläge für freie Zeitfenster gehören zum Zukunftsbild. Bewusst unverplante Zeit ist ein gleichwertiger Zustand.

Synthetisches Beispiel: Eine Person bevorzugt Fitnessstudio-Besuche zwischen 10 und 14 Uhr, weil sie das Studio dann als weniger ausgelastet erlebt. Das ist eine persönliche Präferenz. Daraus darf keine allgemeine Aussage über die objektive Auslastung eines Studios entstehen.

### Anpassbare Lebensbereiche

Vorläufige Kategorien sind Sport und Bewegung; Natur und Aufenthalt draußen; Genuss und Lebensqualität; Kreativität und Handwerk; Wissen und persönliche Entwicklung; Mobilität und Entdeckungen; Kultur und Unterhaltung; Zwischenmenschliches; Erholung.

Eine Aktivität darf mehreren Kategorien angehören. Eigene Kategorien und das Ausblenden bestehender Kategorien sind vorgesehen. Die Taxonomie ist vorläufig und keine freigegebene unveränderliche Datenstruktur.

### Freiwilliges Erfahrungsprofil

Langfristig soll freiwillig erfasst werden können, ob eine Aktivität ausgeübt wurde, Freude bereitete, in der Vorstellung attraktiver war und wiederholt werden soll. Das soll persönliche Empfehlungen verbessern. Es dient keiner Leistungsbewertung. Die konkrete Verarbeitung, Löschung und Darstellung wird erst fachlich und technisch ausgearbeitet.

## Produktgrundsätze – Projektvorgaben in Entwurfsfassung

Die folgende Wiedergabe der Vorgaben des Projektinhabers ist verbindliche Grundlage der Konzeption; sie ist keine Behauptung bereits erfüllter Produkteigenschaften:

- Benutzerfreundlichkeit vor Funktionsumfang.
- Realistische Empfehlungen vor beliebiger Ideenmenge.
- Selbstbestimmung vor starren Routinen.
- Datenschutz und Datensparsamkeit.
- Keine manipulativen Engagement-Mechanismen und kein Zwang zur täglichen Nutzung.
- Keine Werbung oder Tracking-Integration ohne ausdrückliche Freigabe.
- Möglichst geringe beziehungsweise keine laufenden Betriebskosten.
- Möglichst lokale Datenspeicherung in der ersten Entwicklungsstufe.
- Responsive Nutzung auf Desktop, Tablet und Smartphone.
- Barrierearme Gestaltung.
- Wartbare, nachvollziehbare technische Umsetzung ohne unnötige externe Abhängigkeiten.

## Noch nicht entschieden

O01 ist als situationsbezogene Zielgruppenpriorität und POS04/POS05-Verbindung entschieden, O02 als begrenzter C-MVP. Belegte Nachfrage und Produktnutzen bleiben empirisch ungeprüft. O05/O06/O08/O14 sind in ihren Grundsätzen teilweise entschieden; neue Fachmodell-/Regeldetails stehen in CON-001 zur Abnahme. Technische Plattform, Speicher-/Austauschformat, externe Datenquellen, Lizenz, Monetarisierung und Veröffentlichung bleiben offen. Maßgeblich ist das [Entscheidungsregister](../decisions/open-decisions.md). Eine Technologiewahl oder Implementierungsfreigabe folgt aus dieser Vision nicht.
