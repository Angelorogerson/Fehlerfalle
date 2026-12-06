**Teststrategie**

Teil der Projektdokumentation von Fehlerfalle. Stand: 06.12.2026, Version 1.0. Übersicht: [docs/README.md](README.md).


Testebenen:

| Ebene | Werkzeug | Prüft | Ungefähre Anzahl | Laufzeit |
|---|---|---|---|---|
| Unit | JUnit 5, AssertJ, feste Clock | BookingRules, Validierung, DefectSwitch | 30 bis 40 | Sekunden |
| API | REST Assured, Testcontainers | Endpunkte, Statuscodes, Berechtigungen, Fehlerformat | 25 bis 35 | etwa 1 Minute |
| UI | Playwright für Java | 5 Kernabläufe im Browser | 5 bis 8 | 1 bis 2 Minuten |
| Nebenläufigkeit | JUnit, ExecutorService | letzter Platz bei 10 gleichzeitigen Buchungen | 1 bis 2 | Sekunden |
| Architektur | ArchUnit | Clock-Regel, Schichtregel | 2 bis 3 | Sekunden |

Die Berechtigungen werden als eine parametrisierte Tabelle getestet (Rolle, Endpunkt, Eigentümer ja/nein, erwarteter Status). So ist jede Kombination abgedeckt und die Erwartung auf einen Blick lesbar.

