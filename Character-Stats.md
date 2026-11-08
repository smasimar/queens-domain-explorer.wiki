# Character Stats

Part of [Mechanics](Mechanics): [Character Stats](Character-Stats) · [Weapon Damage](Weapon-Damage) · [Damage Types](Damage-Types) · [Resource Generation](Resource-Generation) · [Stagger](Stagger) · [Status Effects](Status-Effects)

How the player character's stats are calculated: attack power, damage reduction, max HP, healing, status resistance, Luck, recharge, Ultra and XP, and how bonuses from accessories, Meals and levels combine. What each accessory gives is on the [Accessories](Accessories) page. Game version: 1.01.05 (patch of 6 November 2026).

Most values from all equipped accessories are **added together** before they are used (the game's `GetSimpleSumStat`). Two of them multiply instead: damage reduction and Throwing Weapon recharge time.

## Damage and defense

- **Damage bonuses add up** (`DamageMultiplier`: Strength Charm 1.1, Brutal Amulet 1.25, Knight's Crest 1.1). The equipment multiplier is 1 + the sum of the bonuses: Strength Charm and Brutal Amulet together give ×1.35, not ×1.375. Tested in game: attack power 101 → 111 with Strength, 126 with Brutal, 137 with both.
- Attack power = base power × equipment multiplier × Disease and Berserk effects.
- **Base power** = 10 + 0.75 per level + 0.75 per Meat Meal + `BaseDamageIncrease` (Chill Amulet +2).
- **Damage reductions multiply** (`DamageReductionPercent`: Protection Charm 0.10, Warding Amulet 0.25, Royal Crest 0.10, Orbewa Holy Amulet 0.10). Each one multiplies the damage the player character takes by (1 − value): Protection Charm and Warding Amulet together give 1 − 0.90 × 0.75 = 32.5%, not 35%. Tested in game: the status screen shows 32% Damage Res.
- **Total damage taken** = incoming damage × defense multiplier, where the defense multiplier = equipment × Weaken × Iron Skin, **but never below 0.25**. Damage reduction is capped at 75%.
- **How to Tolerate Jank** multiplies damage taken by (1 + 1) = 2 after defense.
- **Anima Mundi Blessing** cancels one hit completely, then needs 30 seconds to come back.

## Health

- **Max HP** = (100 + 4 per level + 4 per Chicken Meal) × (1 + sum of `HPIncreasePercent`). Life Charm, Knight's Crest and Chill Amulet each add 0.10.
- **Regeneration** = (sum of `RegenPerSecond` + the Main Weapon's own regen) × healing multiplier, applied once per second. Puwema's Blessing gives 3, Aganmi's Necklace gives 1.
- **Healing multiplier** = (1 + 0.1 per Pizza Meal) × a bonus that grows with time since the last rest × (1 + sum of `HealingEffectIncrease`). Chill Amulet adds 0.10; How to Tolerate Jank adds 1 (double healing).
- **Life steal** (Blood Angel Pendant): each hit the player character deals heals the player character for damage × 0.20. Damage-over-time ticks do not heal.

## Status resistance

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

## Luck and drops

- Luck from all accessories is added (Fossilized Fish 25, White Branch 20, Thief's Mask 10, Chill Amulet 5, Jank 5), plus Luck from Fish Meals.
- Drop chance bonus = Luck ÷ 100 × 5. The drop roll uses a multiplier of 1 + that bonus, so Luck 20 doubles the drop chance and Luck 10 makes it ×1.5. How drops roll, and where to farm: [Farming](Farming).

## Recharge and Ultra

- **Throwing Weapon recharge time** = the product of every equipped `DaggerChargeTimeMult`. This one multiplies: Silver Bangle (0.75) and Thief's Mask (0.8) together give 0.6, which means 40% faster.
- **Energy Cell recharge speed** = base rate × (1 + sum of `GunChargeRateIncrease`) × attack speed. Quick Charger adds 0.25 and Akumu Amulet adds 0.10. Base recharge time is 20 s per cell.
- **Ultra charge gained** from attacks and resources = amount × magic rate × (1 + sum of `UltraChargeRateIncrease`). Crown of the Sea King adds 1, which doubles it.
- **Magic rate** = (1 + sum of `MagicRate`) × the Lobster Meal bonus × (1 + the Main Weapon's bonus). Akumu Amulet adds 0.20 and Chill Amulet adds 0.10.
- **Attack speed** = (1 + sum of `AttackSpeedBonus`) × the Clam Meal bonus. Chill Amulet adds 0.10.

## Experience

- **XP** multiplier = (1 + sum of `XPIncrease`) × (1 + the Main Weapon's XP bonus). Accessories add up: Wodaso's Guidance and the Growth Apparatus together give +75%.
- **Main Weapon XP** multiplier = 1 + sum of `WeaponXPIncrease` (Training Band and Extravagant Hourglass 0.50 each).
- **Stagnation Asanawa** and **Preservation Asanawa** block XP and Main Weapon XP completely.
- **Starvation Asanawa** makes the game ignore every Meal the player character has eaten: Chicken (max HP), Meat (damage), Clam (attack speed), Lobster (magic rate), Fish (resistances, Luck) and Pizza (healing).

## Sources

- Accessory values: see the [Accessories](Accessories) page.
- Formulas: `PlayerStatsAndUtils`, `FS_PlayerChar`, `StrangeMushroomLogic`, `PlayerHealthRegenCalculations`, `PlayerMathFunctions`, `DaggerChargeLogic`, `EnergyChargeLogic`, `MagicPoisonDebuffLogic`, `SpawnItemDrop` and `EnemyBase`.
- Constants: the `PlayerBalance` asset.
