# FAQ and known issues

[← Front page](../README.md)

Every quest raises a question or two. Here are the ones you're likely to bring back from Ashenfall, plus a few quirks we already know about.

## Why does my Megarare still show its old name?

The Megarare name shows on the item card, the tooltip and the mod's menu. Pickup messages and the item lying in the world show the original item name. The item keeps its original model, with the Megarare's glow or particles. It's a famous item with a rather modest disguise.

## Can I reroll an affix or remove a catalyst?

No. Bonuses are permanent, and the Mystic Forge doesn't do returns.

## Why don't the bonuses on an item work for me?

The item belongs to the first character who wore or ascended it. Another character can use the item, but without its bonuses. Its bonuses won't change hands just because the item did. Gravestone looting is coming in 1.0 as part of [PvP](multiplayer.md#pvp): a player who loots the item from that character's gravestone will get its bonuses, which should make gravestones rather popular. A Megarare also needs its skill level before its bonuses wake.

## The menu won't close with Esc

That's intended; Esc has plenty to do elsewhere. Close it with **Close** or the menu key (**F3** by default). Controller support is coming in 1.0, when **B** on a controller will close the menu too.

## My bonuses disappeared after restoring a backup

Did the mod's own file travel with your backup? The mod keeps bonuses in its own file, **AffixAscension_save_3.json**, beside your game saves. Restoring or copying saves needs this file too. See the [install guide](install.md).

## The mod asks "Which bonus?"

Time to play detective. Pick the bonus that belongs to the item, or **None, it never had a bonus**.

## Good to know

A few things Ashenfall won't tell you itself.

- After a death, it takes about 12 seconds for bonuses, windows and tooltips to come back.
- A Mythic Tough enemy can be more than twice its normal size and may get stuck in a doorway. Architecture wins that round.
- In rare cases, if the mod misses the start of a craft, a plain Masterwork or Vestige item you just took out of a chest could get an affix.
- Never install versions 0.6.0, 0.6.1 or 0.6.2.

## Reporting a problem

If the adventure goes wrong for reasons that can't possibly be blamed on your own bravery, send us the details.

Open this repository's [GitHub Issues](https://github.com/Narlotep/AffixAscension/issues) page, click **New issue** and choose **Bug report**.

Include the version shown at the bottom of the **Settings** page, what you did, what you expected, and what happened. If you can, add the **AffixAscension.log** file from the **AffixAscension** folder.

Please don't post your save files or anything that shows your computer's folders or your account details.
