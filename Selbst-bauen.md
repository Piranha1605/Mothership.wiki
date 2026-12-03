# Selbst bauen

## Was du brauchst

- macOS 26 und Xcode 26 oder die Command Line Tools mit Swift 6.2.
- Kein Xcode-Projekt: Mothership ist ein Swift-Paket.

## Bauen

```bash
git clone https://github.com/Piranha1605/Mothership.git
cd Mothership
./build.sh
open ~/Library/Developer/Tagwerk/app/Mothership.app
```

`build.sh` baut die App, setzt das Symbol aus `Icon/AppIcon.icon` und signiert. Es nimmt die erste vorhandene Signatur: `SIGN_IDENTITY`, eine eigene Signatur „Mothership Signatur“, eine Apple-Development-Signatur oder ad hoc. Mit einer festen Signatur merkt sich macOS Erlaubnisse wie den Festplattenvollzugriff über Updates hinweg.

## Prüfen

Alle Prüfungen laufen mit Testdaten in `/tmp` und rühren echte Daten nie an.

| Prüfung | Befehl |
| --- | --- |
| Unit-Tests | `swift test` |
| Selbsttest, fast 1000 Prüfungen | `tools/selftest.sh` |
| Teil des Selbsttests | `APP_SELFTEST_NUR=wiki tools/selftest.sh` |
| Bildschirmfotos hell und dunkel | `tools/snap.sh`, Englisch mit `-AppleLanguages "(en)"` |
| Klickprobe | `tools/clickprobe.sh` |
| Absturzwache | `tools/crashcheck.sh tools/selftest.sh` |
| Raster | `tools/grid-lint.sh` |
| Texte vollständig übersetzt | `tools/strings.sh --check` |

## Aufbau

| Ordner | Inhalt |
| --- | --- |
| `Sources/Tagwerk` | Die App: Fenster, Seiten, Menüs |
| `Sources/TagwerkKit` | Regeln und Daten ohne SwiftUI |
| `Sources/KIFinderKit` | KI-Modelle finden, lesen, laden |
| `Tests` | Swift Testing |
| `Localization` | Texte, Deutsch ist die Quelle |
| `tools` | Prüf- und Bauwerkzeuge |

Die Namen im Paket stammen aus der Zeit, als die App Tagwerk hieß. Die Regeln zu Modulen und Internet stehen in [ARCHITECTURE.md](https://github.com/Piranha1605/Mothership/blob/main/ARCHITECTURE.md).

## Regeln für Änderungen

- Apples Bedienelemente und Systemfarben, Abstände auf dem 4-Punkt-Raster.
- Jede Aktion hat einen Menüeintrag und ein Tastenkürzel.
- Jeder sichtbare Text ist übersetzbar, Deutsch ist die Quelle.
- Ins Internet nur über die Internetpforte.
- Jede neue Funktion bekommt eine Prüfung im Selbsttest.
