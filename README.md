# Escape from Duckov

[Deutsch](README.de.md)

The [game manifest](game.yml) lists 15 mods found under `Duckov_Data/Mods`, with their original Steam Workshop pages. A local Vortex deployment record accounts for five of those mods. The inventory shows which mods were present. The enabled mods, load order and game version could not be verified.

A separate MelonLoader folder was present. It is outside the native mod inventory, and there was no evidence that the game loaded it.

## Set up the mods

1. For a Steam installation, subscribe to the chosen items using the links in [`game.yml`](game.yml) or `dist/MODS.md`. The local copy with `Duckov.exe` had no matching Steam installation manifest.
2. For a manual installation, follow each author's instructions. The game's [modding guide](https://github.com/xvrsl/duckov_modding/blob/main/README_EN.md) documents the native `Duckov_Data/Mods` directory and the format the game reads.
3. Open **Mods** in the main menu to select what to enable. Start with a few inventory or quest aids on a test save, then check the other mods and their dependencies individually.

## Install prepared mod files

To install the files through Overdrive, copy or extract each original mod folder to `payloads/workshop-<id>/Duckov_Data/Mods/<original-folder>/`. Its `info.ini` belongs inside the original folder. The manifest links each ID to its Workshop item. Use a game directory override if store detection is unavailable.

```powershell
.\gco-install.exe install --game-dir "<game directory>" --mod-payloads .\payloads --dry-run
.\gco-install.exe install --game-dir "<game directory>" --mod-payloads .\payloads
```

The installer copies the prepared files with backups for replacements. Enable the mods you want in the game's **Mods** menu.

## Build the mod list

Run these commands with Node.js 24.

```sh
npm ci
npm run validate
npm test
npm run build
```

The build writes `dist/MODS.md` and includes the manifest in `dist/fullrelease.zip`. Download the mods from their original sources.
