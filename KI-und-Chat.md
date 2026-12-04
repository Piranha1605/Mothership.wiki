# KI und Chat

Der Chat steht rechts (⌃⌘K). Die KI läuft auf deinem Mac: Apples KI oder ein KI-Programm wie Ollama oder LM Studio.

![Chat](https://raw.githubusercontent.com/Piranha1605/Mothership/main/docs/bilder/chat.png)

## Oben im Chat

Drei Kacheln legen an: **Neue Notiz**, **Neue Aufgabe** und **Neues Projekt …** (⌃⌥⌘P, auch im Menü Ablage). Ein Projekt bekommt einen Ordner unter `files/projekte` und eine Wiki-Seite mit Ziel, nächsten Schritten und Notizen. Auf der Seite startet **In Claude Code öffnen** Claude Code in diesem Ordner.

Die Fragen der **Schnellauswahl** lassen sich ändern, ergänzen, löschen und umsortieren: **Bearbeiten …** unter den Fragen oder Rechtsklick auf eine Frage.

## Fragen

- Nach Terminen und Aufgaben: „Was steht heute an?“, „Wann habe ich morgen Zeit?“.
- **Vorschläge:** „Morgen 10 Uhr Zahnarzt“ wird ein Vorschlag für einen Termin. Angelegt wird erst mit **Anlegen**, ⌘Z nimmt es zurück.
- **Recherche:** Die Weltkugel (⇧⌘R) schlägt die nächste Frage in der Wikipedia nach und nennt die Quellen. Ins Internet gehen nur die Suchwörter.
- **Sprechen:** Das Mikrofon (⌃⌥⌘S) schreibt mit, mit Apples Spracherkennung auf dem Mac.
- **Wiki fragen** (⌃⌘W) und **Dateien fragen** (⌥⌘K): Die KI antwortet aus deinem Wiki oder den gewählten Dateien.
- **Stopp:** ⌘. oder Escape.

## KI wählen

Einen Überblick über alles gibt die [KI-Übersicht](KI-Übersicht-und-Testcenter) (⌃⌘8). Welches Modell wofür taugt, zeigt das Testcenter (⌃⌘9).

Einstellungen > KI: KI ein und aus, je Aufgabe ein Modell (Chat, Sprache, Recherche, Wiki). Ein eigenes KI-Programm bindest du mit **Verbindung prüfen** an. Mothership spricht nur mit Programmen auf diesem Mac. Eine Speichergrenze schützt vor Modellen, die zu viel Arbeitsspeicher brauchen.

## Claude über dein Abo

Einstellungen > KI > **Claude über dein Abo** ist aus, bis du es einschaltest. Danach lässt sich Claude je Aufgabe wählen. Jede Anfrage steht im Internet-Protokoll. Private Ordner, Schlüssel und Seiten mit `cloud: false` gehen nie zu Claude.

Dafür braucht es Claude Code auf deinem Mac, angemeldet mit deinem Claude-Abo. Ist es nicht angemeldet, öffnet **Bei Claude anmelden …** das Terminal schon mit der Anmeldung; du bestätigst nur im Browser. Kommst du zurück zu Mothership, prüft es gleich wieder.

## Ohne KI

Alles andere geht wie immer, wenn die KI aus ist oder dein Mac sie nicht kann. Der Morgenüberblick, das Schnell-Anlegen und Wiki prüfen haben eigene Wege ohne Modell.
