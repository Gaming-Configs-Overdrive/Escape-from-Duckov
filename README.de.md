# Escape from Duckov

[English](README.md)

Das [Spielmanifest](game.yml) erfasst 15 Mods aus `Duckov_Data/Mods` und verlinkt ihre Originalseiten im Steam Workshop. Für fünf davon gibt es einen lokalen Vortex-Deployment-Eintrag. Die Liste dokumentiert vorhandene Dateien. Aktivierung, Ladereihenfolge und Spielversion ließen sich nicht bestätigen.

Ein separater MelonLoader-Ordner war ebenfalls vorhanden. Er gehört nicht zu den 15 nativen Mods. Ob das Spiel ihn geladen hat, ist offen.

## Mods einrichten

1. Abonniere für eine Steam-Installation die gewünschten Mods über [`game.yml`](game.yml) oder `dist/MODS.md`. Zur lokalen Kopie mit `Duckov.exe` lag kein passendes Steam-Installationsmanifest vor.
2. Folge für die manuelle Installation den Anleitungen der jeweiligen Autoren. Der [Modding-Leitfaden](https://github.com/xvrsl/duckov_modding/blob/main/README_EN.md) dokumentiert den nativen Ordner `Duckov_Data/Mods` und das Format, das das Spiel liest.
3. Öffne im Hauptmenü **Mods** und wähle die Mods aus, die du aktivieren willst. Beginne auf einem Testspielstand mit wenigen Inventar- oder Quest-Hilfen und prüfe weitere Mods samt Abhängigkeiten einzeln.

## Vorbereitete Mod-Dateien installieren

Für die Installation über Overdrive kopiere oder entpacke jeden Originalordner nach `payloads/workshop-<id>/Duckov_Data/Mods/<Originalordner>/`. Die `info.ini` gehört in den Originalordner. Das Manifest verlinkt den Workshop-Eintrag zu jeder ID. Falls die Store-Erkennung das Spiel nicht findet, gib den Spielordner direkt an.

```powershell
.\gco-install.exe install --game-dir "<Spielordner>" --mod-payloads .\payloads --dry-run
.\gco-install.exe install --game-dir "<Spielordner>" --mod-payloads .\payloads
```

Der Installer kopiert die vorbereiteten Dateien und sichert ersetzte Dateien. Aktiviere die gewünschten Mods anschließend im Spielmenü **Mods**.

## Modliste erzeugen

Führe diese Befehle mit Node.js 24 aus.

```sh
npm ci
npm run validate
npm test
npm run build
```

Der Build schreibt `dist/MODS.md` und legt das Manifest in `dist/fullrelease.zip` ab. Die Mods kommen aus ihren Originalquellen.
