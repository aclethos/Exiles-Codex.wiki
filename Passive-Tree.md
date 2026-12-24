# Passive tree

Press the tree icon beside a build in the [[Builds]] tab, and the tree opens in its own resizable window. Or open the build and press **Passive tree**: the tree opens beside the overlay, so the [[DPS simulator|Gear-and-DPS-Simulator]]'s numbers follow every change.

![Passive tree editor, with a Time-Lost jewel changing the passives around it](images/tree-editor.png)

- **Drag** to pan, **scroll** to zoom. **Fit** frames the whole tree.
- **Search** nodes and press Enter to jump between matches.
- **Click** a node to allocate the shortest path to it; click an allocated node to refund it and anything that loses its connection.
- **Passive points / Weapon set 1 / 2 / 3** chooses which points new nodes use. Set 1 is green, set 2 red and set 3 blue.
- The ascendancy menu switches ascendancy. Switching class clears the tree, since each class starts elsewhere.
- **Undo** (or Ctrl+Z), **Revert** and **Save**. Saving keeps everything you didn't touch exactly as it was.

## Attribute passives

Point at an attribute passive and press **1** for Strength, **2** for Dexterity or **3** for Intelligence (change these in [Settings → Keybinds](https://github.com/aclethos/Exiles-Codex/wiki/Settings#keybinds)). The panel at the top left counts your choices and can set all the unchosen ones at once.

## Starting from another class

Pathfinder's **Path of the Sorceress** and **Path of the Warrior** let you take passives from that class's starting point, as in game. Allocate one in the ascendancy, then click passives near the Sorceress or Warrior start. You can have one of the two: picking the other replaces it and refunds what was reached through it. The Split Personality jewel opens a start the same way (see Jewels). The [[DPS simulator|Gear-and-DPS-Simulator]] counts all of these.

![A Pathfinder with passives taken from the Sorceress start](images/tree-pathfinder.png)

## Jewels

1. Make, paste or pick the jewel in the build's [[Gear section|Gear-and-DPS-Simulator]].
2. On the tree, allocate a jewel socket and click it.
3. Choose the jewel. The same list empties or refunds the socket.

Time-Lost and other radius jewels draw their circle. The passives they change are lit, and their tooltips show the new bonuses and which jewel they come from. From Nothing and Controlled Metamorphosis let you allocate passives that aren't connected, Split Personality opens another class's start, and Voices opens its extra sockets.

With **Heroic Tragedy** and **Undying Hate**, small passives show what they turn into, but notables are marked unknown: that depends on the jewel's number, and Path of Building has no data for it.

Attribute choices and socketed jewels are kept beside the build, because the game's build file has no place for them.

Tree data comes from Path of Building PoE2, and works offline once loaded.
