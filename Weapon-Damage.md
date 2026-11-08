# How Weapon Damage Works

Part of [Main Weapons](Main-Weapons): [Main Weapon List](Weapon-List) · [How Weapon Damage Works](Weapon-Damage) · [Special Attack Charges](Special-Attack-Charges) · [Weapon XP](Weapon-XP)

How Main Weapon damage, levels, upgrades and speed work. Game version: 1.01.05 (patch of 6 November 2026).

- **Power** on the weapon screen is the weapon's damage multiplier × 10. Power 10 means the weapon hits for 1.0 × your attack power; Power 14 means 1.4 ×. Your attack power is shown on the status screen (base 10, +0.75 per level, +0.75 per Meat Meal, then accessory bonuses; see [Accessories](Accessories)).
- **Special** is the same multiplier for the weapon's special (secondary) attack.
- **Weapon level** adds **+3% Power per level**, shown as "+X%" next to Power. Level 1 gives +0%, level 2 gives +3%, and so on to +24% at level 9. At **MAX** (level 10) the bonus is **+30%**. Weapons with a different maximum level get 3% × their maximum at MAX (for example +75% for the level-25 guest weapons).
- Weapons need **100 weapon XP per level**. How weapons earn XP is on the [Weapon XP](Weapon-XP) page.
- **Upgrading** (Ossi's upgrade machine) replaces both multipliers with the **Upgraded** values. After the upgrade the weapon level no longer adds anything. To upgrade a weapon you need:
  1. the weapon at MAX level,
  2. its Data Module brought to Ossi (see the [Main Weapon List](Weapon-List)), and
  3. Coins: Holy 8, Magic 7, Ancient 6, Dark 7, High Tech 9, Siraatsu's 7, Common 5, Otherworldly 9, House Abraon 7, Mundane 5.
- **Speed** on the weapon screen is the time to fill the power meter (charge time). The screen shows the label nearest to it: 2 s Very Fast, 2.5 s Fast, 3 s Average, 4 s Slow, 6 s Very Slow, 7 s Extremely Slow.
- **Damage type** is the type the weapon screen shows. How damage types, enemy resistances, Poison and Azure Fire work is on the [Damage Types](Damage-Types) page.
- Weapons that do not set a value use the game's default: Power 10, speed 3 s (Average), damage type Slash, maximum level 10. The Power and speed defaults are confirmed in game (Ancient Short Sword: Power 10, Average).
- **Evolution**: some weapons turn into another weapon, and two turn into an item (Jar Club, Trident). The [Main Weapon List](Weapon-List) names the result; each weapon's own script decides when it happens.

## Sources

- Formulas: `PlayerStatsAndUtils` (`GetWeaponPrimaryAttackPower`, `GetWeaponLevelAttackPowerMult`, `IsWeaponFullyLevelled`, `GetWeaponUpgradeCost`), the weapon screen (`WeaponStats`), the upgrade machine (`WeaponUpgradeEntry`) and `WeaponScriptBase`.
- Constants: the `PlayerBalance` asset (speed thresholds, upgrade costs).
