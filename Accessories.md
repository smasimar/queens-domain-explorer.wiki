# Accessories

What each accessory does, with the real numbers. The in-game descriptions are mostly vague; the values below come from the game's own data (each accessory's `DataTags`) and from the Blueprint code that reads them. Game version: 1.01.05 (patch of 6 November 2026).

## Summary

| Accessory | Effect |
|---|---|
| Life Charm | +10% max HP |
| Protection Charm | 10% damage reduction |
| Warding Amulet | 25% damage reduction |
| Strength Charm | +10% damage |
| Brutal Amulet | +25% damage |
| Sacred Necklace | +25% resistance to all status ailments |
| Amethyst Tear Charm | +50% Poison resistance |
| White Quartz Charm | +50% Heavy resistance |
| Garnet Oval Charm | +50% Weaken resistance |
| Tourmaline Eye Charm | +50% Disease resistance |
| Opal Star Charm | +50% Sticky resistance |
| Agate Link Charm | +50% Binding resistance |
| Jasper Tear Charm | +25% Magic Rot resistance ¹ |
| Puwema's Blessing | regenerate 3 HP per second |
| Blood Angel Pendant | heals 20% of the damage the player character deals |
| Lantern | light radius 9 m ² |
| Amulet of the White Branch | Luck +20 (drop chance ×2) |
| Silver Bangle | Throwing Weapons recharge 25% faster (time ×0.75) |
| Quick Charger | Energy Cells recharge 25% faster |
| Growth Apparatus | +25% XP |
| Wodaso's Guidance | +50% XP |
| Training Band | +50% Main Weapon XP |
| Aganmi's Necklace | +25% Poison resistance, regenerate 1 HP per second |
| House Abraon Knight's Crest | +10% max HP, +10% damage |
| House Abraon Royal Crest | 10% damage reduction, +25% resistance to all status ailments |
| Orbewa Holy Amulet | light radius 11 m ², 10% damage reduction, +25% resistance to all status ailments, +10% Magic Rot resistance ¹ |
| Crown of the Sea King | +100% Ultra charge gain |
| Extravagant Hourglass | +50% XP, +50% Main Weapon XP |
| Thief's Mask | Throwing Weapons recharge 20% faster (time ×0.8), Luck +10 (drop chance ×1.5) |
| Anima Mundi Blessing | blocks one hit completely, then recharges in 30 s |
| Akumu Amulet | +20% magic rate (Ultra charge), Energy Cells recharge 10% faster |
| Chill Amulet | +10% max HP, +2 base damage, +5% resistance to all status ailments, Luck +5, +10% attack speed, +10% magic rate, +10% healing |
| How to Tolerate Jank | the player character takes double damage, healing is doubled, Luck +5 |
| King Abraon's Crown | enemies have double HP and deal double damage, but give double XP ³ |
| Stagnation Asanawa | the player character gets no XP |
| Starvation Asanawa | all Meal bonuses are switched off |
| Preservation Asanawa | Main Weapons get no XP |
| Mask of Second Sight | with the right lens fitted, shows and dispels the magic of the four gods |
| Fossilized Fish | +15% resistance to all status ailments, Luck +25 (drop chance ×2.25) |
| Fossilized Anemone | falling into deep water or a pit puts the player character back on safe ground with no damage |
| Flying Mushroom Fossil | hold Jump in the air to fly straight up at 5 m/s, up to 20 m per charge; the charge refills in 34 s |
| Sonic Crystal Fossil | movement speed ×2 |

¹ The Jasper Tear Charm and the Orbewa Holy Amulet also carry a `MagicPoisonDegenMultiplier` value (1 and 0.5). Nothing in the game reads it: it is not in any Blueprint and not in the game executable. It has no effect.

² Light radius is set by native code. With the Lantern and the Orbewa Holy Amulet both equipped, the light radius is larger than with either one alone (tested in game). The exact rule is not known.

³ Only enemies that spawn while the player character wears the crown are affected, which is why its description says the curse "may take some time to take effect".

How these values combine with each other and with Meals, levels and weapons is on the [Character Stats](Character-Stats) page.

## Fossils

The four fossils are accessories too, but the game keeps them in a separate folder (`/Game/Artifacts/`).

- **Fossilized Fish**: `AllResistances` 0.15 and Luck 25. Its description ("fills your belly") is only flavour. The stats are about the same as 7 or 8 Fish Meals (+2% resistance and +1 Luck each).
- **Fossilized Anemone** (`ItemTags.PitImmunity`): when the player character falls into deep water or a death pit, the game skips the pit damage and puts the player character back on safe ground.
- **Flying Mushroom Fossil**: hold Jump while in the air to boost straight up at 500 units/s (5 m/s). One charge gives up to 2000 units (20 m) of height. `RechargeTime` is 34 s.
- **Sonic Crystal Fossil**: `MovementSpeedMultiplier` 2 multiplies the player character's maximum walk and run speed by 2.

## King Abraon's Crown

While the player character wears it, enemies that spawn get ×2 HP and ×2 damage and give ×2 XP when killed.

## Sources

- Accessory values: `DataTags` on each `FS_ItemData` asset under `/Game/Items/Accessories/` and `/Game/Artifacts/`.
- Formulas: `PlayerStatsAndUtils`, `FS_PlayerChar`, `StrangeMushroomLogic`, `PlayerHealthRegenCalculations`, `PlayerMathFunctions`, `DaggerChargeLogic`, `EnergyChargeLogic`, `MagicPoisonDebuffLogic`, `SpawnItemDrop` and `EnemyBase`.
- Constants: the `PlayerBalance` asset.
