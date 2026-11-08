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

## How the stats work

Most values from all equipped accessories are **added together** before they are used (the game's `GetSimpleSumStat`). Two of them multiply instead: damage reduction and Throwing Weapon recharge time.

### Damage and defense

- **Damage bonuses add up** (`DamageMultiplier`: Strength Charm 1.1, Brutal Amulet 1.25, Knight's Crest 1.1). The equipment multiplier is 1 + the sum of the bonuses: Strength Charm and Brutal Amulet together give ×1.35, not ×1.375. Tested in game: attack power 101 → 111 with Strength, 126 with Brutal, 137 with both.
- Attack power = base power × equipment multiplier × Disease and Berserk effects.
- **Base power** = 10 + 0.75 per level + 0.75 per Meat Meal + `BaseDamageIncrease` (Chill Amulet +2).
- **Damage reductions multiply** (`DamageReductionPercent`: Protection Charm 0.10, Warding Amulet 0.25, Royal Crest 0.10, Orbewa Holy Amulet 0.10). Each one multiplies the damage the player character takes by (1 − value): Protection Charm and Warding Amulet together give 1 − 0.90 × 0.75 = 32.5%, not 35%. Tested in game: the status screen shows 32% Damage Res.
- **Total damage taken** = incoming damage × defense multiplier, where the defense multiplier = equipment × Weaken × Iron Skin, **but never below 0.25**. Damage reduction is capped at 75%.
- **How to Tolerate Jank** multiplies damage taken by (1 + 1) = 2 after defense.
- **Anima Mundi Blessing** cancels one hit completely, then needs 30 seconds to come back.

### Health

- **Max HP** = (100 + 4 per level + 4 per Chicken Meal) × (1 + sum of `HPIncreasePercent`). Life Charm, Knight's Crest and Chill Amulet each add 0.10.
- **Regeneration** = (sum of `RegenPerSecond` + the Main Weapon's own regen) × healing multiplier, applied once per second. Puwema's Blessing gives 3, Aganmi's Necklace gives 1.
- **Healing multiplier** = (1 + 0.1 per Pizza Meal) × a bonus that grows with time since the last rest × (1 + sum of `HealingEffectIncrease`). Chill Amulet adds 0.10; How to Tolerate Jank adds 1 (double healing).
- **Life steal** (Blood Angel Pendant): each hit the player character deals heals the player character for damage × 0.20. Damage-over-time ticks do not heal.

### Status resistance

What each status effect does is on the [Status Effects](Status-Effects) page.

Each ailment's resistance = its own value + `AllResistances`, clamped to 0–100%, then multiplied by (1 + the Main Weapon's bonus for that ailment, if any).

- **At 100% the player character is immune**: the game does not apply an ailment if its resistance is 100%.
- **Below 100%, resistance R weakens the ailment by R**:
  - Poison: damage per tick × (1 − R).
  - Weaken: the extra damage the player character takes is scaled by (1 − R).
  - Disease: the attack power loss is scaled by (1 − R).
  - Heavy: the attack and charge speed loss and the movement slow-down are scaled by (1 − R).
  - Sticky: wears off 1 / (1 − R) times faster, so it lasts (1 − R) as long.
  - Binding: Ultra charge drains (1 − R) as fast.
- `AllResistances` (Sacred Necklace and Royal Crest 0.25, Orbewa Holy Amulet 0.25, Chill Amulet 0.05) applies to the six ailments above. It does **not** apply to Magic Rot.
- **Magic Rot** has its own resistance (`MagicPoisonResistance`: Jasper Tear 0.25, Orbewa Holy Amulet 0.10). Incoming rot build-up is multiplied by (1 − R).

### Luck and drops

- Luck from all accessories is added (Fossilized Fish 25, White Branch 20, Thief's Mask 10, Chill Amulet 5, Jank 5), plus Luck from Fish Meals.
- Drop chance bonus = Luck ÷ 100 × 5. The drop roll uses a multiplier of 1 + that bonus, so Luck 20 doubles the drop chance and Luck 10 makes it ×1.5.

### Recharge and Ultra

- **Throwing Weapon recharge time** = the product of every equipped `DaggerChargeTimeMult`. This one multiplies: Silver Bangle (0.75) and Thief's Mask (0.8) together give 0.6, which means 40% faster.
- **Energy Cell recharge speed** = base rate × (1 + sum of `GunChargeRateIncrease`) × attack speed. Quick Charger adds 0.25 and Akumu Amulet adds 0.10. Base recharge time is 20 s per cell.
- **Ultra charge gained** from attacks and resources = amount × magic rate × (1 + sum of `UltraChargeRateIncrease`). Crown of the Sea King adds 1, which doubles it.
- **Magic rate** = (1 + sum of `MagicRate`) × the Lobster Meal bonus × (1 + the Main Weapon's bonus). Akumu Amulet adds 0.20 and Chill Amulet adds 0.10.
- **Attack speed** = (1 + sum of `AttackSpeedBonus`) × the Clam Meal bonus. Chill Amulet adds 0.10.

### Experience

- **XP** multiplier = (1 + sum of `XPIncrease`) × (1 + the Main Weapon's XP bonus). Accessories add up: Wodaso's Guidance and the Growth Apparatus together give +75%.
- **Main Weapon XP** multiplier = 1 + sum of `WeaponXPIncrease` (Training Band and Extravagant Hourglass 0.50 each).
- **Stagnation Asanawa** and **Preservation Asanawa** block XP and Main Weapon XP completely.
- **Starvation Asanawa** makes the game ignore every Meal the player character has eaten: Chicken (max HP), Meat (damage), Clam (attack speed), Lobster (magic rate), Fish (resistances, Luck) and Pizza (healing).

### Fossils

The four fossils are accessories too, but the game keeps them in a separate folder (`/Game/Artifacts/`).

- **Fossilized Fish**: `AllResistances` 0.15 and Luck 25. Its description ("fills your belly") is only flavour. The stats are about the same as 7 or 8 Fish Meals (+2% resistance and +1 Luck each).
- **Fossilized Anemone** (`ItemTags.PitImmunity`): when the player character falls into deep water or a death pit, the game skips the pit damage and puts the player character back on safe ground.
- **Flying Mushroom Fossil**: hold Jump while in the air to boost straight up at 500 units/s (5 m/s). One charge gives up to 2000 units (20 m) of height. `RechargeTime` is 34 s.
- **Sonic Crystal Fossil**: `MovementSpeedMultiplier` 2 multiplies the player character's maximum walk and run speed by 2.

### King Abraon's Crown

While the player character wears it, enemies that spawn get ×2 HP and ×2 damage and give ×2 XP when killed.

## Sources

- Accessory values: `DataTags` on each `FS_ItemData` asset under `/Game/Items/Accessories/` and `/Game/Artifacts/`.
- Formulas: `PlayerStatsAndUtils`, `FS_PlayerChar`, `StrangeMushroomLogic`, `PlayerHealthRegenCalculations`, `PlayerMathFunctions`, `DaggerChargeLogic`, `EnergyChargeLogic`, `MagicPoisonDebuffLogic`, `SpawnItemDrop` and `EnemyBase`.
- Constants: the `PlayerBalance` asset.
