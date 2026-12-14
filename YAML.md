A list of the various options present within Freedom Planet 2's options YAML (barring the default Archipelago options).

<details>
<summary>General Options</summary>

## Star Card Locks

Whether or not Star Cards will lock stages if the `Chapters` option is set to `individual` or `progressive`.

## Extra Items

Add two `Extra Item Slot` and two `Extra Potion Slot` items into the item pool, which expand their respective category's equip count (see [here](./Items#extra-item-slot) and [here](./Items#extra-potion-slot)).

## Fast Weapon's Core

Skips the actual stage part of Weapon's Core, placing the player straight into the Bakunawa Fusion boss arena.
</details>

<details>
<summary>Goal Options</summary>

## Goal

**Options:**

- merga

- weapons_core (default)

Determine what the goal of the game is. If set to `merga`, then Weapon's Core and the Time Capsules are cut out of the seed entirely. Only requiring 32 Star Cards to be acquired to unlock and defeat Merga.

## Chapters

**Options:**

- individual

- progressive (default)

- open

Determines how chapter unlocks are handled. If set to `individual`, then each of the game's eight chapters will be split into seperate items, whereas `progressive` will add eight Progressive Chapter items into the pool that unlocks them in a set order. `open` instead replaces the chapter unlocks with individual stage unlocks, while also removing their Star Card requirements.

> **Note:**
> For information on the items, see [here](./Items#chapters).

## Valid Starting Stages

Controls what stages can be chosen as the starting one if the Goal option is set to `open`.

## Valid Starting Bosses

Controls what boss only stages can be chosen as the starting one if the Goal option is set to `open`.
</details>

<details>
<summary>Links</summary>

## DeathLink

**Options:**

- disable (default)

- enable

- enable_survive

The default Archipelago DeathLink option. If enabled, then the player will be killed if anyone else with DeathLink on in the multiworld dies. How the player dies depends on which option is set.

If set to `enable`, then the player will be blown up as if they were crushed, forcibly sending them back to the previous checkpoint. If set to `enable_survive`, then the player will instead be given a standard knock-out, allowing them to revive on the spot with minimal health for the cost of a life.

## RingLink

Determines whether RingLink should be used. If enabled, then any Crystal Shards obtained in a stage will also be given to other RingLink players. Buying an item from the Vinyl shop will also deduct the cost from other RingLink players as well.

If a ring loss comes in, then the player will take a point of damage.

## TrapLink

Determines whether TrapLink should be used. If enabled, then traps received will be linked to other TrapLink players.

For a list of the supported traps, what they map to and how other games handle them (if they do), check the [official TrapLink spreadsheet](https://docs.google.com/spreadsheets/d/1yoNilAzT5pSU9c2hYK7f2wHAe9GiWDiHFZz8eMe1oeQ/edit?gid=811965759#gid=811965759).

## DamageLink

Determines whether DamageLink should be used. If enabled, then damage will shared between Freedom Planet 2 and other games, with 10 DamageLink points equating to one life petal on the player HUD.

For a list of other games that use TrapLink and how they handle damage, check the [official DamageLink spreadsheet](https://docs.google.com/spreadsheets/d/1l4A6HMDbV1DxgNopf_vq8xL8gdJ0M3we8gleBT3e7nM/edit?gid=0#gid=0)

## KnockbackLink

Determines whether KnockbackLink should be used. If enabled, then any damage taken in Freedom Planet 2 will cause other KnockbackLink games to inherit the knockback received from the damage. Likewise, another game taking damage will send its knockback to Freedom Planet 2.

For a list of other games that use KnockbackLink and how they handle knockback, check the [official KnockbackLink spreadsheet](https://docs.google.com/spreadsheets/d/1_NBaBtdlbai1WnKYkWm-KI8aKb6UcdvIQqRhJ3iB7OE/edit?gid=0#gid=0)
</details>

<details>
<summary>Extra Progression Items</summary>

## Extra Star Cards

How many extra Progression flagged Star Cards should be added into the item pool, defaults to 16 and can be set in any range from 0 to 64.

## Extra Time Capsules

How many extra Progression flagged Time Capsules should be added into the item pool, defaults to 8 and can be set in any range from 0 to 32. This option will do nothing if the goal is set to `merga`.

## Filler Star Cards

Whether or not extra Star Cards can be added to the item pool as Filler Items. Unlike the Extra Star Cards option, these ones can be removed to make space in a smaller generation and also be replaced with traps.

## Filler Time Capsules

Whether or not extra Time Capsules can be added to the item pool as Filler Items. Unlike the Extra Time Capsules option, these ones can be removed to make space in a smaller generation and also be replaced with traps. This option will do nothing if the goal is set to `merga`.
</details>

<details>
<summary>Rank Sanity Options</summary>

## Rainbow S-Rank

Whether or not getting a Rainbow S-Rank in each stage is a location check. Not recommended for most players.

## S-Rank

Whether or not getting at least an S-Rank in each stage is a location check.

## S-Rank Brave Stones

Whether or not S-Ranks should require a Brave Stone to be acquired before they become logically expected. This option does nothing if S-Ranks are not included in the location pool.

## A-Rank

Whether or not getting at least an A-Rank in each stage is a location check.
</details>

<details>
<summary>Shop Options</summary>

## Milla Shop

Determines whether or not Milla's shop can be accessed from the map. This adds extra locations (the amount being set in `milla_shop_amount`) to the multiworld, with Star Card costs up to 30.

## Milla Shop Amount

How many locations Milla's Shop will add to the multiworld. Defaults to 30.

## Milla Shop Price

Controls how many Gold Gems each item in Milla's shop costs. Defaults to 1.

## Gold Gem Crystal Count

Controls how many Crystal Shards are required for the Gold Gem conversion in the menu. Defaults to the vanilla game's value of 1000.

## Gold Gem Core Cost

Controls how many Robot Cores are required for the Gold Gem conversion in the menu. Defaults to the vanilla game's value of 20.

## Vinyl Shop

Determines whether or not the Vinyl shop can be accessed from the map. This adds extra locations (the amount being set in `vinyl_shop_amount`) to the multiworld, with Star Card costs up to 30.

## Vinyl Shop Amount

How many locations the Vinyl Shop will add to the multiworld. Defaults to 60.

## Vinyl Shop Price

Controls how many Crystal Shards each item in the Vinyl shop costs. Defaults to 100.
</details>

<details>
<summary>Object Sanity Options</summary>

## Chests

Determines whether or not the 82 Chest Locations are added to the location pool.

## Chest Tracer Strict

![](./imgs/chest_lock.png)
*An example of the Strict Chest Tracer in Dragon Valley.*

If this option is enabled, then all the chests within a stage will be completely locked until its approriate Chest Tracer is acquired, preventing out of logic chest checks.

> **Note:**
> This option does nothing if Chest Tracers and one of the two item options aren't enabled.

## Enemies

Enables the 72 Enemy Sanity locations. This option makes it so that killing an enemy type for the first time will send out a location check.

## Bosses

Enables the 44 Boss Sanity locations. This option makes it so that killing a boss type for the first time will send out a location check.

## Item Box Sanity

Enables the Item Box Sanity locations.

> **Note:**
> This option does nothing if at least one of the following four options are not enabled.

## Item Box Sanity (Crystals)

Enables the Crystal Shard Boxes for Item Box Sanity.

## Item Box Sanity (Petals)

Enables the Life Petal Boxes for Item Box Sanity.

## Item Box Sanity (Shields)

Enables the Shield Boxes for Item Box Sanity.

## Item Box Sanity (Gold Gem)

Enables the Gold Gem Boxes for Item Box Sanity.
</details>

<details>
<summary>Chest Tracer Options</summary>

## Chest Tracers

![](./imgs/chest_tracer.png)
*An example of the Chest Tracer in Shenlin Park.*

Determines whether or not Chest Tracer arrows should be enabled, pointing to each chest in a stage (pressing Select (after unbinding it from the pause function) or F9 will show or hide the arrows).

## Chest Tracer Items

**Options:**

- disabled

- perstage (default)

- global

Determines whether the Chest Tracers should be locked behind items. If set to `disabled`, then the arrows are always visible. If set the `perstage`, then each stage will have its own Chest Tracer item that must be acquired to make the arrows appear. If set to `global`, then only a single Chest Tracer item will be added, which will make all stage's arrows appear upon acquisition.

If either the `perstage` or `global` option is selected, then the generation logic will expect the stage's Chest Tracer to be acquired before expecting any chests in it to be opened.

> **Note:**
> This option does nothing if Chest Tracers aren't enabled.
</details>

<details>
<summary>Trap Options</summary>

## Filler Traps

Controls the percentage of filler items that will be replaced with trap items.

## Trap Stones

Causes the Brave Stones that are flagged as traps to be automatically activated if received while in a stage, making them more dangerous to receive depending on the circumstance. If this option is disabled then the Brave Stones will only appear once in the multiworld, whereas having it enabled will allow the generator to place them multiple times like any other trap, assuming any are weighted to appear.

## Dangerous Time Limit

Causes the Time Limit Brave Stone to kill the player should the timer run out, making the Time Limit more dangerous.

## Trap Weights

Options for each individual trap to vaguely try and weight how likely they are to appear (simply by adding extra entries for them into the item table before generation). These are divided into the following categories:

- Brave Stones (contains Double Damage, Expensive Stocks, Explosive Finale, Gravity Boots, Idol of Greed, Invisibility Cloak, Items To Bombs, Life Oscillation, Madstone, No Guarding, No Petals, No Revivals, No Stocks, One Hit KO and Time Limit)
- Annoyance (contains Aaa Trap, DVD Screensaver Trap, Pixellation Trap, PowerPoint Trap, Scott The Woz Trap, Spam Trap and Syntax Jumpscare Trap)
- Gameplay (contains Flood Trap, Mach Speed Trap, Mirror Trap, Pie Trap, Rail Trap, Spike Ball Trap, Spring Trap, Swap Trap and Zoom Trap)
- Mini-Game (contains Trivia Trap and Wordle Trap)
</details>

<details>
<summary>Mod Compatibility Options</summary>

## Sonic Mod

Adds seven Chaos Emerald items to the item pool. Having all seven adds the Chaos Emeralds item from the [Sonic mod](https://gamebanana.com/mods/572139) to the player's inventory, allowing them to use Super Forms.

## Potion Seller Mod

Adds the items from the [Potion Seller mod](https://gamebanana.com/mods/458058) to the item pool.

## Lightning Mod

Adds the Step Booster from the [Lightning mod](https://gamebanana.com/mods/690425) to the item pool.
</details>