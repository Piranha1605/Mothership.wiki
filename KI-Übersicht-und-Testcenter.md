# KI-Übersicht und Testcenter

In der Seitenleiste steht unter E-Mail der Abschnitt **KI** mit zwei Seiten.

## KI-Übersicht (⌃⌘8)

Die ganze KI an einer Stelle:

- **KI verwenden:** ein und aus. Ohne KI geht alles andere in Mothership wie immer.
- **Welches Modell was übernimmt:** Chat, Sprache, Recherche und Wiki. Ändern unter Einstellungen > KI.
- **Angebunden:** Apples KI, ein eigenes KI-Programm auf dem Mac (etwa Ollama oder LM Studio) und Claude über dein Abo.
- **Agenten:** wie viele es gibt und wie viele eingeschaltet sind.
- **Modelle auf diesem Mac** und der **letzte Testlauf**, je mit einem Knopf zur passenden Seite.

## Testcenter (⌃⌘9)

![Testcenter](https://raw.githubusercontent.com/Piranha1605/Mothership/main/docs/bilder/testcenter.png)

Das Testcenter zeigt, welches Modell wofür gut ist.

1. Oben die Modelle wählen. Claude ist nicht vorgewählt, denn seine Fragen gehen ins Internet.
2. **Testlauf starten** (⌃⌘L). Abbrechen mit ⌃⌘.
3. Jedes Modell bekommt dieselben acht Aufgaben, je in einer frischen Sitzung:

| Fähigkeit | Wofür in Mothership |
| --- | --- |
| Rechnen | Zahlen in Mails und Rechnungen |
| Anweisungen | kurze, genaue Antworten im Chat |
| Zusammenfassen | Morgenüberblick, Mails, Wiki-Seiten |
| Daten lesen | Termine und Aufgaben aus Text |
| Werkzeuge | Agenten, die Werkzeuge benutzen |
| Übersetzen | Texte in eine andere Sprache |
| Webseite bauen | Seiten mit Bildern und Animation |
| Spiel programmieren | kleine Programme mit Steuerung |

Mothership bewertet die Antworten selbst, ohne KI. Danach steht je Fähigkeit, welches Modell sie kann, und je Modell Häkchen, Zeit und die Antworten zum Nachlesen. Die Ergebnisse bleiben bis zum nächsten Lauf; **Ergebnis löschen** nimmt eines heraus. Eine Antwort darf höchstens 90 Sekunden dauern, beim Programmieren 5 Minuten.

## Programmieren

- **Webseite bauen:** Das Modell schreibt eine HTML-Seite, die Mothership vorstellt. Es bekommt vier echte Bilder der App und soll eigene Grafiken (SVG oder Canvas) und Animationen dazubauen. Bestanden ist sie mit Mothership im Text, mindestens zwei der Bilder, eigener Grafik, Animation und nichts aus dem Internet.
- **Spiel programmieren:** ein Labyrinth-Spiel mit eigenem Namen und eigenen Figuren. Die Figur frisst Punkte, zwei Verfolger jagen sie, gesteuert mit den Pfeiltasten. Bestanden ist es mit Spielfeld, allen vier Pfeiltasten und einer Spielschleife.

In den Ergebnissen öffnen **Ansehen** und **Spielen** das Ergebnis in einer Vorschau: JavaScript läuft, das Internet bleibt gesperrt. Ins Spiel klicken, dann mit den Pfeiltasten steuern; **Neu starten** lädt es neu.

![Spiel in der Vorschau](https://raw.githubusercontent.com/Piranha1605/Mothership/main/docs/bilder/testcenter-spiel.png)
