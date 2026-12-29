# For mod authors

[← Front page](https://github.com/Narlotep/AffixAscension/blob/main/README.md)

Technical notes on Affix Ascension 0.7.15 (Beta) for other mod creators. Players don't need this page.

## What kind of mod it is

- A UE4SS Lua mod. No C++, no custom game files (no pak files), and no dependency on RuneSchema.
- Made for Steam build 27443598 with UE4SS 4.0.0-44 on the PC.
- PC Game Pass and mod managers (Vortex, the CurseForge app) are not verified.

## How it works

- The mod never changes an individual copy of an item and never adds a new item type. It does temporarily change the reload time stored for a crossbow type while a crossbow with a reload bonus is held (see [Shared game data changed at runtime](#shared-game-data-changed-at-runtime)).
- It keeps its own record for each copy of an item, keyed by every id the game has given that copy, in its own save file: `%LOCALAPPDATA%\RSDragonwilds\Saved\AffixAscension_save_3.json`. Settings are in `AffixAscension_settings_3.json` beside it. The save format is still 3 in 0.7.15.
- While a recorded item is worn, most bonuses are applied through the game's own effect system: the mod builds a private copy of a vanilla effect and gives it to the character. When the item comes off, the mod applies the opposite amount instead of removing the effect, because asking the game to remove an effect crashed it.
- A few stats have no vanilla effect that can be given and taken away, so the mod writes their values on the character directly: Food buff duration, Potion buff duration, the effect of overeating and the size of the special bar (`game/written_stats.lua`).
- A few bonuses are handled by the mod itself rather than by a stat: Health every 5 seconds, crossbow reload time, Free building and Strength of prayers (`by_mod` in `data/stats.lua`).
- Removing the mod leaves a normal game: normal items, normal stats, nothing missing.

## Why Megarares are records on vanilla items

A Megarare is a record attached to a specific vanilla item, not a new item. This avoids adding item types or game files. The visible downside is that pickup messages and the item in the world still show the vanilla name. Only the item card, the tooltip and the mod's menu show the Megarare name. The model is the vanilla one, with the mod's glow or particles on top.

## How the code is organised

By purpose, under `Scripts/`:

| Part | Purpose |
|---|---|
| `config.lua` | Version, starting settings, timings, enchanted spawn rates |
| `data/` | Content: affixes, catalysts, Megarares, enemies, loot, looks, skills |
| `rules/` | Pure logic with no game objects: forge rules, bonus sums, item records, rolls |
| `core/` | Log, timers, save file, events, and choosing the solo, guest or server role |
| `game/` | Wrappers around game objects and game calls: the player, items, effects, monsters, meshes, particles |
| `systems/` | Everything that changes the game while playing |
| `ui/` | Display: menu, forge panel, tooltips, item cards, glows and enemy labels |
| `server/` | Dedicated-server implementation, not loaded in solo play |

`game/` is the intended layer for game objects, but it is not the only part that touches them. Many files in `systems/` and `ui/`, and a few in `core/`, call UE4SS directly, for example to hook game functions, find actors or build widgets. `rules/` has no game objects. Systems announce events, and the UI listens. The UI does not change stats or item records, but it does change how things look, such as the glow on a worn Megarare and the overlay on an enchanted enemy.

## Menu

The menu is drawn by the mod itself. It is mouse-only, opens with F3 or the **Affix Ascension** button in the pause menu, and closes only with **Close** or the menu key. Esc is left to the game.

## Known interactions

- Other mods have not yet been run together with Affix Ascension.
- The Megarare glow is checked twice a second (`ui/looks.lua`):
  - If a look was already on the item when the mod first applies its glow, the mod's glow replaces it. The mod remembers the earlier look and puts it back when its own glow is removed.
  - If something else covers the mod's glow after it was applied, such as a burning or enchanted weapon look, the mod's glow steps aside straight away and comes back once that look ends. If the other look stays for about 10 seconds, the log names it.
  - If something removes the mod's glow, the mod puts it back on the next check.
  - Another mod that uses the same overlay or material slot can therefore be replaced by the glow, or can cover it. JBM is a known mod that uses the same slot. This has not been tested with other mods.
- Keys: F3 is the default menu key. Other mods commonly use F2, F4 and F6 to F10.

## Shared game data changed at runtime

These changes are made to shared game data while the mod runs, so another mod that reads or changes the same data could conflict:

- **Prayer duration cap.** `MaximumValue` on the data asset `DA_Attribute_PrayerDurationPercentageIncrease` is raised from 1.0 to 2.0, unless it is already 2.0 or higher.
- **Staff casting while running.** On the 16 basic staff attack data assets (`DA_Spell_Primary_Air/Earth/Fire/Water_01` to `_04`), the PlayMontage module gets `bShouldBlockMovement = false` and `MaxMovementSpeedDuringMontage = 450`. Wand attacks are not touched.
- **Crossbow reload.** While a crossbow with a reload bonus is held, the mod shortens that crossbow type's reload time (`ReloadDuration`, and `ReloadQuickShotWindowStartTime`, the quick-reload window that goes with it) on the item type's data. It puts the game's own values back when the crossbow leaves your hands, when the bonus changes, and when the world is left (`systems/reload.lua`).
- **Three borrowed unused cheat effects.** The game reads the stat an effect changes from the effect class, so the mod changes the class defaults of three effects the game does not otherwise use: `GE_CHEAT_InfiniteStaminaRegen` (lent to Healing received), `GE_CriticalHitChanceCheatModifier` (lent to Damage taken) and `GE_CHEAT_InfiniteSpecialChargeRegen` (lent to Ranged damage). Their periodic tick and minimum clamp are also switched off.

The mod also changes single enemies and the character while playing, such as an enchanted enemy's size, speed and health, but those are changes to individual actors, not to shared data.

## Scope

- This beta is for solo play on a Steam PC, installed by hand.
- Hosted co-op, dedicated servers, PC Game Pass, PvP and controller support are planned for v1.0. None of them is supported yet.
- The source code is not published here.

## Credits

See the [credits page](https://github.com/Narlotep/AffixAscension/blob/main/docs/credits.md).

## Permissions

All rights reserved. Please don't re-upload or modify without permission.

---

Describes version 0.7.15.
