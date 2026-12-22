# Entscheidungstabellen für Bedingungen

Stand: 2026-12-03 · CON-001 / Auftrag 004 · **Fachlicher Vorschlag zur Prüfung**, keine Implementierungsfreigabe.

Die Produktbeschlüsse D014–D019 sind verbindliche Grundlage. Die hier neu ausgearbeiteten Detailregeln, Werte und Taxonomie sind noch nicht fachlich freigegeben (R12). Der MVP bleibt bei 37 FR und 18 NFR; Erweiterungsmodelle begründen keinen zusätzlichen Umfang.

## DT-01 – Wahrheitswerte

E = erfüllt, V = verletzt, U = unbekannt. Die Tabellen prüfen notwendige Aussagen; persönliche Vorlieben sind keine vierte Wahrheit.

| A | B | A UND B | A ODER B |
| --- | --- | --- | --- |
| E | E | E | E |
| E | V | V | E |
| E | U | U | E |
| V | E | V | E |
| V | V | V | V |
| V | U | V | U |
| U | E | U | E |
| U | V | V | U |
| U | U | U | U |

UND gilt über alle notwendigen Gruppen, ODER ausschließlich innerhalb ausdrücklich zugelassener Alternativen. Eine bestätigt leere Bedarfsliste ergibt keinen Materialbedarf. Eine unbekannte Liste ist keine leere UND-Gruppe.

## DT-02 – Ergebniszustand

| Anfrage | Katalogeintrag | Bekannte harte Verletzung | Notwendiges unknown | Ergebnis |
| --- | --- | --- | --- | --- |
| Ungültig | Beliebig | Beliebig | Beliebig | Anfrage stoppen, Eingabekonflikt erklären |
| Gültig | Strukturell ungültig | Beliebig | Beliebig | Eintrag zurückstellen, gesonderter Katalogfehler; andere weiterprüfen |
| Gültig | Gültig | Ja | Ja oder nein | Nach Angaben nicht passend; Verletzung und zusätzliche Unklarheit erläutern |
| Gültig | Gültig | Nein | Ja | Noch zu klären; nicht in Zufall/neu bestätigter Planung |
| Gültig | Gültig | Nein | Nein | Nach Angaben passend; verbleibende Vorlieben kennzeichnen |

## DT-03 – Zeit und Geld

| Fall | Fachliche Folge | Gegenprobe |
| --- | --- | --- |
| Gesamtzeit 60, verfügbar 59 | Nicht passend | TC-007 |
| Gesamtzeit 60, verfügbar 60 | Zeitbedingung erfüllt | TC-006 |
| Empfohlen 40, verfügbar 30; keine Dauerwahl | Nicht passend; nicht automatisch auf 20 kürzen | TC-037 |
| Bekanntes Minimum 20; ausdrücklich 20 gewählt | Bei übriger Eignung passend | TC-038 |
| Gewählte 15 unter bekanntem Minimum 20 | Ungültige Eingabe | TC-039 |
| Notwendige Wegezeit unbekannt | Noch zu klären, nicht als null rechnen | TC-030 |
| Budget 0, erforderliche Gesamtkosten 5 | Nicht passend | TC-003 |
| Budget 0, erforderliche Gesamtkosten unbekannt | Noch zu klären | TC-004 |
| Erforderlich 0, optional 4 nicht gewählt | Budget erfüllt; optional anzeigen | TC-002 |
| Budgetfilter inaktiv, bekannte Gesamtkosten 5 | Keine Budgetverletzung; 5 anzeigen | TC-035 |
| Budgetfilter inaktiv, Gesamtkosten unbekannt | Notwendige Klärung bleibt | TC-036 |

## DT-04 – Ausrüstung und Kategorien

| Bedingung | Ergebnis |
| --- | --- |
| Bedarf bestätigt keine Ausrüstung | Materialprüfung erfüllt, ohne pauschale Besitzabfrage |
| Bedarf unbekannt | Unbekannt; kein Schluss voraussetzungslos |
| Benötigter Gegenstand im Bestand bestätigt fehlt | Verletzt |
| Benötigter Gegenstand ohne Bestandsaussage | Unbekannt |
| Papier UND (Stift ODER Bleistift); Papier/Stift vorhanden | Erfüllt, Bleistift darf fehlen |
| Papier vorhanden, beide Alternativen fehlen | Verletzt |
| Papier vorhanden, Stift fehlt, Bleistift unbekannt | Unbekannt |
| Mehrfachzuordnung; eine Wurzel hart gesperrt | Verletzt einschließlich Nachfahren |
| Kategorie nur aus Navigation ausgeblendet | Keine fachliche Sperre |
| Favorit und geltender Ausschluss gleichzeitig | Verletzt; gültige Wunschlage, kein Fehler |

## DT-05 – Geltung und Uhrzeiten

| Geltende Vorgaben | Resultat |
| --- | --- |
| Global maximal 0 EUR; Tag maximal 5 EUR | Wirksam maximal 0 EUR, nicht 5 |
| Global innen zwingend; Tag ausschließlich außen zwingend | Ungültiger Anfragekontext, leere Schnittmenge |
| Weich 10–14 Uhr; Gesamtblock 14–15 Uhr | Möglich bei sonstiger Eignung, Abweichung erklären |
| Hart 10–14 Uhr; Gesamtblock 13–14 Uhr | Erfüllt, exakter Endpunkt zulässig |
| Hart 10–14 Uhr; Gesamtblock 13:30–14:30 Uhr | Verletzt trotz teilweise passendem Beginn |
| Heute bestätigt verfügbar; morgen ungeklärt | Für Zielplanung morgen erneut klären |
| Spezifischer weicher Wunsch widerspricht globaler harter Sperre | Harte Sperre bleibt |
| An Ursprung ausdrücklich harte Grenze geändert | Nach Bestätigung vollständig neu prüfen, keine stille Lockerung |

## DT-06 – Auswahl, Planung und Daten

| Zustand / Aktion | Zulässige Reaktion | Unzulässig |
| --- | --- | --- |
| 0 passend, mehrere ungeklärt | Getrennt erklären; explizite Änderungen anbieten | Unknown in Zufall aufnehmen |
| Zufall mit Kandidaten A/B/C, letztes B | Nächste Menge A/C gemäß Vorschlag BR-019 | Ausgeschlossenen Kandidaten neu aufnehmen |
| Zufall mit einzigem A, letztes A | Wiederholung mit Hinweis zulässig | Leere Zufallsausgabe als technischen Fehler tarnen |
| Ziel bewusst frei oder nicht verfügbar | Keine automatische Auswahl/Belegung; erst separat freigeben | Vorliebe als Überschreibungsfreigabe nutzen |
| Verschieben unzulässig oder abgebrochen | Ausgangseintrag und Ziel unverändert | Alten Eintrag vor Zielprüfung entfernen |
| Quelle geändert/gelöscht | Bestehenden Eintrag/Snapshot halten, Prüfbedarf | Still ersetzen/löschen |
| Wochenwechsel | Bisherige Woche erhalten, genau Zielwoche aktivieren | Einträge automatisch in neue Woche datieren |
| Import ungültig oder abgebrochen | Bestehenden persönlichen Bestand erhalten | Teilweise überschreiben |
| Gültiger Vollimport bestätigt | Persönlichen Umfang vollständig und zusammenhängend ersetzen | Ungefragte Zusammenführung oder Änderung Grundkatalog |

[BR-001–026](recommendation-rules.md) sind die normativen Vorschläge dieser Tabellen. Die [TC-Prüffälle](functional-test-cases.md) enthalten konkrete Katalog-/Kontextwerte statt bloßer Regelwiederholungen. Keine dieser Tabellen dokumentiert laufende Software.

## Ergänzende Modusgrenze

Ein bekanntes Überschreiten eines nur **weichen** Budgetwunsches erzeugt eine sichtbare Abweichung, keinen harten Ausschluss; eine aktiv harte Budgetgrenze dagegen schon. Ein fehlender gültiger Grenzwert bei aktivem Filter ist ein Eingabefehler. Strukturelle Planverfügbarkeit, sachlicher Materialbedarf und notwendige Nebenzeiten können nicht zu weichen Wünschen umgedeutet werden. „Budgetlimit inaktiv“ und „Budget weich aktiv“ sind verschiedene sichtbare Zustände, keine unbekannte Zahl.
