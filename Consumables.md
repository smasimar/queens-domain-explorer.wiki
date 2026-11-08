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
| Spirit Oil | gives the Main Weapon in hand 250 weapon XP (2.5 levels); accessory bonuses do not apply. See [Weapon XP](Resource-Generation#weapon-xp). |

## Travel

| Item | Effect | Reusable |
|---|---|---|
| Travel Crystal Fragment | travel to a Crystal Monument | no, it breaks |
| Travel Crystal | travel to a Crystal Monument | yes |
| Wing Stone Fragment | travel to a Wing Altar | no, it crumbles |
| Wing Stone | travel to a Wing Altar | yes |

## Other

| Item | Effect |
|---|---|
| Memento Mirror | reveals things that are otherwise hidden ("reveals details that you could swear were not there before") |
| Witch's Grimoire | inscribe words in its pages. It has 3 uses, plus one for every ink it makes; ink fills from the resources the player character's attacks generate. |
| Pigeon Fossil | no gameplay effect was found ("Long live the new flesh") |
| Ratpod | starts a teleport after 2 s; the destination was not traced |

## Sources

- Item data: `FS_ItemData` assets under `/Game/Items/Consumables/` (`Duration`, `Cooldown`, `DamageMultiplier`, `RegenPerSecond` data values).
- `FS_PlayerChar`: item use, `ApplyRejuvenatingPotion`, `TryApplyRejuvPotion`, `ApplyPanacea`, `CanUsePanacea`, `ApplyWeaponXPOrb`, buff status components; `PlayerStatsAndUtils`: `CalculateHealingEffectMult`, `Calculate Full Defense Multiplier`, `Calculate Full Attack Power`.
- The `PlayerBalance` asset: `HealingHerb1/2/3HealAmount` 30/60/90, `HealingPotion1/2/3HealAmount` 50/100/200, `Iron Skin Fruit/Potion Damage Reduction` 0.1/0.25, `BerserkFruit/PotionDamageIncrease` 0.1/0.25, `RadiantFruitRadiusAdd` 1000, `MagicRotResistAmount` 0.5, `MagicRotResistDuration` 120, `HealItemIncreaseOverTime_MaxMult` 1.5, `HealItemIncreaseOverTime_HrsToMax` 5, `GrimoireInkRequirement` 100.
- Descriptions: the game's own item texts.
