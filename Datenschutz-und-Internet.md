# Datenschutz und Internet

Mothership ist für eine Person auf ihrem eigenen Mac gebaut. Es gibt kein Konto, keine Cloud, keine Werbung und keine Messung.

## Was auf dem Mac bleibt

- Notizen, Einstellungen, Agenten, Verlauf: `~/Library/Application Support/Mothership`.
- Termine und Aufgaben: in Apples Kalender und Erinnerungen.
- Passwörter: im Schlüsselbund, in einem Eintrag „Mothership“.
- Dein Wiki: in deinem eigenen Ordner.

## Die Internet-Leuchte

Oben rechts im Fenster. Sie wird orange, sobald Mothership etwas ins Internet schickt. Ein Klick zeigt das Protokoll: was wohin ging und wann.

![Internet-Protokoll](https://raw.githubusercontent.com/Piranha1605/Mothership/main/docs/bilder/internet.png)

Beim ersten Mal fragt Mothership je Zweck um Erlaubnis. Die Schalter stehen im Protokoll und unter Einstellungen > Internet.

| Zweck | Was rausgeht | Wohin |
| --- | --- | --- |
| Wetter | Nur dein Ort | Open-Meteo |
| Recherche | Nur die Suchwörter | Wikipedia |
| E-Mail | Deine Mails | Nur die Server deiner Postfächer |
| Bilder in Mails | Die Bildadresse | Erst nach „Bilder laden“ |
| Artikel | Die Adresse des Artikels | Die Seite selbst, nie Adressen im eigenen Netz |
| Modelle laden | Der Name des Modells | Ollama, Hugging Face |
| Claude | Deine Frage und was du freigibst | Anthropic, nur wenn du es einschaltest |

## Was nie rausgeht

- Private Ordner, Schlüssel und Passwörter, an keine KI.
- Wiki-Seiten mit `cloud: false`, nie an Claude.
- Daten an Mothership selbst: Es gibt keinen Server.
