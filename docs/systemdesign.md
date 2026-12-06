**Systemdesign**

Teil der Projektdokumentation von Fehlerfalle. Stand: 06.12.2026, Version 1.0. Übersicht: [docs/README.md](README.md).


**1. Kontext**

```text
+-------------+     Browser (HTML)     +------------------------+     JDBC/TLS    +-------------+
| Studierende | ---------------------> |                        | --------------> |             |
| Dozierende  |                        |  Fehlerfalle-App       |                 | PostgreSQL  |
+-------------+                        |  (Spring Boot)         |                 | (Neon)      |
+-------------+     REST/JSON (Basic)  |                        |                 |             |
| API-Clients | ---------------------> |                        |                 +-------------+
| und Tests   |                        +------------------------+
+-------------+                                    ^
                                                   | Docker-Image
+-------------+   Push   +------------------------------------------+   Pages   +-------------+
| Entwickler  | -------> | GitHub Actions: ci.yml, defect-matrix.yml | -------> | Matrix-Seite|
+-------------+          +------------------------------------------+          +-------------+
```

**2. Architekturstil**

- Monolith mit Paketen nach Fachbereich (officehour, booking, user), nicht nach technischer Schicht.
- Innerhalb jedes Pakets: Controller, Service, Repository, Entität.
- Fachregeln liegen in einer reinen Klasse BookingRules ohne Spring- und Datenbankabhängigkeit. So sind sie ohne Container testbar.
- Begründung: Für eine Anwendung dieser Größe wären Microservices nur zusätzliche Komplexität. Eine eigene Architekturentscheidung (ADR 0002) dazu ist geplant.

**3. Komponenten**

| Paket | Verantwortung | Wichtige Klassen |
|---|---|---|
| user | Konten, Rollen, Laden für Spring Security | AppUser, Role, UserRepository, AppUserDetailsService |
| officehour | Sprechstunden anlegen und auflisten | OfficeHour, OfficeHourService, OfficeHourRepository, OfficeHourApiController, OfficeHourPageController |
| booking | Buchen, stornieren, Regeln | Booking, BookingStatus, BookingRules, BookingService, BookingRepository, BookingApiController, BookingPageController |
| security | zwei Filterketten, Rollenabbildung | SecurityConfig, CurrentUser |
| web | einheitliche Fehlerbehandlung | ApiExceptionHandler, Fachausnahmen |
| time | Zeitquelle | ClockConfig |
| defects | Fehlerschalter | Defect, DefectSwitch |
| demo | Demo-Daten im Profil demo | DemoDataLoader |

**4. Datenmodell**

```sql
-- V1__schema.sql
create table app_user (
    id            bigserial primary key,
    email         varchar(254) not null unique,
    password_hash varchar(100) not null,
    display_name  varchar(100) not null,
    role          varchar(20)  not null check (role in ('STUDENT','LECTURER','ADMIN'))
);

create table office_hour (
    id          bigserial primary key,
    lecturer_id bigint      not null references app_user(id),
    starts_at   timestamptz not null,
    ends_at     timestamptz not null,
    room        varchar(50) not null,
    capacity    int         not null check (capacity between 1 and 20),
    version     bigint      not null default 0,
    check (ends_at > starts_at)
);

create table booking (
    id             bigserial primary key,
    office_hour_id bigint      not null references office_hour(id),
    student_id     bigint      not null references app_user(id),
    status         varchar(20) not null check (status in ('ACTIVE','CANCELLED')),
    created_at     timestamptz not null,
    cancelled_at   timestamptz
);

-- höchstens eine aktive Buchung je Person und Sprechstunde
create unique index ux_booking_active
    on booking (office_hour_id, student_id) where status = 'ACTIVE';

create index ix_office_hour_starts_at on office_hour (starts_at);
create index ix_booking_student on booking (student_id, status);
```

Entscheidungen:

- Zeiten als timestamptz und in Java als Instant; Umrechnung nach Europe/Berlin nur bei Anzeige und Fristen.
- Die Datenbank sichert R2 zusätzlich über den Teilindex ab. Die Anwendung prüft R2 vorher, damit eine verständliche Meldung entsteht.
- R1 sichert die Datenbank nicht ab; dafür sorgt die Sperre aus FA-13. Genau deshalb kann D13 eine Überbuchung erzeugen, und der Nebenläufigkeitstest hat etwas zu finden.
- Fehlertabellen wie "Belegung" werden nicht gespeichert, sondern gezählt. Das vermeidet inkonsistente Zähler.

**5. API**

| Methode und Pfad | Rolle | Erfolg | Fehler |
|---|---|---|---|
| GET /api/office-hours | alle angemeldeten | 200, Liste | 401 |
| POST /api/office-hours | LECTURER | 201, Location-Header | 400, 401, 403 |
| GET /api/office-hours/{id}/participants | LECTURER (eigene), ADMIN | 200 | 401, 403, 404 |
| POST /api/office-hours/{id}/bookings | STUDENT | 201 | 401, 403, 404, 409, 422 |
| GET /api/me/bookings | STUDENT | 200 | 401, 403 |
| POST /api/bookings/{id}/cancel | STUDENT (eigene), LECTURER (eigene Sprechstunde) | 200 | 401, 404, 422 |

Beispiel Antwort GET /api/office-hours:

```json
[
  {
    "id": 12,
    "lecturer": "Prof. Weber",
    "startsAt": "2027-03-10T09:00:00Z",
    "endsAt": "2027-03-10T09:30:00Z",
    "room": "B 2.14",
    "capacity": 3,
    "freeSeats": 1
  }
]
```

Beispiel Fehler bei voller Sprechstunde:

```json
{
  "type": "https://fehlerfalle.example/problems/office-hour-full",
  "title": "Sprechstunde ausgebucht",
  "status": 409,
  "detail": "Für diese Sprechstunde ist kein Platz mehr frei."
}
```

Die Adresse in type muss nicht aufrufbar sein; sie ist eine eindeutige Kennung. Verwendet wird eine Adresse unterhalb der GitHub-Pages-Seite des Projekts.

**6. Oberfläche**

| Seite | Pfad | Rolle | Inhalt |
|---|---|---|---|
| Anmeldung | /login | alle | E-Mail, Passwort, Fehlermeldung |
| Sprechstunden | / | alle angemeldeten | Liste, Knopf "Buchen" je Zeile (Studierende) |
| Meine Buchungen | /me/bookings | STUDENT | Liste, Knopf "Stornieren" |
| Neue Sprechstunde | /office-hours/new | LECTURER | Formular mit Feldfehlern |
| Teilnehmende | /office-hours/{id}/participants | LECTURER | Liste |

Jede Aktion zeigt nach der Weiterleitung eine Meldung (Erfolg oder Fehler). Alle geprüften Elemente tragen data-testid.

**7. Ablauf "Buchen"**

```text
Browser/Client      Controller          BookingService               BookingRules     Datenbank
     | POST book         |                     |                           |               |
     |------------------>| book(ohId, user)    |                           |               |
     |                   |-------------------->| begin transaction         |               |
     |                   |                     | findByIdForUpdate(ohId) --------------->  | SELECT ... FOR UPDATE
     |                   |                     | countActive(ohId) ----------------------> |
     |                   |                     | existsActive(ohId,user) ----------------> |
     |                   |                     | check(oh, count, exists, now) |           |
     |                   |                     |-------------------------->|               |
     |                   |                     |<-- ok oder Fachausnahme --|               |
     |                   |                     | save(booking) --------------------------> | INSERT
     |                   |                     | commit                                    |
     |                   |<--------------------|                           |               |
     |<-- 201 / Weiterleitung mit Meldung      |                           |               |
```

Fachausnahmen werden im ApiExceptionHandler zu Problem Details und im Seiten-Controller zu Meldungen. Die Sperre gilt bis zum Ende der Transaktion; zwei gleichzeitige Buchungen derselben Sprechstunde laufen dadurch nacheinander.

**8. Sicherheit**

| Bedrohung | Maßnahme | Test |
|---|---|---|
| Zugriff auf fremde Buchung über die Kennung (IDOR) | Abfragen immer mit Benutzerbezug (findByIdAndStudentId) | API-Test, Fehler D08 |
| Fremde Teilnehmendenliste | Abfrage mit lecturer_id des angemeldeten Benutzers | API-Test, Fehler D09 |
| CSRF auf Formularen | Spring-Security-Standard für die Oberflächenkette | UI-Test: Formular ohne Token wird abgelehnt |
| Passwort-Raten | Anmelde-Ratenbegrenzung (S im MVP) | API-Test |
| Interne Details in Fehlern | Problem Details, server.error.include-* = never | API-Test |
| Überbuchung durch Gleichzeitigkeit | Sperre in Transaktion | Nebenläufigkeitstest, Fehler D13 |
| Fehlerschalter in Produktion | Startabbruch im Profil prod | Unit-Test des DefectSwitch |
| Geheimnisse im Repository | nur Umgebungsvariablen; .env in .gitignore | Review, optional Secret-Scanning von GitHub |

**9. Bereitstellung und CI**

```text
Push auf Zweig       -> ci.yml: Build, alle Tests ohne Fehler, Coverage, Dependency-Check
Push auf main        -> ci.yml wie oben, zusätzlich Image-Bau
                     -> defect-matrix.yml: 11 Läufe (NONE + 10 Fehler) -> Auswertung -> GitHub Pages
Render beobachtet main -> baut app/Dockerfile -> startet mit SPRING_PROFILES_ACTIVE=prod,demo
```

Umgebungen:

| Umgebung | Datenbank | Profil | Fehler |
|---|---|---|---|
| Lokal Entwicklung | PostgreSQL in docker compose | dev, demo | beliebig |
| Tests | PostgreSQL in Testcontainers | test | je Lauf einer |
| Online-Demo | Neon Free | prod, demo | keine |

**10. Projektstruktur**

```text
fehlerfalle/
  pom.xml                 Elternprojekt (Module app, später matrix)
  mvnw, mvnw.cmd, .mvn/   Maven Wrapper
  docker-compose.yml      PostgreSQL für die lokale Entwicklung
  .github/workflows/      ci.yml, später defect-matrix.yml
  docs/                   diese Dokumentation
  app/
    src/main/java/de/fehlerfalle/app/
      defects/ user/ officehour/ booking/ security/ web/ time/ demo/
    src/main/resources/
      db/migration/       Flyway-Migrationen
      templates/          Thymeleaf-Seiten
    src/test/java/de/fehlerfalle/app/
      unit/ api/ ui/ concurrency/ support/
  matrix/                 Auswertung der Testberichte (ab Meilenstein M5)
```


