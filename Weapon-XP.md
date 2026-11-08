# Weapon XP

Part of [Main Weapons](Main-Weapons): [Main Weapon List](Weapon-List) · [How Weapon Damage Works](Weapon-Damage) · [Special Attack Charges](Special-Attack-Charges) · [Weapon XP](Weapon-XP)

How Main Weapons earn XP and how to farm it. Game version: 1.01.05 (patch of 6 November 2026).

Weapon XP comes from **resources**, which your attacks generate when they hit an enemy. It does **not** come from kills, and it does **not** depend on how much damage the hit deals.

**Resources per attack** depend on what the attack spends:

| Spent on the attack | Resources |
|---|---|
| Each second of power meter | 1 |
| Each Energy Cell | 10 |
| Each weapon ability point (special attack charges) | 0.5 |

- Area-of-effect hits give half.
- **Throwing Weapons give no weapon XP.** Their hits generate resources (for Ultra charge), but the game skips weapon XP for them, and the XP does not go to your Main Weapon either.
- Each attack counts **once**, even when it hits several enemies.
- A "bonus" hit (more of its damage types are weaknesses than resistances) gives +10%; a "resisted" hit gives −10%. See [Damage Types](Damage-Types). Damage itself does not matter.
- A charged attack gives a small extra bonus.

**Weapon XP = resources × 1.5 × weapon XP multiplier.** The multiplier is 1 + the sum of `WeaponXPIncrease` from accessories: Training Band +50%, Extravagant Hourglass +50%, both +100%. The Preservation Asanawa blocks all weapon XP.

**Spirit Oil** gives the weapon in your hand 250 XP (2.5 levels) directly. Accessory multipliers do not apply to it.

## Farming weapon XP

- **The enemy does not matter.** A starting-area enemy gives the same weapon XP per hit as an endgame enemy. Killing gives nothing extra.
- **What matters is how much power meter (or Energy) you spend on hits.** With full-meter attacks, every weapon earns about 1.5 XP per second of meter spent, whatever its speed: a slow weapon spends more meter per swing but swings less often.
- **Weakness and resistance change XP by only ±10%.** Hitting a weakness is slightly better; it is not worth seeking out tough enemies for it.
- **Hitting a group does not help**, because each attack counts once. A single durable enemy that you can hit again and again without killing it works as well as anything.
- Wear the Training Band and the Extravagant Hourglass for double weapon XP, and use Spirit Oil on the weapon you want to level.

## Sources

- Weapon XP: `FS_PlayerChar` (`EnemyWasDamaged`, `Grant XP Via Resource Gen to Weapon`, `GrantXPDirectlyToWeapon`, Spirit Oil), `PlayerStatsAndUtils` (`CalculateResourceGenForAttackCost`) and the `PlayerBalance` asset (`Resource Conversion To Weapon XP` 1.5, `Weapon XP Needed Per Level` 100, `WeaponXPOrbAmount` 2.5).
