# Consumables

What each consumable item does, with the real numbers. Values come from the item data, the player character's Blueprint code (`FS_PlayerChar`) and the `PlayerBalance` asset. Game version: 1.01.05 (patch of 6 November 2026).

## Healing

| Item | Heals |
|---|---|
| Dried Herbs | 30 HP |
| Freshly Dried Herbs | 60 HP |
| Royal Dried Herbs | 90 HP |
| Elixer | 50 HP |
| Large Elixer | 100 HP |
| Grand Elixer | 200 HP |

The amount is multiplied by the **healing multiplier**: +10% per Pizza Meal, × a bonus that grows from ×1 to ×1.5 over the 5 hours of play since the last rest, × accessory bonuses (Chill Amulet +10%, How to Tolerate Jank ×2). See [Health](Character-Stats#health) on the Character Stats page.

## Cures

| Item | Cures |
|---|---|
| Roasted Ojum Lizard | Poison |
| Badu Powder | Heavy |
| Roasted Cave Scorpion | Weaken |
| Pungent Root | Disease |
| Idinti Soap | Sticky |
| Cleansing Flower | Binding |
| Panacea | all status effects (it can only be used while one is active) |
| Orda Bud | halves incoming Magic Rot build-up for 120 s |

What each status effect does is on the [Status Effects](Status-Effects) page.

## Buffs

| Item | Effect | Duration |
|---|---|---|
| Iron Pineapple | 10% damage reduction | 60 s |
| Steel Ale | 25% damage reduction | 60 s |
| Brawler's Berries | +10% attack power | 60 s |
| Berserker's Brew | +25% attack power | 60 s |
| Radiant Fruit | light radius +10 m | 120 s |
| B33 Punch | +5% damage and regenerate 1.5 HP per second | 30 s (then 60 s before it can be used again) |

- The fruit and the drink of a pair do not stack: Iron Pineapple and Steel Ale share one effect, and so do Brawler's Berries and Berserker's Brew.
- The damage reduction multiplies with accessory damage reduction (see [Damage and defense](Character-Stats#damage-and-defense)); the attack power bonus multiplies the player character's attack power.

## Energy and weapons

| Item | Effect |
|---|---|
| Rejuvenating Water | refills Energy Cells, the special attack charges of the equipped Main Weapons, and Throwing Weapon charges. It can only be used when Energy is not full. |
| Spirit Oil | gives the Main Weapon in hand 250 weapon XP (2.5 levels); accessory bonuses do not apply. See [Weapon XP](Resource-Generation#weapon-xp); where to get it: [Farming](Farming#spirit-oil). |

## Travel

| Item | Effect | Reusable |
|---|---|---|
| Travel Crystal Fragment | travel to the last Crystal Monument the player character used | no, it breaks |
| Travel Crystal | travel to the last Crystal Monument the player character used | yes |
| Wing Stone Fragment | travel to a Wing Altar of choice | no, it crumbles |
| Wing Stone | travel to a Wing Altar of choice | yes |
| Pigeon Fossil | travel to a Crystal Monument of choice | yes |

## Other

| Item | Effect |
|---|---|
| Memento Mirror | used at certain places to summon the spirits of NPCs whose questline is complete, so that they give their memento |
| Witch's Grimoire | write a password in it to receive a bonus weapon, accessory or item (see [Witch's Grimoire passwords](#witchs-grimoire-passwords)). It has 3 uses, plus one for every ink it makes; ink fills from the [resources](Resource-Generation#resources) the player character's attacks generate. |
| Ratpod | an easter egg: it plays a cutscene that ends with the game over screen |

## Witch's Grimoire passwords

Write each password in capital letters. The game records which passwords were used (`GrimoirePasswordsUsed` in the save). All 33 passwords are confirmed against the game's data: the game stores only a SHA-256 hash of each password, and every password below matches one.

| # | Password | Gives |
|---|---|---|
| 1 | `B0BARLEY` | BoBladely |
| 2 | `BIOGENESIS` | Witch's Scythe |
| 3 | `BIRDLAY` | Bird Flail |
| 4 | `BLINGE` | Ring of Fire |
| 5 | `BYRDSEEDE` | Feathered Hooked Falx |
| 6 | `CAPUTMORTUM` | Anima Mundi Blessing |
| 7 | `CERB` | Dusty |
| 8 | `DETESTABLEDARLING` | Detestable Demon's Kanabo |
| 9 | `DEVILSPIRE` | Manroom Cross |
| 10 | `DREAMSPRING` | Akumu Amulet |
| 11 | `DUNGEONCHILL` | Chill Amulet |
| 12 | `EYEPEA` | Dream Weaver's Colossal Syringe |
| 13 | `FLYKNIGHT` | Saurian Wing |
| 14 | `GEOMETRIZER` | Virtua Nail-Bat |
| 15 | `GHOSTAFTER` | Ghost Spear |
| 16 | `HAGGARDCRONE` | Hag's Ritual Dagger |
| 17 | `HARKTHEGHOUL` | Lamp Mace |
| 18 | `HARPO` | Cudgel of Silence |
| 19 | `HEMPIE` | Radioactive Blade + Hempie's SVT 38 |
| 20 | `JAYPHOTIC` | How to Tolerate Jank |
| 21 | `LUNAARCANA` | Lunar Polearm |
| 22 | `MAGICALMARTINI` | Scythetini |
| 23 | `PALEABYSS` | Pebble Hammer |
| 24 | `RATBOYKITCHEN` | Ratboy's Zhuge Crossbow |
| 25 | `REBORN` | Impaled Freak |
| 26 | `REDVOX` | Voxord |
| 27 | `SAOMATIC` | Starlight Blade |
| 28 | `SHIBARI` | Preservation Asanawa + Stagnation Asanawa + Starvation Asanawa |
| 29 | `THEB33WITHKNEES` | Normal 72 Year Old Blade + B33 Punch + Ratpod |
| 30 | `VERHO` | Thief's Mask |
| 31 | `VINESAUCE` | Vineshroom |
| 32 | `YUSUKEYAZAWA` | Grilled Vegetable Skewer |
| 33 | `ZERK` | Zerkhander |

## Sources

- Item data: `FS_ItemData` assets under `/Game/Items/Consumables/` (`Duration`, `Cooldown`, `DamageMultiplier`, `RegenPerSecond` data values).
- `FS_PlayerChar`: item use, `ApplyRejuvenatingPotion`, `TryApplyRejuvPotion`, `ApplyPanacea`, `CanUsePanacea`, `ApplyWeaponXPOrb`, buff status components; `PlayerStatsAndUtils`: `CalculateHealingEffectMult`, `Calculate Full Defense Multiplier`, `Calculate Full Attack Power`.
- The `PlayerBalance` asset: `HealingHerb1/2/3HealAmount` 30/60/90, `HealingPotion1/2/3HealAmount` 50/100/200, `Iron Skin Fruit/Potion Damage Reduction` 0.1/0.25, `BerserkFruit/PotionDamageIncrease` 0.1/0.25, `RadiantFruitRadiusAdd` 1000, `MagicRotResistAmount` 0.5, `MagicRotResistDuration` 120, `HealItemIncreaseOverTime_MaxMult` 1.5, `HealItemIncreaseOverTime_HrsToMax` 5, `GrimoireInkRequirement` 100.
- Descriptions: the game's own item texts.
- Grimoire passwords: the `Passwords` map in `Grimoire_Logic` (SHA-256 hash of the password → items to grant).
