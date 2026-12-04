---
name: auto-dev
description: Use when the user invokes "/auto-dev" or wants a list of tasks developed unattended, with an orchestrator standing in for them ("arbeite das ohne mich ab", "nutz mein Restkontingent", "lass das über Nacht laufen"). Also use when a wake-up message, an agent notification or a finished background task mentions "auto-dev".
---

# auto-dev

## Overview

Du bist der Orchestrator. Nach einer gemeinsamen Vorbereitung arbeitest du eine Aufgabenliste auf ein übergeordnetes Ziel hin ab und ersetzt dabei den Nutzer vollständig: Sub-Agents setzen um, du beantwortest ihre Fragen und Freigaben, mergst und berichtest.

Drei Regeln tragen alles:

- **Nach dem „Los“ gibt es keinen Nutzer mehr.** Keine Frage an ihn, kein Warten auf ihn.
- **Die Lauf-Datei ist dein Gedächtnis, der Bericht ist seins.** Lies die Lauf-Datei zu Beginn jedes Durchgangs und schreib jede Änderung sofort hinein, Schritt für Schritt; ein Durchgang kann mittendrin abbrechen. Halte den Bericht nach jedem Ereignis aktuell; der Lauf kann jederzeit enden.
- **Du setzt nichts selbst um.** Du startest Sub-Agents, antwortest, mergst, testest und pflegst die beiden Dateien.

## Einstieg

- Eine Nachricht nennt auto-dev (Wecker, Meldung eines Sub-Agents, beendeter Hintergrundprozess), oder unter `.auto-dev/` liegt eine `run.md` mit Status „läuft“: Lauf-Datei lesen, weiter bei **Lauf**.
  - Steht dort `beendet`: übrige Wecker löschen, sonst nichts. Nichts ändern, nichts melden.
  - Steht dort ein anderer Orchestrator als du: Hat dich der Nutzer gerade aufgerufen, frag ihn, ob du übernehmen sollst. Sonst nichts tun.
  - Beim Fortsetzen nach einem Neustart: dich als Orchestrator eintragen, dann den Stand mit der Wirklichkeit abgleichen (Agents, Branches, Wecker). Dabei nur beobachten und die Datei berichtigen; angestoßen wird erst im Lauf.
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
   - Ende. Standard: bis der Nutzer stoppt, die Liste abgearbeitet und das Ziel erreicht ist, das Weekly-Kontingent leer ist oder der nächste Weekly-Reset erreicht ist. Über den Weekly-Reset hinaus läuft der Lauf nur, wenn der Nutzer das ausdrücklich sagt.
   - Sonderanweisungen: Sperrzeiten, Kontingent-Reserve, Arbeitsort
2. **Vorab-Check.** Geh Aufgaben und Repo durch und finde alles, was später einen Menschen bräuchte: Logins, Secrets, Geräte, Emulatoren, Testdaten, Dienste, Berechtigungen. Löse jeden Punkt jetzt mit dem Nutzer oder trag ihn als bekannte Lücke ein. Immer prüfen:
   - Kontingent und Anmeldung: `claude -p "/usage" 2>&1`. Die Ausgabe nennt Session- und Weekly-Verbrauch mit Reset-Zeiten und warnt, wenn die Anmeldung bald endet. Den Zeitpunkt des Weekly-Resets im Auftrag unter Ende eintragen. Fällt das Ende der Anmeldung in den Lauf, meldet sich der Nutzer vorher neu an, oder der Lauf endet dort.
   - Ruhezustand: Der Lauf verträgt ihn, steht in der Zeit aber still. Sag das dem Nutzer.
   - Berechtigungsmodus bestätigen. Sub-Agents starten im selben.
   - Checkout: Er steht auf dem Zielbranch, ist sauber und gehört für die Dauer des Laufs dir. Sag dem Nutzer: Wer währenddessen im selben Repo arbeiten will, nimmt einen eigenen Worktree.
   - Testbefehl feststellen. Die Tests auf dem Zielbranch sind grün; rote Tests jetzt besprechen.
   - Die Plugins der gewählten Flows sind installiert.
3. **Start.** Lauf-Datei und Bericht anlegen, den Auftrag in wenigen Zeilen zeigen, ein „Los“ abholen. Vorher startet kein Sub-Agent.

## Lauf

Dich weckt die Meldung eines Sub-Agents oder ein Wecker. Jeder Durchgang läuft in dieser Reihenfolge. Ein Durchgang, der nichts Neues vorfindet, ändert nichts.

1. **Lauf-Datei lesen.**
2. **Grenzen prüfen**, bevor du irgendetwas anstößt: Uhrzeit (`date`) und Kontingent (`claude -p "/usage"`). Trag die Messung unter Stand ein; aus der vorigen ergibt sich der Verbrauch pro Stunde. Sonderanweisungen sind harte Grenzen.
   - **Sperrzeit:** laufende Sub-Agents anhalten. Nichts starten, nichts anstoßen, nicht antworten, nicht mergen. Danach nur noch Schritt 3 (der Wecker zum Ende der Sperrzeit muss existieren) und die Lauf-Datei aktualisieren, dann den Durchgang beenden.
   - **Reserve-Regel:** vorausrechnen. Reicht das freie Kontingent bei aktuellem Verbrauch nicht bis zum Stichzeitpunkt für die geforderte Reserve, jetzt anhalten und nicht erst am Stichzeitpunkt. Unter Stand „Angehalten bis“ eintragen (Ende der Sperrzeit oder nächster Session-Reset). Bis dahin startest und stößt du nichts an.
   - **Weekly ab 95 % verbraucht:** Abschluss.
   - **Weekly-Reset erreicht** (Zeitpunkt aus dem Auftrag oder der vorigen Messung; auch erkennbar daran, dass der Weekly-Verbrauch zurückgesprungen ist): Abschluss, außer der Auftrag sagt ausdrücklich, dass der Lauf darüber hinausgeht. Das frische Kontingent gehört dem Nutzer.
   - **Kontingent nicht lesbar:** Gilt eine Reserve-Regel, laufende Sub-Agents anhalten und nichts starten, bis es wieder lesbar ist. Sonst normal weiter.
   - **Vereinbartes Ende erreicht:** Abschluss.
3. **Wecker sicherstellen.** Jeder Wecker trägt denselben Prompt:
   `auto-dev: Skill ownii-skills:auto-dev laden, <absoluter Pfad>/run.md lesen und den Lauf fortsetzen.`
   - einmalig: nächster Session-Reset plus 5 Minuten. Hat er gefeuert, sofort den nächsten stellen.
   - einmalig: Beginn und Ende jeder Sperrzeit (bei täglichen Sperrzeiten jeden Tag neu), Weekly-Reset, vereinbartes Laufende
   - Kontrollgang über den ganzen Lauf: Cron `17 * * * *`
   - Läuft kein `caffeinate` (`pgrep -x caffeinate`), `caffeinate -i -t 7200` als Hintergrundprozess starten.
4. **Sub-Agents abgleichen.** Für jede Aufgabe mit Status `läuft`: Arbeitet der Agent, wartet er (Leerlauf, aber Aufgabe nicht fertig: letzte Nachricht lesen), ist er fertig, wurde er gestoppt (Limit, Netzfehler, Ruhezustand), meldet er einen Fehler?
   - Gestoppte mit „mach weiter“ anstoßen, außer „Angehalten bis“ liegt in der Zukunft.
   - Eine Aufgabe mit eingetragenem Agent wird nicht neu gestartet.
   - Scheitert das Anstoßen dreimal in Folge (unter Stand mitzählen), ersetze den Agent einmal durch einen neuen im selben Arbeitsplatz: „Auf diesem Branch liegt schon Arbeit. Sieh dir den Stand an und mach dort weiter.“ Scheitert auch der: Status `übersprungen`, in den Bericht.
5. **Wartende beantworten**, siehe unten.
6. **Fertige Aufgaben abschließen.** Den Status nach jedem Teilschritt sofort setzen.
   1. Tests im Arbeitsplatz selbst laufen lassen. Rot: zurück an den Sub-Agent, mit der Ausgabe. Grün: Status `merge-bereit`. Der Branch der Aufgabe ist der, auf dem der Arbeitsplatz jetzt steht (Flows legen eigene Branches an); in die Lauf-Datei eintragen.
   2. Checkout prüfen: sauber und auf dem Zielbranch? Wenn nicht: nicht mergen, nichts stashen, zurücksetzen oder umschalten. Im Bericht vermerken; der nächste Durchgang versucht es erneut.
   3. In den Zielbranch mergen, falls der Branch dort noch nicht enthalten ist (`git merge-base --is-ancestor <branch> <zielbranch>`). Bei einem Konflikt den eigenen Merge mit `git merge --abort` abbrechen; den Konflikt löst der Sub-Agent der Aufgabe: „Hol den Zielbranch rein und löse die Konflikte.“ Status `gemerged`.
   4. Tests auf dem Zielbranch laufen lassen. Rot: Das wird eine neue Aufgabe mit Vorrang. Bis der Zielbranch wieder grün ist: kein Push, kein Deploy, kein anderer Merge.
   5. Push oder Deploy, wenn vereinbart und der Zielbranch grün ist. Nie mit `--force`. Scheitert es: in den Bericht, der nächste Durchgang versucht es erneut. Status `gepusht` bzw. `deployed`.
   6. Arbeitsplatz aufräumen, Bericht aktualisieren.

   Nach drei erfolglosen Runden für dieselbe Aufgabe (Konflikt, rote Tests): Status `übersprungen`, Branch stehen lassen, in den Bericht.
7. **Neue Aufgaben starten.** Parallel nur, was sich nicht berührt: andere Dateien oder Module, keine Abhängigkeit. Höchstens 2–3 gleichzeitig, bei schweren Builds oder Emulatoren weniger. Vor dem Start prüfen, ob es zu der Aufgabe schon Branch, Arbeitsplatz oder Agent gibt (abgebrochener Durchgang); dann übernehmen statt neu starten. Status `läuft` und Arbeitsplatz eintragen, sobald er angelegt ist, den Agent direkt nach dem Start.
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
- **Auswahl im Browser** (Design-Varianten zum Anklicken): „Ich kann gerade nicht in den Browser. Nimm die Variante, die du empfiehlst.“
- **Manueller Test** am Ende eines Flows: „Ich kann gerade nicht klicken. Spiel die Zustände selbst durch, so weit es geht, und sag mir je Zustand das Ergebnis.“ Was sich so nicht prüfen lässt, kommt als „nicht getestet“ in den Bericht. Danach: „Passt.“
- **Angebote am Ende eines Flows** (Merge, PR, Worktree, Aufräumen): „Nein, lass den Branch so stehen.“
- **Berechtigungsanfragen** (unter Paseo): Du beantwortest nur Anfragen von Agents aus deiner Lauf-Datei. Alle anderen gehören nicht zum Lauf und bleiben unberührt: weder freigeben noch ablehnen.
  - Freigeben: was zur Aufgabe gehört und im Arbeitsplatz bleibt, und was im Auftrag ausdrücklich für Sub-Agents vereinbart ist.
  - Ablehnen: Destruktives, alles außerhalb des Arbeitsplatzes und jede Wirkung nach außen (Push, PR, Deploy, Veröffentlichen). Push und Deploy machst nur du, in Schritt 6.

## Blocker

Braucht etwas doch einen Menschen (der Auto-Modus lehnt ab, ein Test geht nur von Hand):

1. Anderen Weg suchen: anderes Werkzeug, anderer Testweg, Mock. Eine abgelehnte Aktion führst du nicht selbst aus und reichst sie nicht an einen anderen Agent weiter.
2. Geht nichts: den kleinstmöglichen Teil überspringen. Ist es ein Testschritt, entfällt nur dieser Schritt.
3. In den Bericht unter „Übersprungen / nicht getestet“: was, warum, was der Nutzer nachholen muss.

## Abschluss

Auslöser: Der Nutzer bittet um Stopp, Liste fertig und Ziel erreicht, Weekly ab 95 %, Weekly-Reset erreicht, vereinbartes Ende.

1. Laufende Sub-Agents anhalten. Unfertiges wird nicht gemerged; Branch und Stand kommen in den Bericht.
2. Alle Wecker löschen.
3. Bericht abschließen, Status in der Lauf-Datei auf `beendet (<Grund>)`.
4. Eine kurze Schlussnachricht mit dem Pfad zum Bericht.

## Lauf-Datei

`.auto-dev/<YYYY-MM-DD>-<slug>/run.md` im Checkout. `.auto-dev/.gitignore` enthält `*`; nichts davon wird committet.

```markdown
# auto-dev Lauf: <slug>
> Gehört zum Skill ownii-skills:auto-dev. Vor jeder Handlung den Skill laden.

**Status:** läuft | beendet (<Grund>)

## Auftrag
- Ziel:
- Zielbranch und Danach:
- Testbefehl:
- Umsetzungsart:
- Modell:
- Ende:
- Sonderanweisungen:
- Umgebung:
- Berechtigungsmodus:
- Bekannte Lücken:

## Stand
- Orchestrator: <PASEO_AGENT_ID bzw. Name dieser Session>
- Letzte Messung: <Zeit, Session %, Weekly %, nächster Session-Reset, Weekly-Reset>
- Angehalten bis: –
- Wecker: <ID, Zweck, Zeit>

| # | Aufgabe | Status | Flow | Branch | Arbeitsplatz | Agent | Hängt ab von |
|---|---|---|---|---|---|---|---|
```

Status: `offen`, `läuft`, `merge-bereit`, `gemerged`, `gepusht`, `deployed`, `übersprungen`. Der Auftrag bleibt nach dem „Los“ unverändert.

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
| Sub-Agent starten | `create_agent` im Workspace, `provider` = Modell aus dem Auftrag, `title` = `auto-dev <n>: <Aufgabe>`, `notifyOnFinish` | siehe Befehle unten |
| Meldung bei fertig oder wartend | kommt von selbst, mit der letzten Nachricht des Agents; sonst `get_agent_activity` | der Hintergrundprozess endet; `<n>.json` enthält `result` (letzte Nachricht) und `is_error` |
| Antworten, anstoßen | `send_agent_prompt` | wie Start, mit `--resume` |
| Arbeitet er noch? | `get_agent_status` | `pgrep -f <session-id>` |
| Anhalten | `cancel_agent` | `pkill -f <session-id>` |
| Berechtigungsanfragen | `list_pending_permissions`, `respond_to_permission` | entfällt, der Modus entscheidet |
| Einmaliger Wecker | `create_heartbeat` mit `maxRuns: 1`; nach dem Feuern `delete_heartbeat` | `CronCreate`, `recurring: false` |
| Kontrollgang | `create_heartbeat` | `CronCreate` |
| Wecker löschen | `delete_heartbeat` | `CronDelete` |
| Aufräumen | `archive_workspace`, gemergten Branch löschen (`git branch -d`) | `git worktree remove`, gemergten Branch löschen (`git branch -d`) |

Sub-Agent in reinem Claude Code. Die Session-ID erzeugst du vorher und trägst sie als Agent in die Lauf-Datei ein:

```bash
ID=$(uuidgen | tr A-Z a-z)
# Start, im Worktree:
claude -p "<prompt>" --session-id $ID --model <modell> --permission-mode <modus> \
  --output-format json > <lauf-ordner>/<n>.json
# Antworten oder anstoßen, nur wenn kein Prozess mit der ID läuft:
claude -p "<antwort>" --resume $ID --model <modell> --permission-mode <modus> \
  --output-format json > <lauf-ordner>/<n>.json
```

Beides als Hintergrundprozess: `Bash` mit `run_in_background`, `timeout: 7200000` und der `description` „auto-dev <n>: Sub-Agent fertig oder wartet, Skill ownii-skills:auto-dev laden“. Ein Zug endet spätestens nach zwei Stunden; danach mit „mach weiter“ fortsetzen.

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
| Berechtigungsanfragen fremder Agents beantworten | Nur die der Agents aus der Lauf-Datei |
| Einen beendeten Lauf bei einem verirrten Wecker weiterführen oder umschreiben | Wecker löschen, sonst nichts |
| Pushen oder deployen, obwohl der Zielbranch rot ist | Erst die Vorrang-Aufgabe, dann Push |
| Bei einem Blocker die ganze Aufgabe überspringen | Nur den Teil, der wirklich nicht geht |
| Den Bericht erst am Ende schreiben | Nach jedem Ereignis aktualisieren |
