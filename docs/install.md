# Install guide

[← Front page](../README.md)

Before you march into Ashenfall, a short stop at camp. This guide gets the mod into your game and, if you ever want it out, takes it back out again.

**Version 0.7.16.** These steps install the mod by hand on a **Steam PC**. Please use these steps rather than a mod manager.

Gather these before you set off:

- RuneScape: Dragonwilds on Steam for Windows.
- **UE4SS**, a free tool that lets mods run in the game. The mod was made for **UE4SS for RSDragonwilds 4.0.0-44**.
- The Affix Ascension download. The download for this version is named `AffixAscension-0.7.16-release.zip`. It will be available on the mod's CurseForge page, which is not yet live. This guide will link to that page once it is ready.

## 1. Before you start

1. Close RuneScape: Dragonwilds completely.
2. Back up your saves:
   1. Press the **Windows key + R**.
   2. Type `%LOCALAPPDATA%\RSDragonwilds` and press **Enter**.
   3. Right-click the **Saved** folder, click **Copy**, then paste it somewhere safe, such as your Documents folder.

## 2. Install UE4SS (skip this if UE4SS is already installed)

1. Download UE4SS from the [UE4SS releases page on GitHub](https://github.com/UE4SS-RE/RE-UE4SS/releases). The mod was made for **UE4SS for RSDragonwilds 4.0.0-44**.
2. Open Steam, go to **Library**, right-click **RuneScape: Dragonwilds**, point to **Manage**, and click **Browse local files**. The game's folder opens.
3. Open the folder **RSDragonwilds**, then **Binaries**, then **Win64**. This folder holds the game's program file.
4. Open the downloaded UE4SS zip and follow the README that comes with it. The UE4SS files go into this **Win64** folder.
5. Check that the **Win64** folder now has a folder named **ue4ss** in it.

## 3. Install Affix Ascension

1. In the **Win64** folder, open **ue4ss**, then open **Mods**.
2. Open the Affix Ascension zip.
3. Copy the **AffixAscension** folder from inside the zip into the **Mods** folder.
4. Check the result: open **Mods**, then **AffixAscension**. You should see a file named **enabled.txt** and a folder named **Scripts**. If you see another **AffixAscension** folder inside, move the inner folder up into **Mods**.

The finished location ends like this:

```
...\RSDragonwilds\Binaries\Win64\ue4ss\Mods\AffixAscension\enabled.txt
```

## 4. Check that it loaded

Time to find out whether the mod came along for the ride.

1. Start the game and load your world.
2. Press **F3**. The **Affix Ascension** menu should open. You can also press **Esc** and click the **Affix Ascension** button in the pause menu, just under **Settings**.
3. Click the **Settings** tab. The bottom of the page shows **Version 0.7.16**.
4. Click **Close** at the bottom right, or press **F3** again, to close the menu. Esc does not close it.

If the menu doesn't open, see [If something goes wrong](#if-something-goes-wrong).

## 5. Update to a newer version

Swap out the old folder, and leave your hard-earned collection where it is.

1. Close the game.
2. Open the **Mods** folder (Steam **Library**, right-click **RuneScape: Dragonwilds**, **Manage**, **Browse local files**, then **RSDragonwilds**, **Binaries**, **Win64**, **ue4ss**, **Mods**).
3. Delete the old **AffixAscension** folder, or move it somewhere outside **Mods**.
4. Copy the new **AffixAscension** folder into **Mods**, and check that **enabled.txt** is directly inside it.

Your catalysts and bonuses are kept, because the mod saves them outside its own folder.

## 6. Remove the mod

Hanging up your sword, or just fancy a trip without the extra company?

1. Close the game.
2. Open the **Mods** folder and delete the **AffixAscension** folder.

Your items stay, and they behave like normal items again. Your bonuses are remembered in the mod's save file, so if you install the mod again later, they come back.

To remove the mod's saved bonuses and settings completely:

1. Press the **Windows key + R**, type `%LOCALAPPDATA%\RSDragonwilds\Saved`, and press **Enter**.
2. Delete the files whose names start with **AffixAscension_**, such as `AffixAscension_save_3.json` and `AffixAscension_settings_3.json`.

## Where the mod keeps its bonuses

The mod keeps bonuses, affixes and catalysts in its own file, `AffixAscension_save_3.json`, in `%LOCALAPPDATA%\RSDragonwilds\Saved`. They are not in the game's own save. If you back up, copy or restore your saves, include this file too. If it is deleted, the bonuses are lost and the items become normal items.

## Dedicated servers

Dedicated server support is coming in 1.0, and its installation steps will arrive with it.

## If something goes wrong

No need to abandon the expedition yet. Work through these checks.

- **The menu doesn't open with F3.** Press **Esc** and look for the **Affix Ascension** button in the pause menu. If you changed the menu key, use your chosen key instead.
- **Check the mod folder.** Make sure **enabled.txt** is directly inside **Mods\AffixAscension**, not inside a second folder.
- **Check the log.** The mod writes `AffixAscension.log` inside **Mods\AffixAscension**. UE4SS writes `UE4SS.log` inside the **ue4ss** folder. If you report a problem, these logs help. See [Reporting a problem](faq-and-known-issues.md#reporting-a-problem).
