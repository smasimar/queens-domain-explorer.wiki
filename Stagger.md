# Stagger

Part of [Mechanics](Mechanics): [Character Stats](Character-Stats) · [Weapon Damage](Weapon-Damage) · [Damage Types](Damage-Types) · [Resource Generation](Resource-Generation) · [Stagger](Stagger) · [Status Effects](Status-Effects)

How hits build stagger on enemies and what a stagger does. Values come from the game's Blueprint code (`EnemyBase`, `PlayerStatsAndUtils`, `DaggerChargeLogic`) and the `PlayerBalance` asset. Game version: 1.01.05 (patch of 6 November 2026).

## What a stagger does

Every enemy has a **stagger threshold** (`StaggerStacks` in its data). The player character's hits add **stagger** to the enemy. When the enemy's stagger reaches its threshold, the enemy is **staggered**:

- It stops moving and stops its attack, and plays its stagger animation (at least 1 s).
- It cannot act until the animation ends plus 0.5 s.
- Its stagger goes back to 0.

Stagger fades when the hits stop: 6 s after the last hit that added stagger, the enemy starts to lose 3 stagger at a time.

Typical thresholds: most normal enemies have 9 (Ratty Bug, Giant Spider, skeletons). Big enemies have more: the Mossy Golem and the Bone Machine have 30, and bosses such as Dagoom the Sea King and Queen Siraatsu have 50. The highest is 70.

## How much stagger a hit adds

### Main Weapons

A Main Weapon attack's stagger depends on what the attack **spends**, like [resources](Resource-Generation#resources):

stagger = (seconds of power meter × 1 + Energy Cells × 10 + special charge points × 0.25) × the attack's force

- **Attacks that use less than 66% of the power meter add no stagger** (unless the weapon sets a minimum attack strength). A full-meter attack staggers much better than quick, weak swings.
- Slow weapons (long charge time) spend more meter per swing, so a single full swing adds more stagger.
- The attack's force is set per weapon for its normal and special attacks. Most weapons do not set it, and the default cannot be read from the game files.

### Throwing Weapons

A Throwing Weapon hit adds **stagger force × recharge time × 0.2**. This is the "Stagger force" column on the [Throwing Weapon List](Throwing-Weapon-List). Heavy, slow-to-return weapons stagger the most: a Strange Stone Block (force 12, 10 s) adds 24, enough to stagger most normal enemies in one hit, while a Throwing Dagger (0.66, 5 s) adds 0.66.

## What changes stagger on the enemy

The enemy multiplies the stagger from each hit:

| Condition | Multiplier |
|---|---|
| A big hit: for every 34% of the enemy's max HP dealt in one hit | ×2 (stacks: 68% gives ×4) |
| "Bonus" hit (weakness, see [Damage Types](Damage-Types)) | ×1.5 |
| "Resisted" hit | ×0.25 |
| Enemy has Disease | ×1.5 |

- The weakness and resistance step uses the hit's label (more weak types than resistant types, or the other way round), not the averaged damage multiplier.
- Some attacks never stagger, and some ignore the weakness/resistance step.

## Tips

- Use full-power attacks: below 66% power meter a Main Weapon attack adds nothing.
- Hit weaknesses: ×1.5 stagger, against ×0.25 on resisted hits.
- Disease (Grave Knife, Grave Reaper, Sin Keeper's Spear and others) makes the enemy take ×1.5 stagger.
- Heavy Throwing Weapons such as the stone blocks stagger normal enemies in one throw.

## Sources

- `PlayerStatsAndUtils`: `CalculateBaseStaggerDamageForAttackCost`.
- `DaggerChargeLogic`: `GetDaggerDamage` (Throwing Weapon stagger).
- `EnemyBase`: `CalculateAppliedStaggers`, `TryApplyDamage`, `StartStagger`, the stagger decay loop.
- The `PlayerBalance` asset: `Stagger Power Meter Threshold` 0.66, `Stagger Power Meter Conversion` 1, `Stagger EnergyCell Conversion` 10, `Stagger WAP Conversion` 0.25, `Stagger Dagger Seconds Conversion` 0.2, `Enemy_StaggerHPPercent` 0.34, `Stagger Heavy Damage Bonus` 2, `Stagger Res More/Less Damage Mult` 1.5 / 0.25, `Stagger Disease Mult` 1.5, `Stagger Degen Removal Count` 3, `Stagger Degen Removal Time` 6.
- Enemy thresholds: `StaggerStacks` on each `EnemyData` asset.
