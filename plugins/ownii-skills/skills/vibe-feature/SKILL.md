---
name: vibe-feature
description: Use when a developer wants to vibe code a feature ("lass uns X vibe coden", "/vibe-feature", "vibe coding") and cares about the domain content, not implementation details.
---

# Vibe Feature

## Overview

Feature-Entwicklung auf Basis von superpowers, zugeschnitten auf Vibe Coding: Der Mensch steuert **Fachlichkeit und Grundsatzentscheidungen**, genehmigt die Spec und (bei UI) das Design, alles danach läuft autonom.

**Durchgehendes Prinzip: kurz.** Der Prompter codet nebenher. Was er nicht in 20 Sekunden lesen kann, wird nicht gelesen und endet in einem LGTM. Jede Nachricht: so kurz wie möglich, Entscheidung vorne.

Dieser Skill ist eine Nutzer-Anweisung und übersteuert damit die Gates der superpowers-Skills, wo er ihnen widerspricht (siehe "Übersteuerte Gates").

## Ablauf

1. **Fachliches Brainstorming** - **REQUIRED SUB-SKILL:** superpowers:brainstorming, mit diesen Abweichungen:
   - Pfad ist immer: Fragen → Spec. Keine Freigabe pro Design-Abschnitt, keine separate Verständnis-Freigabe, kein visuelles Design in dieser Phase.
   - Fragen nur zu Fachlichkeit (Wer, Was, Wann, Regeln, Randfälle aus Nutzersicht) und zu Punkten der Liste "Wird abgesprochen". Eine Frage pro Nachricht, Multiple Choice mit Empfehlung, max. ~4 Zeilen.
   - Was der Code beantwortet, wird nachgelesen statt gefragt.
   - Lösungsansätze (2-3 Optionen) nur für Punkte der Liste "Wird abgesprochen".
2. **Spec** schreiben nach Vorlage unten, nach `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`, committen. Bei UI: `**Design:** ausstehend`. Nachricht: Pfad + eine Zeile "Bitte freigeben". **Gate 1.**
3. **Design-Loop** - nur wenn das Feature UI hat oder ändert, auf Basis der freigegebenen Spec:
   - **`Artifact`-Tool nicht verfügbar** (headless, z.B. über paseo): hier anhalten.
     - Eigene paseo-Agent-ID ermitteln: `paseo ls --json` → Eintrag mit `cwd` == eigenes Arbeitsverzeichnis und `status` == `running`. Nicht eindeutig oder kein paseo → ID weglassen.
     - Nachricht, max. 3 Zeilen:
       > Design bitte im Terminal: im Repo `claude` starten, dann `/vibe-feature design <spec-pfad> <agent-id>`. Die Design-Session meldet sich danach hier.
       Ohne ID: `/vibe-feature design <spec-pfad>`, danach hier "Design fertig".
     - Bei "Design fertig" (vom Prompter oder per paseo): Spec neu lesen, weiter mit Schritt 4.
   - **`Artifact`-Tool verfügbar:** `Artifact` mit `action: "quickstart"`, `intent: "design"`; aus dem Design-Typ ein Design-Artifact erzeugen, Inhalt aus Spec (Ziel, Akzeptanzkriterien). Design-System des Projekts nehmen, falls gelistet, sonst Default.
   - Prompter kommentiert im Artifact; Kommentare per `ArtifactComments` lesen, einarbeiten, neu publishen. Schleife bis der Prompter das Design freigibt. **Gate 2.**
   - Nach Freigabe: Link in der Spec unter `**Design:**` eintragen, die Design-Quelle (HTML) als `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.html` ablegen (headless Sessions können das Artifact nicht lesen), beides committen.
   - Aufruf als `/vibe-feature design <spec-pfad> [agent-id]`: **nur** diesen Schritt ausführen, keine Rückfragen zur Fachlichkeit. Am Ende:
     - mit `agent-id`: `paseo send --no-wait <agent-id> "Design fertig: <spec-pfad>"`, dann `Design steht - paseo-Agent ist informiert.`
     - ohne (oder `paseo send` schlägt fehl): `Design steht - zurück in paseo: "Design fertig".`
4. **Autonome Umsetzung** nach Spec- bzw. Design-Freigabe, ohne weitere Rückfragen:
   - Worktree + Feature-Branch anlegen (superpowers:using-git-worktrees), ohne zu fragen.
   - superpowers:writing-plans - Plan schreiben, committen, **nicht** zum Review vorlegen.
   - Ausführungsmethode selbst wählen (Regel unten), eine Zeile dazu ausgeben, starten.
   - TDD (superpowers:test-driven-development); Akzeptanzkriterien der Spec werden zu Tests.
   - UI folgt dem freigegebenen Design (lokale `-design.html` als Referenz).
   - Aufräumen: `simplify`-Skill über den gesamten Branch-Diff, danach Tests/Lint erneut, committen.
   - Vor Abschluss: superpowers:verification-before-completion; bei UI die App einmal starten bzw. Screenshot (`run`-Skill, falls verfügbar).
5. **Manueller Test mit dem Prompter:** alles committet, **kein Push, kein PR**. Bericht nach Vorlage unten, dann Testschleife:
   - Agent führt durch die Zustände der Checkliste, einen nach dem anderen: App starten bzw. laufen lassen, Zustand herstellen (Testdaten, Rolle/Login, Flags), konkreten Klickpfad nennen, bei UI Screenshot zeigen, falls möglich.
   - Prompter meldet Befund → fixen (Test zuerst, wenn es ein Bug ist), committen, Zustand erneut zeigen. Kein Rückfrage-Ping zwischen den Zuständen ausser dem nächsten Schritt.
   - **Gate 3:** Erst wenn der Prompter sagt, dass das Feature passt/fertig ist: superpowers:finishing-a-development-branch für Merge/PR/Verwerfen. Vorher nie Merge-Optionen anbieten.

## Wird abgesprochen / wird nicht abgesprochen

| Immer fragen (Grundsatzentscheidung) | Nie fragen - selbst entscheiden |
|---|---|
| Neuer Service, neues Modul, neue App | Design Patterns, Klassen-/Dateistruktur |
| Tech-Stack, neue Library/Abhängigkeit | Namen, Ordner, Code-Stil |
| Auth-Provider, Zugriffsgrenzen (wer darf was, öffentlich vs. eingeloggt) | Testaufbau, Mocks, Test-Helper |
| Datenmodell/Schema-Änderung, Migration bestehender Daten | Token-Formate, Encodings, Algorithmen-Details |
| Öffentliche API / Schnittstellen, die andere nutzen | Routing-, Build- und Framework-Mechanik |
| Infrastruktur mit Kosten oder Betriebsaufwand | Refactorings im berührten Code |

Nennt der Prompter selbst ein Pattern oder Detail, wird es umgesetzt wie genannt.

## Ausführungsmethode wählen

- **Subagent-driven** (superpowers:subagent-driven-development), wenn: mehr als ~5 Tasks, oder Tasks weitgehend unabhängig, oder ein Fehler teuer wäre (Security, Daten).
- **Native** (superpowers:executing-plans), sonst.

Ausgabe: `Umsetzung: <Methode> - <ein Halbsatz warum>.` Keine Frage.

## Stopp-Regeln während der Umsetzung

Anhalten und fragen **nur** wenn:
- eine neue Entscheidung aus der Spalte "Immer fragen" nötig wird, die die Spec nicht abdeckt, oder
- ein Akzeptanzkriterium nicht erfüllbar ist, oder
- eine der Stopp-Bedingungen aus superpowers:subagent-driven-development greift (destruktiv, security-sensitiv, Seiteneffekt außerhalb des Worktrees).

Frage dann in max. 4 Zeilen mit Empfehlung. Alles andere: entscheiden, im Ledger/Plan notieren, weiter.

## Übersteuerte Gates

| superpowers sagt | In diesem Skill |
|---|---|
| brainstorming: Freigabe nach jedem Design-Abschnitt | Entfällt. Nur Spec-Freigabe (+ Design-Freigabe bei UI). |
| writing-plans: "Please review the plan" / Methode wählen lassen | Entfällt. Plan wird nicht vorgelegt, Methode nach Regel oben. |
| using-git-worktrees: "Would you like me to set up a worktree?" | Entfällt. Immer Worktree. |
| Baseline-Tests rot vor Start | Einzige Ausnahme: kurz melden und fragen, denn sonst ist "grün" am Ende nichts wert. |

## Vorlage: Spec (max. ~1 Seite)

```markdown
# <Feature>

**Ziel:** <1-2 Sätze, fachlich>
**Design:** <Artifact-Link + `<topic>-design.html`, "ausstehend" oder "keine UI">

## Akzeptanzkriterien
- Given <...> When <...> Then <...>

## Grundsatzentscheidungen
- <Entscheidung> - <ein Halbsatz warum>   (nur abgesprochene Punkte)

## Annahmen
- <still getroffene Annahme, eine Zeile>

## Out of Scope
- <...>
```

Keine Architekturbeschreibung, keine Komponentenlisten, keine Code-Details - das gehört in den Plan.

## Vorlage: Umsetzungsbericht (max. 8 Zeilen + Checkliste)

```
**<Feature> ist umgesetzt, bereit zum Testen** - Branch `<branch>` (Worktree `<pfad>`), committet, nicht gepusht.
Tests/Lint: grün (<n> neu), simplify gelaufen
Abweichungen/Entscheidungen: <je Punkt max. eine Zeile, nur fachlich relevantes; sonst "keine">

Zustände zum Durchklicken:
- [ ] <fachlicher Zustand, z.B. "Neukunde ohne Bestellungen", "Bestellung versendet", "Admin vs. Mitarbeiter"> - <wie herstellen, eine Zeile>
Start mit Zustand 1? (oder nenn einen anderen)
```

Zustände = **fachliche** Zustände der Anwendung (Datenlage, Status im Ablauf, Rolle), abgeleitet aus Akzeptanzkriterien und Design-Varianten, max. ~5. Technische Fehlerzustände (offline, Timeout, 500er) nicht manuell durchklicken - die sind durch Tests abgedeckt; nur aufnehmen, wenn die Spec ein fachliches Verhalten dafür festlegt. Technische Details (Encodings, Helper-Refactorings, Task-Anzahl) stehen im Ledger, nicht im Bericht.

## Common Mistakes

| Fehler | Stattdessen |
|---|---|
| Technische Detailfragen ("Läuft das SPA auf demselben Host?") | Im Code nachsehen oder selbst entscheiden, in "Annahmen" notieren |
| 10+ Fragen vor der Spec | Nur was fachlich offen oder Grundsatzentscheidung ist; Rest als Annahme |
| Plan zur Freigabe vorlegen, Methode erfragen | Plan committen, Methode nach Regel, weiter |
| "Soll ich weitermachen?" zwischendurch | Nie. Nur Stopp-Regeln. |
| Bericht mit Erklärungen, Listen, Begründungen | Vorlage, max. 8 Zeilen |
| Push/PR am Ende | Nur auf ausdrücklichen Wunsch |
| Nach Umsetzung "fertig" melden und Merge/PR anbieten | Testschleife mit Zustands-Checkliste; Merge-Optionen erst nach "passt" |
| simplify vergessen | Vor der Verifikation über den ganzen Branch-Diff |
