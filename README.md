# Lively Shoppers

**LivelyShoppers 1.11.0** — a MeitouClient code mod for Kenshi.

NPCs earn wages, spend money at your shop counters, buy food when hungry, trade in stacks, periodically reset their inventories, and can sell back items they bought from you.

> **Requires MeitouClient 0.44.0 or newer.** This is not a vanilla Kenshi data mod: it uses `meitou.json`, a compiled DLL, Meitou mod APIs, and Meitou's settings/UI systems. It was tested with MeitouClient 0.57.0.

---

## Features

- **NPC shopping at player counters** — citizens, guards and nobles visit your counters and buy items they can use.
- **Hungry buyers** — hungry NPCs carrying no food immediately buy the cheapest available meal; they can also buy from town bars/shops when your counters cannot feed them.
- **Daily wages** — citizens, guards and nobles receive separate wage ranges and savings limits.
- **Trader purchases** — wandering trader groups can buy whole stacks from your counters, and optionally from shop-stock storage.
- **Better gear equipping** — weapons and armour bought from you can automatically replace weaker equipped gear.
- **Inventory resets** — NPC inventories are periodically cleaned of loose loot while worn gear and important items are preserved.
- **Buy-back menu** — right-click an NPC near one of your characters to buy back items they purchased from your counters.
- **Faction shopping tastes** — tune what each faction prefers to buy: food, weapons, armour, medical supplies, drugs, luxuries, robotics and more.
- **Optional logging** — wage payments, inventory resets and skipped faction types can be written to Meitou's `log.txt`.

All gameplay values are configurable under **Settings → Mods → LivelyShoppers**.

---

## Installation

1. Install a compatible MeitouClient version.
2. Download the latest release and extract the `LivelyShoppers` folder into your Kenshi `mods` directory, for example:

   ```text
   D:\SteamLibrary\steamapps\common\Kenshi\mods\LivelyShoppers\
   ```

3. Make sure the folder directly contains:

   ```text
   LivelyShoppers.dll
   LivelyShoppers.mod
   meitou.json
   README.md
   ```

4. Enable **LivelyShoppers** in the Meitou launcher.
5. Restart the game and load your save.

Back up your save before enabling inventory resets or updating the mod.

---

## Who participates?

Characters are classified by their record name:

- **Guards:** names containing `guard`, `police`, `samurai`, `paladin`, `sentinel`, `soldier`, `mercenary`, `hunter`, `ninja`, `captain`, `sergeant` or `conscript`.
- **Nobles:** names containing `noble`, or starting with `Lord ` / `Lady `, unless they are also classified as guards.
- **Citizens:** everyone else.

The following groups receive no wages, do not shop and are not reset:

- Slaves, including escaped slaves
- Bandits
- Vagrants and beggars

Their existing money and inventory are left alone. Town peasant groups that the game calls “peasant vagrants” are treated as ordinary citizens when they live in a town; roaming vagrants and Starving Vagrants remain excluded.

Enemies, animals, prisoners and shopkeepers do not use the normal shopper logic.

---

## Money and wages

Each person earns a wage on each game day. The game stores money as a shared group purse, so individual wages and savings limits are added together for the group.

| Scale | Daily wage | Savings limit |
|---|---:|---:|
| Citizens | 100–300 | 3,000 |
| Guards | 500–1,500 | 20,000 |
| Nobles | 1,000–3,000 | 30,000 |

Money a group already has above its savings limit is not removed.

Wandering trader groups do not receive wages. An arriving trader group is given **30,000** starting money once if the game gave it less.

---

## Shopping

Each eligible person receives a random shopping time during the day, then another shopping opportunity roughly **24–36 game hours** later.

Default chances and limits:

| Setting | Default |
|---|---:|
| Chance a guard shops each day | 5% |
| Chance anyone else shops each day | 10% |
| Shopper reach for citizens | 1,000 units |
| Shopper reach for guards/nobles | 3,000 units |
| Max items a citizen buys per day | 3 |
| Max items a guard or noble buys per day | 4 |
| Trader group chance per day | 10% |
| Trader reach | 1,500 units |

Shoppers buy from counters near their current position. Items must fit in their inventory unless **“Guards also buy gear they cannot carry”** is enabled.

Guards prefer weapons, armour and medical supplies.

### Better gear

When **“Shoppers wear better gear they buy”** is enabled, purchased weapons and armour are compared with the shopper's current equipment using the game's own quality/damage/protection rules. Better items are equipped immediately, and replaced items are moved to the shopper's inventory. If the old item does not fit, it may be lost.

### Hungry buyers

When **“Hungry people buy food at once”** is enabled, an eligible hungry NPC carrying no food buys the cheapest available food within shopper reach. The purchase uses the NPC group's money.

If **“Hungry people also buy from town shops”** is enabled and your counters cannot feed them, the NPC buys a meal from a nearby town bar or shop. Town shop stock decreases and the shop owner receives the money.

### Wandering traders

When **“Traders buy your counter stock”** is enabled, a trader group within reach can buy whole stacks from player counters, at most once per day.

Enable **“Traders also buy from Shop stock storage”** to let them use storage containers assigned as shop stock in the same building/outpost.

---

## Buy-back

1. Select one of your characters.
2. Stand within about **200 units** of the NPC.
3. Right-click the NPC.
4. Choose a **“Buy back …”** menu row.

This is a character right-click menu, not the normal trade window.

Buy-back rows cover sales made through your shop counters. Goods sold directly to a trader are not covered. Bought items remain eligible for buy-back for **3 game days** by default; after that, the inventory reset may remove them.

---

## Inventory reset

By default, NPC inventories are reset every **3 game days**.

The reset removes loose/unequipped items, including loot from enemies, while preserving:

- Worn and equipped gear
- Crossbow ammunition
- First-aid kits
- All food
- Items carried by animals
- Unique items
- Keys
- Cats
- Locked items
- Traders' backpacks and their stock

Items bought from the player are removed once they are older than the buy-back window.

A reset can also remove loot that was pickpocketed, so keep that in mind before enabling it.

---

## Faction shopping tastes

Open **Settings → Mods → LivelyShoppers**, choose a faction under **“Faction to edit”**, then adjust the percentage sliders. The sliders always total 100%; changing one redistributes the remaining percentage.

Factions are matched by their English names.

| Faction | Main preferences |
|---|---|
| Tech Hunters | Robotics, parts, books/research |
| Machinists | Parts, robotics, books/research |
| Skeletons | Robotics, parts, materials |
| Holy Nation | Food, weapons, armour, materials |
| United Cities | Luxuries, drink, food |
| Empire peasants | Food, drink, materials |
| Shek | Weapons, food, drink |
| Anti-Slavers | Medical, food, weapons |
| Flotsam | Weapons, food, medical |
| Slavers | Weapons, drink, food |
| Hive | Food, materials, goods |
| Shinobi | Drugs, luxuries, weapons, drink |
| Other ninjas | Weapons, armour, food |
| Mercenaries | Medical, weapons, armour |
| Swampers | Drugs, food, weapons |
| Traders | Materials, luxuries, goods |
| Nomads | Food, materials, medical |
| Drifters | Food, drink |
| Everyone else | Mixed goods, mostly food and drink |

Guards additionally lean toward weapons and armour; nobles lean toward luxuries and drink.

---

## Logging

Log lines are written to Meitou's `log.txt`.

Available log categories:

- **Wage settings:** printed on load and whenever wage values change.
- **Wages:** each group payday, including member names, character types, wage scale, and group purse before/after.
- **Inventory resets:** each NPC that loses items, with the removed item names/types.
- **Skipped types:** the first slave, bandit or vagrant of each type encountered.

Wage and reset logging can be disabled separately in the mod settings.

Paydays occur when a new game day starts. Inventory resets occur when a new reset period starts. Time counts while the game is running; it is not retroactively calculated from before a save was loaded.

---

## Performance notes

The mod does not use per-hit combat patches. Its main world scan runs every 60 simulation ticks, with heavier wage/reset work only on day or reset-period boundaries. Shopping and trader checks are also throttled per character/group.

---

## Uninstalling

Disable the mod in the Meitou launcher and remove its folder.

Wages already added, items already sold, and items already removed by a reset remain part of the save. Removing the mod does not undo those changes, so keep a backup if you are testing resets or wage settings.

---

## Building from source

The mod targets .NET 11 and references the Meitou modding packages. From the source project directory:

```powershell
dotnet build -c Release
```

The compiled assembly is written to:

```text
src\bin\Release\net11.0\LivelyShoppers.dll
```

Copy that DLL together with `meitou.json` and `LivelyShoppers.mod` into the distributable `LivelyShoppers` folder.
