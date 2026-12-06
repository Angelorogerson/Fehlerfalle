**Rollen und User Stories**

Teil der Projektdokumentation von Fehlerfalle. Stand: 06.12.2026, Version 1.0. Übersicht: [docs/README.md](README.md).


| Rolle | Wer | Ziel |
|---|---|---|
| Studierende (STUDENT) | Anna, 4. Semester | schnell einen freien Termin finden und buchen |
| Dozierende (LECTURER) | Prof. Weber | Sprechstunden anbieten, wissen, wer kommt |
| Administration (ADMIN) | Fachbereichsbüro | im MVP nur per API: alle Daten lesen |
| Testverantwortliche | Entwickler und Tester des Projekts | wissen, welche Fehler die Suite findet |
| Besucher der Demo | Recruiter, Teamleitung | in fünf Minuten verstehen, was das Projekt zeigt |

Die letzten beiden Rollen sind keine Benutzerkonten der Anwendung. Sie stehen hier, weil das Testlabor eigene Anforderungen erzeugt.



Priorität: M = Muss im MVP, S = Soll im MVP (fällt bei Zeitnot zuerst weg).

**Epic A: Anmeldung und Zugriff**

US-01 Anmelden (M)
Als Benutzerin möchte ich mich mit E-Mail und Passwort anmelden, damit ich nur meine Funktionen sehe.

- Angenommen ein Konto anna@example.test existiert, wenn ich korrekte Daten eingebe, dann sehe ich die Sprechstundenliste und meinen Namen.
- Angenommen ich gebe ein falsches Passwort ein, dann sehe ich "E-Mail oder Passwort falsch" und keine Angabe, welches von beiden falsch war.
- Wenn ich nicht angemeldet bin und eine geschützte Seite aufrufe, dann werde ich zur Anmeldung umgeleitet.
- Wenn ich mich abmelde, dann ist meine Sitzung ungültig.

US-02 Nur eigene Daten (M)
Als Studentin möchte ich sicher sein, dass andere meine Buchungen weder sehen noch ändern können.

- Angenommen Ben ist angemeldet, wenn er die Buchung von Anna stornieren will, dann erhält er 404 und Annas Buchung bleibt aktiv.
- Angenommen Ben ist Student, wenn er die Teilnehmendenliste einer Sprechstunde aufruft, dann erhält er 403.
- Angenommen Prof. Weber ist angemeldet, wenn er die Teilnehmendenliste einer Sprechstunde von Prof. Kaya aufruft, dann erhält er 404.

**Epic B: Sprechstunden anbieten**

US-03 Sprechstunde anlegen (M)
Als Dozent möchte ich eine Sprechstunde mit Beginn, Ende, Raum und Kapazität anlegen, damit Studierende buchen können.

- Wenn ich Beginn 10.03.2027 10:00, Ende 10:30, Raum "B 2.14", Kapazität 3 eingebe, dann erscheint die Sprechstunde in der Liste.
- Wenn das Ende vor oder gleich dem Beginn liegt, dann sehe ich am Feld "Ende" den Hinweis "Ende muss nach Beginn liegen" und meine anderen Eingaben bleiben erhalten.
- Wenn die Dauer unter 15 oder über 120 Minuten liegt, dann wird die Sprechstunde abgelehnt.
- Wenn der Beginn in der Vergangenheit liegt, dann wird die Sprechstunde abgelehnt.
- Wenn die Kapazität nicht zwischen 1 und 20 liegt, dann wird die Sprechstunde abgelehnt.
- Als Studentin sehe ich keinen Knopf zum Anlegen, und die API antwortet mit 403.

US-04 Teilnehmende sehen (M)
Als Dozent möchte ich sehen, wer meine Sprechstunde gebucht hat, damit ich mich vorbereiten kann.

- Die Liste zeigt Name und Buchungszeitpunkt aller aktiven Buchungen.
- Stornierte Buchungen erscheinen nicht.

**Epic C: Buchen und stornieren**

US-05 Sprechstunden finden (M)
Als Studentin möchte ich alle kommenden Sprechstunden mit freien Plätzen sehen, damit ich einen passenden Termin finde.

- Die Liste zeigt Dozent, Datum, Uhrzeit, Raum und "frei: X von Y".
- Vergangene Sprechstunden erscheinen nicht.
- Die Liste ist nach Beginn aufsteigend sortiert.
- Eine ausgebuchte Sprechstunde ist als "ausgebucht" gekennzeichnet, mit Text und nicht nur über Farbe.

US-06 Buchen (M)
Als Studentin möchte ich einen freien Platz buchen, damit ich sicher drankomme.

- Angenommen eine Sprechstunde mit Kapazität 2 und einer aktiven Buchung, wenn ich buche, dann sehe ich "Buchung bestätigt" und die Anzeige ändert sich auf "frei: 0 von 2".
- Angenommen die Sprechstunde ist ausgebucht, wenn ich buche, dann sehe ich "Diese Sprechstunde ist ausgebucht" und es entsteht keine Buchung. Die API antwortet mit 409.
- Angenommen ich habe diese Sprechstunde schon gebucht, wenn ich erneut buche, dann sehe ich "Du hast diese Sprechstunde bereits gebucht". Die API antwortet mit 409.
- Angenommen die Sprechstunde beginnt in weniger als 60 Minuten, wenn ich buche, dann sehe ich "Buchungsschluss erreicht". Die API antwortet mit 422.
- Angenommen zehn Studierende buchen gleichzeitig den letzten Platz, dann ist genau eine Buchung erfolgreich.

US-07 Eigene Buchungen (M)
Als Studentin möchte ich meine kommenden Buchungen sehen, damit ich meine Termine kenne.

- Die Liste zeigt nur meine aktiven, kommenden Buchungen, sortiert nach Beginn.

US-08 Stornieren (M)
Als Studentin möchte ich eine Buchung stornieren, damit der Platz für andere frei wird.

- Angenommen der Beginn ist mehr als 24 Stunden entfernt, wenn ich storniere, dann ist die Buchung storniert und der Platz wieder frei.
- Angenommen der Beginn ist 24 Stunden oder weniger entfernt, dann sehe ich "Stornierung nicht mehr möglich, bitte Dozent kontaktieren". Die API antwortet mit 422.
- Nach der Stornierung kann ich dieselbe Sprechstunde erneut buchen, solange ein Platz frei ist.

US-09 Stornieren durch Dozierende (S)
Als Dozent möchte ich Buchungen meiner Sprechstunde auch kurzfristig stornieren können, damit ich auf Absagen reagieren kann.

- Für Dozierende gilt die 24-Stunden-Frist nicht, aber nur für eigene Sprechstunden.

**Epic D: Testlabor**

US-10 Fehler einschalten (M)
Als Testverantwortliche möchte ich einen oder mehrere eingebaute Fehler per Konfiguration aktivieren, damit ich prüfen kann, ob meine Tests ihn finden.

- Wenn ich mvnw verify -Dfehlerfalle.defects=D01 ausführe, dann ist genau D01 aktiv.
- Wenn kein Wert gesetzt ist, dann ist kein Fehler aktiv.
- Wenn ein unbekannter Code gesetzt ist, dann startet die Anwendung nicht und nennt den Code.
- Wenn das Profil prod aktiv ist und ein Fehler gesetzt ist, dann startet die Anwendung nicht.

US-11 Erkennungsmatrix (M)
Als Testverantwortliche möchte ich nach jedem Push auf main eine Matrix sehen, welcher Fehler von welcher Testebene erkannt wurde, damit ich Lücken in der Suite finde.

- Die Matrix hat eine Zeile je Fehler und eine Spalte je Testebene.
- Jede Zelle zeigt die Anzahl roter Tests; ein Klick oder Aufklappen zeigt die Testnamen.
- Eine Spalte zeigt die erwartete Ebene laut Katalog, eine weitere Spalte Abweichungen.
- Oben steht "X von 10 Fehlern erkannt".
- Ist der Lauf ohne Fehler rot, wird keine Matrix veröffentlicht und der Workflow schlägt fehl.

US-12 Projekt verstehen (M)
Als Besucher der Demo möchte ich in fünf Minuten verstehen, was das Projekt zeigt.

- Das README beginnt mit Problem, Lösung und einem Link zur Matrix.
- Die Demo-Konten stehen im README.
- Die Einschlafzeit der Online-Demo ist erwähnt.


