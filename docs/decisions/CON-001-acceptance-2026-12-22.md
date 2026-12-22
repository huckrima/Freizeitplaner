# Fachliche Annahme CON-001 – D022

Stand: 2026-12-22 · Entscheidung im Auftrag des Repository-Inhabers. Die fachliche Prüfung der CQ-001–010 und der Merge bei bestandenem Review wurden ausdrücklich delegiert.

Geprüfter Original-Head: `8915ed51fd86028679a92dda895dcc75bef41622`, erwartete Basis `24d73969a4d2fafea43cc08296b3227d4ba5e228`. PR [#8](https://github.com/huckrima/Freizeitplaner/pull/8) regulär gemergt als `3955da49db3d0f209440c08ea46ab9eb123289a3`; der vollständige Merge-Baum stimmt mit dem geprüften Head überein. Issue #7 wurde abgeschlossen.

## Entscheidungen

| ID | Annahme als Konzeptgrundlage | Noch zu erbringen |
| --- | --- | --- |
| CQ-001 | Zwei Ebenen, neun Wurzeln und neun Unterbereiche; keine Kategorieverwaltung im Kern. | Verständlichkeit und Taxonomie mit Nutzern prüfen. |
| CQ-002 | Ein aktiver Eintrag pro Slot; Restzeit ungeplant; weitere Aktivitäten in separaten Slots. | Bedienbarkeit in P05 prüfen. |
| CQ-003 | Letzte ID nur bei mindestens zwei zulässigen Kandidaten von der nächsten Ziehung ausschließen; keinen Kandidaten künstlich entfernen. | Zufallsverfahren und statistische Tests. |
| CQ-004 | Empfohlene Dauer als Standard; zulässige kürzere Wahl explizit, nie automatisch kürzen. | Eingabe und Grenzfälle im UX-Prototyp. |
| CQ-005 | Lokale Wochen Montag–Sonntag; taggleiche Blöcke; keine stillen Zeitzonenwechsel. | Zeitumstellung vor technischer Freigabe konkretisieren. |
| CQ-006 | Bestätigte Snapshots erhalten; Quelländerungen mit Prüfbedarf; aktuelle Übernahme nur bestätigt. | Versionierung und Speicherung. |
| CQ-007 | Vollständiges Ersetzen nach Vorschau und Bestätigung; Fehler/Abbruch erhält Bestand. Kein Merge persönlicher Bestände. | Dateiformat, Crash-Sicherheit, Sicherung und Wiederherstellung testen. |
| CQ-008 | Nachweise für Geräte, Browser, Performance und Zugänglichkeit erst in P05/P06 konkretisieren. | Keine Messgrenzen oder Normkonformität freigegeben. |
| CQ-009 | Harte Grenzen schneiden, Ausschlüsse vereinigen; Lockerung ausdrücklich am Ursprung. | Verständliche Einstellungsführung. |
| CQ-010 | Notwendige unbekannte Voraussetzungen auch bei inaktiven Filtern getrennt klären; nicht als sicher passend ausgeben. | Reale Katalogqualität und Umfang fehlender Angaben prüfen. |

## Prüfnachweis und Abgrenzung

47 Dateien anhand der Blob-IDs gegen den unveränderten PR-Head geprüft; 3.141 relative Links/Anker ohne festgestellte Abweichung. 17 Entitäten, 26 Regeln, 30 Aktivitäts-Fixtures, 70 schriftliche Fälle und 10 CQ-Fragen gezählt. Der Must-have-Scope bleibt exakt 37 FR / 18 NFR. Die entscheidungsrelevanten Gegenproben und Regeltexte wurden abgeglichen (u. a. TC-015/059, 031–032, 037–039, 042/048, 049–057, 024–026, 004/010/036/058/065/068). Keine implementierte Anwendung, ausgeführten Softwaretests, unabhängige menschliche Fachprüfung oder Nutzervalidierung. Keine CI-Läufe für den geprüften Head vorhanden; Dokumentenprüfung ist kein Softwaretest.

R12 wird als begrenzte fachliche Grundlage angenommen. CQ-008 sowie technische Restfragen aus CQ-005–007, O03/O04/O07/O09–O13 und die übrigen P05-/P06-Nachweise sind nicht erledigt. Keine Implementierungs-, Architektur-, Hosting-, Lizenz- oder Veröffentlichungsfreigabe. P05 UX/UI erst als eigener Auftrag. Historische Berichte sind unverändert als Nachweise ihres damaligen Stands zu lesen.
