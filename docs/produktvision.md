**Produktvision und Umfang**

Teil der Projektdokumentation von Fehlerfalle. Stand: 06.12.2026, Version 1.0. Übersicht: [docs/README.md](README.md).

**Produktvision und MVP-Ziel**

Vision: Fehlerfalle zeigt messbar, welche Fehler eine Testsuite findet und auf welcher Testebene.

Das Produkt hat zwei Seiten:

- **Die Buchungsanwendung:** Studierende buchen Sprechstunden bei Dozierenden. Sie ist klein, aber fachlich echt und sicher gebaut.
- **Das Testlabor:** In die Anwendung sind Fehler eingebaut, die einzeln per Schalter aktiviert werden. CI führt die Testsuite gegen jede Fehlervariante aus und erzeugt eine Erkennungsmatrix.

MVP-Ziel: Eine fremde Person kann

- die Anwendung online öffnen und eine Buchung durchspielen,
- die Erkennungsmatrix für 10 Fehler auf einer öffentlichen Seite ansehen,
- das Repository klonen und mit drei Befehlen alle Tests lokal grün laufen lassen.

Erfolgskriterien des MVP:

- Alle 10 MVP-Fehler sind im Katalog beschrieben; mindestens 8 davon erkennt die Suite.
- Der Lauf ohne Fehler ist grün, und zwar zehnmal hintereinander.
- Die vollständige Matrix läuft in CI in höchstens 20 Minuten.
- Die Demo ist online erreichbar (mit Einschlafzeit des kostenlosen Dienstes).

Aufwand: etwa 60 bis 75 Stunden, bei 12 bis 15 Stunden pro Woche etwa 5 bis 6 Wochen.


**Umfang**

Im MVP:

- Anmeldung mit vorgegebenen Demo-Konten (keine Registrierung)
- Sprechstunden anlegen (Dozierende)
- Sprechstunden auflisten, buchen, stornieren (Studierende)
- Eigene Buchungen anzeigen (Studierende)
- Teilnehmende einer eigenen Sprechstunde anzeigen (Dozierende)
- REST-API für dieselben Funktionen
- 9 Fachregeln (R1 bis R5, R7, R9, R10, R12 aus der Anleitung)
- 10 Fehlerschalter
- Testebenen: Unit, API, UI, Nebenläufigkeit
- Erkennungsmatrix in GitHub Actions, veröffentlicht auf GitHub Pages
- Bereitstellung der fehlerfreien Anwendung auf Render Free mit Neon
- README, Teststrategie, Fehlerkatalog, eine Architekturentscheidung

Nicht im MVP (spätere Versionen):

- Wochenlimit (R6), Kapazität senken (R8), seitenweise Listen und Sortieroptionen (R11)
- Sprechstunden ändern oder löschen
- Administrationsoberfläche
- BDD mit Cucumber, Vertragstest, Mutationstests mit PIT
- Jenkinsfile, Selenium
- E-Mail-Benachrichtigungen
- Fehler D05, D06, D10, D12, D14 bis D18, D20


