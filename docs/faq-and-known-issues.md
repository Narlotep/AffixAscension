# FAQ and known issues

[← Front page](../README.md)

Common questions, plus a few problems we already know about.

## Is the mod working? Everything seems normal

Look beside the day/night clock for the Strange Gem. If it's there, the mod is working. The start is quiet on purpose: until the gem wakes, all you'll notice is the gem itself, the catalysts you earn from skills, skill milestones and Agility, and the bonuses on Masterwork and Vestige gear you craft. See [The Strange Gem](strange-gem.md). *Planned* While the Strange Gem sleeps, the catalysts you earn are kept quietly rather than announced. When the gem wakes, they're revealed together in one notice, quest rewards included.

## I haven't had a drop in ages. Is something broken?

Probably not. Legend pieces and whole catalysts are rare on purpose. Some rewards are guaranteed, though: a long run of skilling without one ends with a guaranteed catalyst, and once the Strange Gem wakes, every boss kill gives a regular catalyst and a Mythic always drops one. If one of those doesn't arrive, that's worth reporting. See [Reporting a problem](#reporting-a-problem).

## Which platforms does the mod support?

*In 0.8.0* The install guide covers the Steam PC version. *Planned* PC Game Pass support is planned for 1.0.

## Can I keep my character from an earlier version?

Version 0.8.0 is for fresh characters only. It uses a new save format, so earlier catalysts and bonuses don't carry over. Back up your saves and start a new character. Your earlier mod save file is left where it is.

## Why are some details in the menu sealed?

Explanations are hidden to begin with. Go to the **Strange Gem** tab and click the eye button to the right of **Activate** or the **On**/**Off** switch. Click it again to hide them.

## Why does my Legend still show its old name?

The Legend name shows on the item card, the tooltip and the mod's menu. Pickup messages and the item lying in the world show the original item name. The item keeps its original model, with the Legend's glow or particles.

## Can I reroll an affix or remove a catalyst?

No. Bonuses are permanent.

## Why don't the bonuses on an item work for me?

The item belongs to the first character who wore or ascended it. Another character can use the item, but without its bonuses. *Planned* Gravestone looting is part of [PvP](multiplayer.md#pvp): a player who loots the item from that character's gravestone will get its bonuses.

If the item is a Legend, its bonuses also won't work until you reach the skill level it needs.

## The menu won't close with Esc

For now, that's how it works: close it with **Close** at the bottom right. *Planned* Esc on the keyboard and **B** on a controller will close it.

## My bonuses disappeared after restoring a backup

The mod's save file probably wasn't in your backup. The mod keeps bonuses in its own file, **AffixAscension_save_4.json**, beside your game saves. Whenever you restore or copy your saves, include this file too. See the [install guide](install.md).

## The mod asks "Which bonus?"

Pick the bonus that belongs to the item, or **None, it never had a bonus**.

## Good to know

- After a death, it takes a few moments for bonuses, windows and tooltips to come back.
- A Mythic Tough enemy can be much larger than normal and may get stuck in a doorway.
- In rare cases, if the mod misses the start of a craft, a plain Masterwork or Vestige item you just took out of a chest could get an affix.
- Never install versions 0.6.0, 0.6.1 or 0.6.2.

## Reporting a problem

Open this repository's [GitHub Issues](https://github.com/Narlotep/AffixAscension/issues) page, click **New issue** and choose **Bug report**.

Include the version you installed, what you did, what you expected, and what happened. Once the Strange Gem wakes, you can find the version at the bottom of the **Settings** page. If you can, add the **AffixAscension.log** file from the **AffixAscension** folder.

Please don't post your save files or anything that shows your computer's folders or your account details.
