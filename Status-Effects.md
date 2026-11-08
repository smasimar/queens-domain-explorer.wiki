# Status Effects

Part of [Mechanics](Mechanics): [Character Stats](Character-Stats) · [Weapon Damage](Weapon-Damage) · [Damage Types](Damage-Types) · [Resource Generation](Resource-Generation) · [Stagger](Stagger) · [Status Effects](Status-Effects)

What each status effect does to the player character and to enemies. The short descriptions are the game's own (from its Status Effects guide); the numbers come from the Blueprint code (`FS_PlayerChar`, `EnemyBase` and the status components) and the `PlayerBalance` asset. Game version: 1.01.05 (patch of 6 November 2026).

## Summary

| Status | On the player character | On enemies |
|---|---|---|
| Poison | lose 1% of max HP per second for 60 s | the poison is dealt over 12 s; stacks |
| Heavy | slower movement, attacks, power meter and Wing dash, for 40 s | move and act at half speed |
| Weaken | take +50% damage, for 60 s | take +50% damage |
| Disease | deal −50% damage, for 60 s | deal −50% damage; take ×1.5 stagger |
| Sticky | cannot use Throwing Weapons, for 60 s | — |
| Binding | cannot use magic abilities; Ultra and charges drain, for 30 s | — |
| Paralysis | — | frozen and staggered |
| Azure Flame | burns a fire pool (see below) | burns a fire pool; stacks |
| Magic Rot | builds up; when full, drains HP fast | — |
| Wound | max HP lowered; heals back slowly | — |

"—" means no code for it was found on that side.

## On the player character

The player character's resistance to an effect is set by accessories, Fish Meals and some Main Weapons (see [Status resistance](Character-Stats#status-resistance) on the Character Stats page). With resistance R (0–100%):

- At **100% the player character is immune**: the effect is not applied.
- Below 100%, the effect is **weakened by R** and, for Heavy, Weaken, Sticky and Disease, it also **lasts (1 − R) as long**.

The durations below are at 0% resistance.

- **Poison** ("slowly drains life points"): the player character loses 1% of max HP every second, for 60 s. Damage per tick × (1 − R).
- **Heavy** ("slows movement and power meter regeneration"), 40 s:
  - walk speed ×0.7,
  - attack speed and power meter speed −20%,
  - Wing dash distance ×0.7,
  - Energy Cells recharge 20% slower.
  - Resistance scales the slow-downs.
- **Weaken** ("increases damage taken"), 60 s: the player character takes +50% damage, scaled by (1 − R).
- **Disease** ("decreases damage dealt"), 60 s: the player character's attack power ×0.5, scaled by resistance (at 50% resistance, ×0.75).
- **Sticky** ("prevents the use of throwing weapons"), 60 s: the player character cannot throw. It wears off 1 / (1 − R) times faster. A new Sticky hit restarts the timer. Idinti Soap cures it.
- **Binding** ("prevents the use of magic abilities"), 30 s: Ultra charge drains at 1 per second × (1 − R), Main Weapons that [charge over time](Resource-Generation#special-attack-charges) lose points instead, Energy Cells recharge slower and the player character's hits generate half the resources. Cleansing Flower cures it.
- **Azure Flame** ("drains life points as it burns"): fire goes into a pool; every 0.5 s the player character takes 25% of the pool (at least 1). More fire adds to the pool. The pool is saved with the game.
- **Magic Rot** ("accumulates slowly and rapidly drains life points"): rot builds up from rot surfaces and attacks and slowly drains away (0.05 per second). Rot resistance (Jasper Tear Charm, Orbewa Holy Amulet) multiplies incoming rot by (1 − R). When the build-up is full, the player character loses 2% of max HP per tick until it drains.
- **Wound**: lowers the player character's max HP by the wound amount (for example 20% wound = 80% max HP). Wounds add up. 2 s after the last wound, it heals back at 1% of max HP per second.

## On enemies

- **Poison** and **Azure Flame** both stack; how much they deal and how is on the [Damage Types](Damage-Types) page.
- **Heavy**: the enemy moves and acts at half speed.
- **Weaken**: the enemy takes ×1.5 damage.
- **Disease**: the enemy deals half damage to the player character, and takes ×1.5 [stagger](Stagger). Its duration is multiplied by the enemy's disease level (×1.25 weak, ×0.5 resistant, immune enemies get none).
- **Paralysis**: the enemy is staggered and frozen in place for the duration.
- **Durations add up on enemies.** A new Heavy, Weaken, Disease or Paralysis hit adds its duration to what is left.
- Fire-immune enemies get no Azure Flame; poison-immune enemies get no Poison.

## Sources

- The game's own text: `guide_status_00_desc`, `item_cure_sticky_*`, `item_cure_binding_*`.
- `EnemyBase`: `TryApplyDamage`, `ApplyHeavy`, `ApplyWeaken`, `ApplyDisease`, `Paralyze`, `Recalculate Local Time Dilation`.
- `FS_PlayerChar`: status timers, `TickSticky`, `Prepare To Fire Dagger`, `Update Binding Ultra Degen`, `Calculate Full Defense Multiplier` and `Calculate Full Attack Power` (in `PlayerStatsAndUtils`).
- Components: `MagicFireEffectLogic`, `MagicPoisonDebuffLogic`, `WoundLogic`, `WeaponScriptBase` (Binding charge drain), `EnergyChargeLogic`.
- The `PlayerBalance` asset: durations, `HeavyMovementSpeedMult` 0.7, `HeavyPowerMeterSpeedIncrease` −0.2, `HeavyFlyingSwordDistMult` 0.7, `WeakenDamageReduction` −0.5, `DiseaseAttackPowerMultiplier` 0.5, `PoisonDamagHP%` 0.01, `MagicPoisonHP%PerTick` 0.02, `WoundRegenDelay` 2, `WoundRegenRate` 0.01, `Enemy_HeavyEffectTimeScale` 0.5, `EnemyWeakenDamageReduction` −0.5, `EnemyDiseaseAttackPowerMultiplier` 0.5.
