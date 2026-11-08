# Damage Types

How damage types, enemy resistances, Poison and Azure Fire work. This applies to Main Weapons and Throwing Weapons alike. Values come from the game's own Blueprint code (`EnemyBase`, `DamageUtils`) and the `PlayerBalance` asset. Game version: 1.01.05 (patch of 6 November 2026).

## Physical damage types

Every hit carries one or more damage types: **Slash**, **Pierce**, **Impact** (Blunt in the game files) and **Absolute**.

Each enemy has a level for Slash, Pierce and Impact:

| Enemy's level | Damage multiplier |
|---|---|
| Normal | ×1.0 |
| Weak | ×1.25 |
| Resistant | ×0.5 |
| Immune | ×0 |

**Absolute** always counts as ×1.0: it ignores resistances and weaknesses.

### Hits with more than one type

The game takes one multiplier for each damage type on the hit and uses their **average**. It is never the better one or the worse one.

Example for a hit that is Pierce and Slash:

| Enemy | Multiplier |
|---|---|
| Weak to both | ×1.25 |
| Weak to Pierce, normal Slash | (1.25 + 1) ÷ 2 = ×1.125 |
| Weak to Pierce, resists Slash | (1.25 + 0.5) ÷ 2 = ×0.875 |
| Immune to Slash, normal Pierce | (0 + 1) ÷ 2 = ×0.5 |
| Immune to both | ×0 (immune) |

So:

- A second damage type turns an immunity into half damage.
- The full ×1.25 needs every type on the hit to be a weakness. One weak type and one normal type give ×1.125.
- Absolute mixed with other types counts as a ×1.0 in the average.

### "And" and "Or" weapons

The weapon screen shows the damage type:

- **"A + B"** (for example Pierce + Slash): every hit carries both types, so every hit uses the average.
- **"A or B"** (for example Pierce or Slash): different attacks use different types. The Engraved Halberd hits with Slash on normal attacks and with Pierce on its special attack. Each attack uses only its own type.

### Hit labels and resource gain

Each hit is also labelled by counting its types: if more of them are weaknesses than resistances, it is a **bonus** hit (+10% resource gain); if more are resistances, it is a **resisted** hit (−10% resource gain). With equal counts there is no label, even when the average multiplier is below 1. This only changes resource gain, not damage.

## Azure Fire (Magic Fire)

Weapons with Azure Fire convert part of each hit into fire (the "X% of damage as Magic Fire" notes on the [Main Weapons](Main-Weapons) page). For a hit of damage D with X converted:

- The direct hit becomes D × (1 − X) + X. At 100% conversion the direct hit deals 1.
- The fire gets D × 1.2 × X.

On the enemy:

- The fire amount is multiplied by the enemy's fire level (×1, ×1.25, ×0.5). Fire-immune enemies get no fire at all.
- The fire goes into a **fire pool** on the enemy. Every 0.5 s the enemy takes 25% of the pool as damage (at least 1, and never more than what is left), and that amount leaves the pool. The fire ends when less than 0.05 is left.

**Azure Fire stacks.** Every new hit adds its fire to the same pool. A bigger pool burns faster (25% of a bigger number), and the total fire damage is the sum of everything you added. Most of a pool burns in the first few seconds: after 2 s about 68% is gone, after 4 s about 90%; the rest burns at 1 per tick.

Example: three hits that each add 20 fire make a pool of 60. The next ticks deal 15, 11.3, 8.4, 6.3, … for 60 damage in total.

## Poison

Weapons with Poison convert part of each hit into poison (the "X% of damage as Poison" notes). For a hit of damage D with X converted:

- The direct hit becomes D × (1 − X).
- The poison gets D × 1.6 × X. Some weapons add poison on top of the hit instead; that poison is also × 1.6.

On the enemy:

- The poison amount is multiplied by the enemy's poison level (×1, ×1.25, ×0.5, ×0 for immune).
- The poison is then dealt as damage over **12 ticks**.

**Whether Poison stacks is not known yet.** The game hands the poison to native code (`ApplyPoisonInternal`), which cannot be read from the game files. It may add to the remaining poison or restart it.

## Damage over time and resistances

Fire and poison ticks are damage-over-time hits with no physical type, so Slash, Pierce and Impact resistances do not change them. Their only resistance step is the fire or poison level when they are applied. Life steal does not heal from these ticks.

For Poison and Magic Rot on the player, see Status resistance on the [Accessories](Accessories) page.

## Sources

- `EnemyBase`: `DetermineTakenDamageMultiplier`, `TryApplyDamage`, `ApplyMagicFire`, `TickMagicFire`, `Directly Apply Poison`, `GetPoisonResistance`.
- `DamageUtils`: `ConvertDamageToMagicFire`, `ConvertDamageToPoison`, `ApplyPoisonToDamage`.
- `FS_PlayerChar`: `EnemyWasDamaged` (resource gain).
- The `PlayerBalance` asset: `Enemy_*DamageMultiplier`, `MagicFireDamageMult` 1.2, `MagicFireDamage%PerTick` 0.25, `MagicFireDamageMinPerTick` 1, `PoisonDamageMult` 1.6, `PoisonDamageTickCount` 12, `CriticalHit_Resgen_Mult` and `ResistedHit_Resgen_Mult` (±0.1).
