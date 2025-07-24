A list of the various options present within Freedom Planet 2's options YAML (barring the default Archipelago options).

# Chapters

**Options:**

- individual

- progressive (default)

- open

Determines how chapter unlocks are handled. If set to `individual`, then each of the game's eight chapters will be split into seperate items, whereas `progressive` will add eight Progressive Chapter items into the pool that unlocks them in a set order. `Open` instead replaces the chapter unlocks with individual stage unlocks, while also removing their Star Card requirements.

> **Note:**
> For information on the items, see [here](./Items#chapters).

# Chests

Determines whether or not the 82 Chest Locations are added to the location pool.

# Chest Tracers

![](./imgs/chest_tracer.png)
*An example of the Chest Tracer in Shenlin Park.*

Determines whether or not Chest Tracer arrows should be enabled, pointing to each chest in a stage (pressing Select (after unbinding it from the pause function) or F9 will show or hide the arrows).

# Chest Tracer Items

**Options:**

- disabled

- perstage (default)

- global

Determines whether the Chest Tracers should be locked behind items. If set to `disabled`, then the arrows are always visible. If set the `perstage`, then each stage will have its own Chest Tracer item that must be acquired to make the arrows appear. If set to `global`, then only a single Chest Tracer item will be added, which will make all stage's arrows appear upon acquisition.

If either the `perstage` or `global` option is selected, then the generation logic will expect the stage's Chest Tracer to be acquired before expecting any chests in it to be opened.

> **Note:**
> The `disabled` option currently seems to be broken and stops the world from successfully generating?

> **Note:**
> This option does nothing if Chest Tracers aren't enabled.

# Chest Tracer Strict

![](./imgs/chest_lock.png)
*An example of the Strict Chest Tracer in Dragon Valley.*

If this option is enabled, then all the chests within a stage will be completely locked until its approriate Chest Tracer is acquired, preventing out of logic chest checks.

> **Note:**
> This option does nothing if Chest Tracers and one of the two item options aren't enabled.

# Milla Shop

Determines whether or not Milla's shop can be accessed from the map. This adds 30 locations to the multiworld, with an extra Star Card required for each successive one.

# Vinyl Shop

Determines whether or not the Vinyl shop can be accessed from the map. This adds 60 locations to the multiworld, with an extra Star Card required for each successive pair.

# Shop Information

![](./imgs/shop_noinfo.png)
*An example of the Shop Information set to `hidden`.*

**Options:**

- full (default)

- flags

- hidden

- nothing

Controls how much information should be shown about an item in the shops, Battlesphere challenge list and end of stage pickup.

If set to `full`, then the item's name and whether its a progressive or trap item will be displayed. In addition, if a custom sprite for the item is given, then it will be shown (the shop will also show custom descriptions if they are present too).

If set to `flags`, then the item will only show the recepient and whether its a progressive or trap item. Any custom sprite or description will be ignored, instead displaying a version of the generic Archipelago logo depending on its flags. 

If set to `hidden`, then the item will only show the recepient with the generic Archipelago logo.

If set to `nothing`, then no information about the item will be given at all.

> **Note:**
> For information on setting up custom sprites and descriptions, see [here](./Custom#item-sprites-and-descriptions).

# Milla Shop Price

Controls how many Gold Gems each item in Milla's shop costs. Defaults to 1.

# Vinyl Shop Price

Controls how many Crystal Shards each item in the Vinyl shop costs. Defaults to 300.

# Enemies

Enables the 72 Enemy Sanity locations. This option makes it so that killing an enemy type for the first time will send out a location check.

# Bosses

Enables the 44 Boss Sanity locations. This option makes it so that killing a boss type for the first time will send out a location check.

# Extra Items

Add two `Extra Item Slot` and two `Extra Potion Slot` items into the item pool, which expand their respective category's equip count (see [here](./Items#extra-item-slot) and [here](./Items#extra-potion-slot)).

# Trap Stones

Causes the Brave Stones that are flagged as traps to be automatically activated if received while in a stage, making them more dangerous to receive depending on the circumstance. If this option is disabled then the Brave Stones will only appear once in the multiworld, whereas having it enabled will allow the generator to place them multiple times like any other trap.

# Dangerous Time Limit

Causes the Time Limit Brave Stone to kill the player should the timer run out, making the Time Limit more dangerous.

# Fast Weapon's Core

Skips the actual stage part of Weapon's Core, placing the player straight into the Bakunawa Fusion boss arena.

# DeathLink

**Options:**

- disable (default)

- enable

- enable_survive

The default Archipelago DeathLink option. If enabled, then the player will be killed if anyone else with DeathLink on in the multiworld dies. How the player dies depends on which option is set.

If set to `enable`, then the player will be blown up as if they were crushed, forcibly sending them back to the previous checkpoint. If set to `enable_survive`, then the player will instead be given a standard knock-out, allowing them to revive on the spot with minimal health for the cost of a life.

# RingLink

Determines whether RingLink should be used. If enabled, then any Crystal Shards obtained in a stage will also be given to other RingLink players. Buying an item from the Vinyl shop will also deduct the cost from other RingLink players as well.

If a ring loss comes in, then the player will take a point of damage.

> **Note:**
> RingLink tends to cause minor hitches upon collecting Crystal Shards depending on the latency to the server.

# TrapLink

Determines whether TrapLink should be used. If enabled, then traps received will be linked to other TrapLink players. Freedom Planet 2's own traps map 1:1, whereas other games (currently only Super Mario World, Sonic Adventure 2: Battle and Sonic Adventure DX) only have some of their traps map (others will do nothing).

For the list of how other traps map into Freedom Planet 2, check [this section](https://github.com/Knuxfan24/Freedom-Planet-2-Archipelago/blob/master/SocketEvents.cs#L174) of the source code.

---

> **Note:**
> The template YAML from the Archipelago Launcher adds options for `individual_chapters`, `progressive_chapters` and `chest_tracer_global`. These are not intended to be present (being handled by other options in the YAML) and should be left alone.