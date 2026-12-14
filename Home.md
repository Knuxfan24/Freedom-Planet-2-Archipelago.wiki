A wiki to document the behaviour of the mod, as well as how it interacts with the Archipelago multiworld.

# Goal

The goal in a Freedom Planet 2 Archipelago run is to either collect enough Star Cards and Time Capsules (32 and 13 respectively) to unlock and complete Weapon's Core or collect enough Star Cards to unlock and defeat Merga.

# Differences from the Base Game

## Connecting

![](./imgs/connection_menu.png)
*The connection menu, with the plugin defaults displayed.*

Upon passing the Title Screen, a Connection Menu will appear. This is where the player should input their Archipelago server URL and port, their slotname and their server password (if one is needed) by pressing the enter key on any of the three textboxes and typing in the approriate value.

In addition, the player character can be selected here. Any modded characters added through FP2Lib's custom character system can also be selected, but are not guaranteed to be able to fully complete a run on their own.

Selecting the Connect button will attempt to connect with the provided settings. If successful, then the configuration will be saved into the mod's configuration file (found at `BepInEx\config\K24_FP2_Archipelago.cfg`) to be loaded and auto filled on the next boot.

## World Map

![](./imgs/worldmap_dv.png)
*The World Map on a fresh Archipelago file with both Enemy and Boss Sanity options enabled.*

For stage selection, the Classic Mod World Map is used. By default only Dragon Valley and Shenlin Park are accessible, with the other stages requiring their approriate chapter item (and a certain number of Star Cards for stages past Globe Opera).

In addition, the user interface on the map appears slightly different, as extra information is added to track various elements of the multiworld. Next to the stage name is a location counter; this tracks how many of the highlighted stage's location checks have been done. To the right of this counter is an indicator for whether or not the stage's Chest Tracer has been acquired (see [here](./YAML#chest-tracer-items)).

If the Enemy or Boss Sanity options are enabled (see [here](./YAML#enemies)), then an extra counter will be added beneath the time label. This shows how many enemy checks have been done and how many still exist.

![](./imgs/worldmap_etb.png)
*The World Map with the map tile for The Battlesphere highlighted.*

If the map tile for The Battlesphere is unlocked and highlighted, then another counter will appear underneath the stage name. This counter shows how many of the 18 Battlesphere Keys have been obtained.

![](./imgs/worldmap_nl.png)
*The World Map with the map tile for Nalao Lake highlighted, but unselectable due to lacking the approriate chapter item. In addition, the tile for Gravity Bubble can be seen with a Star Card lock of 11/23 on it.*

There are three ways a map tile can be locked. These are (in order of priority):

- A Star Card requirement, which will display the collected amount of Star Cards and how many are required on the tile. This requirement can be disabled.
- A Time Capsule requirement,  which will display the collected amount of Time Capsules and how many are required on the tile. This only applies to Weapon's Core if using that goal option, else Time Capsules are not present in the world at all.
- A Chapter requirement, which will simply display the word "Chapter" or "Access" (depending on the option used) on the lock panel.

![](./imgs/tracker.png)
*The tracker page for Airship Sigwada.*

Each stage also has a tracker associated with it, accessible from the stage's selection menu. This shows the locations that the stage has within it (organised by category) and whether or not they've been checked.

## Shop

![](./imgs/shopmenu_nomilla.png)
*The Shop menu, with Milla's shop disabled in the YAML options.*

The shop menu is only modified to lock out access to either of the two shops depending on the YAML options (see [here](./YAML#milla-shop) and [here](./YAML#vinyl-shop)). If Milla's shop is disabled then the `Buy Items` and `Gold Gem Exchange` options will be locked out, where as the Vinyl shop option being disabled will lock out the `Buy Music` option.

![](./imgs/shop_vinyl.png)
*The Vinyl shop.*

The shops behave in a similar fashion to their vanilla selves, barring the different prices (see [here](./YAML#milla-shop-price) and [here](./YAML#vinyl-shop-price])), unlock requirements and a cosmetic edit where purchased items are not moved to the end of the list.

## Jukebox
![](./imgs/jukebox.png)
*The Jukebox, playing Captain Kalaw's boss theme.*

As the Vinyls cannot be obtained, every song in the Jukebox is always avaliable. This is entirely cosmetic, mostly to allow the player to listen to some music if temporarily stuck in BK mode.