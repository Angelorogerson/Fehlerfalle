**Fehlerkatalog**

Teil der Projektdokumentation von Fehlerfalle. Stand: 06.12.2026, Version 1.0. Übersicht: [docs/README.md](README.md).

Die Spalte "Erwartet erkannt durch" ist eine Vorhersage, die vor dem Einbau der Fehler festgelegt wurde. Die Spalte "Tatsächlich erkannt" wird nach jedem Lauf der Erkennungsmatrix ergänzt.

| Nr. | Fehler | Regel | Erwartet erkannt durch | Tatsächlich erkannt |
|---|---|---|---|---|
| D01 | Kapazitätsprüfung mit <= statt < | R1 | Unit | offen |
| D02 | Stornierte Buchungen zählen weiter | R5 | Unit, API | offen |
| D03 | Doppelbuchung derselben Person erlaubt (Prüfung im Code fehlt) | R2 | Unit, API | offen |
| D04 | Buchungsschluss ignoriert | R3 | Unit | offen |
| D07 | Prüfung "Ende nach Beginn" fehlt in der Anwendung | R7 | API | offen |
| D08 | Studierende können fremde Buchungen stornieren | R9 | API | offen |
| D09 | Studierende sehen Teilnehmende jeder Sprechstunde | R10 | API | offen |
| D11 | Volle Sprechstunde liefert 500 statt 409 | R12 | API | offen |
| D13 | Sperre beim Buchen entfernt | R1 | Nebenläufigkeit | offen |
| D19 | Erfolgsmeldung erscheint auch bei abgelehnter Buchung | R1 | UI | offen |

Hinweise:

- Bei D03 und D07 greift zusätzlich die Datenbank (Teilindex, Check-Constraint). Der Fehler zeigt sich dann nicht als erfolgreiche Doppelbuchung, sondern als 500 mit Datenbankfehler. Der API-Test erkennt das, weil er 409 beziehungsweise 400 erwartet. Das ist ein gutes Beispiel für "Verteidigung in mehreren Schichten".
- D13 wird nicht in jedem Lauf erkannt, weil Nebenläufigkeitsfehler vom Zeitverhalten abhängen. Die Erkennungsquote wird über zehn Läufe gemessen und hier sowie im README angegeben.


