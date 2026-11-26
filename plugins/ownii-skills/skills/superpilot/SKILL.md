---
name: superpilot
description: Use when the user invokes "/superpilot" or wants to build a feature the superpowers way but steered ("lass uns Feature X bauen, aber gesteuert"). Like vibe-feature, but the user follows and steers the technical approach instead of vibe coding.
---

# Superpilot

## Overview

superpowers-Workflow (brainstorming → Spec → Plan → Umsetzung) mit wenigen Anpassungen. Anders als `vibe-feature` ist das **kein Vibe Coding**: Der Prompter soll verstehen, was technisch passiert, und es steuern können. Technische Fragen sind deshalb erlaubt, Grundsatzentscheidungen werden immer abgesprochen.

Dieser Skill ist eine Nutzer-Anweisung und übersteuert die superpowers-Skills dort, wo er ihnen widerspricht. Alles, was hier nicht geregelt ist, läuft wie in superpowers.

## Ablauf

0. **Ticket als Einstieg (optional):** Wird ein Ticket mitgegeben (Key oder Link), es über den verfügbaren Jira-Zugang (MCP-Server oder Skill) lesen und Titel, Beschreibung und Akzeptanzkriterien so behandeln, als hätte der Prompter seinen Wunsch selbst so beschrieben. Mit Ticket steht der Branch fest: jetzt schon den Worktree anlegen (Abschnitt „Worktree“), damit Spec und Plan auf dem Feature-Branch landen. Danach normal weiter mit Schritt 1.
1. **Brainstorming** - **REQUIRED SUB-SKILL:** superpowers:brainstorming, mit diesen Abweichungen:
   - **Keine Eröffnungsnachricht** aus "Your First Message": kein Hinweis auf "Fragen überspringen", keine offene Frage nach einem "realen Moment" bzw. einer Anekdote.
   - Stattdessen: Request und Code lesen, dann direkt die erste konkrete Frage zum Zweck bzw. zum wichtigsten offenen Punkt. Ist die Anfrage schon klar, das Verständnis kurz zurückspielen und um Korrektur bitten.
   - Eine Frage pro Nachricht; Multiple Choice mit Empfehlung ist erlaubt, wenn sie hilft.
   - Fachliche **und** technische Fragen sind erlaubt (Architektur, Libraries, Datenmodell, Schnittstellen). Was der Code beantwortet, wird nachgelesen statt gefragt.
   - Kein Visual Companion. Design läuft über Schritt 3.
   - **Ohne Ticket** nach "Size the Work" und vor dem Schreiben der Spec den Worktree anlegen (Abschnitt „Worktree“), damit Spec, Design und Plan auf dem Feature-Branch landen.
   - Status (Worktree angelegt, auch nach Schritt 0): `brainstorm`.
   - Rest wie im Skill: Play back, Size the Work, Spec mit Builder Check, Spec-Freigabe. **Gate 1.**
2. **Spec**: Gibt das Repo eine Doku-Konvention vor (CLAUDE.md/AGENTS.md, Vorlage, Ablageort), Spec und Plan danach ablegen statt unter `docs/superpowers/`. Bei UI ohne vorgegebenes Design (Figma, Screenshot, bestehender Screen, der nur erweitert wird) `**Design:** ausstehend` eintragen.
   - Status (Spec committet vor Gate 1): `spec --gate approval --spec <pfad>`.
   - Status (Gate 1 frei): `design` (UI ohne Design) bzw. `plan`.
3. **Design** - nur wenn das Feature UI hat und kein Design vorgegeben ist. **Gate 2.**
   - **Werkzeug wählen**, beim ersten Design der Session; die Wahl gilt für den Rest der Session:
     - Claude Design ist verfügbar, wenn das `Artifact`-Tool von Claude Code da ist (die Artifacts von Antigravity zählen nicht) und `Artifact` mit `action: "quickstart"`, `intent: "design"` einen Design-Typ liefert.
     - Claude Design verfügbar: eine Frage, Multiple Choice mit Empfehlung. Claude Design = teilbarer Link, Kommentare im Artifact, Design-System. Visual Companion = lokal im Browser, Varianten nebeneinander zum Anklicken. Empfohlen wird Claude Design, wenn der Quickstart ein eigenes Design-System des Projekts listet (nicht nur das Default), sonst der Visual Companion.
     - Claude Design nicht verfügbar (kein `Artifact`-Tool, z.B. headless unter Paseo oder in Antigravity, oder kein Design-Typ): Visual Companion, ohne Frage.
   - **Claude Design:** aus dem Design-Typ des Quickstarts ein Design-Artifact erzeugen, Inhalt aus der Spec (Ziel, Akzeptanzkriterien); Design-System des Projekts nehmen, falls gelistet, sonst Default. Der Prompter kommentiert im Artifact; Kommentare per `ArtifactComments` lesen, einarbeiten, neu publishen, bis er freigibt. Den Artifact-Link zusätzlich unter `**Design:**` eintragen.
   - **Visual Companion** nach `visual-companion.md` im Ordner des Skills superpowers:brainstorming (die Skripte liegen dort unter `scripts/`; ist der Ordner nicht bekannt, nach `**/brainstorming/visual-companion.md` suchen): Mockups und Varianten im Browser, immer die vollständige URL mit `?key=` nennen, Auswahl aus den Events im `state_dir` lesen. Nur visuelle Fragen in den Browser, der Rest bleibt im Text.
   - Nach Freigabe das Design (Artifact-Quelle bzw. gewähltes Mockup) als `<topic>-design.html` neben die Spec legen (headless Sessions können das Artifact nicht lesen), unter `**Design:**` verlinken, committen.
   - Status (Design vorgelegt): `design --gate approval --design <pfad>`.
4. **Plan**: superpowers:writing-plans schreiben und committen, aber **nicht** zum Lesen vorlegen und die Methode nicht erfragen. Stattdessen:
   - **Technischer Überblick** in eigenen Worten: Was wird gebaut, wo im Code, welcher Ansatz, was die kritischen Stellen sind.
     - Einfache Aufgabe: 2-3 Sätze.
     - Komplexe Aufgabe: 2-3 Absätze.
     - Keine Task-Liste und keine Code-Ausschnitte; der Plan-Pfad steht in einer Zeile darunter.
   - Ausführungsmethode selbst wählen (Abschnitt „Ausführungsmethode wählen“), eine Zeile: `Umsetzung: <Methode> - <warum>.`
   - Abschluss mit einer Frage zur Code-Tour (Prompter entscheidet, wie tief er in den Code einsteigt):
     ```
     Passt? Und nach der Umsetzung eine Code-Tour über den Diff? (ja/nein)
     ```
     **Gate 3.** Bei Einwänden: Plan anpassen, Überblick erneut zeigen.
   - Status (Plan committet, Überblick gezeigt): `plan --gate approval --plan <pfad>`.
5. **Umsetzung** nach "Passt", ohne weitere Rückfragen:
   - Status ("Passt"): `build`.
   - TDD (superpowers:test-driven-development); Akzeptanzkriterien werden zu Tests.
   - **Nach jedem Task** den `simplify`-Skill über den Diff dieses Tasks, danach Tests erneut, committen, dann nächster Task. Bei subagent-driven führt der Controller das nach dem Review jedes Tasks aus.
   - UI folgt dem freigegebenen Design.
   - Anhalten und fragen **nur** bei einer neuen Grundsatzentscheidung, die die Spec nicht abdeckt (neuer Service/Modul, neue Library, Auth/Zugriffsgrenzen, Datenmodell/Migration, öffentliche Schnittstelle, Infrastruktur mit Kosten), bei einem unerfüllbaren Akzeptanzkriterium oder bei den Stopp-Bedingungen aus superpowers:subagent-driven-development (destruktiv, security-sensitiv, Seiteneffekt außerhalb des Worktrees). Frage in max. 4 Zeilen mit Empfehlung. Weicht die Umsetzung spürbar vom technischen Überblick ab, ebenfalls kurz melden. Alles andere: entscheiden, im Ledger/Plan notieren, weiter.
   - Rote Baseline-Tests vor dem Start: kurz melden und fragen, sonst ist "grün" am Ende nichts wert.
   - Vor Abschluss: superpowers:verification-before-completion.
   - Status (nach verification-before-completion): `test`.
6. **Manueller Test**: alles committet, **kein Push, kein PR**. Umsetzungsbericht nach Vorlage unten, dann Testschleife:
   - Durch die Zustände der Checkliste führen, einen nach dem anderen: App starten bzw. laufen lassen, Zustand herstellen (Testdaten, Rolle/Login, Flags), konkreten Klickpfad nennen, bei UI Screenshot zeigen, falls möglich.
   - Prompter meldet Befund → fixen (Test zuerst, wenn es ein Bug ist), committen, Zustand erneut zeigen. Kein Rückfrage-Ping zwischen den Zuständen außer dem nächsten Schritt.
7. **Code-Tour** (nur wenn gewählt), nach dem Test, damit die Fixes aus dem Test schon drin sind: `code-tours:review-tour` über den Branch-Diff. Kommentare per `code-tours:tour-resolve` abarbeiten; wenn ein Fix Verhalten ändert, den betroffenen Zustand kurz erneut testen lassen.
   - Status (Code-Tour startet): `tour`.
8. **Ende**: Sagt der Prompter, dass alles passt: ein kurzer Abschlusssatz in eigenen Worten, sonst nichts. Keine Merge-, PR-, Push- oder Cleanup-Optionen anbieten und nichts davon ausführen. Wie die Umsetzung abgeschlossen wird, entscheidet der Prompter selbst.
   - Status (Ende): `done`.

## Worktree

Ohne Rückfrage, der erste passende Fall gilt:

1. **Session läuft schon in einem Worktree** (`git rev-parse --git-dir` ≠ `git rev-parse --git-common-dir`): keinen weiteren anlegen, den Feature-Branch dort anlegen bzw. auschecken. Unter Paseo den Workspace per `rename_workspace` passend benennen.
2. **Paseo-Session** (Umgebungsvariable `PASEO_AGENT_ID` gesetzt, Paseo-MCP verfügbar): `create_workspace` mit `isolation: worktree`, `mode: branch-off` + `branchName` (bzw. `checkout-branch` + `branch` für einen bestehenden Branch) und einem `title`, der die Arbeit beschreibt. Danach im neuen Worktree weiterarbeiten. Nie `superpowers:using-git-worktrees`, `EnterWorktree` oder `git worktree add`: die legen den Worktree an Paseo vorbei an.
3. **Sonst** superpowers:using-git-worktrees.

Mit Ticket einen vorhandenen Branch zum Ticket (`git branch -a --list "*<KEY>*"`) weiterverwenden. Ein neuer Branch trägt den Ticket-Key, ohne Ticket einen kurzen Slug zum Thema aus dem Brainstorming; Präfix nach der Konvention des Repos.

## Statusdatei

Protokolliert Phasen- und Gate-Übergänge; ein fehlgeschlagener Aufruf ist nie ein Grund anzuhalten:
```bash
bash <skill-ordner>/scripts/status [-C <worktree>] <run> <phase> [--gate approval] [--spec|--design|--plan <pfad>]
```
`RUN` = Name der Spec ohne `-design.md` bzw. `.md` (z. B. `2026-11-23-flight-deck`). Läuft der Controller außerhalb des Worktrees (Orchestrator), `-C <worktree>` setzen.

## Ausführungsmethode wählen

- **Subagent-driven** (superpowers:subagent-driven-development), wenn: mehr als ~5 Tasks, oder Tasks weitgehend unabhängig, oder ein Fehler teuer wäre (Security, Daten).
- **Native** (superpowers:executing-plans), sonst.

## Vorlage: Umsetzungsbericht (max. 8 Zeilen + Checkliste)

```
**<Feature> ist umgesetzt, bereit zum Testen** - Branch `<branch>` (Worktree `<pfad>`), committet, nicht gepusht.
Tests/Lint: grün (<n> neu), simplify gelaufen
Abweichungen/Entscheidungen: <je Punkt max. eine Zeile; sonst "keine">

Zustände zum Durchklicken:
- [ ] <fachlicher Zustand, z.B. "Neukunde ohne Bestellungen", "Admin vs. Mitarbeiter"> - <wie herstellen, eine Zeile>
Start mit Zustand 1? (oder nenn einen anderen)
```

Zustände = **fachliche** Zustände der Anwendung (Datenlage, Status im Ablauf, Rolle), abgeleitet aus Akzeptanzkriterien und Design-Varianten, max. ~5. Technische Fehlerzustände (offline, Timeout, 500er) nicht manuell durchklicken - die sind durch Tests abgedeckt; nur aufnehmen, wenn die Spec ein fachliches Verhalten dafür festlegt.

## Übersteuerte Gates

| superpowers sagt | In diesem Skill |
|---|---|
| brainstorming: Eröffnung mit "Fragen überspringen?" und offener Moment-Frage | Entfällt. Direkt mit der ersten konkreten Frage starten. |
| brainstorming: Visual Companion anbieten | Entfällt im Brainstorming. In Schritt 3 einmal pro Session fragen: Claude Design oder Visual Companion; ohne Claude Design direkt Visual Companion. |
| writing-plans: "Please review the plan" + Methode wählen | Entfällt. Technischer Überblick + Methode nach Regel, ein "Passt?". |
| using-git-worktrees: "Would you like me to set up a worktree?" | Entfällt. Immer Worktree, wie im Abschnitt „Worktree“. |
| brainstorming/writing-plans: Ablage unter `docs/superpowers/` | Doku-Konvention des Repos, falls es eine gibt. |
| Ausführung ohne simplify | simplify nach **jedem** Task. |
| finishing-a-development-branch (Merge/PR/Verwerfen) | Entfällt komplett. Am Ende nur ein kurzer Abschlusssatz. |

## Common Mistakes

| Fehler | Stattdessen |
|---|---|
| "Erzähl mir vom letzten Mal, als ..." als Einstieg | Erste konkrete Frage zum Zweck oder zum offenen Punkt |
| Plan-Datei verlinken und "bitte lesen" | Überblick in 2-3 Sätzen bzw. Absätzen |
| Überblick als Task-Liste oder voller Code | Prosa: Ansatz, Orte im Code, kritische Stellen |
| simplify erst am Ende über alles | Nach jedem Task |
| Technische Fragen wegdrücken wie in vibe-feature | Hier darf und soll technisch gesteuert werden |
| Code-Tour ungefragt erstellen | Nur wenn beim technischen Überblick gewählt |
| Claude Design ungefragt nehmen, nur weil das `Artifact`-Tool da ist | Beim ersten Design der Session fragen |
| Beim zweiten Design in derselben Session erneut fragen | Wahl vom ersten Design übernehmen |
| Am Ende Merge/PR anbieten | Kurzer Abschlusssatz, nichts weiter |
| Zweiten Worktree anlegen, obwohl die Session schon in einem läuft | Feature-Branch im bestehenden Worktree |
| Unter Paseo `using-git-worktrees` oder `EnterWorktree` | Paseo `create_workspace` |
| Spec vor dem Worktree schreiben oder committen | Mit Ticket Worktree in Schritt 0, ohne Ticket nach "Size the Work" |
