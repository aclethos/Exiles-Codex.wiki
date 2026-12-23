# Installing and updating

## Install

1. Open the [latest release](https://github.com/aclethos/Exiles-Codex/releases/latest) and download **ExilesCodex-Setup-x.y.z.exe**.
2. Run it. Windows SmartScreen may say the publisher is unknown, because the installer isn't code-signed. Choose **More info → Run anyway**.
3. Pick a folder (or keep the default) and finish. You get Start menu and desktop shortcuts.

Nothing else is needed: no Node, Python, Path of Building or other tools. The installer carries everything.

**Requirements:** 64-bit Windows. Path of Exile 2 for the in-game features (prices, builds and filters work without the game running).

**Size:** the download is about 156 MB and takes about 410 MB once installed. The app uses about 400 MB of memory, and up to about 700 MB for a few minutes after a DPS simulation.

## Update

From 0.1.5, the app looks for a new version when it starts and asks if you want it: **Update now** or **Not now**. Nothing pops up if you're up to date. You can also check by hand:

Open **Settings** (the gear at the top right) → **Updates** → **Check for updates**. When a new version is out, press **Update**. The app downloads it, installs it and restarts on its own. You never need to download a new installer by hand.

![Settings, with Updates at the top](images/settings.png)

## Where your data lives

- Settings, recorded stacks and history: `%APPDATA%\exiles-codex` (0.1.2 moves an older folder there by itself)
- Crash log: `crash-log.txt` in that same folder. Your Windows user name is left out of it. The `Crashpad` folder beside it can hold small crash dumps; share the log rather than those.
- Builds and filters: the game's own folder, `Documents\My Games\Path of Exile 2` (the `BuildPlanner` folder and your `.filter` files), so the game sees them too.
- Before any file is overwritten or deleted, the old copy goes to the `backups` folder in the app's data folder.

## Uninstall

Windows Settings → Apps → Installed apps → **Exile's Codex** → Uninstall. Your builds and filters stay in the game's folder.
