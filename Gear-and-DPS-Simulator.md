# Gear and DPS simulator

## Gear

The Gear section is laid out like the game's inventory, with tabs for weapon sets I and II and a small slot beside each weapon showing the other set's weapon (click it to swap).

![Gear, in the game's inventory layout](images/build-gear.png)

Each slot has four buttons:

- **Top left: gear notes.** The notes the game's Build Planner shows for that slot. They open in their own window and are saved with the build.
- **Top right, from the top: create, paste, unique.** These set the slot's item for the DPS simulator.
  - **Create** opens the item creator.
  - **Paste** uses the item you copied in game (Ctrl+C, or the left stick on a controller).
  - **Unique** picks a unique that fits the slot.

To fill every slot from the gear you're wearing, use [[Quick gear|Builds]].

### Jewels

The Jewels row under the inventory shows a slot for each jewel socket you've allocated on the [[passive tree|Passive-Tree]]. Create, paste or pick a unique as for any other slot. If a unique comes in several versions, you choose yours. A jewel marked **Unused** isn't in a socket yet: click a socket on the tree to put it in.

## Item creator

Pick a base type from a list grouped like the game's shop: weapons by type, armour by attribute (Str, Str/Dex, Int…).

![Choosing a base](images/creator-base.png)

Then pick the rarity, item level and quality, and one mod per prefix and suffix row from the mods that can roll on that base at that item level, each with its tier and value.

![Choosing a mod](images/creator-mods.png)

Path of Building checks the item as you go. **Item text** shows or takes the item as text. Here is TestCharacter's spear:

![TestCharacter's spear](images/creator-craft.png)

## DPS simulator

Press **Open** in the DPS Simulator section. It runs Path of Building's own calculations in the background, with nothing of Path of Building's window showing. It uses the build's tree and skills plus the gear you set above, or a Path of Building / PoB Redux build you paste.

Set the character level, gem level and quality, and choose the main skill (each one lists its DPS). You get offence (DPS, average hit, attack rate, hit and crit chance), defence (life, energy shield, mana, Spirit, armour, evasion, effective hit pool), resistances and the biggest hits you can take. The arrow beside **Effective hit pool** shows it for each damage type: how much of that damage you can take, with resistances, armour, evasion and block counted.

If the main skill has a buff or mark to go with it, tick **Use ...** under it to include that in the numbers. Skills that deal damage over time also show **DOT DPS**, with poison, ignite and bleed under the arrow in the results.

With TestCharacter's spear, Spear Stab does about 5,076 DPS:

![DPS simulator](images/build-dps.png)

The simulated items are kept beside the build and are never written into the game's build file.

Path of Building's engine uses about 300 MB of memory while it runs, so it stops after 3 minutes without a simulation. The next simulation starts it again, which takes a few seconds.
