# Empfehlung für Zielgruppen und Nutzungssituationen

Stand: 2026-12-03 · REQ-001 nach Auftrag 004: fachliche Anforderungsbasis angenommen, MVP C (37 FR / 18 NFR) freigegeben. Neue P04-Detailregeln bleiben zur Prüfung; keine Implementierungsfreigabe.

Priorisiert werden **Situationen**, keine demografischen Merkmale. Z01–Z06 stammen aus RES-001 und bleiben Hypothesen. Die konzeptionelle Priorisierung R07 wurde mit Auftrag 004 als O01-Beschluss angenommen (D014); sie ist weiterhin kein empirisch bestätigtes Segment. [Marktgrundlage](../02-research/target-group-hypotheses.md) und [Problemhypothesen H01–H07](../02-research/problem-validation.md) bleiben in ihrer Evidenzgrenze gültig.

| Hypothese | Relevante Situationen | Empfehlung für erste Version | Begründung / Gegenargument |
| --- | --- | --- | --- |
| Z01 – spontane Zeitfenster | SZ01/SZ02/SZ10/SZ14 | Primär: schnell konkrete, unter Angaben passende Freizeit wählen | Direkter Nutzenpfad; eine eigene Liste kann bereits ausreichend sein. |
| Z03 – begrenztes Budget | SZ02/SZ03/SZ16 | Primärer Kontext quer zu Z01/Z06 | 0-Euro-Grenzen, fehlendes Material und Nebenzeiten sind klar prüfbar; Verbreitung des Bedarfs ungeklärt. |
| Z06 – flexible Planung | SZ05/SZ06/SZ12/SZ13/SZ15 | Zweiter primärer Nutzungspfad: bekannte Ideen direkt planen oder passende Ideen übernehmen | Verbindet POS04 und POS05; nicht jeder Entdecker muss planen. Zusatznutzen gegenüber Kalender ist offen. |
| Z02 – größere freie Tagesabschnitte | SZ06/SZ11/SZ15 | Sekundär | Freie Zeit bedeutet keinen Wunsch nach Vollplanung; keine generelle Lebensoptimierung anbieten. |
| Z05 – Abwechslung | SZ06/SZ07/SZ21 | Sekundär, über manuelle Kategorienwahl mitbedienbar | Keine automatische Abwechslungsquote; Vielfalt und nachhaltige Nutzung sind nicht untersucht. |
| Z04 – neue Hobbys/Interessen | SZ03/SZ09/SZ19 | Sekundärer Einstieg über Kategorien/Basisinteressen; langfristig zentraler eigener Pfad | Das differenzierte Interessen-/Erfahrungsprofil wird nicht aufgegeben, aber nicht vollständig ins erste MVP gedrängt. |

## Mit Auftrag 004 angenommene Priorisierung R07

Die erste Version sollte zwei unabhängig benutzbare Situationen verbinden: **eine passende Idee jetzt auswählen** und **eine eigene lockere Woche gestalten**. Budget/Ausrüstung sind Querbedingungen, keine demografische Zielgruppe. Primär sind damit Z01 und Z06 mit besonderer Prüfung von Z03; Z02/Z04/Z05 sind sekundär, ohne ihre langfristige Bedeutung zu verlieren.

Die persönliche Eignung für den Projektinhaber wird ausschließlich an den im Auftrag formulierten Zielen beurteilt: Interessen entdecken, spontane Wahl und manuell flexible Planung. Private Lebensumstände sind keine öffentliche Persona. Variante C entspricht diesen geäußerten Produktzielen konzeptionell am stärksten; Zufriedenheit oder spätere Nutzung sind damit nicht vorhergesagt.

## Vergleich mit einfachen Ersatzlösungen

Die Tabelle ist eine **konzeptionelle Szenarioanalyse**, kein praktisch ausgeführter Nutzer- oder Produkttest. Papier/Notizen können vom Nutzer manuell entsprechend erweitert werden; ihr Prüfaufwand ist nicht gemessen. Bei bestehenden Freizeit-Apps werden nur belegte Überschneidungen aus RES-001 genannt, keine unbekannte Funktion als fehlend behauptet.

| Szenario | Papierliste | Eigene Notizen | Gewöhnlicher Kalender | Zufallsgenerator | Bestehende Freizeit-/Planungs-App |
| --- | --- | --- | --- | --- | --- |
| [SZ01](use-cases.md#sz01) | Bekannte Ideen ablesen | Freie Suchwörter/Ideenliste | Zeit notieren, Idee selbst wählen | Nur aus zuvor passenden Optionen ziehen | Zeit-/Kontextwahl bei Produkten P01/P04 dokumentiert |
| [SZ02](use-cases.md#sz02) | Kosten je Idee manuell prüfen | Zusatzkosten selbst notieren | Budget nicht automatisch aus Termin ableiten | Vorher auf echte 0-Euro-Ideen begrenzen | Budgetfilter P01; Prüfung aller Nebenpreise nicht bestätigt |
| [SZ03](use-cases.md#sz03) | Material bei jeder Idee abgleichen | Eigene Bestandsnotiz | Termintitel ersetzt keine Materialprüfung | Ungeeignete Lose vorher entfernen | Inventarabgleich im Research nicht verifizierbar |
| [SZ04](use-cases.md#sz04) | Innenliste manuell wählen | Regenhinweis ergänzen | Outdoor-Termin selbst ersetzen | Nur Innenoptionen aufnehmen | P01 manuelle Innen-/Außenwahl; keine automatische Wetterzusage |
| [SZ05](use-cases.md#sz05) | Zeitvorliebe neben Idee schreiben | Vorliebe dokumentieren | Manuell im Fenster eintragen | Uhrzeitprüfung vorher selbst leisten | Zeitpräferenzfunktion der direkten Apps unbekannt |
| [SZ06](use-cases.md#sz06) | Wochenblatt mit freien Feldern | Lose Wochenstruktur | Starker Ersatz für eigene Slots | Kein Plan allein durch Ziehung | Flexible Planer vorhanden; Integrationsnutzen ungeprüft |
| [SZ07](use-cases.md#sz07) | Lernideen heute übergehen | Tagessperre notieren | Termin nur manuell vermeiden | Lernlose vorher entfernen | Tagesweise Kategoriesperre öffentlich nicht bestätigt |
| [SZ08](use-cases.md#sz08) | Eigene Idee ergänzen | Eigener Inhalt unmittelbar möglich | Eigene Idee als Termin | Eigene Optionen eintragen | Eigene lokale Ideen bei P03 dokumentiert |
| [SZ09](use-cases.md#sz09) | Neue Rubrik durchsehen | Interessenliste ergänzen | Termin braucht zuvor Idee | Aus unbekannten Optionen ziehen | Hobbyprofile bei P02 dokumentiert |
| [SZ10](use-cases.md#sz10) | Keine Idee als passend markieren | Konflikte manuell notieren | Freien Slot leer lassen | Keine ungeprüfte Ersatzoption ziehen | Detailliertes Nulltrefferverhalten unbekannt |
| [SZ11](use-cases.md#sz11) | Eigene Einschätzung je Idee | Energienotiz je Tätigkeit | Termin sagt nichts über Energie | Vorher subjektiv eingrenzen | Energiequalität nicht praktisch getestet |
| [SZ12](use-cases.md#sz12) | Dauer gegen Slot abgleichen | Nebenzeiten selbst ergänzen | Guter Zeitvergleich; Idee selbst prüfen | Alle Ziehoptionen vorfiltern | Planer können ersetzen; vollständige Eignung unbekannt |
| [SZ13](use-cases.md#sz13) | Radieren/neu schreiben | Notiz ändern | Starker Ersatz fürs Verschieben/Entfernen | Neuziehen ersetzt keinen Planeintrag | Flexible Planer dokumentiert, kein Alleinstellungsbeleg |
| [SZ14](use-cases.md#sz14) | Fragezeichen sichtbar lassen | Unbekannt ausdrücklich notieren | Termin gibt keine Bestätigung | Unklare Optionen herausnehmen | Umgang mit unknown nicht durchgängig belegt |
| [SZ15](use-cases.md#sz15) | Feld bewusst leer/gesperrt lassen | Keine Vorschläge ergänzen | Zeit bewusst blocken | Generator nicht für diese Zeit nutzen | Schutz unverplanter Zeit öffentlich nicht umfassend bestätigt |
| [SZ16](use-cases.md#sz16) | Nur zuhause erreichbare Ideen | Anreisebestätigung selbst pflegen | Anreisezeit selbst berücksichtigen | Ortsgebundene Optionen vorab prüfen | Outdoor-Portale P11/P12 liefern andere Orts-/Routendaten |
| [SZ17](use-cases.md#sz17) | Papierkopie/physische Ablage | Export hängt vom Notizmittel ab | Sicherung abhängig vom Kalender | Kein persönlicher Bestand zwingend | P03/P10 lokal; genaue Importfunktionen unbekannt |
| [SZ18](use-cases.md#sz18) | Einzelwiederholungen handschriftlich | Serienausnahmen notieren | Starker Ersatz mit Serienfunktion | Generator löst keine Serie | Wiederholungen bei Planern dokumentiert |
| [SZ19](use-cases.md#sz19) | Eigenes Reflexionsblatt | Freiwillige Erwartung/Erfahrung notieren | Kein Schluss aus Terminerledigung | Auswahl ist keine Erfahrung | P02 erfasst Hobbys/Feedback; keine H05-Validierung |
| [SZ20](use-cases.md#sz20) | Quelle/Datum bei Idee notieren | Öffnung/Wetter aktuell selbst recherchieren | Termin ersetzt keine Quellenprüfung | Nur bestätigte Optionen verwenden | Spezialplattformen bieten konkrete Teilinformationen |
| [SZ21](use-cases.md#sz21) | Liste manuell aktualisieren | Änderungen selbst prüfen | Termine gesondert anpassen | Optionen vor nächster Ziehung pflegen | Personalisierung dokumentiert; nicht alle Folgen von Änderungen verifiziert |

Produkt-IDs P01 usw. bezeichnen den [RES-001-Katalog](../02-research/market-overview.md), nicht Projektphasen. Die Unterschiede sind Arbeitsannahmen; kein Zeitgewinn oder Nutzervorteil wurde gemessen. O01 ist als bedürfnisbezogene Priorisierung und POS04/POS05-Verbindung entschieden, ohne Marktvalidierung. Historische Entscheidungsgrundlage: [DP-O01](decision-proposals.md#dp-o01).
