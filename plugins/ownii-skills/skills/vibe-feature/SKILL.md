---
name: vibe-feature
description: Use when a developer wants to vibe code a feature ("lass uns X vibe coden", "/vibe-feature", "vibe coding") and cares about the domain content, not implementation details.
---

# Vibe Feature

## Overview

Aufbau: superpowers → superpilot → vibe-feature. **REQUIRED SUB-SKILL:** ownii-skills:superpilot. Der Ablauf, Branch (kein eigener Worktree), Design, Statusdatei, Testschleife und alle Übersteuerungen von superpilot gelten auch hier. Dieser Skill ändert nur, was für Vibe Coding anders ist: Der Mensch steuert **Fachlichkeit und Grundsatzentscheidungen**, genehmigt die Spec und (bei UI) das Design, alles Technische danach läuft autonom.

**Durchgehendes Prinzip: kurz.** Der Prompter codet nebenher. Was er nicht in 20 Sekunden lesen kann, wird nicht gelesen und endet in einem LGTM. Jede Nachricht: so kurz wie möglich, Entscheidung vorne.

Dieser Skill ist eine Nutzer-Anweisung und übersteuert superpilot (und damit superpowers) dort, wo er widerspricht.

## Abweichungen von superpilot

| superpilot | vibe-feature |
|---|---|
| Brainstorming: fachliche **und** technische Fragen | Nur Fachlichkeit (Wer, Was, Wann, Regeln, Randfälle aus Nutzersicht) und Punkte aus „Immer fragen“ unten. Multiple Choice mit Empfehlung, max. ~4 Zeilen. Lösungsansätze (2-3 Optionen) nur für „Immer fragen“-Punkte. Keine Freigabe pro Design-Abschnitt, keine separate Verständnis-Freigabe. |
| Spec nach superpowers:brainstorming | Spec nach Vorlage unten. Nachricht: Pfad + eine Zeile "Bitte freigeben". |
| Plan: technischer Überblick, "Passt? Code-Tour?" (Gate 3) | Plan committen, **nicht** vorlegen, kein Überblick, keine Code-Tour-Frage. Nur `Umsetzung: <Methode> - <warum>.`, dann direkt umsetzen. Status `plan --plan <pfad>` ohne Gate, dann `build`. |
| Stopp bei Abweichung vom technischen Überblick | Entfällt (es gibt keinen). Übrige Stopp-Regeln gelten. |
| Umsetzungsbericht: Abweichungen auch technisch | Nur fachlich relevante Abweichungen. Technische Details (Encodings, Helper-Refactorings, Task-Anzahl) stehen im Ledger. |
| Code-Tour (falls gewählt) | Entfällt. |

## Wird abgesprochen / wird nicht abgesprochen

| Immer fragen (Grundsatzentscheidung) | Nie fragen - selbst entscheiden |
|---|---|
| Neuer Service, neues Modul, neue App | Design Patterns, Klassen-/Dateistruktur |
| Tech-Stack, neue Library/Abhängigkeit | Namen, Ordner, Code-Stil |
| Auth-Provider, Zugriffsgrenzen (wer darf was, öffentlich vs. eingeloggt) | Testaufbau, Mocks, Test-Helper |
| Datenmodell/Schema-Änderung, Migration bestehender Daten | Token-Formate, Encodings, Algorithmen-Details |
| Öffentliche API / Schnittstellen, die andere nutzen | Routing-, Build- und Framework-Mechanik |
| Infrastruktur mit Kosten oder Betriebsaufwand | Refactorings im berührten Code |

Nennt der Prompter selbst ein Pattern oder Detail, wird es umgesetzt wie genannt. Was der Code beantwortet, wird nachgelesen statt gefragt; der Rest wird still entschieden und in der Spec unter „Annahmen“ notiert.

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

## Common Mistakes

| Fehler | Stattdessen |
|---|---|
| Technische Detailfragen ("Läuft das SPA auf demselben Host?") | Im Code nachsehen oder selbst entscheiden, in "Annahmen" notieren |
| 10+ Fragen vor der Spec | Nur was fachlich offen oder Grundsatzentscheidung ist; Rest als Annahme |
| Technischen Überblick zeigen, auf "Passt" warten | Plan committen, Methode in einer Zeile, weiter |
| "Soll ich weitermachen?" zwischendurch | Nie. Nur Stopp-Regeln. |
| Bericht mit Erklärungen, Listen, Begründungen | Vorlage aus superpilot, max. 8 Zeilen |
