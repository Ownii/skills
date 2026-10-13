---
name: check-ticket-done
description: Use when the user wants to verify whether a ticket (Jira or similar) is fully implemented and ready for review/merge — takes the ticket as pasted markdown, a ticket number or a ticket link, checks its description & acceptance criteria against the actual code, runs the project's tests if it has any, and — only in projects that care about tests — ensures testable logic requirements are covered. Project- and technology-independent.
---

# Ticket-Fertigstellung prüfen

## Überblick

Prüft, ob ein Ticket wirklich **fertig** ist, bevor es in Review/Merge geht. Gates:

1. **Fachlich** — jede Anforderung aus Beschreibung & Akzeptanzkriterien ist im Code umgesetzt.
2. **Build/Tests grün** — das Projekt baut, vorhandene Tests laufen durch.
3. **Testabdeckung** — *nur im Test-Modus „streng"*: testbare Logik-Anforderungen sind durch
   Tests abgedeckt (fehlende werden ergänzt).

**Kernprinzip: „Fertig" wird nur mit Belegen behauptet.** Jede Aussage stützt sich auf eine
Fundstelle (`file:line`), einen Testnamen oder echte Build-/Test-Ausgabe — nie auf eine Vermutung.

## Input

Das Argument ist eine von drei Formen:
- **Markdown** (Beschreibung + Akzeptanzkriterien) → direkt verwenden.
- **Ticketnummer** (z.B. `ABC-123`) oder **Link** → Nummer extrahieren und über das passende
  Jira-Tool holen. Welche Jira-Instanz/welcher MCP-Server zum Projekt gehört, steht in der
  Projekt-`CLAUDE.md` oder einem projektspezifischen Jira-Skill — den zuerst laden, dort stehen
  auch Sonderfelder (z.B. Akzeptanzkriterien in einem Custom Field statt in der Beschreibung).
- **Nichts** → die Nummer aus dem Branch-Namen (z.B. `feature/ABC-123_...`) nehmen und das
  Ticket wie oben holen; ohne Nummer im Branch kurz nachfragen.

Die Ticketnummer dient im Report als Prefix.

## Workflow

### 0. Projektkontext ermitteln
Aus Projekt-`CLAUDE.md`, README und Build-Dateien (`package.json`, `build.gradle*`, `*.csproj`,
`Makefile`, `pyproject.toml`, …) bestimmen:
- **Basis-Branch** (`develop`, `main`, …) für den Diff.
- **Build-, Lint- und Test-Befehl.**
- **Test-Modus:**
  - **streng** — es gibt eine gepflegte Testsuite (nennenswerte Anzahl Tests, Tests neben dem
    geänderten Code, CI führt sie aus) oder die `CLAUDE.md` fordert Tests.
  - **locker** — kaum/keine Tests, keine Testkonvention im Projekt. Dann wird Gate 3 nicht
    geprüft und keine Tests nachgezogen.

  Eine explizite Ansage des Users oder der `CLAUDE.md` geht vor. Im Zweifel den gewählten Modus
  im Report nennen, statt nachzufragen.

### 1. Anforderungen extrahieren
Zerlege Beschreibung und Akzeptanzkriterien in eine **nummerierte, einzeln prüfbare Checkliste**.
Markiere je Punkt den Typ:
- **Logik** — automatisiert testbar (Geschäftslogik, Berechnung, Mapping, State-Übergänge,
  Datenzugriff, API-Verhalten).
- **UI/Visuell** — per Code-Inspektion prüfbar, i.d.R. nicht sinnvoll im Unit-Test abbildbar.

### 2. Umsetzung im Code verifizieren
- Wenn ein `graphify-out/` existiert, **zuerst graphify** zum Orientieren
  (`graphify query "<Anforderung>"`), erst danach gezielt Dateien lesen.
- Branch-Diff ansehen, um den tatsächlichen Umfang zu erfassen:
  `git diff <basis>...HEAD --stat` und gezielt die relevanten Hunks.
- Jeder Anforderung einen Status zuordnen: **✅ umgesetzt / ⚠️ teilweise / ❌ fehlt**,
  jeweils mit Fundstelle (`file:line`).
- **DoD-Check im Diff:** geänderte Dateien auf vergessene Debug-Artefakte scannen — Debug-Logs
  und Konsolenausgaben, `TODO`/`FIXME`, auskommentierter Code, leere Handler im Produktivpfad.
  Gehören nicht zur AK-Liste, sondern unter „Hinweise" in den Report.

### 3. Build & Tests ausführen
- Den in Schritt 0 ermittelten Build-/Lint-Befehl und — falls vorhanden — den Test-Befehl laufen
  lassen.
- Alles grün → weiter. Rot → **superpowers:systematic-debugging** nutzen, Ursache finden,
  beheben, erneut laufen lassen. Nicht weitermachen, solange etwas rot ist.
- Gibt es keine Tests, das im Report so vermerken — kein Blocker.

### 4. Testabdeckung der Logik-Anforderungen (nur Test-Modus „streng")
Im Modus **locker** diesen Schritt überspringen.

Für jede **Logik**-Anforderung prüfen, ob ein Test sie abdeckt.
- Fehlt ein Test und ist er sinnvoll → **TDD-konform ergänzen** (siehe
  **superpowers:test-driven-development**): erst den Test schreiben, dann sicherstellen, dass er
  gegen die vorhandene Implementierung grün wird. Die im Projekt bereits genutzten
  Test-Libraries und Konventionen verwenden, keine neuen einführen.
- **UI/Visuell** ist von der Testpflicht ausgenommen — im Report als „nicht (sinnvoll)
  unit-testbar" vermerken, nicht still überspringen.
- Nach dem Ergänzen Tests erneut laufen lassen (Schritt 3) und grün bestätigen.

### 5. Report
Tabelle + klares Gesamturteil. Die Spalte **Test** nur im Modus „streng":

| # | Anforderung | Typ | Status | Fundstelle | Test |
|---|---|---|---|---|---|
| 1 | … | Logik | ✅ | `src/…/Foo.ts:88` | `… should …` |
| 2 | … | UI | ✅ | `src/…/Bar.tsx:140` | nicht unit-testbar |
| 3 | … | Logik | ❌ | – | fehlt |

Darunter:
- **Test-Modus:** streng/locker, mit kurzer Begründung.
- **Build/Test-Lauf:** Befehl + Ergebnis mit echter Ausgabe (bzw. „keine Tests im Projekt").
- **Ergänzte Tests:** welche neu geschrieben wurden (nur „streng").
- **Hinweise (kein AK-Blocker, aber DoD-relevant):** Debug-Logs, `TODO`s, auskommentierter Code
  — mit `file:line`. Weglassen, wenn nichts gefunden wurde.
- **Gesamturteil:** **FERTIG** nur wenn alle Anforderungen ✅ **und** Build/Tests grün **und**
  (im Modus „streng") testbare Logik abgedeckt. Sonst **NICHT FERTIG** mit konkreter,
  nummerierter Liste der offenen Punkte.

### 6. Folgeschritt bei FERTIG
Bei **FERTIG** fragen, ob jetzt ein Pull Request angelegt werden soll. Bei Zustimmung den
PR-Skill des Projekts nutzen (z.B. `create-pull-request`), sonst `gh pr create` bzw. das
Äquivalent der Plattform. Bei **NICHT FERTIG** nicht anbieten.

## Red Flags — nicht „fertig" melden, wenn

- Eine Anforderung mit ⚠️ oder ❌ offen ist.
- Build/Tests nicht ausgeführt wurden oder rot sind („sieht plausibel aus" zählt nicht).
- Im Modus „streng" eine Logik-Anforderung ohne Test bleibt, ohne begründet als „nicht testbar"
  markiert zu sein.
- Der Status auf Annahme statt auf einer Fundstelle/Ausgabe beruht.
