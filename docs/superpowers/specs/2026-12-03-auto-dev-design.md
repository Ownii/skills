# auto-dev – Design

Stand: 2026-12-03. Markierung **(Vorschlag)** = von Claude ergänzt, nicht vom Nutzer gesagt.

## Absicht

Ungenutztes Kontingent der Claude-Subscription sinnvoll verbrauchen, ohne dass der Nutzer Zeit investiert. `/auto-dev` startet einen Orchestrator, der den Menschen vollständig ersetzt: Er arbeitet eine Aufgabenliste auf ein übergeordnetes Ziel hin ab, über Session-Limits hinweg, und hinterlässt einen Bericht.

## Ziele

- Aufgabenliste und übergeordnetes Ziel ohne Nutzerinteraktion abarbeiten. Das Ziel wird bei jeder Entscheidung beachtet.
- Eine gemeinsame Vorbereitung mit dem Nutzer klärt alles, was später eine Interaktion bräuchte. Danach keine Rückfrage mehr.
- Jede Aufgabe läuft in einem eigenen Arbeitsplatz (Worktree/Workspace) bei einem Sub-Agent, der nichts von auto-dev weiß. Der Orchestrator beantwortet dessen Rückfragen und Freigaben als wäre er der Nutzer.
- Unabhängige Aufgaben laufen parallel, je nach Schwere 2–3 gleichzeitig.
- Der Lauf überlebt Session-Limits, Auto-Compact, Ruhezustand des Rechners und Phasen ohne Internet. Er pausiert dann und macht danach von selbst weiter.
- Der Nutzer versteht am Ende über den Bericht in wenigen Minuten, was erreicht wurde.
- Funktioniert unter Paseo und in reinem Claude Code. Paseo-Features werden genutzt, wo sie etwas vereinfachen.

## Nicht-Ziele

- Kein externes Treiberprogramm (launchd, Skript-Schleife). Endet der Orchestrator-Prozess (Neustart, Absturz; laut Nutzer selten), setzt der Nutzer mit `/auto-dev` fort.
- Kein eigener Umsetzungs-Flow. auto-dev nutzt vorhandene (superpilot, vibe-feature, superpowers) oder einen freien Prompt.
- Kein `claude setup-token` (Nutzerentscheidung).
- Ein Lauf arbeitet in einem Repo **(Vorschlag)**.
- Kein Paseo-Progress-Dashboard in der ersten Version **(Vorschlag)**.

## Anti-Ziele

- Der Orchestrator stellt nach dem Start eine Frage an den Nutzer oder wartet auf ihn.
- Ein Sub-Agent hängt unbemerkt an einer Frage.
- Der Lauf verbraucht Kontingent in einer Sperrzeit oder unterschreitet eine vereinbarte Reserve.
- Bei einem Blocker wird mehr übersprungen als nötig.
- Etwas nach außen Wirkendes (Push, Deploy) passiert, ohne dass es vereinbart war.
- Der Bericht ist ein Protokoll statt einer Zusammenfassung.

## Geprüfte Fakten

- `claude -p "/usage"` liefert ohne Oberfläche Session-Prozent, Weekly-Prozent und beide Reset-Zeiten als Text.
- `claude -p` meldet auf stderr, wann die Anmeldung endet.
- Die Statuszeile läuft headless nicht, taugt also nicht als Kontingent-Quelle.
- CronCreate (Claude Code): Wecker leben nur in der Session, feuern nur im Leerlauf, wiederkehrende bis zu 30 min verspätet.
- SendMessage (Claude Code): Eine Session in anderem Berechtigungsmodus hält Nachrichten zur Freigabe zurück. Sub-Sessions brauchen deshalb denselben Modus wie der Orchestrator.
- superpilot und vibe-feature enden ohne Merge und mit einer manuellen Testschleife; Freigaben: Spec, Design (bei UI), „Passt“ (nur superpilot).

## Ungeprüfte Annahmen (erster Schritt im Plan)

1. `claude --bg` in einem Worktree plus `SendMessage` mit `notify_when_idle` reicht, um einen Sub-Agent zu starten, seine Frage zu lesen (`claude logs`) und zu antworten.
2. Ein CronCreate-Wecker, der kurz nach dem Reset feuert, weckt eine Session, die vorher ins Limit gelaufen ist.
3. `claude -p "/usage"` antwortet auch bei erreichtem Limit.
4. Ein Paseo-Heartbeat mit `maxRuns: 1` taugt als einmaliger Wecker.
5. Ein wiederkehrender Wecker (CronCreate, Paseo-Heartbeat) feuert nach Ruhezustand oder Offline-Phase wieder, und ein Takt, der mangels Netz scheitert, verhindert die folgenden nicht.

Hält eine Annahme nicht, gilt der Rückfall in der Werkzeugtabelle.

## Ansätze

| | Ansatz | Abwägung |
|---|---|---|
| **A (gewählt)** | Ein Ablauf in neutralen Schritten, eine Tabelle übersetzt jeden Schritt für Paseo und für reines Claude Code | Zwei Spalten pflegen und testen; behält Paseos Vorteile (Workspaces sichtbar, Heartbeat überlebt die Session) |
| B | Nur Claude-Code-Mittel, auch unter Paseo | Ein Weg, aber keine Workspaces pro Aufgabe in Paseo und überall der schwächere Wecker |
| C | Externes Treiberskript, `claude -p` pro Takt | Am robustesten, aber ein Programm statt eines Skills |

Der Nutzer hat A gewählt: nicht auf Paseo festlegen, Paseo aber nutzen, wo es hilft.

## Aufbau

Ein Skill `plugins/ownii-skills/skills/auto-dev/SKILL.md`, Aufruf `/auto-dev`. Zwei Dateien pro Lauf unter `.auto-dev/<YYYY-MM-DD>-<slug>/` im Haupt-Checkout **(Vorschlag)**:

- `run.md` – die Lauf-Datei, das Gedächtnis des Orchestrators.
- `report.md` – der Bericht für den Nutzer.

`.auto-dev/.gitignore` mit `*`, wie bei superpilots Statusdatei. Nichts davon wird committet.

### Lauf-Datei

Zwei Teile:

- **Auftrag** (nach dem Start unverändert): Ziel, Zielbranch und was nach dem Merge passiert, Umsetzungsart, Ende-Bedingung, Sonderanweisungen, Ergebnisse der Vorbereitung inklusive bekannter Lücken, Umgebung (Paseo oder Claude Code), Berechtigungsmodus.
- **Stand** (laufend aktualisiert): Aufgabentabelle (Status, Branch, Arbeitsplatz, Agent-ID, Abhängigkeiten), IDs der gestellten Wecker, nächster Session-Reset.

Regel: Die Lauf-Datei ist die Wahrheit. Jeder Weckruf und jede Meldung beginnt damit, sie zu lesen; jede Zustandsänderung wird sofort hineingeschrieben. Der Prompt jedes Weckers lautet sinngemäß „auto-dev: lies `<pfad>/run.md` und mach weiter“. Das macht den Lauf unempfindlich gegen Auto-Compact und erlaubt das Fortsetzen nach einem Neustart.

## Ablauf

### 1. Vorbereitung (einzige Phase mit dem Nutzer)

1. **Fortsetzen?** Gibt es eine Lauf-Datei mit Status „läuft“, wird fortgesetzt statt neu begonnen: Stand mit der Wirklichkeit abgleichen (Agents, Branches), Wecker neu stellen, weiter bei Schritt 2 des Laufs.
2. **Klären**, was der Aufruf offenlässt, eine Frage pro Nachricht:
   - übergeordnetes Ziel
   - Aufgabenliste (Text, Datei oder Tickets)
   - Zielbranch und was danach passiert: nur Merge, Push, Deploy (mit Befehl)
   - Umsetzungsart: Standard für den Lauf, Ausnahmen pro Aufgabe. Zur Wahl stehen superpilot, vibe-feature, superpowers oder ein freier Prompt für Kleinigkeiten; der Orchestrator empfiehlt nach Aufgabengröße.
   - Ende: Standard ist „bis der Nutzer stoppt, Liste abgearbeitet und Ziel erreicht ist oder das Weekly-Kontingent leer ist“. Abweichend z. B. eine Dauer.
   - Sonderanweisungen: Sperrzeiten, Kontingent-Reserve (z. B. „um 8 Uhr müssen pro verbleibender Session-Stunde 25 % frei sein“), Arbeitsort (z. B. alles im Haupt-Worktree).
3. **Vorab-Check.** Aufgaben und Repo durchgehen und alles finden, was später einen Menschen bräuchte: Logins, Secrets, Geräte oder Emulatoren, Testdaten, Dienste, Berechtigungen. Jeden Punkt jetzt mit dem Nutzer lösen oder als bekannte Lücke in die Lauf-Datei schreiben. Feste Punkte:
   - Kontingent lesen (`claude -p "/usage"`) und nächsten Reset notieren.
   - Anmeldung: wann sie endet und ob das in den Lauf fällt. Wenn ja, meldet sich der Nutzer vorher neu an, oder der Lauf endet dort und der Bericht vermerkt es.
   - Ruhezustand: Der Lauf verträgt ihn (zugeklappt, unterwegs, offline), steht in der Zeit aber still. Der Nutzer weiß das. Gegen den Ruhezustand bei Untätigkeit startet der Orchestrator in reinem Claude Code `caffeinate -i` im Hintergrund **(Vorschlag)**.
   - Berechtigungsmodus bestätigen; Sub-Agents starten im selben.
   - Checkout: Der Checkout, in dem der Orchestrator läuft, steht auf dem Zielbranch und gehört für die Dauer des Laufs dem Orchestrator (Nutzerentscheidung). Der Nutzer wird darauf hingewiesen: Wer im selben Repo arbeiten will, nimmt einen eigenen Worktree.
   - Zielbranch existiert, Arbeitsverzeichnis ist sauber, die Tests sind auf dem Zielbranch grün. Rote Tests werden jetzt besprochen, weil superpilot sonst später danach fragt.
   - Plugins für die gewählten Flows sind installiert.
4. **Start bestätigen.** Lauf-Datei schreiben, dem Nutzer den Auftrag in wenigen Zeilen zeigen, ein „Los“ abholen. Das ist die letzte Interaktion.

### 2. Lauf

Der Orchestrator wird geweckt durch die Meldung eines Sub-Agents oder durch einen Wecker. Jedes Mal:

1. Lauf-Datei lesen.
2. **Grenzen prüfen:** Uhrzeit und Kontingent gegen Sonderanweisungen und Ende-Bedingung. In einer Sperrzeit laufende Sub-Agents anhalten und nichts Neues starten. Eine Reserve-Regel wird vorausschauend eingehalten: rechtzeitig aufhören, nicht erst beim Verstoß. Sonderanweisungen sind harte Grenzen.
3. **Wecker sicherstellen:**
   - einmalig kurz nach dem nächsten Session-Reset (Reset-Zeit plus etwa 5 Minuten); feuert er, stellt der Orchestrator sofort den nächsten
   - zum Beginn und Ende jeder Sperrzeit und zum vereinbarten Laufende
   - ein stündlicher Kontrollgang über den ganzen Lauf **(Vorschlag)**. Er fängt hängende Agents, die keine Meldung auslösen, und holt den Lauf nach Ruhezustand oder Offline-Phase wieder ab: verpasste Wecker neu stellen, gestoppte Agents anstoßen.
4. **Sub-Agents abgleichen:** fertig, wartet auf Antwort, gestoppt (Limit, Netzfehler, Ruhezustand), Fehler, hängt. Gestoppte mit „mach weiter“ neu anstoßen. Ein Agent im Leerlauf, dessen Aufgabe nicht fertig ist, wartet auf eine Antwort: letzte Nachricht lesen.
5. **Antworten** (Regeln unten).
6. **Fertige Aufgabe abschließen:**
   - Tests im Arbeitsplatz selbst laufen lassen.
   - Vor dem Merge prüfen, ob der Checkout sauber ist und auf dem Zielbranch steht. Wenn nicht: nicht mergen, nichts aufräumen oder umschalten, im Bericht vermerken und beim nächsten Durchgang erneut versuchen. Dass sich der Zielbranch inzwischen bewegt hat, ist kein Hindernis.
   - In den Zielbranch mergen, im Checkout des Orchestrators. Bei Konflikten löst sie der Sub-Agent der Aufgabe („hol den Zielbranch rein und löse die Konflikte“).
   - Tests auf dem Zielbranch erneut laufen lassen. Sind sie rot, wird das eine neue Aufgabe mit Vorrang.
   - Push oder Deploy, falls vereinbart.
   - Arbeitsplatz archivieren bzw. entfernen.
   - Bericht und Lauf-Datei aktualisieren.
7. **Neue Aufgaben starten.** Die nächste aus der Liste, parallel nur, wenn sie sich mit laufenden nicht in die Quere kommt (andere Dateien oder Module, keine Abhängigkeit). Höchstens 2–3 gleichzeitig, bei schweren Builds oder Emulatoren weniger. Der Startprompt ist der Flow-Aufruf plus die Aufgabe, formuliert wie vom Nutzer, mit dem Kontext, den ein Nutzer mitgeben würde. Kein Wort über auto-dev.
8. **Neue offene Punkte** aus den Meldungen der Sub-Agents in den Bericht schreiben. Zahlt ein Punkt auf das Ziel ein, kommt er zusätzlich als Aufgabe auf die Liste, markiert als „neu entstanden“.
9. **Ende prüfen.** Ist die Liste leer, das Ergebnis gegen das Ziel halten. Fehlt etwas Konkretes zum Ziel, wird daraus eine neue Aufgabe; Politur zählt nicht. Sonst Abschluss.
10. Zug beenden. Die nächste Meldung oder der nächste Wecker weckt wieder.

Der Orchestrator setzt nichts selbst um. Er merged, testet, antwortet und pflegt die beiden Dateien; so bleibt sein Kontext klein.

Arbeitsort „alles im Haupt-Worktree“: keine Arbeitsplätze, eine Aufgabe nach der anderen.

### 3. Abschluss

Auslöser: Nutzer bittet um Stopp, Liste fertig und Ziel erreicht, Weekly-Kontingent leer, vereinbartes Ende.

- Wecker löschen, `caffeinate` beenden.
- Bei Stopp oder Zeitende: laufende Sub-Agents anhalten. Halbfertiges wird nicht gemerged; Branch und Stand stehen im Bericht.
- Bericht abschließen, Status in der Lauf-Datei auf „beendet (Grund)“.
- Eine kurze Schlussnachricht mit dem Pfad zum Bericht.

Weil das Weekly-Kontingent ohne Vorwarnung enden kann, ist der Bericht nach jedem Ereignis aktuell und nicht erst am Schluss.

## Antworten als der Nutzer

- Aus Ziel, Aufgabe, Lauf-Datei und Code antworten: kurz und entschieden. Keine Gegenfrage, kein Hinweis auf auto-dev.
- **Freigaben** (Spec, Design, Plan): gegen Aufgabe und Ziel prüfen, dann freigeben oder konkret korrigieren. Code-Tour: nein.
- **Grundsatzentscheidungen** (neue Library, Datenmodell, Schnittstellen …): selbst entscheiden, mit Begründung im Bericht.
- **Manueller Test** am Ende von superpilot/vibe-feature: Der Sub-Agent spielt die Zustände selbst durch, so weit es geht (App starten, Screenshot, Aufruf), und meldet je Zustand das Ergebnis. Was sich so nicht prüfen lässt, steht im Bericht als „nicht getestet“. Danach „passt“.
- **Berechtigungsanfragen** eines Sub-Agents (nur unter Paseo sichtbar) **(Vorschlag)**: freigeben, was zur Aufgabe gehört und im Arbeitsplatz bleibt oder in der Vorbereitung vereinbart wurde. Destruktives, alles außerhalb des Arbeitsplatzes und nicht vereinbarte Wirkung nach außen ablehnen und einen anderen Weg suchen.

## Blocker

Braucht etwas doch einen Menschen (der Auto-Modus lehnt ab, ein Test geht nur von Hand):

1. Einen anderen Weg suchen: anderes Werkzeug, anderer Testweg, Mock. Eine abgelehnte Aktion wird nicht über einen anderen Agent durchgedrückt.
2. Geht nichts, den kleinstmöglichen Teil überspringen. Ist es ein Testschritt, entfällt nur dieser Schritt, nicht die Aufgabe.
3. Im Bericht unter „Übersprungen“ festhalten: was, warum, was der Nutzer nachholen muss.

## Bericht

Wird laufend gepflegt. Höchstens etwa eine Seite plus Tabelle, Ergebnis zuerst:

```markdown
# auto-dev: <Ziel in einem Satz>

**Stand:** läuft | beendet (<Grund>) · <Start> – <Ende>
**Ziel erreicht:** ja | teilweise | nein – <ein Satz>

## Aufgaben
| # | Aufgabe | Ergebnis | Branch / Commit | Hinweis |
|---|---|---|---|---|

## Abweichungen und Entscheidungen
- <Aufgabe>: <was anders lief oder entschieden wurde> – <warum>

## Übersprungen / nicht getestet
- <was> – <warum> – <was du nachholen musst>

## Offene Punkte
- <Punkt> – <erledigt als Aufgabe n | nur notiert, weil …>

## Was du jetzt tun solltest
1. <konkreter nächster Schritt>
```

Ergebnis je Aufgabe: gemerged, gepusht, deployed, offen, übersprungen. Leere Abschnitte bleiben mit „keine“ stehen.

## Werkzeugtabelle

Umgebung: Paseo, wenn `PASEO_AGENT_ID` gesetzt und der Paseo-MCP da ist; sonst reines Claude Code.

| Schritt | Paseo | Reines Claude Code |
|---|---|---|
| Arbeitsplatz anlegen | `create_workspace`, `isolation: worktree`, `mode: branch-off`, `baseBranch` = Zielbranch | `git worktree add` mit neuem Branch vom Zielbranch |
| Sub-Agent starten | `create_agent` im Workspace, `notifyOnFinish` | `claude --bg` im Worktree, gleicher Berechtigungsmodus |
| Meldung bei fertig oder wartend | kommt über `notifyOnFinish` | `SendMessage` mit `notify_when_idle` |
| Frage lesen | Abschlussmeldung bzw. `get_agent_activity` | `claude logs <id>` |
| Antworten, neu anstoßen | `send_agent_prompt` | `SendMessage` |
| Anhalten | `cancel_agent` | `claude stop <id>` |
| Berechtigungsanfragen | `list_pending_permissions`, `respond_to_permission` | entfällt, der Modus entscheidet |
| Einmaliger Wecker | `create_heartbeat` mit `maxRuns: 1` | `CronCreate`, `recurring: false` |
| Kontrollgang | `create_heartbeat`, stündlich | `CronCreate`, stündlich |
| Aufräumen | `archive_workspace` | `claude rm <id>`, `git worktree remove` |
| Kontingent lesen | `claude -p "/usage"` | `claude -p "/usage"` |

Rückfall, wenn ein einmaliger Wecker nicht funktioniert oder verschlafen wurde: Der stündliche Kontrollgang übernimmt.

## Dem Builder überlassen

- Wortlaut und Gliederung der `SKILL.md`; ob die Werkzeugtabelle in eine eigene Datei wandert.
- Die fünf ungeprüften Annahmen ausprobieren, bevor der Skill geschrieben wird, und die Tabelle anpassen.
- Genaues Format der Lauf-Datei.
- Ablageort der Worktrees in reinem Claude Code.
- README-Eintrag und Versionssprung in `plugin.json` (0.8.0 → 0.9.0).
- Tests des Skills nach superpowers:writing-skills.
