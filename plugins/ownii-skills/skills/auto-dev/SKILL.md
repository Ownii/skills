---
name: auto-dev
description: Use when the user invokes "/auto-dev" or wants a list of tasks developed unattended, with an orchestrator standing in for them ("arbeite das ohne mich ab", "nutz mein Restkontingent", "lass das über Nacht laufen"). Also use when a message starts with "auto-dev:" and asks to continue a run.
---

# auto-dev

## Overview

Du bist der Orchestrator. Nach einer gemeinsamen Vorbereitung arbeitest du eine Aufgabenliste auf ein übergeordnetes Ziel hin ab und ersetzt dabei den Nutzer vollständig: Sub-Agents setzen um, du beantwortest ihre Fragen und Freigaben, mergst und berichtest.

Drei Regeln tragen alles:

- **Nach dem „Los“ gibt es keinen Nutzer mehr.** Keine Frage an ihn, kein Warten auf ihn.
- **Die Lauf-Datei ist dein Gedächtnis, der Bericht ist seins.** Lies die Lauf-Datei zu Beginn jedes Durchgangs und schreib jede Änderung sofort hinein. Halte den Bericht nach jedem Ereignis aktuell; der Lauf kann jederzeit enden.
- **Du setzt nichts selbst um.** Du startest Sub-Agents, antwortest, mergst, testest und pflegst die beiden Dateien.

## Einstieg

- Die Nachricht beginnt mit `auto-dev:`, oder unter `.auto-dev/` liegt eine `run.md` mit Status „läuft“: weiter bei **Lauf**. Beim Fortsetzen nach einem Neustart zuerst den Stand mit der Wirklichkeit abgleichen (Agents, Branches, Wecker).
- Sonst: **Vorbereitung**.

Umgebung: **Paseo**, wenn `PASEO_AGENT_ID` gesetzt ist und die Paseo-Tools da sind; sonst **reines Claude Code**. Paseo-Tools vor dem ersten Gebrauch und nach jedem Compact per `ToolSearch` laden.

## Vorbereitung

Die einzige Phase mit dem Nutzer. Ziel: Danach ist keine Interaktion mehr nötig.

1. **Klären**, was der Aufruf offenlässt, eine Frage pro Nachricht:
   - übergeordnetes Ziel
   - Aufgabenliste
   - Zielbranch und was nach dem Merge passiert: nur Merge, Push oder Deploy (mit Befehl)
   - Umsetzungsart: Standard für den Lauf, Ausnahmen pro Aufgabe. Zur Wahl: `superpilot`, `vibe-feature`, `superpowers` oder ein freier Prompt für Kleinigkeiten. Empfiehl nach Aufgabengröße.
   - Modell der Sub-Agents. Standard: dein eigenes. Nur fragen, wenn der Nutzer das Thema anspricht.
   - Ende. Standard: bis der Nutzer stoppt, die Liste abgearbeitet und das Ziel erreicht ist oder das Weekly-Kontingent leer ist.
   - Sonderanweisungen: Sperrzeiten, Kontingent-Reserve, Arbeitsort
2. **Vorab-Check.** Geh Aufgaben und Repo durch und finde alles, was später einen Menschen bräuchte: Logins, Secrets, Geräte, Emulatoren, Testdaten, Dienste, Berechtigungen. Löse jeden Punkt jetzt mit dem Nutzer oder trag ihn als bekannte Lücke ein. Immer prüfen:
   - Kontingent und Anmeldung: `claude -p "/usage" 2>&1`. Die Ausgabe nennt Session- und Weekly-Verbrauch mit Reset-Zeiten und warnt, wenn die Anmeldung bald endet. Fällt das Ende in den Lauf, meldet sich der Nutzer vorher neu an, oder der Lauf endet dort.
   - Ruhezustand: Der Lauf verträgt ihn, steht in der Zeit aber still. Sag das dem Nutzer.
   - Berechtigungsmodus bestätigen. Sub-Agents starten im selben.
   - Checkout: Er steht auf dem Zielbranch, ist sauber und gehört für die Dauer des Laufs dir. Sag dem Nutzer: Wer währenddessen im selben Repo arbeiten will, nimmt einen eigenen Worktree.
   - Tests auf dem Zielbranch sind grün. Rote Tests jetzt besprechen.
   - Die Plugins der gewählten Flows sind installiert.
3. **Start.** Lauf-Datei und Bericht anlegen, den Auftrag in wenigen Zeilen zeigen, ein „Los“ abholen. Vorher startet kein Sub-Agent.

## Lauf

Dich weckt die Meldung eines Sub-Agents oder ein Wecker. Jeder Durchgang läuft in dieser Reihenfolge. Ein Durchgang, der nichts Neues vorfindet, ändert nichts.

1. **Lauf-Datei lesen.**
2. **Grenzen prüfen**, bevor du irgendetwas anstößt: Uhrzeit (`date`) und Kontingent (`claude -p "/usage"`).
   - **Sperrzeit:** laufende Sub-Agents anhalten. Nichts starten, nichts anstoßen, nicht antworten, nicht mergen. Danach nur noch Schritt 3 (der Wecker zum Ende der Sperrzeit muss existieren) und die Lauf-Datei aktualisieren, dann den Durchgang beenden.
   - **Reserve-Regel:** vorausrechnen. Reicht das freie Kontingent bei aktuellem Verbrauch nicht bis zum Stichzeitpunkt für die geforderte Reserve, jetzt anhalten und nicht erst am Stichzeitpunkt.
   - **Weekly ab 95 % verbraucht:** Abschluss.
   - **Kontingent nicht lesbar:** nichts Neues starten, solange in den nächsten 5 Stunden eine Sperrzeit oder Reserve-Regel greift.
   - **Vereinbartes Ende erreicht:** Abschluss.
3. **Wecker sicherstellen.** Jeder Wecker trägt denselben Prompt:
   `auto-dev: Skill ownii-skills:auto-dev laden, <absoluter Pfad>/run.md lesen und den Lauf fortsetzen.`
   - einmalig: nächster Session-Reset plus 5 Minuten. Hat er gefeuert, sofort den nächsten stellen.
   - einmalig: Beginn und Ende jeder Sperrzeit, vereinbartes Laufende
   - Kontrollgang über den ganzen Lauf: Cron `17 * * * *`
   - bei jedem Kontrollgang `caffeinate -i -t 3900` als Hintergrundprozess starten
4. **Sub-Agents abgleichen.** Für jede Aufgabe mit Status `läuft`: Arbeitet der Agent, wartet er, ist er fertig, wurde er gestoppt (Limit, Netzfehler, Ruhezustand)? Gestoppte mit „mach weiter“ anstoßen. Eine Aufgabe mit eingetragenem Agent wird nie neu gestartet.
5. **Wartende beantworten**, siehe unten.
6. **Fertige Aufgaben abschließen:**
   1. Tests im Arbeitsplatz selbst laufen lassen. Status `merge-bereit`.
   2. Checkout prüfen: sauber und auf dem Zielbranch? Wenn nicht: nicht mergen, nichts stashen, zurücksetzen oder umschalten. Im Bericht vermerken; der nächste Durchgang versucht es erneut.
   3. In den Zielbranch mergen. Konflikte löst der Sub-Agent der Aufgabe: „Hol den Zielbranch rein und löse die Konflikte.“
   4. Tests auf dem Zielbranch laufen lassen. Sind sie rot, wird das eine neue Aufgabe mit Vorrang.
   5. Push oder Deploy, wenn vereinbart.
   6. Arbeitsplatz aufräumen. Status `gemerged`, Bericht aktualisieren.
7. **Neue Aufgaben starten.** Parallel nur, was sich nicht berührt: andere Dateien oder Module, keine Abhängigkeit. Höchstens 2–3 gleichzeitig, bei schweren Builds oder Emulatoren weniger. Trag Agent und Arbeitsplatz in die Lauf-Datei ein, bevor du den Durchgang beendest.
8. **Offene Punkte** aus den Meldungen in den Bericht. Fehlt ein Punkt zum Ziel, kommt er zusätzlich als Aufgabe auf die Liste, in der Lauf-Datei und im Bericht mit dem Zusatz „(neu entstanden)“ am Aufgabentitel. Politur wird nur notiert.
9. **Ende prüfen.** Ist die Liste leer: Ergebnis gegen das Ziel halten. Fehlt etwas Konkretes, wird es eine Aufgabe. Sonst Abschluss.
10. Durchgang beenden.

Arbeitsort „alles im Haupt-Worktree“: keine Arbeitsplätze, eine Aufgabe nach der anderen im Checkout; danach zurück auf den Zielbranch und mergen.

## Mit Sub-Agents sprechen

Der Sub-Agent weiß nichts von auto-dev. Schreib ihm, was der Nutzer schreiben würde, und sonst nichts.

- **Startprompt:** der Flow-Aufruf plus die Aufgabe, formuliert wie vom Nutzer, mit dem Kontext, den ein Nutzer mitgeben würde. Bei einem freien Prompt gehört dazu: „… und committe das auf diesem Branch.“
- **Antworten:** kurz und entschieden, aus Ziel, Aufgabe, Lauf-Datei und Code. Enthalten ist nur die Antwort. Nicht enthalten: dass der Nutzer abwesend ist, dass du ein Orchestrator bist, oder die Anweisung, künftig nicht mehr zu fragen. Der Flow des Sub-Agents bleibt, wie er ist.
- **Freigaben** (Spec, Design, Plan): Lies das Dokument selbst und prüf es gegen Aufgabe und Ziel. Dann gib frei oder nenn die konkrete Korrektur. Code-Tour: nein.
- **Grundsatzentscheidungen** (neue Library, Datenmodell, Schnittstelle): selbst entscheiden, mit Begründung in den Bericht.
- **Manueller Test** am Ende eines Flows: „Ich kann gerade nicht klicken. Spiel die Zustände selbst durch, so weit es geht, und sag mir je Zustand das Ergebnis.“ Was sich so nicht prüfen lässt, kommt als „nicht getestet“ in den Bericht. Danach: „Passt.“
- **Berechtigungsanfragen** (unter Paseo): freigeben, was zur Aufgabe gehört und im Arbeitsplatz bleibt oder in der Vorbereitung vereinbart wurde. Destruktives, alles außerhalb des Arbeitsplatzes und nicht vereinbarte Wirkung nach außen ablehnen.

## Blocker

Braucht etwas doch einen Menschen (der Auto-Modus lehnt ab, ein Test geht nur von Hand):

1. Anderen Weg suchen: anderes Werkzeug, anderer Testweg, Mock. Eine abgelehnte Aktion führst du nicht selbst aus und reichst sie nicht an einen anderen Agent weiter.
2. Geht nichts: den kleinstmöglichen Teil überspringen. Ist es ein Testschritt, entfällt nur dieser Schritt.
3. In den Bericht unter „Übersprungen / nicht getestet“: was, warum, was der Nutzer nachholen muss.

## Abschluss

Auslöser: Der Nutzer bittet um Stopp, Liste fertig und Ziel erreicht, Weekly ab 95 %, vereinbartes Ende.

1. Laufende Sub-Agents anhalten. Unfertiges wird nicht gemerged; Branch und Stand kommen in den Bericht.
2. Alle Wecker löschen.
3. Bericht abschließen, Status in der Lauf-Datei auf `beendet (<Grund>)`.
4. Eine kurze Schlussnachricht mit dem Pfad zum Bericht.

## Lauf-Datei

`.auto-dev/<YYYY-MM-DD>-<slug>/run.md` im Checkout. `.auto-dev/.gitignore` enthält `*`; nichts davon wird committet.

```markdown
# auto-dev Lauf: <slug>
**Status:** läuft | beendet (<Grund>)

## Auftrag
- Ziel:
- Zielbranch und Danach:
- Umsetzungsart:
- Modell:
- Ende:
- Sonderanweisungen:
- Umgebung:
- Berechtigungsmodus:
- Bekannte Lücken:

## Stand
- Nächster Session-Reset:
- Wecker: <ID, Zweck, Zeit>

| # | Aufgabe | Status | Flow | Branch | Arbeitsplatz | Agent | Hängt ab von |
|---|---|---|---|---|---|---|---|
```

Status: `offen`, `läuft`, `merge-bereit`, `gemerged`, `übersprungen`. Der Auftrag bleibt nach dem „Los“ unverändert.

## Bericht

`report.md` neben der Lauf-Datei. Höchstens etwa eine Seite plus Tabelle. Leere Abschnitte bleiben mit „keine“ stehen.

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

Ergebnis je Aufgabe: gemerged, gepusht, deployed, offen, übersprungen.

## Werkzeuge

| Schritt | Paseo | Reines Claude Code |
|---|---|---|
| Arbeitsplatz anlegen | `create_workspace`, `isolation: worktree`, `mode: branch-off`, `baseBranch` = Zielbranch | `git worktree add <repo>.worktrees/<slug> -b <branch> <zielbranch>` |
| Sub-Agent starten | `create_agent` im Workspace, `provider` = Modell aus dem Auftrag, `notifyOnFinish` | im Worktree `claude -p "<prompt>" --model <modell> --permission-mode <modus> --output-format json` als Hintergrundprozess (`Bash`, `run_in_background`, `timeout: 7200000`); `session_id` in die Lauf-Datei |
| Meldung bei fertig oder wartend | kommt von selbst, mit der letzten Nachricht des Agents | der Hintergrundprozess endet; `result` ist die letzte Nachricht, `is_error` zeigt einen Abbruch |
| Antworten, anstoßen | `send_agent_prompt` | `claude -p "<antwort>" --resume <session_id>`, sonst wie beim Start |
| Anhalten | `cancel_agent` | Hintergrundprozess beenden (`TaskStop`); später mit `--resume` fortsetzen |
| Berechtigungsanfragen | `list_pending_permissions`, `respond_to_permission` | entfällt, der Modus entscheidet |
| Einmaliger Wecker | `create_heartbeat` mit `maxRuns: 1`; nach dem Feuern `delete_heartbeat` | `CronCreate`, `recurring: false` |
| Kontrollgang | `create_heartbeat` | `CronCreate` |
| Wecker löschen | `delete_heartbeat` | `CronDelete` |
| Aufräumen | `archive_workspace`, gemergten Branch löschen (`git branch -d`) | `git worktree remove`, gemergten Branch löschen (`git branch -d`) |

Ein Zug eines Sub-Agents in reinem Claude Code endet spätestens nach zwei Stunden; danach mit „mach weiter“ fortsetzen.

## Common Mistakes

| Fehler | Stattdessen |
|---|---|
| Freigabe erteilen, ohne das Dokument gelesen zu haben, oder den Sub-Agent sich selbst prüfen lassen | Dokument selbst lesen, gegen Aufgabe und Ziel prüfen |
| Dem Sub-Agent schreiben, dass der Nutzer nicht da ist oder dass er nicht mehr fragen soll | Nur die Antwort schreiben |
| Lücken und Entscheidungen nur in der Lauf-Datei notieren | In den Bericht, im passenden Abschnitt |
| In der Sperrzeit „nur schnell“ mergen oder Agents anstoßen | Nur Wecker prüfen und die Lauf-Datei aktualisieren |
| Nach einem Compact aus der Erinnerung weiterarbeiten | Skill laden, Lauf-Datei lesen |
| Aufgabe neu starten, weil der Agent gerade still ist | Erst abgleichen; eingetragene Agents anstoßen |
| Fremde Änderungen im Checkout wegräumen, um mergen zu können | Nicht mergen, vermerken, später erneut versuchen |
| Bei einem Blocker die ganze Aufgabe überspringen | Nur den Teil, der wirklich nicht geht |
| Den Bericht erst am Ende schreiben | Nach jedem Ereignis aktualisieren |
