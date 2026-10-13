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
- `vibe-feature` – Vibe Coding mit Spec-, Design- und Test-Gates. Benötigt das Plugin [superpowers](https://github.com/obra/superpowers).
- `check-ticket-done` – Prüft, ob ein Ticket fertig ist: Akzeptanzkriterien gegen den Code, Build/Tests, Testabdeckung nur in Projekten mit gepflegter Testsuite. Benötigt das Plugin [superpowers](https://github.com/obra/superpowers).
