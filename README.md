# skills

Claude-Code-Marketplace mit meinen Skills.

## Installieren

```
/plugin marketplace add Ownii/skills
/plugin install ownii-skills@ownii
```

Updates holen: `/plugin marketplace update ownii`

### Zugriff (privates Repo)

Das Repo ist privat. Du brauchst eine Einladung (Leserechte reichen) und lokal funktionierenden GitHub-Zugriff (`gh auth login`, Credential Helper oder SSH-Key).

- Nur SSH eingerichtet? Volle URL nutzen: `/plugin marketplace add git@github.com:Ownii/skills.git`
- Für automatische Updates beim Start `GITHUB_TOKEN` setzen, z. B. in `~/.zshrc`: `export GITHUB_TOKEN=$(gh auth token)`. Ohne Token gehen nur manuelle Updates.

## Skill hinzufügen

Neuen Ordner `plugins/ownii-skills/skills/<skill-name>/` mit einer `SKILL.md` anlegen:

```markdown
---
name: skill-name
description: Wann Claude den Skill nutzen soll.
---

Anleitung …
```

Danach `version` in `plugins/ownii-skills/.claude-plugin/plugin.json` hochzählen, committen, pushen.

## Enthaltene Skills

- `tldr` – Zusammenfassung der letzten Antwort oder eines Themas. Übernommen aus [itsdevcoffee/devcoffee-agent-skills](https://github.com/itsdevcoffee/devcoffee-agent-skills) (MIT).
- `vibe-feature` – Vibe Coding auf Basis von `superpilot`: gleicher Ablauf (Feature-Branch ohne eigenen Worktree, Design, Statusdatei für Flight Deck, Testschleife), aber nur fachliche Fragen, kein technischer Überblick, keine Code-Tour. Benötigt das Plugin [superpowers](https://github.com/obra/superpowers).
- `superpilot` – Feature-Entwicklung mit superpowers, aber mit weniger Rückfragen und mehr technischer Steuerung als `vibe-feature`. Details unten.
- `check-ticket-done` – Prüft, ob ein Ticket fertig ist: Akzeptanzkriterien gegen den Code, Build/Tests, Testabdeckung nur in Projekten mit gepflegter Testsuite. Benötigt das Plugin [superpowers](https://github.com/obra/superpowers).
- `auto-dev` – Arbeitet eine Aufgabenliste unbeaufsichtigt ab: Nach einer gemeinsamen Vorbereitung ersetzt ein Orchestrator dich vollständig, startet pro Aufgabe einen Sub-Agent im eigenen Worktree, beantwortet dessen Rückfragen und Freigaben, mergt und schreibt einen Bericht. Läuft über Session-Limits hinweg, unter Paseo und in reinem Claude Code. Der Checkout gehört für die Dauer des Laufs dem Orchestrator; wer nebenher im selben Repo arbeitet, nimmt einen eigenen Worktree. Die gewählten Flows (`superpilot`, `vibe-feature`, superpowers) brauchen ihre eigenen Plugins.

## superpilot

Eine Abwandlung des superpowers-Workflows (Brainstorming → Spec → Plan → Umsetzung). Anders als bei `vibe-feature` verstehst du, was technisch passiert, und steuerst es selbst. Gegenüber dem originalen superpowers ändert sich:

| superpowers | superpilot |
|---|---|
| Brainstorming startet mit „Fragen überspringen?“ und einer offenen Frage nach einem konkreten Erlebnis | Direkt die erste konkrete Frage; fachliche und technische Fragen sind erlaubt |
| Visual Companion im Browser | UI-Design wird bei Bedarf (wenn keins vorgegeben ist) interaktiv erarbeitet. Beim ersten Design der Session fragt Claude, ob über ein Claude-Design-Artifact oder über den Visual Companion im Browser; die Wahl gilt für die ganze Session. Ohne Claude Design (headless, z.B. Paseo) direkt über den Visual Companion |
| Plan zum Lesen vorlegen, Ausführungsmethode wählen lassen | Plan wird nur committet. Claude erklärt den technischen Ansatz (2–3 Sätze, bei komplexen Aufgaben 2–3 Absätze), wählt die Methode selbst, du bestätigst einmal mit „Passt“ |
| – | Beim „Passt“ entscheidest du, ob es nach der Umsetzung eine Code-Tour über den Diff gibt |
| Worktree erst nach Rückfrage | Kein eigener Worktree: Umsetzung im Arbeitsverzeichnis der Session (Haupt-Checkout oder bestehender Worktree). Der Feature-Branch wird angelegt, bevor die Spec entsteht (mit Ticket schon vor dem Brainstorming). Einen Worktree gibt es nur, wenn du ihn ausdrücklich willst; in Paseo-Sessions legt ihn dann Paseo an |
| Spec und Plan unter `docs/superpowers/` | Gibt das Repo eine Doku-Konvention vor, gilt die |
| kein `simplify` | `simplify` nach jedem Task |
| Nach der Umsetzung Merge/PR/Verwerfen anbieten | Manueller Test mit Testfall-Checkliste, dann die Code-Tour, danach Schluss. Merge/PR machst du selbst |

Ein Jira-Ticket kann als Einstieg mitgegeben werden (`/superpilot ABC-123`); sein Inhalt zählt dann wie deine eigene Beschreibung.

Benötigt die Plugins [superpowers](https://github.com/obra/superpowers) und Code-Tours (für die Code-Tour).
