**Anforderungen**

Teil der Projektdokumentation von Fehlerfalle. Stand: 06.12.2026, Version 1.0. Übersicht: [docs/README.md](README.md).


Fachregeln (auf sie verweisen Anforderungen, Tests und Fehlerkatalog):

| Regel | Inhalt | Im MVP |
|---|---|---|
| R1 | Eine Buchung ist nur möglich, solange aktive Buchungen kleiner als die Kapazität sind. | ja |
| R2 | Eine Person kann dieselbe Sprechstunde nur einmal aktiv buchen. | ja |
| R3 | Buchungsschluss ist eine Stunde vor Beginn. | ja |
| R4 | Studierende stornieren bis 24 Stunden vor Beginn, danach nur Dozierende. | ja |
| R5 | Stornierte Buchungen geben den Platz wieder frei. | ja |
| R6 | Höchstens drei aktive Buchungen je Person und Kalenderwoche (Europe/Berlin). | nein |
| R7 | Eine Sprechstunde dauert 15 bis 120 Minuten, das Ende liegt nach dem Beginn. | ja |
| R8 | Die Kapazität darf nicht unter die Zahl aktiver Buchungen gesenkt werden. | nein |
| R9 | Studierende sehen und stornieren nur eigene Buchungen. | ja |
| R10 | Dozierende ändern nur eigene Sprechstunden und sehen nur deren Teilnehmende. | ja |
| R11 | Listen sind nach Beginn aufsteigend sortiert. | teilweise (Sortierung ja, seitenweise Listen nein) |
| R12 | Fehlerantworten der API haben ein einheitliches Format ohne interne Details (RFC 9457). | ja |

Die aktuelle Zeit kommt im Code immer aus einer java.time.Clock-Bean. Nur so lassen sich Fristen zuverlässig testen.


Anmeldung und Zugriff:

- FA-01: Die Oberfläche nutzt Formular-Anmeldung mit Sitzung und CSRF-Schutz.
- FA-02: Die API unter /api nutzt HTTP Basic, ist zustandslos und hat keinen CSRF-Schutz.
- FA-03: Passwörter werden mit BCrypt gespeichert.
- FA-04: Zugriffe auf fremde Buchungen und fremde Sprechstunden liefern 404; fehlende Rolle liefert 403; fehlende Anmeldung liefert 401 (API) oder eine Umleitung (Oberfläche).

Sprechstunden:

- FA-05: Dozierende legen Sprechstunden mit starts_at, ends_at, room (1 bis 50 Zeichen) und capacity (1 bis 20) an.
- FA-06: Regel R7: ends_at liegt nach starts_at; Dauer 15 bis 120 Minuten; starts_at in der Zukunft.
- FA-07: Die Liste zeigt nur kommende Sprechstunden, sortiert nach starts_at aufsteigend, mit freien Plätzen.

Buchungen:

- FA-08: Regel R1: Buchung nur, wenn aktive Buchungen kleiner als capacity.
- FA-09: Regel R2: höchstens eine aktive Buchung je Person und Sprechstunde.
- FA-10: Regel R3: Buchungsschluss 60 Minuten vor Beginn.
- FA-11: Regel R4: Studierende stornieren bis 24 Stunden vor Beginn; Dozierende ihre eigenen Sprechstunden jederzeit.
- FA-12: Regel R5: Stornierte Buchungen zählen nicht zur Belegung.
- FA-13: Die Prüfung von R1 und das Anlegen der Buchung geschehen in einer Transaktion mit Sperre auf der Sprechstunde.
- FA-14: Stornieren ändert den Status auf CANCELLED und setzt cancelled_at; Buchungen werden nie gelöscht.

Fehlerantworten:

- FA-15: Regel R12: Die API antwortet bei Fehlern im Format Problem Details (RFC 9457) mit type, title, status, detail und, bei Validierungsfehlern, einer Liste der Felder. Keine Stacktraces, keine Klassennamen, kein SQL.

Testlabor:

- FA-16: Fehlerschalter werden über die Eigenschaft fehlerfalle.defects gesetzt (kommagetrennte Codes oder NONE).
- FA-17: Im Profil prod verweigert die Anwendung den Start, wenn ein Fehler gesetzt ist.
- FA-18: Jede Testebene schreibt JUnit-XML in einen eigenen Ordner target/reports/<ebene>.
- FA-19: Das Modul matrix liest alle Berichte und erzeugt matrix.md, matrix.json und index.html.
- FA-20: Der Workflow defect-matrix läuft bei Push auf main und manuell, mit je einem Lauf für NONE und jeden MVP-Fehler.

Demo:

- FA-21: Das Profil demo legt beim Start ausgedachte Demo-Daten an: 2 Dozierende, 3 Studierende, 6 Sprechstunden relativ zum aktuellen Datum, davon eine ausgebucht.



| ID | Bereich | Anforderung | Prüfung |
|---|---|---|---|
| NFA-01 | Reproduzierbarkeit | Frischer Klon: docker compose up -d, mvnw verify ist grün | fremde Person prüft |
| NFA-02 | Stabilität | Lauf ohne Fehler zehnmal hintereinander grün | CI-Lauf mit Wiederholung |
| NFA-03 | Laufzeit | mvnw verify lokal unter 5 Minuten; Matrix in CI unter 20 Minuten | Zeitmessung |
| NFA-04 | Testbarkeit | Aktuelle Zeit nur über eine Clock-Bean | ArchUnit-Regel |
| NFA-05 | Architektur | Controller greifen nicht direkt auf Repositories zu | ArchUnit-Regel |
| NFA-06 | Sicherheit | OWASP-Grundlagen: Zugriffskontrolle serverseitig, keine internen Details in Fehlern, Passwörter gehasht, Geheimnisse nur in Umgebungsvariablen | API-Tests, Code-Review |
| NFA-07 | Sicherheit | Abhängigkeiten ohne bekannte kritische Schwachstellen | OWASP Dependency-Check in CI |
| NFA-08 | Datenschutz | Nur ausgedachte Daten; keine echten Namen oder E-Mail-Adressen; Domain example.test | Review der Demo-Daten |
| NFA-09 | Betrieb | Läuft mit 512 MB Arbeitsspeicher | Render Free |
| NFA-10 | Barrierefreiheit | Formularfelder mit Beschriftung, sichtbarer Fokus, Status nicht nur über Farbe | Playwright-Prüfung der Beschriftungen, manuelle Tastaturprüfung |
| NFA-11 | Sprache | Oberfläche auf Deutsch; Code, API-Felder und Commits auf Englisch | Review |
| NFA-12 | Dokumentation | README, Teststrategie, Fehlerkatalog, ADR 0001 vorhanden | Checkliste |
| NFA-13 | Codequalität | Unit-Coverage der Pakete booking und officehour mindestens 80 Prozent; Coverage ist Hinweis, kein Ziel | JaCoCo |


