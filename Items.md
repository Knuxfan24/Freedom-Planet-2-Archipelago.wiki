A list of the various items that Freedom Planet 2 can add to a multiworld, organised by various types.
<details>
<summary>Key Items</summary>

## Star Card

Generic collectible that function like Emblems in Sonic Adventure 2 Battle and Power Stars in Super Mario 64. There is always at least 32 Star Cards in the item pool, with two options to add more, those being the `Extra Star Cards` (which forces between 0 or 64 extra Progression flagged Star Cards into the item pool) and `Filler Star Cards` (which allows Star Cards to also appear as filler items) options. 32 are enforced as the goal stage will always require that many Star Cards to unlock.

If the `Chapters` option is set to Individual or Progressive and the `Star Locks` option is enabled, then Star Cards will also gate stages from Globe Opera onwards, requiring 11 Star Cards to unlock while the Bakunawa stages require 23.

Star Cards also gate Shop locations, fully unlocking the shop requires 30, with the amount of items that each card unlocks being determined by the amount of locations in each.

## Time Capsule

Generic collectible that are added to the item pool if the `Goal` option is set to Weapon's Core, with 13 being required to unlock it in addition to 32 Star Cards. If included, there are always at least 13 Time Capsules in the item pool, with two options to add more, those being the `Extra Time Capsules` (which forces between 0 or 32 extra Progression flagged Time Capsules into the item pool) and `Filler Time Capsules` (which allows Time Capsules to also appear as filler items) options.

## Battlesphere Key

Generic collectible required to unlock challenges in the Battlesphere. 18 Battlesphere Keys are present in the item pool, with each one unlocking a challenge in order.

## Chapters

Unlocks the game's various chapters. Depending on the value of the `Chapters` option in the player YAML, there will either be 8 `Progressive Chapter` items, which unlock the stage sets in a fixed order, or 8 unique items for each individual chapter, those being:

- Mystery of the Frozen North
- Sky Pirate Panic
- Enter the Battlesphere
- Globe Opera
- Justice in the Sky Paradise
- Robot Wars! Snake VS Tarsier
- Echoes of the Dragon War
- Bakunawa

## Stages

Unlocks the game's various stages. These are only used if the `Chapters` option is set to `open`, replacing the Chapter items seen above. Two of these (one stage and one boss) will be given as part of your starting item pool. The stage item names are:

- Dragon Valley
- Shenlin Park
- Tiger Falls
- Robot Graveyard
- Shade Armory
- Avian Museum
- Airship Sigwada
- Phoenix Highway
- Zao Land
- The Battlesphere
- Globe Opera 1
- Globe Opera 2
- Palace Courtyard
- Tidal Gate
- Sky Bridge
- Lightning Tower
- Zulon Jungle
- Nalao Lake
- Ancestral Forge
- Magma Starscape
- Gravity Bubble
- Bakunawa Chase
- Bakunawa Rush
- Clockwork Arboretum
- Inversion Dynamo
- Lunar Cannon

And the boss item names are:

- Snowfields
- Auditorium
- Diamond Point
- Refinery Room
- Merga (only included if Weapon's Core is the goal)
</details>

<details>
<summary>Extra Slots</summary>

The two items listed here required the `Extra Items` option in the player YAML to be enabled (see [here](./YAML#extra-items)).

## Extra Item Slot

Allows an extra Brave Stone to be equipped. Two copies of this item exist, allowing the player to equip up to Four Brave Stones.

## Extra Potion Slot

Allows a few extra Potions to be equipped. Two copies of this item exist, allowing the player to equip a maximum of Ten Potions.
</details>

<details>
<summary>Potions</summary>

The potions that are avaliable from Milla's shop in the base game are present in the item pool. These are:

- Potion - Extra Stock
- Potion - Strong Revivals
- Potion - Cheaper Stocks
- Potion - Healing Strike
- Potion - Attack Up
- Potion - Strong Shields
- Potion - Accelerator
- Potion - Super Feather*
- Potion - Hover^
- Potion - Energy^
- Potion - Resonance^

**Classed as a Progression item instead of a Useful item, as some chests and item boxes require it when playing as certain characters. If using [Universal Tracker](https://github.com/FarisTheAncient/Archipelago/releases?q=Tracker) these locations will be marked as "Glitched" if this potion is missing, as they are still mostly accessible.*

*^Requires the `Potion Seller Compatibility` option to be enabled.*
</details>

<details>
<summary>Brave Stones</summary>

The various Brave Stones that can be acquired from stages and shops in the base game are also present in the item pool. These are:

- Element Burst
- Max Life Up
- Crystals to Petals
- Powerup Start
- Shadow Guard
- Payback Ring
- Wood Charm
- Earth Charm
- Water Charm
- Fire Charm
- Metal Charm
- No Stocks*
- Expensive Stocks*
- Double Damage*
- No Revivals*
- No Guarding*
- No Petals*
- Time Limit*
- Items To Bombs*
- Life Oscillation*
- One Hit KO*
- Petal Armor
- Rainbow Charm
- Angel Tear^
- Turtle Godshell^
- Tinker Glove^
- Pheonix Tonic[sic]^
- Warpstone^
- Madstone^*
- Guardian Charm^
- Explosive Finale^*
- Idol of Greed^*
- Bomb Magnet^
- Ninja Garb^
- Ice Crown^
- Invisibility Cloak^*
- Gravity Boots^*
- Magic Compass^
- Step Booster#

**These Brave Stones are classed as Trap items, allowing the `filler_traps` option to create duplicates of them in the item pool, based on the `Trap Weights (Brave Stones)` option values. In addition, enabling the `trap_stones` option will cause any of these Brave Stones to be automatically activated if received while in a stage. These are also logically expected to be used for S-Ranks if they are included and the `S-Rank Brave Stones` option is enabled.*

*^Requires the `Potion Seller Compatibility` option to be enabled.*

*#Requires the `Lightning Mod Compatibility` option to be enabled.*
</details>

<details>
<summary>Chaos Emeralds</summary>

If the `Sonic Mod Compatibility` option is enabled, then seven different Chaos Emerald items (those being Red, Blue, Yellow, Green, White, Cyan and Purple) will be added to the item pool. Having all seven of them will add the Chaos Emeralds item from the Sonic mod to the player's inventory, allowing them to use Super Forms.
</details>

<details>
<summary>Chest Tracers</summary>

If the `chest_tracer_items` option is not set to `disabled`, then items for the Chest Tracer system will be added to the item pool. There can either be a single `Chest Tracer` item if the option is set to `global`, or one for every stage (barring a few boss only stages that don't contain any chests).
</details>

<details>
<summary>Traps</summary>

Trap items that are added to the pool if the `filler_traps` option is set, replacing any of the filler items listed below.

## Swap Trap

Swaps the player character for the remainder of a stage. This trap can only swap the player character to ones that exist in the base game, as modded characters can behave in unpredictable ways and thus cause errors.

## Mirror Trap

Activates the effect intended for the unused Mirror Lens item, flipping the stage horizontally (including controls) for 30 seconds (this timer is paused when not in a stage).

## Pie Trap

Spawns one of Acrabelle's pies on the player.

## Spring Trap

Spawns a diagonal, orange spring on top of the player, pointing in the opposite direction of them.

## PowerPoint Trap

Drops the game's framerate down to 15FPS for 30 seconds.

## Zoom Trap

Zooms the camera in, making it harder to see for 30 seconds (this timer is paused when not in a stage).

## Aaa Trap

Causes a random number of voice lines from Aaa (between 3 and 10) to play, mostly consisting of him screaming.

## Spike Ball Trap

Spawns eight Macer spike balls from the edges of the screen (four on each side) with velocity that flings them in the direction of the player.

## Pixellation Trap

Drops the game's internal resolution to 25%, resulting in a heavy pixellation for 30 seconds.

## Rail Trap

Turns every solid surface in the stage into a grind rail.

## Spam Trap

Spawns a box with a humorous message in it that changes location on the screen, colour and contents a few times.

## Syntax Jumpscare Trap

Spawns a sprite of Syntax that takes up most of the screen and plays a voice line before vanishing again.

## Trivia Trap

Forces the player to answer a life or death trivia question. For information on setting up the database of questions used by this, check the [Trivia Trap page](./Trivia-Trap.md).

## Mach Speed Trap

Doubles the game's delta time for 15 seconds, causing the game to run at double speed.

## Scott The Woz Trap

Places a blue border around the edge of the screen for 30 seconds.

## Wordle Trap

Forces the player to guess a five letter word in six attempts or die.

## Flood Trap

Fills the stage with water (up to the player's height at the time of receiving) for roughly a minute.

## DVD Screensaver Trap

Spwans a DVD Logo which bounces around the screen to distract the player for roughly a minute.
</details>

<details>
<summary>Filler Items</summary>

Basic items that are only used to fill up the item pool.

## Gold Gem

Grants the player a single Gold Gem.

> **Note:**
> This item cannot appear if the `milla_shop` option is disabled.

## Crystals

Grants the player 100 Crystal Shards.

> **Note:**
> This item cannot appear if the `vinyl_shop` option is disabled.

## Extra Life

Grants the player an Extra Life.

## Invincibility

Grants the player the Rainbow Charm's Invincibility.

## Wood Shield

Grants the player a Wood Shield.

## Earth Shield

Grants the player an Earth Shield.

## Water Shield

Grants the player a Water Shield.

## Fire Shield

Grants the player a Fire Shield.

## Metal Shield

Grants the player a Metal Shield.

## Powerup

Grants the player their active character's unique Powerup.
</details>