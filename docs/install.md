# Install guide

[← Front page](https://github.com/Narlotep/AffixAscension/blob/main/README.md)

**Beta 0.7.15.** These steps are for solo play on a **Steam PC**, installed by hand. PC Game Pass and mod managers (Vortex, the CurseForge app) are not verified, so please follow these steps by hand. Hosted co-op, dedicated servers and PC Game Pass are planned for v1.0, but are not supported yet.

You need:

- RuneScape: Dragonwilds on Steam for Windows.
- **UE4SS**, a free tool that lets mods run in the game. The mod was made for **UE4SS for RSDragonwilds 4.0.0-44**, available on [Nexus Mods](https://www.nexusmods.com/runescapedragonwilds/mods/4).
- The Affix Ascension beta download, which you get directly from the author. For this beta it is named `AffixAscension-0.7.15-release.zip`.

## 1. Before you start

1. Close RuneScape: Dragonwilds completely.
2. Back up your saves:
   1. Press the **Windows key + R**.
   2. Type `%LOCALAPPDATA%\RSDragonwilds` and press **Enter**.
   3. Right-click the **Saved** folder, click **Copy**, then paste it somewhere safe, such as your Documents folder.

## 2. Install UE4SS (skip this if UE4SS is already installed)

1. Download **UE4SS for RSDragonwilds** (4.0.0-44) from [Nexus Mods](https://www.nexusmods.com/runescapedragonwilds/mods/4).
2. Open Steam, go to **Library**, right-click **RuneScape: Dragonwilds**, point to **Manage**, and click **Browse local files**. The game's folder opens.
3. Open the folder **RSDragonwilds**, then **Binaries**, then **Win64**. This folder holds the game's program file.
4. Open the downloaded UE4SS zip and follow the README that comes with it. The UE4SS files go into this **Win64** folder.
5. Check that the **Win64** folder now has a folder named **ue4ss** in it.

## 3. Install Affix Ascension

1. In the **Win64** folder, open **ue4ss**, then open **Mods**.
2. Open the Affix Ascension zip you received.
3. Copy the **AffixAscension** folder from inside the zip into the **Mods** folder.
4. Check the result: open **Mods**, then **AffixAscension**. You should see a file named **enabled.txt** and a folder named **Scripts**. If you see another **AffixAscension** folder inside, move the inner folder up into **Mods**.

The finished location looks like this:

```
...\steamapps\common\RSDragonwilds\RSDragonwilds\Binaries\Win64\ue4ss\Mods\AffixAscension\enabled.txt
```

## 4. Check that it loaded

1. Start the game and load your world.
2. Press **F3**. The **Affix Ascension** menu should open. You can also press **Esc** to open the pause menu and click the **Affix Ascension** button under **Settings**.
3. Click the **Settings** tab. The bottom of the page shows **Version 0.7.15**.
4. Click **Close** at the bottom right, or press **F3** again, to close the menu. Esc does not close it.

If the menu doesn't open, see [If something goes wrong](#if-something-goes-wrong).

## 5. Update to a newer version

1. Close the game.
2. Open the **Mods** folder (Steam **Library**, right-click **RuneScape: Dragonwilds**, **Manage**, **Browse local files**, then **RSDragonwilds**, **Binaries**, **Win64**, **ue4ss**, **Mods**).
3. Delete the old **AffixAscension** folder, or move it somewhere outside **Mods**.
4. Copy the new **AffixAscension** folder into **Mods**, and check that **enabled.txt** is directly inside it.

Your catalysts and bonuses are kept, because the mod saves them outside its own folder.

## 6. Remove the mod

1. Close the game.
2. Open the **Mods** folder and delete the **AffixAscension** folder.

Your items stay, and they behave like normal items again. Your bonuses are remembered in the mod's save file, so if you install the mod again later, they come back.

To remove the mod's saved bonuses and settings completely:

1. Press the **Windows key + R**, type `%LOCALAPPDATA%\RSDragonwilds\Saved`, and press **Enter**.
2. Delete the files whose names start with **AffixAscension_**, such as `AffixAscension_save_3.json` and `AffixAscension_settings_3.json`.

## Where the mod keeps its bonuses

The mod keeps bonuses, affixes and catalysts in its own file, `AffixAscension_save_3.json`, in `%LOCALAPPDATA%\RSDragonwilds\Saved`. If you back up, copy or restore your saves, include this file too. If it is deleted, the bonuses are lost and the items become normal items.

## If something goes wrong

- **The menu doesn't open with F3.** Press **Esc** to open the pause menu and look for the **Affix Ascension** button under **Settings**.
- **Check the mod folder.** Make sure **enabled.txt** is directly inside **Mods\AffixAscension**, not inside a second folder.
- **Check the log.** The mod writes `AffixAscension.log` inside **Mods\AffixAscension**. UE4SS writes `UE4SS.log` inside the **ue4ss** folder. If you report a problem, these logs help. See [Beta testing and known issues](https://github.com/Narlotep/AffixAscension/blob/main/docs/beta-testing.md).

---

Describes version 0.7.15.
