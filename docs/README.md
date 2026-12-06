**Dokumentation von Fehlerfalle**

Stand: 06.12.2026, Version 1.0 (MVP-Spezifikation).

Fehlerfalle ist eine kleine Buchungsanwendung für Sprechstunden mit eingebauten, einzeln schaltbaren Fehlern. Eine Testsuite läuft gegen jede Fehlervariante, und eine Erkennungsmatrix zeigt, welcher Fehler auf welcher Testebene gefunden wird.

Empfohlene Lesereihenfolge:

1. [Produktvision und Umfang](produktvision.md) – Ziel, Erfolgskriterien, was zum MVP gehört und was nicht
2. [Rollen und User Stories](user-stories.md) – zwölf Stories mit Akzeptanzkriterien
3. [Anforderungen](anforderungen.md) – Fachregeln R1 bis R12, funktionale und nicht-funktionale Anforderungen
4. [Systemdesign](systemdesign.md) – Architektur, Datenmodell, API, Abläufe, Sicherheit, Bereitstellung
5. [Teststrategie](teststrategie.md) – Testebenen, Werkzeuge, Umfang
6. [Fehlerkatalog](fehlerkatalog.md) – die eingebauten Fehler mit vorhergesagter und tatsächlicher Erkennung
7. [Rückverfolgbarkeit](rueckverfolgbarkeit.md) – von der User Story über Anforderungen und Tests bis zu den Fehlern
8. [Definition of Done, Meilensteine und Risiken](definition-of-done.md)

Architekturentscheidungen:

- [ADR 0001: Fehlerschalter im Produktivcode](adr/0001-fehlerschalter-im-produktivcode.md)

Kennungen (US-xx, FA-xx, NFA-xx, Rx, Dxx) werden nie umnummeriert. Entfällt etwas, bleibt die Kennung mit dem Vermerk "entfallen" stehen.
