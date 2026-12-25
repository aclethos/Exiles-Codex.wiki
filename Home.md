# Exile's Codex

An all-in-one overlay for **Path of Exile 2**, styled to match the game's own panels and fully playable with an **Xbox controller**.

![Exile's Codex, Play tab](images/play.png)

Every screenshot in this wiki uses a demo character, **TestCharacter**, a level 24 Deadeye in Act 2.

## What it does

| | |
|---|---|
| [Play tab](https://github.com/aclethos/Exiles-Codex/wiki/Play) | Your character, level and zone from the game log, session tracking, campaign bonus checklist, trade whispers |
| [Price check](https://github.com/aclethos/Exiles-Codex/wiki/Price-Check) | Copy an item in game (Ctrl+C) for its poe.ninja price, a trade search, waystone warnings and filter rule |
| [Over the game](https://github.com/aclethos/Exiles-Codex/wiki/Over-the-Game) | Build guide, campaign bonus tracker and trade whisper cards drawn over the game |
| [[Builds]] | Build planner, Maxroll and Mobalytics import, skills and Spirit |
| [Skill Preview](https://github.com/aclethos/Exiles-Codex/wiki/Skill-Preview) | Every skill and spirit gem with its video and tooltip, no gem needed |
| [Passive tree](https://github.com/aclethos/Exiles-Codex/wiki/Passive-Tree) | Full passive tree editor in its own window |
| [Gear and DPS simulator](https://github.com/aclethos/Exiles-Codex/wiki/Gear-and-DPS-Simulator) | Inventory-style gear planner, item creator and Path of Building's damage engine |
| [[Crafting]] | Odds and cost of the modifiers you want, every modifier's weight, and practice crafting on a copy |
| [[Filters]] | Item filter editor with loot preview, sounds, folders and NeverSink downloads |
| [Economy and Wealth](https://github.com/aclethos/Exiles-Codex/wiki/Economy-and-Wealth) | poe.ninja prices, and your wealth from stacks you copy |
| [War Map](https://github.com/aclethos/Exiles-Codex/wiki/War-Map) | Conquerors of Wraeclast castles and factions |
| [[Controller]] | Every screen works with an Xbox controller |
| [[Settings]] | Hotkey, controller options, league, sounds and updates |

## Getting started

See [[Installing and updating|Installing-and-Updating]]. In short: run the installer once, then the app updates itself from **Settings → Updates**.

Run the game in **windowed fullscreen** (borderless) so the overlay can draw over it. Open and close the overlay with **Ctrl+Shift+Space** or the controller's Guide button.

## Is it safe to use?

Path of Exile 2 has no addon API, and GGG bans tools that read the game's memory or inject into it. Exile's Codex does neither. It's a separate window that reads the game's log file and your files in `Documents\My Games\Path of Exile 2`, and calls public web services (poe.ninja, the trade site). It never sends input to the game. The one exception is optional: with a controller, a left stick click presses Ctrl+C once to price-check the item you're hovering.
