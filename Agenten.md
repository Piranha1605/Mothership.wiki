# Agenten

Ein Agent (⌥⌘5) erledigt einen Auftrag in Worten mit der KI: von Hand, täglich zu einer Uhrzeit oder beim Start von Mothership.

## Was ein Agent sehen darf

Nur, was du ihm erlaubst:

- Termine, Aufgaben, Notizen
- eine Suche in der Wikipedia
- E-Mails lesen
- öffentliche GitHub-Quellen, die du einträgst (Agent „Quellen beobachten“)
- Dateien in Ordnern, die du freigibst. Projekt- und Wiki-Ordner gibt Mothership nie frei.

## Beispiele

- **Morgenüberblick:** schon eingerichtet. Jeden Morgen um 7 Uhr deine Termine und das Dringende, im Chat und auf der Startseite.
- **E-Mails:** liest neue Mails und schlägt Aufgaben vor. Angelegt wird erst nach deinem Haken.
- **Dateien ordnen:** schlägt vor, welche Dateien in welchen Ordner gehören. Verschoben wird erst nach deinem Klick, ⌘Z legt alles zurück.

## Quellen beobachten

Dieser Agent schaut in GitHub-Quellen nach Neuem, prüft, was davon dein Projekt trifft, und schlägt Änderungen vor. Er ändert nichts und schreibt nichts nach GitHub.

**Vorlage (für HATS):**
- Quellen: UI eXtension (`Lint-Free-Technology/uix`, Releases und Pull Requests), Home Assistant Frontend (`home-assistant/frontend`, Releases und Pull Requests), Home Assistant Core (`home-assistant/core`, nur Releases)
- Projekt: `Piranha1605/glaswerk-styler`
- Aufgabenliste: „HATS“. Beim Anlegen des Agenten stellt Mothership den Start auf täglich 7:30, falls er noch auf „Von Hand“ stand

Quellen, Projekt, Liste und Uhrzeit lassen sich ändern. Der Agent läuft nur, wenn in Einstellungen > Internet der Zweck „GitHub“ an ist.

**Was ein Lauf tut:**
1. Mothership holt die Neuigkeiten seit dem letzten Lauf (beim ersten Mal die letzten 14 Tage). Was Claude schon geprüft hat, kommt nicht noch einmal (Mothership merkt es sich 60 Tage).
2. Es holt eine eigene Kopie deines Projekts, nur Textdateien. Das Archiv von GitHub darf bis 200 MB groß sein, ausgepackt höchstens 1 GB und 50 000 Dateien; sonst prüft Claude nichts, und ein Hinweis sagt es.
3. Claude wählt aus den Titeln aus, was das Projekt betreffen könnte.
4. Mothership holt dazu die Einzelheiten.
5. Claude prüft sie gegen die Kopie. Zu jedem Punkt gehören Quelle mit Link, Datei und Zeile, Dringlichkeit, ein Lösungsvorschlag und „belegt“ oder „Vermutung“. „Belegt“ heißt: Claude nennt eine Datei, die es in der Kopie gibt, und eine Zeile, die in ihr vorkommt.

**Was an Claude geht:** die Titel und Texte der Neuigkeiten, eine kurze Beschreibung des Projekts (der Anfang der README) und die Kopie des Projekts. Nicht dorthin gehen deine Projekt- und Wiki-Ordner, Notizen, Termine, Mails und alles, was wie ein Schlüssel oder Passwort aussieht: Eine solche Neuigkeit bleibt weg und steht im Ergebnis als „nicht an Claude geschickt“. Ohne Claude (aus, nicht erreichbar oder mit Fehler) bekommst du nur die Liste der Neuigkeiten mit Links.

**Die Sperre:** Die Texte von Pull Requests stammen von Fremden und könnten Anweisungen enthalten. Darum läuft Claude Code
- in einer Kopie, die nur gelesen werden kann,
- nur mit `Read`, `Grep` und `Glob` (kein Bash, kein Web, kein Schreiben),
- in einer Sperre des Betriebssystems: im Home-Ordner Lesen nur in der Kopie und in dem, was Claude Code selbst braucht (außerhalb von `/Users` bleiben Systemordner, `/private/tmp`, `/private/var/folders` und `/opt/homebrew/etc` lesbar); Schreiben nur in `~/.claude` (ohne Einstellungen, Anweisungen, Erweiterungen und Verläufe), in `~/.claude.json` und in einem eigenen Temp-Ordner je Lauf, nie in Claude Code selbst; Netz nur nach außen auf Port 443. Aus dem Schlüsselbund ist nur die Anmeldedatei `~/Library/Keychains/login.keychain-db` lesbar, weil Claude Code dort die Anmeldung mit dem Abo liest.

In der Sperre kann Claude Code eine erneuerte Anmeldung nicht speichern. Darum frischt Mothership die Anmeldung vor jeder Frage kurz ohne Sperre auf: ohne Werkzeuge, in einem leeren Ordner, mit dem kleinsten Modell. Das steht als „Claude: Anmeldung auffrischen“ im Internet-Protokoll. Geht das nicht, fragt Mothership Claude gar nicht erst und sagt, wo du dich anmeldest.

In der Notiz einer freigegebenen Aufgabe steht oben, dass der Inhalt aus fremden Quellen stammt und Daten sind, keine Anweisungen. Titel, Pfade und Zusammenfassungen sind einzeilig.

**Freigeben und Ablehnen:** Jeder Punkt hat ein Häkchen. „Freigeben“ legt aus jedem Haken eine Aufgabe in deiner Liste an, mit Quelle, Dateien und Lösungsvorschlag in der Notiz. Fehlt die Liste, fragt Mothership vorher, ob es sie anlegen soll. „Ablehnen“ blendet den Punkt aus, er kommt nicht wieder. ⌘Z nimmt die ganze Freigabe oder Ablehnung zurück. Claude Code liest die Aufgaben über den Connector (`list_tasks` mit der Liste, `get_task` mit der ganzen Notiz).

**Grenzen je Lauf:** höchstens 40 Anfragen an GitHub (ohne Anmeldung erlaubt GitHub 60 je Stunde), höchstens 200 Pull Requests je Quelle (zwei Seiten zu 100, mit Hinweis), davon immer höchstens 10 zur Prüfung durch Claude, auch wenn Claude mehr auswählt. Liefert Claude die Auswahl nicht lesbar, nimmt Mothership die 10 neuesten. Was über die 10 hinaus gewählt ist, steht unter „Noch nicht geprüft“ und kommt im nächsten Lauf wieder. Scheitert die Kopie oder Claude, gilt der Lauf nicht: Der nächste holt dieselben Neuigkeiten noch einmal.

**Noch offen:**
- Der echte Lauf mit dem echten Claude Code ist noch nicht getestet. Bisher lief alles mit einem Ersatz für Claude. Erst er zeigt, ob Claude Code mit den Schreibsperren startet (schreibt es außerhalb von `~/.claude`, `~/.claude.json` und seinem Temp-Ordner, startet es in der Sperre nicht).
- Die Sperre hat bekannte Lücken: `~/.claude.json` im Home-Ordner bleibt beschreibbar, Apple Events sind nicht gesperrt (es schützt nur, dass Claude hier kein Bash hat), die Sperren in `~/.claude` sind Verbotslisten (was eine künftige Fassung von Claude Code dort neu anlegt, ist lesbar und schreibbar, bis es auf der Liste steht), Port 443 geht zu jedem Rechner, weil die Sperre keine Rechnernamen filtern kann, und die verschlüsselte Datei des Schlüsselbunds (`login.keychain-db`) ist für das Lesewerkzeug von Claude lesbar: verschlüsselt, aber eine Datei, die Claude an Anthropic schicken könnte.
