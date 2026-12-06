**ADR 0001: Fehlerschalter im Produktivcode**

Status: angenommen. Datum: 06.12.2026.

**Kontext**

Fehlerfalle soll messen, welche Fehler die Testsuite findet. Dafür müssen realistische Fehler in genau dem Code stecken, den die Tests prüfen. Möglichkeiten:

- Fehler als eigene Git-Zweige: Jeder Zweig weicht mit der Zeit vom Hauptstand ab; 10 bis 20 Zweige aktuell zu halten ist aufwendig und fehleranfällig.
- Fehler per Mutationstest-Werkzeug (zum Beispiel PIT): Erzeugt automatisch viele kleine Änderungen, aber keine fachlich realistischen Fehler wie fehlende Berechtigungsprüfungen oder entfernte Sperren.
- Fehlerschalter im Code: Jeder Fehler ist eine kleine, benannte Abzweigung, die über eine Konfiguration aktiviert wird.

**Entscheidung**

Fehler werden als Schalter im Produktivcode umgesetzt:

- Ein Aufzählungstyp Defect benennt alle Fehler (D01 bis D20).
- Eine Bean DefectSwitch liest die Eigenschaft fehlerfalle.defects (kommagetrennte Codes, Standard NONE) und beantwortet, ob ein Fehler aktiv ist.
- Jeder Fehler steckt an genau einer Stelle im Code und ist dort mit seinem Code gekennzeichnet.
- Ein unbekannter Code verhindert den Start.

**Schutzmaßnahmen**

- Der Standardwert ist NONE; ohne ausdrückliche Konfiguration ist kein Fehler aktiv.
- Im Profil prod verweigert die Anwendung den Start, sobald ein Fehler gesetzt ist. Ein Unit-Test prüft genau das.
- Die Online-Demo läuft im Profil prod. Fehlervarianten laufen nur in CI.
- ArchUnit-Regel: Nur die Fachpakete dürfen DefectSwitch verwenden, nicht Controller oder Konfiguration.

**Folgen**

- Vorteil: Ein Stand, eine Testsuite, beliebig viele Fehlervarianten; die Erkennungsmatrix entsteht automatisch.
- Vorteil: Jeder Fehler ist im Code auffindbar und erklärbar.
- Nachteil: Der Produktivcode enthält Abzweigungen, die in einer echten Anwendung nichts zu suchen hätten. Für ein Testlabor ist das bewusst in Kauf genommen und hier dokumentiert.
- Nachteil: Die Schalter erhöhen die Komplexität leicht. Gegenmaßnahme: Jede Abzweigung ist ein einzelner, kurzer Ausdruck.
