**Definition of Done, Meilensteine und Risiken**

Teil der Projektdokumentation von Fehlerfalle. Stand: 06.12.2026, Version 1.0. Übersicht: [docs/README.md](README.md).


Definition of Done je User Story:

- Akzeptanzkriterien als automatisierte Tests vorhanden und grün
- Kein neuer Fehler in CI (Build, Tests, Dependency-Check)
- Fehlerantworten im Problem-Details-Format
- Oberflächentexte auf Deutsch, Elemente mit data-testid
- README oder Dokumentation angepasst, falls sich Verhalten geändert hat

Definition of Done für das MVP:

- Alle M-Stories erfüllt
- Erfolgskriterien aus [produktvision.md](produktvision.md) erfüllt
- Demo online, Matrix online, Video aufgenommen
- Eine fremde Person hat die Startanleitung erfolgreich befolgt

Meilensteine:

| Woche | Meilenstein | Stories | Ergebnis |
|---|---|---|---|
| 1 | M1 Gerüst und Spezifikation | – | Projekt startet, CI grün, Risikoliste und Fehlerkatalog geschrieben |
| 2 | M2 Fachkern | US-03, US-06, US-08 (Logik) | BookingRules vollständig, Unit-Tests grün |
| 3 | M3 API und Sicherheit | US-01, US-02, US-04, US-05, US-07, US-09 | API vollständig, Berechtigungstabelle grün |
| 4 | M4 Oberfläche und Fehlerschalter | US-10, Oberfläche zu allen Stories | 10 Fehler eingebaut, UI-Tests grün |
| 5 | M5 Matrix | US-11 | Matrix auf GitHub Pages |
| 6 | M6 Auslieferung | US-12 | Render-Demo, README, Video, Fremdtest |

Risiken:

| Risiko | Wahrscheinlichkeit | Gegenmaßnahme |
|---|---|---|
| Spring Boot 4 weicht von älteren Anleitungen ab | hoch | pom von start.spring.io, offizielle Doku statt Blogartikel |
| Playwright-Tests instabil | mittel | nur 5 Abläufe, data-testid, keine festen Wartezeiten |
| Testcontainers unter Windows startet nicht | mittel | Docker Desktop prüfen, notfalls Tests in WSL oder nur in CI |
| Spring Boot passt nicht in 512 MB | mittel | Speicheroptionen, kleiner Pool, notfalls nur lokal mit Video |
| Matrix-Lauf zu langsam | niedrig | Browser-Cache, alpine-Images, Matrix nur auf main |
| Umfang wächst über das MVP hinaus | hoch | alles Neue in eine Liste "Version 2"; nur M-Stories vor M6 |
