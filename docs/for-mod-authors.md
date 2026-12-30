# For mod authors

[← Front page](../README.md)

Welcome behind the curtain, fellow tinkerer. Here's how Affix Ascension is built and which parts of the game it touches, in case our mods meet in the same world.

- Affix Ascension is a UE4SS Lua mod. It uses no C++ and no custom game files (no pak files), and it doesn't need RuneSchema.
- The Steam PC version is made for Steam build 27443598 with UE4SS 4.0.0-44. The unfinished dedicated-server code uses UE4SS 3.0.1.
- The mod's code uses one **AffixAscension** folder for solo play, co-op hosts, guests and dedicated servers. At present, dedicated servers are packaged separately, and those downloads are not for use yet. *Planned* Players and servers will share a single download, with server installation steps to match.
- The mod stores bonuses as records on vanilla items, in its own save file. A Legend keeps the vanilla model and adds a glow or particles.
- Most bonuses use the game's own effect system. When an item comes off, the mod applies the opposite amount.

## Shared game data changed at runtime

If your mod and ours reach for the same levers, this is where you're likely to bump elbows. The prayer duration cap and staff casting while running only change once the Strange Gem wakes.

- **Prayer duration cap.** The maximum prayer duration is raised from 1.0 to 2.0, unless it is already higher.
- **Staff casting while running.** The 16 basic staff attacks can be used at running speed. Wands are untouched.
- **Crossbow reload.** In solo play, while you're holding a crossbow with a reload bonus, the mod shortens the reload time for that type of crossbow and restores it afterwards. For a co-op host in 0.8.0, once a friend has joined, crossbows keep the normal reload time; an Agility catalyst on a crossbow gives faster special recharge instead. *Planned* The same behaviour will apply across all multiplayer.
- **Unused game effects.** The mod changes the defaults of three effects the game does not otherwise use, to apply Healing received, Damage taken and Ranged damage.
- **Legend glow.** Another mod that uses the same overlay or material slot can clash with the glow.

## Other mods

*Planned* Compatibility checks and optional links with other mods are part of the road to 1.0.

There's room in Ashenfall for more than one mod. Affix Ascension is designed to work alongside other mods rather than replace their features.

Optional connections and PvP support will make Ashenfall a little more neighbourly. Optional connections will add display settings to Mod Menu, show Affix Ascension's enemies on an existing minimap mod, and use LootBeams for its drops. PvP duels will work with Player Duels. Other mod creators can add a page to the menu with **menu.add_page**.

The menu opens only from the Strange Gem in the inventory, once the gem wakes. It adds no button to the game's pause menu.

The source code is not published here. All rights reserved.
