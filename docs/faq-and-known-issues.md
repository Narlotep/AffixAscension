# FAQ and known issues

[← Front page](../README.md)

Every quest raises a question or two. Here are the ones you're likely to bring back from Ashenfall, plus a few quirks we already know about.

## Is the mod working? Everything seems normal

Look beside the day/night clock for the Strange Gem. The start of your adventure is quiet on purpose. At first, you'll only notice the mod from the gem, the catalysts you earn from skills, skill milestones and Agility, and the bonuses on Masterwork and Vestige gear you craft. The gem won't stay asleep forever. See [The Strange Gem](strange-gem.md).

## I haven't had a drop in ages. Is something broken?

Probably not. Legend pieces and whole catalysts are rare on purpose. Some rewards always come, though: a long run of skilling without one ends with a guaranteed catalyst, and once the Strange Gem wakes, every boss kill gives a regular catalyst and a Mythic always drops one. If one of those doesn't arrive, that's worth reporting. See [Reporting a problem](#reporting-a-problem).

## Which platforms does the mod support?

*In 0.8.0* The install guide covers the Steam PC version. *Planned* PC Game Pass support is part of the road to 1.0.

## Can I keep my character from an earlier version?

Version 0.8.0 is for fresh characters only. It uses a new save format, so earlier catalysts and bonuses don't carry over. Back up your saves and start a new character. Your earlier mod save file is left where it is.

## Why are some details in the menu sealed?

Explanations are hidden to begin with. Go to the **Strange Gem** tab and click the eye button to the right of **Activate** or the **On**/**Off** switch. Click it again to restore the mystery.

## Why does my Legend still show its old name?

The Legend name shows on the item card, the tooltip and the mod's menu. Pickup messages and the item lying in the world show the original item name. The item keeps its original model, with the Legend's glow or particles. It's a famous item with a rather modest disguise.

## Can I reroll an affix or remove a catalyst?

No. Bonuses are permanent, and the Mystic Forge doesn't do returns.

## Why don't the bonuses on an item work for me?

The item belongs to the first character who wore or ascended it. Another character can use the item, but without its bonuses. Its bonuses won't change hands just because the item did. *Planned* Gravestone looting is part of [PvP](multiplayer.md#pvp): a player who loots the item from that character's gravestone will get its bonuses, which should make gravestones rather popular. A Legend also needs its skill level before its bonuses wake.

## The menu won't close with Esc

That's intended; Esc has plenty to do elsewhere. Close it with **Close** at the bottom right. *Planned* With controller support, **B** on a controller will close the menu too.

## My bonuses disappeared after restoring a backup

Did the mod's own file travel with your backup? The mod keeps bonuses in its own file, **AffixAscension_save_4.json**, beside your game saves. Whenever you restore or copy your saves, include this file too. See the [install guide](install.md).

## The mod asks "Which bonus?"

Time to play detective. Pick the bonus that belongs to the item, or **None, it never had a bonus**.

## Good to know

A few things Ashenfall won't tell you itself.

- After a death, it takes a few moments for bonuses, windows and tooltips to come back.
- A Mythic Tough enemy can be much larger than normal and may get stuck in a doorway. Architecture wins that round.
- In rare cases, if the mod misses the start of a craft, a plain Masterwork or Vestige item you just took out of a chest could get an affix.
- Never install versions 0.6.0, 0.6.1 or 0.6.2.

## Reporting a problem

If the adventure goes wrong for reasons that can't possibly be blamed on your own bravery, send us the details.

Open this repository's [GitHub Issues](https://github.com/Narlotep/AffixAscension/issues) page, click **New issue** and choose **Bug report**.

Include the version you installed, what you did, what you expected, and what happened. Once the Strange Gem wakes, you can find the version at the bottom of the **Settings** page. If you can, add the **AffixAscension.log** file from the **AffixAscension** folder.

Please don't post your save files or anything that shows your computer's folders or your account details.
