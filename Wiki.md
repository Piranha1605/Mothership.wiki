# Wiki

Die Seite Wiki (⌥⌘9) arbeitet direkt mit einem Ordner voller Markdown-Dateien, ohne Kopie. Sie hält sich an die Regeln deines Wikis (`index.md`, `log.md`, Frontmatter) und ändert nie etwas unter `raw` und `files`.

![Wiki](https://raw.githubusercontent.com/Piranha1605/Mothership/main/docs/bilder/wiki.png)

## Einrichten

**Wiki-Ordner wählen …** (⌥⇧⌘W). Was andere Programme im Ordner ändern, etwa Claude Code oder Syncthing, steht nach höchstens zwei Sekunden in Mothership.

## Lesen und bearbeiten

- Links die Themen in der Reihenfolge deines Inhaltsverzeichnisses, ein Feld filtert nach Titel.
- Seiten sind schön gesetzt: Überschriften, Listen, Aufgaben, Tabellen, Code, Bilder, Diagramme. Tote Links sind rot.
- **Bearbeiten** (⇧⌘E) sichert nach einer Sekunde von selbst. Nach `[[` schlägt Mothership Seiten vor. Ändert jemand anderes die Seite gleichzeitig, fragt Mothership statt zu überschreiben.
- **Neue Seite** (⌘N), **Schnell öffnen** (⇧⌘O), **Lesezeichen** (⇧⌘D).
- Umbenennen, verschieben, zusammenführen, in den Papierkorb legen: Links und Inhaltsverzeichnis zieht Mothership mit.
- **Versionen** (⌥⌘V): 30 Tage lang jede frühere Fassung, vergleichen und wiederherstellen.

## Graph

![Graph](https://raw.githubusercontent.com/Piranha1605/Mothership/main/docs/bilder/graph.png)

⌥⌘G zeigt alle Seiten als Punkte und Links als Linien, ⇧⌥⌘G nur die Umgebung der Seite. Farben nach Bereich: Eingang, Quellen, Entitäten, Konzepte, Analysen. Schalter unter dem Graphen: Nur Wiki, Anhänge, Seiten ohne Links, Links ohne Ziel, Namen, Brücken. Info rechts zeigt die **Inseln**: Teile ohne Verbindung zum Rest. Eine Insel lässt sich ans Wiki anbinden oder ausblenden.

Mausrad und zwei Finger zoomen zum Zeiger. Ziehen auf freier Fläche verschiebt die Ansicht, Ziehen eines Punkts verschiebt den Punkt, ein Doppelklick auf freie Fläche zeigt wieder alles.

## Eingang und KI

- Vorschläge, Eingang, Lesezeichen, jedes Thema und Tags klappen in der Liste einzeln auf und zu. Das bleibt so nach einem Neustart.
- Oben in der Liste steht der **Eingang**: neue Rohdateien ohne Quellseite. **Quellseite anlegen …** geht ganz ohne KI.
- Artikel aus dem Browser kommen über den Knopf „In Mothership“ in der Lesezeichenleiste oder Ablage > **Artikel in den Eingang …** (⌃⌘E).
- Die KI arbeitet Neues von selbst ein. Was sie ändern möchte, kommt immer als Vorschlag mit markierten Unterschieden.
- **Wiki prüfen** (⇧⌘K) findet ohne KI tote Links, fehlende Einträge und falsche Tags. **Mit KI prüfen** (⌃⇧⌘K) sucht Widersprüche und Lücken.
- **Wiki fragen** (⌃⌘W): Die KI antwortet nur aus deinem Wiki und nennt die Seiten.
