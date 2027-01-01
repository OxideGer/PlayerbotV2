# Our changes to PlayerbotV2

Base: Karrz's version 0.1.44 (branch `PlayerbotV2-upstream/0.1.44`). Earlier contributions of ours, such as the self bot, are already part of that
base and are not listed. Details of every change: `git show <commit>`.

The new features in detail: [FEATURES.md](FEATURES.md).

"Default" is the value in `playerbot.conf.dist`. "Open" means: on the beta server, not confirmed in game.

## Hyjal Summit and raids, December 28, 2026 to January 1, 2027

A raid of 20 bots, led by a player, has beaten all 13 bosses of Hyjal Summit on the beta server. Every boss has its own rules in
`Bot/Raid/RaidEncounterData_Forever.cpp`, tied to its creature id. They need the Hyjal Summit changes of the core to play as described.
One commit per step: `git log --oneline f4cd52c..`.

| Change | Commit | Switches (default) | Game test |
|---|---|---|---|
| Core 0.1.45 and 0.1.45.1 merged | `4a0ded7`, `b903415` | – | – |
| Raids play a boss on their own after "pull" (so far Bandalar) | `c035558` | `Playerbot.Raid.SelfPlay` (**1**) | Bandalar beaten |
| A bot is ready only with full health and mana | `5855a92` | `Playerbot.Behavior.ReadyCheckFullPct` (**98**) | open |
| Kathris the Haunted: tank swaps, Shadow Vent | `d98ad56` | – | beaten |
| Council of Thorns | `701f85c` | – | beaten |
| Nythus the Dreambound | `4372be2` | – | beaten |
| The Wild King | `f9d41af` | – | beaten 2027-01-01 |
| Dead tanks are raised first | `e229245` | – | test fights only |
| Delete items no vendor buys, panel 2.12.0-beta16 | `3f1f6a1` | `Playerbot.Remote.Delete.Enable` (0) | open |
| Fish Here shows the real answer, panel 2.12.0-beta17 | `8e46e3a` | – | open |
| Prepare for Adventure: an enchanter gets its runed rod | `f5db93d` | `Playerbot.Remote.Prep.PotionDelivery` (0) | open |

## New features, December 26, 2026

| Feature | Commit | Switches (default) | Database | Unit tests | Game test |
|---|---|---|---|---|---|
| Prepare for Adventure: tools and potions | `74d3d39` | `Playerbot.Remote.Prep.PotionDelivery` (0) | – | ClassicRemotePrep, ClassicRemoteSupply | open |
| Go Loot | `828cb9e` | `Playerbot.Remote.GoLoot.Enable` (0) | – | ClassicGoLoot | **confirmed by the player** 2026-12-26: once and on/off (a first version failed and was corrected) |
| Raid Inventory: trade or mail items | `c7d5b30` | `Playerbot.Remote.GetItems.Enable` (0) | – | ClassicRemoteGet | **confirmed by the player** 2026-12-26: trade and mail |
| Transmog for bots | `fe8a505` | `Playerbot.Remote.Wardrobe.Enable` (0), `Playerbot.Remote.Wardrobe.AltBots.Enable` (0) | 0085 | ClassicWardrobe (rules only) | companions: works as reported by the player; own characters played as bots: open |
| Transmog for alt bots: keep the look when played | `5599b6d` | `Playerbot.Remote.Wardrobe.AltBots.OwnOutfitWhenPlayed` (1) | – | none | open |
| Guild orders with parts and log | `1665f28` | `Playerbot.GuildOrders.Enable` (0), `.MaxCount` (100), `.CraftParts` (0), `.AuctionMaxGold` (0) | 0085 | ClassicGuildOrder, ClassicCraftPlan | **gathering and mail delivery confirmed** 2026-12-26 (two orders of 100 linen cloth, from the order log); open: parts, crafting, auction house; known: one herb order stood still at 26 of 100, cause unknown |
| Guild orders mailed at a mailbox, sent items counted | `79486d9` | – (with `Playerbot.GuildOrders.Enable`) | – | ClassicGuildOrder | open |
| Professions without a trainer | `93fe029` | `Playerbot.Professions.AutoLearn` (0) | – | ClassicCraftPlan | open |
| ForeverBots Panel 2.12.0-beta7 | `c6ee94c` | – | – | outside the repository | open |
| ForeverBots Panel 2.12.0-beta9: Go Loot buttons in one place | `9cbf403` | – | – | outside the repository | open |
| Guild orders: item list by profession and name search, panel 2.12.0-beta10 | `95dc971` | – (with `Playerbot.GuildOrders.Enable`) | – | ClassicGuildOrder | open |
| Guild orders: ranks and levels in the item list, panel 2.12.0-beta11 | `5ea90df` | – (with `Playerbot.GuildOrders.Enable`) | – | ClassicGuildOrder | open |
| Professions part 2: fishing, first aid, cooking, enchanting, riding, guild bank, orders without the player, panel 2.12.0-beta12 | `18ebcee` | twelve, all (0) except `Playerbot.Enchanter.MaxQuality` (4): see [FEATURES.md, 13](FEATURES.md#13-professions-part-2-december-27-2026) | – | ClassicFishRules, ClassicSelfCareRules, ClassicCraftPlan, ClassicGuildOrder, ClassicRidingTier, ClassicRemoteGet | open |
| Old potions, elixirs and bandages to the auction house | `db7702a` | `Playerbot.SelfCare.SellOldSupplies` (0): see [FEATURES.md, 13](FEATURES.md#13-professions-part-2-december-27-2026) | – | ClassicFishRules, ClassicSelfCareRules, ClassicCraftPlan, ClassicGuildOrder, ClassicRidingTier, ClassicRemoteGet | open |
| Bots on a guild order wade through brooks in their way | `943e72a` | – | – | ClassicFishRules, ClassicSelfCareRules, ClassicCraftPlan, ClassicGuildOrder, ClassicRidingTier, ClassicRemoteGet | open |
| A player's own characters: log in for orders, sell old potions, share supplies; automatic disenchanting leaves their gear alone | `1bc176c` | `Playerbot.GuildOrders.WhileOfflineAlts` (0), `Playerbot.SelfCare.SellOldSuppliesAlts` (0), `Playerbot.SelfCare.ShareSuppliesAlts` (0) | – | all 1,705 passed, none for this alone | open |
| Raid strategies stage 1, battleground AI with team tactics | `5b441a5` | `Playerbot.Raid.Strategies` (0) | 0086 | ClassicRaidStrategy | open |
| Spawns known, fishing, spacing, first aid, hand-overs between bots, panel 2.12.0-beta13 | `70904ca` | `Playerbot.GuildOrders.KnowSpawns` (0), `Playerbot.Enchanter.BuyReagents` (0), `Playerbot.Behavior.FollowSpread` (0), `Playerbot.Remote.FishHere.Outfit` (0) | – | ClassicGuildOrder, ClassicFishRules, ClassicFormation, ClassicBotTrade | open |
| Long walks through a city gate, flight master, Disenchant learned, Collect & Disenchant, panel 2.12.0-beta14 | `428b5af` | `Playerbot.Behavior.LongWalksOnPath` (0), `Playerbot.Enchanter.Collect` (0) |

Migration 0085 is `sql/playerbot_v2/0085_bot_look_and_guild_orders.sql` (characters database). It only adds three tables.

## Earlier changes, December 21 to 24, 2026

| Change | Commit | Switches (default) |
|---|---|---|
| Self bot's player counts as a human; no bandages without cloth | `4a4b125` | – |
| World-boss response | `37c1902` | `Playerbot.WorldBoss.Enable` (**1**) and eleven more |
| Vendor runs walk to the live vendor | `7ef7682` | – |
| All Bots: sell, share gear and quest items, quest loot | `88d462a` | `Playerbot.Remote.Sales.*`, `.GearShare.*`, `.QuestShare.*`, `.QuestLoot.Enable` (main switches 0) |
| Class quest kit for alt bots | `6c612df` | `Playerbot.AltBots.ClassQuestKit.Enable` (0), `Playerbot.ClassQuests.MarkDone.Enable` (0) |
| Prepare for Adventure: a fight holds the run | `81771fd` | – |
| Hunter pets of the region | `a40b66f` | `Playerbot.HunterPet.Region.Enable` (0), `.Region.Families` |
| No walk to a cancelled summoning portal | `53bdfe6` | – |
| `focus` pins an enemy (#477) | `6d4075d` | – |

## Interfaces for other modules of ours

| Change | Commits | Module |
|---|---|---|
| WarBoard: orders for world bots | `7bc22fb`, `e290aed`, `221a3d2`, `edb8bd9`, `ee5e8e8` | Living Factions |
| Prices from the auction house module | `f11d4cb` | Auction House Bot |
| Comments only | `a33f1c9`, `dca9d62`, `bbed38b` | SelfBot Remaster, Dungeon Ascension, Massive Battlegrounds |

## Before you take something over

- **A core hook is needed for one commit:** `f11d4cb` calls `ScriptMgr::GetAuctionMarketPrice`, which core 0.1.44 does not have. Leave that
  commit out on such a core.
- **The new features were built and tested together,** at the end of the line. The commits split them by topic afterwards and were not built one
  by one. Take them in their order.
- **New `.cpp` files:** run CMake again before building.
- **Defaults:** all new switches are off, only the world-boss response is on.
- **Origin:** the guild orders follow an idea of TortoiseBots (AGPL-3.0). No code was copied.

## Not in this repository

Changes outside the bot module: core fixes, the modules named above and Progress Together. They have their own repositories or pull requests.
