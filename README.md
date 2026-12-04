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
- `auto-dev` – Arbeitet eine Aufgabenliste unbeaufsichtigt ab: Ein Orchestrator ersetzt dich, lässt Sub-Agents umsetzen, mergt und schreibt einen Bericht. Details unten.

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

## auto-dev

Für Restkontingent, das sonst verfällt: Du gibst ein Ziel und eine Aufgabenliste vor, danach entwickelt Claude ohne dich weiter, auch über Nacht und über Session-Limits hinweg. Ein Orchestrator übernimmt deine Rolle. Er setzt nichts selbst um, sondern startet pro Aufgabe einen Sub-Agent, beantwortet dessen Rückfragen, gibt Spec, Design und Plan frei, testet, mergt und führt einen Bericht.

```
/auto-dev Ziel: Der Checkout funktioniert vollständig mit Gutscheinen.
Aufgaben: 1. Gutscheinfeld im Warenkorb  2. Validierung im API-Client  3. Rabatt in der Bestellübersicht
Auf develop mergen, nicht pushen. Zwischen 8 und 16 Uhr nichts machen.
```

### Ablauf

1. **Vorbereitung, die einzige Phase mit dir.** Claude klärt, was der Aufruf offenlässt: Ziel, Aufgaben, Zielbranch und was nach dem Merge passiert (nur Merge, Push oder Deploy), Umsetzungsart pro Aufgabe (`superpilot`, `vibe-feature`, superpowers oder ein freier Prompt für Kleinigkeiten), Ende und Sonderanweisungen. Danach sucht es alles, was später einen Menschen bräuchte (Logins, Secrets, Emulatoren, Testdaten, ablaufende Anmeldung), und löst das jetzt mit dir oder notiert es als bekannte Lücke. Erst nach deinem „Los“ startet der erste Sub-Agent.
2. **Lauf.** Jede Aufgabe bekommt einen eigenen Worktree und einen eigenen Sub-Agent, der von auto-dev nichts weiß und den Orchestrator für dich hält. Was sich nicht berührt, läuft parallel, höchstens 2–3 gleichzeitig. Ist eine Aufgabe fertig, lässt der Orchestrator die Tests selbst laufen, mergt in den Zielbranch, testet dort erneut und pusht oder deployt, falls vereinbart. Neue offene Punkte, die zum Ziel fehlen, kommen als Aufgabe auf die Liste; Politur wird nur notiert.
3. **Ende.** Der Lauf endet, wenn du „Stopp“ sagst, die Liste abgearbeitet und das Ziel erreicht ist, das Weekly-Kontingent zu 95 % verbraucht ist, der nächste Weekly-Reset erreicht ist oder ein vereinbartes Ende erreicht ist. Über den Weekly-Reset hinaus läuft er nur, wenn du das beim Aufruf ausdrücklich sagst; das frische Kontingent gehört sonst dir. Unfertiges wird nicht gemergt, der Branch bleibt stehen.

### Kontingent, Sperrzeiten, Unterbrechungen

- **Session-Limit:** Kurz nach jedem Session-Reset weckt ein Wecker den Orchestrator. Er stößt gestoppte Sub-Agents wieder an und stellt den nächsten Wecker. Zusätzlich gibt es einen stündlichen Kontrollgang als Rückfall.
- **Sperrzeit** (z. B. „8–16 Uhr nichts machen“): Sub-Agents werden angehalten, es wird nichts gestartet, beantwortet oder gemergt.
- **Reserve** (z. B. „um 8 Uhr müssen pro verbleibender Session-Stunde 25 % frei sein“): Der Orchestrator rechnet aus dem bisherigen Verbrauch voraus und hält rechtzeitig vorher an, nicht erst zum Stichzeitpunkt.
- **Ruhezustand, kein Netz, Auto-Compact:** Der Lauf steht in der Zeit still und läuft danach weiter. Der ganze Zustand liegt in einer Datei, nicht im Gedächtnis der Session.

### Was der Orchestrator für dich entscheidet

- Rückfragen und Freigaben der Sub-Agents. Dokumente liest er selbst und prüft sie gegen Aufgabe und Ziel, bevor er freigibt.
- Grundsatzentscheidungen (neue Library, Datenmodell, Schnittstelle), mit Begründung im Bericht.
- Blocker, die eigentlich einen Menschen brauchen: Er sucht einen anderen Weg. Geht nichts, überspringt er den kleinstmöglichen Teil (bei einem Testschritt nur diesen Schritt) und hält fest, was du nachholen musst.

Was er nie tut: pushen oder deployen, solange der Zielbranch rot ist, `--force` benutzen, fremde Änderungen im Checkout wegräumen. Sub-Agents pushen und deployen gar nicht; das macht nur der Orchestrator.

### Bericht und Zustand

Beides liegt unter `.auto-dev/<Datum>-<Name>/` im Repo und wird nicht committet:

- `report.md` – für dich, etwa eine Seite: erledigte Aufgaben mit Branch und Commit, Abweichungen und Entscheidungen, Übersprungenes und nicht Getestetes, offene Punkte, deine nächsten Schritte. Er ist nach jedem Ereignis aktuell, du kannst also auch mitten im Lauf hineinsehen.
- `run.md` – das Gedächtnis des Orchestrators: Auftrag, Stand jeder Aufgabe, Wecker, letzte Kontingent-Messung.

Einen unterbrochenen Lauf setzt `/auto-dev` fort; in einer neuen Session fragt es vorher, ob es den Lauf übernehmen soll.

### Voraussetzungen und Grenzen

- Der Checkout steht auf dem Zielbranch, ist sauber und gehört für die Dauer des Laufs dem Orchestrator. Wer nebenher im selben Repo arbeitet, nimmt einen eigenen Worktree.
- Läuft unter Paseo (Workspaces, Agents, Heartbeats) und in reinem Claude Code (git-Worktrees, `claude -p` im Hintergrund, Cron-Wecker). Die Session des Orchestrators muss offen bleiben.
- Die gewählten Flows brauchen ihre Plugins: [superpowers](https://github.com/obra/superpowers) für `superpilot`, `vibe-feature` und superpowers.
- Stand 0.9.1: Erprobt ist ein Lauf unter Paseo mit freien Prompts. Ein Lauf mit `superpilot` als Sub-Agent und ein Lauf in reinem Claude Code stehen noch aus, ebenso das Verhalten direkt am Limit. Den ersten Lauf dieser Art am besten beaufsichtigen.
