# Our new features in detail (December 26, 2026)

What each feature does, how a player uses it, how it works inside, and what is still open. The short table is in [CHANGES.md](CHANGES.md);
the full commit text comes with `git show <commit>`.

Base: Karrz's PlayerbotV2 0.1.44. **Every new feature is off by default.** One new switch, `OwnOutfitWhenPlayed`, is 1 by default, which
keeps the behaviour of the feature it belongs to. "Confirmed" means a player saw it work in the game client on our beta server.

## Contents

1. [Prepare for Adventure: tools and potions](#1-prepare-for-adventure-tools-and-potions)
2. [Go Loot](#2-go-loot)
3. [Raid Inventory](#3-raid-inventory)
4. [Transmog for bots](#4-transmog-for-bots)
5. [Guild orders](#5-guild-orders)
6. [Professions without a trainer](#6-professions-without-a-trainer)
7. [ForeverBots Panel](#7-foreverbots-panel)
8. [All switches](#8-all-switches)
9. [Database](#9-database)
10. [Add-on messages](#10-add-on-messages)
11. [Log tags](#11-log-tags)
12. [Tests and open points](#12-tests-and-open-points)
13. [Professions part 2 (December 27, 2026)](#13-professions-part-2-december-27-2026)

## 1. Prepare for Adventure: tools and potions

Commit `74d3d39`

**The problem.** In a capital the button answered "no bot has anything to fetch" although tools and potions were missing. In other places it
sent bots kilometres away for one potion.

**What changed**
- Vendors that only stand there during an inactive game event, or that are sold out, no longer count.
- The limit is the real way by road, not the straight line. For a vendor with limited stock only a short way is worth it.
- Missing profession tools are bought, one of each. Before, they were only reported.
- Vendors have 1 to 4 potions every two hours. With `PotionDelivery = 1` potions, and tools no vendor near sells, come straight to the bot's
  bags. The bot pays the vendor price; nothing is free.

**Files:** `Session/RemotePrep.cpp`, `Session/RemoteSupply.cpp`, `Api/RemotePrepRules.h`, `Api/RemoteSupplyRules.h`

**Limits:** vendors on the same map only.

## 2. Go Loot

Commit `828cb9e`, panel buttons moved in `9cbf403`

**For the player.** After a big fight every bot runs to a corpse of its own around you. Once, or after every fight until you log out.
Buttons in the Utility tab and on the mini bar, or `/fbp goloot [on | off]`.

**How it works**
- The closest pair of bot and corpse goes first; two bots never get the same corpse (`Bot/GoLootRules.h`).
- The loot rules of the group hold: need and greed rolls, master loot, shared gold and the quest items of players.
- Next to a player, the core never gives a corpse's round-robin turn to a bot. Go Loot passes on the turn of the player who asked. Corpses of
  other players are left alone. The first version lacked this and found no corpse.
- Nobody is sent during a fight, while told to stay, or to a corpse with an idle enemy beside it.

**Files:** `Fleet/GoLoot.*`, `Bot/GoLootRules.h`, answered in `Session/GroupOrders.cpp`

**State:** confirmed, once and on/off.

## 3. Raid Inventory

Commit `c7d5b30`

**For the player.** One page with the bags of all bots in the group, or of one bot. Pick items and amounts, then have them traded or mailed
to yourself, to another player or to one of your bots. A preview comes first.

**How it works**
- New group action `GET_ITEMS` with a list of items and counts, planned first and then run like the other group actions.
- Trade: group members, players within 60 yards, or own bots in the group. Mail: any character of the own faction. The bot pays 30 copper
  per stack.
- Items a bot still needs for an open quest stay with it.

**Files:** `Session/GroupOrders.cpp`, `Api/RemoteGetRules.h`

**Limits:** at most 32 different items per order. Mail goes out where the bot stands, not at a mailbox.

**State:** confirmed, trade and mail.

## 4. Transmog for bots

Commits `fe8a505`, `5599b6d`

**For the player.** Give a bot a fixed look, one item per slot, with an item search. It stays when the bot changes its gear. Also in the
ForeverBots Creator, so a new bot arrives dressed.

**How it works**
- Only the look changes, never items or stats. Offered is what the class can wear, at any level (`Bot/WardrobeRules.h`). A weapon look shows
  while the bot holds the same kind of weapon.
- Companions: the look is written to their own transmog outfit.
- **Your own characters played as bots** (`AltBots.Enable = 1`): the look lies only over the viewed outfit, which the game never saves. Your
  outfits are not changed.
- **When you play such a character yourself,** `AltBots.OwnOutfitWhenPlayed` decides:

| Value | The character wears |
|---|---|
| 1 (default) | its own outfit again |
| 0 | the look chosen for the bot, over its armor. An outfit you put on or change in game shows until the next login |

**Files:** `Session/BotWardrobe.*`, `Bot/WardrobeRules.h`, login hooks in `PlayerbotV2.cpp` and `PlayerbotV2Scripts.cpp`

**Limits:** the character selection may show the bot's look until the player has played the character once.

**State:** companions work, as reported by the player. Own characters: open.

## 5. Guild orders

Commits `1665f28`, `79486d9`, `95dc971`, `5ea90df`

**For the player.** "Get me 20 copper bars." Pick a bot of your guild or group, an item and an amount. The bot gets or makes it and mails it.
Page "Guild Orders" in the panel, or whisper `order <item> [x20]`.

### The way of an order
1. The bot takes the order, or refuses and says why. Bind-on-pickup and quest items are refused.
2. A bot of your group leaves the group for it, without a time limit.
3. It gets the items: from its bags, by gathering, hunting or crafting.
4. It walks to a mailbox and mails them there.
5. It comes back to your group: when it is done, when you cancel, or when it dies.

Orders are stored and go on after a restart, **as soon as both the bot and the player are logged in**. An order older than 7 days is not taken
up again.

### Making the parts first (`CraftParts = 1`)
`Bot/CraftPlan.h` plans up to five recipes deep. Each part comes from the first source that works: bags, mailbox, herb or ore node, a known
recipe, vendor, creatures (also skinning), and last the auction house. The auction house is only used for what nothing else gives, with the
bot's own gold and up to `AuctionMaxGold` per order. The bot plans again from its bags after every step.

### Mailing
- The bot takes the nearest of up to four mailboxes on its continent, none in enemy land, and mails within 6 yards of a real one.
- A mailbox it does not reach within 10 minutes is skipped. Without any, it keeps the items and hands them over in a trade.
- Counted is what really went out by mail. Before, a finished order could be reported as failed.

### Choosing the item
- The panel lists items by profession, so no shift-click is needed. A tab for each rank: Apprentice, Journeyman, Expert, Artisan, All.
  Finished items on the left, materials on the right, easiest first.
- Each line shows the skill and the level needed to use the item. With a bot picked, it also shows what that bot can already make.
- The search finds any item by a part of its name.
- `Fleet/OrderCatalog` builds the lists at the start: recipes a trainer in the world or a recipe item teaches, their materials, herbs, ores
  and leather. The skill is what the trainer or recipe item asks for. The number stored with the spell is often only 1.

### Guild
- Bots of other guilds can be taken in, from the panel or with `/ginvite`. They leave their guild and join yours.
- A guild master refuses and whispers why.

**Files:** `Fleet/GuildOrders.*`, `Fleet/OrderCatalog.*`, `Session/GuildOrderDesk.*`, `Bot/GuildOrder.h`, `Bot/CraftPlan.h`,
`Fleet/PlayerCraftOrders.cpp`

**Limits**
- Only the bot's own continent. Neutral creatures are not hunted. The auction house is only used for stackable goods.
- The gold limit counts anew after a restart.
- Enchantments are not items and are not in the list. Fish are found by name only.
- A material stands at the rank of the first recipe that needs it. Skinning has no ranks.

**State:** gathering and delivery by mail confirmed from the order log. Open: the walk to the mailbox, parts, auction house, guild invites and
the item list. One herb order stood still at 26 of 100; the cause is unknown.

**Origin:** the idea comes from TortoiseBots by Sagiroth (AGPL-3.0). No code was copied.

## 6. Professions without a trainer

Commit `93fe029`

**For the player.** When a bot's profession goes up, it learns the new recipes and the next rank by itself, free of charge.

**How it works**
- Taught is what the profession trainers standing in Kalimdor and the Eastern Kingdoms teach, 449 recipes in our data.
- The next rank comes at skill 75, 150 and 225, from character level 10, 20 and 35.
- Bots are looked at about every ten seconds, at most ten per second get lessons.

**Files:** `Fleet/ProfessionTrainer.*`, `Bot/ProfessionTraining.h`

**Limits:** recipes from drops, vendors and quests, and the specialisations, are not learned. The switch counts for every bot, own characters
played as bots included. After the first start with it many bots learn at once.

**State:** seen working in the server log. Not yet checked in game.

## 7. ForeverBots Panel

The add-on side of all this, in `src/modules/PlayerbotV2/Addon/ForeverBotsPanel`. Now 2.12.0-beta11. Commits `c6ee94c`, `9cbf403` and the
guild order commits. Every version: private repository OxideGer/ForeverBotsPanel, with its own CHANGES.md. The translations were not checked
by native speakers.

## 8. All switches

All in `playerbot.conf`. The panel pages also need `Playerbot.Remote.Enable = 1`.

| Switch | Default | What it does |
|---|---|---|
| `Playerbot.Remote.Prep.PotionDelivery` | 0 | potions and tools come straight to the bags, at the vendor price |
| `Playerbot.Remote.GoLoot.Enable` | 0 | Go Loot |
| `Playerbot.Remote.GetItems.Enable` | 0 | Raid Inventory: trade and mail |
| `Playerbot.Remote.Wardrobe.Enable` | 0 | transmog for companions |
| `Playerbot.Remote.Wardrobe.AltBots.Enable` | 0 | the same for own characters played as bots |
| `Playerbot.Remote.Wardrobe.AltBots.OwnOutfitWhenPlayed` | 1 | 0 = the look also stays when the player plays the character |
| `Playerbot.GuildOrders.Enable` | 0 | guild orders (existed before) |
| `Playerbot.GuildOrders.MaxCount` | 100 | most pieces of one order (existed before) |
| `Playerbot.GuildOrders.CraftParts` | 0 | get and make the parts of a recipe |
| `Playerbot.GuildOrders.AuctionMaxGold` | 0 | gold per order for the auction house, 0 = never |
| `Playerbot.Professions.AutoLearn` | 0 | recipes and ranks without a trainer |

## 9. Database

Characters database, `sql/playerbot_v2/0085_bot_look_and_guild_orders.sql`. It adds three tables and changes none.

| Table | Holds |
|---|---|
| `playerbot_v2_bot_look` | the look of a bot, one item per slot |
| `playerbot_v2_guild_order` | the running orders, one per bot |
| `playerbot_v2_guild_order_log` | the order log of the panel, kept for 30 days |

To undo it, drop the three tables.

## 10. Add-on messages

Sent over the add-on channel of ForeverBots Remote. The fields are described in the header named here and in `REMOTE.md`.

| Feature | Messages | Header |
|---|---|---|
| Go Loot | `GROUP_LOOT` | `Session/GroupOrders.h` |
| Raid Inventory | `GROUP_PLAN` with `GET_ITEMS`, `GROUP_RUN` | `Session/GroupOrders.h` |
| Transmog | `LOOK_CAPS_REQ`, `LOOK_FIND_REQ`, `LOOK_GET_REQ`, `LOOK_SET` | `Session/BotWardrobe.h` |
| Guild orders | `ORDER_CAPS_REQ`, `ORDER_LIST_REQ`, `ORDER_NEW`, `ORDER_CANCEL`, `ORDER_LOG_REQ`, `ORDER_ITEMS_REQ`, `ORDER_RECRUIT` | `Session/GuildOrderDesk.h` |

`ORDER_CAPS_RESP` ends with the version of the item lists, now 2. The panel greys "Choose Item" out when the version does not match.

## 11. Log tags

In `Playerbot.log`: `[remote_prep]`, `[go_loot]`, `[group_orders]`, `[wardrobe]`, `[guild_order]`, `[craft_order]`, `[order_catalog]`, `[profession]`.

## 12. Tests and open points

Full unit test run on December 26, 2026: 599,036 assertions in 1,695 cases, all passed. That is the whole test program, not only our part.

| Unit test | Covers |
|---|---|
| `ClassicRemotePrep`, `ClassicRemoteSupply` | tools, potions, which vendor is worth the way |
| `ClassicGoLoot` | who goes to which corpse |
| `ClassicRemoteGet` | which items go to whom |
| `ClassicWardrobe` | which look fits which class and slot, not the display |
| `ClassicGuildOrder` | order rules, mailbox, name search, pages, ranks |
| `ClassicCraftPlan` | parts of a recipe, ranks of a profession |

**No unit test:** `OwnOutfitWhenPlayed` and everything that needs a running world.

**Still to check in game:** tools and potions, transmog of own characters, the walk to the mailbox, orders with parts and the auction house,
guild invites, the item list with ranks, and new recipes in the profession window.

## 13. Professions part 2 (December 27, 2026)

Commit `18ebcee`. Every switch below is 0 by default.

| Feature | For the player | Inside | Switch |
|---|---|---|---|
| Standing orders repaired | a bot of the group really leaves for its order | `GuildOrders::HasOrder` holds back `idle:owner_escort`; an unreachable node is given up after 45 s | none |
| Long ways | orders reach far places by road, flight and ship | `OrderTravel` in `GatheringRules.cpp` uses `DriveTravelPlanTo`; up to 40 minutes on the way | none |
| Fish Here | UTILITY tab or `/fbp fish 20`: the bots fish where the player stands | `Fleet/FishJobs`, `Bot/FishRules.h`, rule `idle:fish_job` | `Playerbot.Remote.FishHere.Enable` |
| Orders for fish | the bot finds a water that has the fish, buys a pole if it has none, and with `CraftParts` cooks the dish | source `Fish` in `Bot/CraftPlan.h`; zones from `fishing_loot_template` | `Playerbot.GuildOrders.Fish` |
| Guild bank | an order goes into the guild bank, and materials come out of it; Raid Inventory has a "Guild Bank" button | `Fleet/GuildBankStock` reads content and rights from the database, the moves use the game's own function | `Playerbot.GuildOrders.GuildBank` |
| Orders without the player | go on after a restart although the player is offline | pool bots log in 90 s after the start; own characters never do | `Playerbot.GuildOrders.WhileOffline` |
| Fishing pole | Prepare for Adventure buys one | `Session/RemotePrep` | `Playerbot.Remote.Prep.FishingPole` |
| First aid | bots make bandages from cloth and bandage the wounded when no healer is near | `Fleet/SelfCare`, `Bot/SelfCareRules.h` | `Playerbot.SelfCare.FirstAid` |
| Cooking | bots cook what they carry, at a fire or an own campfire | `Fleet/SelfCare` | `Playerbot.SelfCare.Cooking` |
| Sharing | a bot without bandages or potions gets some; the giver keeps 3 | automatic plan `SUPPLY_SHARE` in `Session/GroupOrders` | `Playerbot.SelfCare.ShareSupplies` |
| Old supplies | a bot that can make a better one of the same kind sells the old ones at the auction house; 5 of a kind stay | `Fleet/OldSupplies` compares the item spells (`Better` in `Bot/SelfCareRules.h`) | `Playerbot.SelfCare.SellOldSupplies` |
| Enchanting | a bot enchants or disenchants for the player over a trade | `Session/EnchantDesk`, `Api/BotTradeShop` | `Playerbot.Enchanter.Service` |
| Gear to the enchanter | gear no bot and not the player would wear is taken apart, **for good** | automatic plan `DISENCHANT`, or by mail | `Playerbot.Enchanter.AutoDisenchant`, `.MaxQuality` (4) |
| Riding | the bots learn the player's rank and get the mount of their race | `Fleet/RidingShare` | `Playerbot.Riding.ShareWithBots` |

**Database.** No migration. `playerbot_v2_guild_order.away` holds flags now: 1 = away from the group, 2 = into the guild bank.

**Add-on messages.** `GROUP_FISH` and the `GET_ITEMS` mode `bank` (`Session/GroupOrders.h`), `ENCH_CAPS_REQ`, `ENCH_LIST_REQ`, `ENCH_START`,
`ENCH_STOP` (`Session/EnchantDesk.h`). `ORDER_NEW` has a sixth field (1 = guild bank), `ORDER_CAPS_RESP` a last one (guild bank on), and the
bot record of `ORDER_LIST_RESP` an eighth (professions).

**Log tags.** `[fish_job]`, `[selfcare]`, `[old_supplies]`, `[enchant]`, `[riding]`, and as before `[guild_order]` and `[group_orders]`.

**Tests.** Full unit test run: 1,704 cases, all passed. New: `ClassicFishRules`, `ClassicSelfCareRules`; extended:
`ClassicCraftPlan`, `ClassicGuildOrder`, `ClassicRidingTier`, `ClassicRemoteGet`.

**World test** (separate server, no client): orders of offline players after a restart. The bots logged in by themselves, one gathered cloth and
mailed it, one walked to a lake and fished, one planned its way from Booty Bay over two ships.

**Still to check in game:** everything a client has to show or click: the trades of the enchanter, Fish Here, the guild bank with bought tabs,
sharing, riding.
