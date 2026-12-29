# Beta testing and known issues

[← Front page](https://github.com/Narlotep/AffixAscension/blob/main/README.md)

**Beta 0.7.15.** Thank you for trying Affix Ascension. This page explains what this beta is, what to look out for, what is already known, and how to report a problem.

## What this beta is

- It is an early test version for **solo play on a Steam PC**, installed by hand. See the [install guide](https://github.com/Narlotep/AffixAscension/blob/main/docs/install.md).
- Some parts were played and checked in earlier versions, such as the forge, catalysts, most Megarares, enchanted enemies and the menu.
- Other parts are new and haven't been tried in the game yet. That includes the affixes and combat effects added in 0.7.13, the changes in 0.7.13 to how often the Loot Goblin and enchanted enemies appear, the 0.7.14 changes to the Loot Goblin and loot packs, and the fixes and clearer screens in 0.7.15.
- Numbers are starting points and may be tuned after play.

## What to try

Play normally and keep an eye on these:

1. **On-kill stamina.** Wear a weapon with the **On-kill stamina** affix and kill an enemy. Does your stamina bar go up?
2. **Cold on enemies.** Use a weapon with **Cold on hit** or a **Cold amplifier**. Does a cold effect show on the enemy, and does it go away properly?
3. **Loot Goblin.** Is 2 minutes enough time to find and defeat the green Loot Goblin? Do its packs fit the area where it appears? How often does it appear, and should it appear in the earliest areas?
4. **Early enchanted enemies.** In starter areas such as Bramblewood, do enchanted enemies feel fair, or too many or too few?
5. **Duration labels.** Do **Food buff duration** and **Potion buff duration** read clearly on item cards?
6. **Karil's Repeater.** Does it still reload about as fast as you can pull the trigger?
7. **The menu and the forge.** Does the menu open with **F3** or the **Affix Ascension** button under **Settings** in the pause menu, and close with **Close** or the menu key? Are the 0.7.15 changes to the menu pages and the forge panel clear?
8. **Smite and boss traits.** With a **Smite** shield, does the lightning appear on the nearest enemy when you block or parry? Does a boss with a trait show the trait's name under its health bar?
9. **Anything else** that looks wrong, crashes, or feels too strong or too weak.

## Known issues and limits

- **Not fully playtested.** The newest affixes and spawn changes from 0.7.13, the Loot Goblin and loot pack changes in 0.7.14, and the fixes and screen changes in 0.7.15 have only been checked outside the game so far.
- **The menu is mouse-only.** A controller can't click through it. Controller support is planned for v1.0.
- **Esc doesn't close the menu.** Use **Close** or the menu key.
- **Megarare names.** Pickup messages and items lying in the world show the name of the normal item a Megarare was made from. The item card, tooltip and menu show the Megarare name.
- **After dying.** For about 12 seconds after you come back, the mod waits before showing bonuses and windows again.
- **Lost track of an item.** Rarely, the mod may ask **Which bonus?** if it can't tell which bonus an item had. Pick the one it had, or **None, it never had a bonus**.
- **Multiplayer, Game Pass and PvP.** Hosted co-op, dedicated servers, PC Game Pass and PvP are planned for v1.0, but are not supported yet.
- **Other mods.** Affix Ascension hasn't been tested together with other mods yet.
- **Game updates.** A game update can break the mod until it is updated.

## How to report a bug

Open a [new issue](https://github.com/Narlotep/AffixAscension/issues/new/choose) and choose **Bug report**. The form asks for everything listed below. If you'd rather not post publicly, send your report to whoever gave you the beta.

Please include:

- The mod version (shown on the **Settings** page of the menu, for example **Version 0.7.15**).
- Your game version, and your UE4SS version if you know it.
- What you were doing, what you expected, and what happened.
- Whether it happens every time.
- Whether you use any other mods.
- The mod's log, `AffixAscension.log`, from `...\RSDragonwilds\Binaries\Win64\ue4ss\Mods\AffixAscension\`. If the game crashed or the mod didn't load, also include `UE4SS.log` from the **ue4ss** folder.
- A screenshot or short video, if it helps.

Please don't send your save files, and check that screenshots and logs don't show personal details you don't want to share. If a log shows your Windows user folder, you can leave that part out.

---

Describes version 0.7.15.
