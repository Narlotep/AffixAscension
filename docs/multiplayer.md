# Multiplayer

[← Front page](../README.md)

> **Status:** Co-op first arrives in 0.7.16, a test build that has not yet been tested in game. That build also contains earlier, unfinished dedicated-server code. Full co-op and dedicated-server support are planned for version 1.0. This page describes how multiplayer is meant to work.

You will be able to play with friends in a world you host, or on a dedicated server. A hosted world switches to co-op automatically when a friend joins, without restarting the game. Dedicated servers will use the same download as players. Server installation steps will come with dedicated server support; see the [install guide](install.md#dedicated-servers).

## Your own gear and progress

> **Planned for 1.0:** In the 0.7.16 test build, friends who join a hosted world see the host's enchanted enemies and boss traits, but do not yet get their own co-op bonuses or loot. Full co-op is meant to work like this:

- Each player will have their own bonuses, catalysts and Megarares, and use the Mystic Forge for their own gear.
- Your character will carry its bonuses between solo play, hosted co-op and dedicated servers.
- The mod will roll catalysts and Megarare pieces separately for everyone near a kill. Gear on the ground will go to whoever picks it up first. See [loot](enchanted-enemies.md#loot).
- Each player will have their own [Strange Gem](strange-gem.md), which affects enemies near that player.
- Other players will be able to see your Megarare glows and effects.
- Enemies will gain health in co-op as they do in the normal game. Enchanted enemies appearing together will be kept within the host's limits.

## Settings

> **Planned for 1.0:** Settings for hosts and server owners are not in 0.7.16.

The host or server owner will control gameplay settings, such as drop rates, limits on enchanted enemies and PvP strength. Each player will keep their own display settings, such as labels and effects.

## Crossbows in multiplayer

> **Status:** The 0.7.16 test build includes this change for the host of a co-op world, and it has not yet been tested in game. The full multiplayer behaviour below is planned for 1.0.

Crossbows will reload at normal speed on a dedicated server, and in a hosted world once a friend has joined. This will keep reloads the same for every player holding the same type of crossbow. Karil's Repeater will keep its other bonuses, and an Agility catalyst on a crossbow will give faster special recharge instead. Faster reloading will return when you play alone.

## PvP

> **Planned for 1.0:** PvP support is not in 0.7.16. This is how it is meant to work.

Bonuses will work against other players in Friendly Fire worlds and in duels with the Player Duels mod, at close to full strength with a few PvP limits. The host or server owner will be able to adjust the overall strength of PvP bonuses with one setting.

- Killing a player or knocking one out in a duel will trigger on-kill effects.
- In a Friendly Fire world, area effects will hit anyone nearby, following the game's friendly fire rules. In a duel, they will only hit the two duellists.
- If you take gear from another player's gravestone, its bonuses will become yours.
