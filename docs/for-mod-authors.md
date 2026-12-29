# For mod authors

[← Front page](../README.md)

- Affix Ascension is a UE4SS Lua mod. It uses no C++ and no custom game files (no pak files), and it doesn't need RuneSchema.
- The Steam PC version is made for Steam build 27443598 with UE4SS 4.0.0-44. Dedicated servers use UE4SS 3.0.1.
- One mod folder, **AffixAscension**, runs as solo, as a co-op host, as a guest, or on a dedicated server.
- The mod stores bonuses as records on vanilla items, in its own save file. A Megarare keeps the vanilla model and adds a glow or particles.
- Most bonuses use the game's own effect system. When an item comes off, the mod applies the opposite amount.

## Shared game data changed at runtime

- **Prayer duration cap.** The maximum prayer duration is raised from 1.0 to 2.0, unless it is already higher.
- **Staff casting while running.** The 16 basic staff attacks can be used at running speed. Wands are untouched.
- **Crossbow reload.** In solo play, while a crossbow with a reload bonus is held, the mod shortens that crossbow type's reload time and restores it afterwards. In multiplayer, crossbows keep the normal reload time; an Agility catalyst on a crossbow gives faster special recharge instead.
- **Unused game effects.** The mod changes the defaults of three effects the game does not otherwise use, to apply Healing received, Damage taken and Ranged damage.
- **Megarare glow.** Another mod that uses the same overlay or material slot can clash with the glow.

## Other mods

Affix Ascension is designed to work alongside other mods rather than replace their features. Optional connections add its display settings to Mod Menu, show its enemies on an existing minimap mod, and use LootBeams for its drops. PvP duels work with Player Duels. Other mod creators can add a page to the menu with **menu.add_page**.

The default menu key is **F3**. Players can change it in Settings.

The source code is not published here. All rights reserved.
