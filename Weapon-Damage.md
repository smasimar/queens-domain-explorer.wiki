# Weapon Damage

Part of [Mechanics](Mechanics): [Character Stats](Character-Stats) · [Weapon Damage](Weapon-Damage) · [Damage Types](Damage-Types) · [Resource Generation](Resource-Generation) · [Stagger](Stagger) · [Status Effects](Status-Effects)

How Main Weapon and Throwing Weapon damage works: Power, levels, upgrades, speed, charges and recharge. Game version: 1.01.05 (patch of 6 November 2026).

## Main Weapons

- **Power** on the weapon screen is the weapon's damage multiplier × 10. Power 10 means the weapon hits for 1.0 × the player character's attack power; Power 14 means 1.4 ×. Attack power is shown on the status screen (base 10, +0.75 per level, +0.75 per Meat Meal, then accessory bonuses; see [Character Stats](Character-Stats)).
- **Special** is the same multiplier for the weapon's special (secondary) attack.
- **Weapon level** adds **+3% Power per level**, shown as "+X%" next to Power. Level 1 gives +0%, level 2 gives +3%, and so on to +24% at level 9. At **MAX** (level 10) the bonus is **+30%**. Weapons with a different maximum level get 3% × their maximum at MAX (for example +75% for the level-25 guest weapons).
- Weapons need **100 weapon XP per level**. How weapons earn XP is on the [Weapon XP](Resource-Generation#weapon-xp) page.
- **Upgrading** (Ossi's upgrade machine) replaces both multipliers with the **Upgraded** values. After the upgrade the weapon level no longer adds anything. To upgrade a weapon, these are necessary:
  1. the weapon at MAX level,
  2. its Data Module brought to Ossi (see the [Main Weapon List](Weapon-List)), and
  3. Coins: Holy 8, Magic 7, Ancient 6, Dark 7, High Tech 9, Siraatsu's 7, Common 5, Otherworldly 9, House Abraon 7, Mundane 5.
- **Speed** on the weapon screen is the time to fill the power meter (charge time). The screen shows the label nearest to it: 2 s Very Fast, 2.5 s Fast, 3 s Average, 4 s Slow, 6 s Very Slow, 7 s Extremely Slow.
- **Damage type** is the type the weapon screen shows. How damage types, enemy resistances, Poison and Azure Fire work is on the [Damage Types](Damage-Types) page.
- Weapons that do not set a value use the game's default: Power 10, speed 3 s (Average), damage type Slash, maximum level 10. The Power and speed defaults are confirmed in game (Ancient Short Sword: Power 10, Average).
- **Evolution**: some weapons turn into another weapon, and two turn into an item (Jar Club, Trident). The [Main Weapon List](Weapon-List) names the result; each weapon's own script decides when it happens.

## Throwing Weapons

### Damage

- **Damage = the player character's attack power × the weapon's damage multiplier.** Attack power is the same value Main Weapons use (base 10, +0.75 per level, +0.75 per Meat Meal, then accessory, Disease and Berserk effects; see [Character Stats](Character-Stats)).
- The Main Weapon in hand does not change Throwing Weapon damage, and Throwing Weapons have no levels or upgrades.
- Damage types and enemy resistances work as on the [Damage Types](Damage-Types) page. Some Throwing Weapons convert their damage: the Poisoned Dirk turns all of it into Poison (× 1.6) and Wodaso's Power Cube turns all of it into Azure Fire (× 1.2).

### Charges and recharge

- **The player character can throw as many at once as are owned.** Each copy of a Throwing Weapon in the inventory is one charge.
- **Thrown weapons return one at a time.** Each charge takes the weapon's recharge time; the next one starts when the previous one is back. Refilling from empty takes recharge time × number of copies.
- **Recharge time = base × recharge multipliers ÷ magic rate.**
  - The multipliers are the product of every equipped `DaggerChargeTimeMult`: Silver Bangle 0.75 and Thief's Mask 0.8, both 0.6.
  - Magic rate also speeds it up: Akumu Amulet +20%, Chill Amulet +10%, Zerkhander and Starlight Blade while held, and Lobster Meals.
- The **Speed** label on the item screen is set per weapon in its data (Instant, Fast, Average, Slow, Very Slow). The table on the [Throwing Weapon List](Throwing-Weapon-List) also gives the real recharge time.

### The Dagger Belt

The player character needs the **Dagger Belt** to equip Throwing Weapons ("The Dagger Belt is required to equip Throwing Weapons"). Two do not need it: the Ring of Fire and the Vineshroom.

## Sources

- Formulas: `PlayerStatsAndUtils` (`GetWeaponPrimaryAttackPower`, `GetWeaponLevelAttackPowerMult`, `IsWeaponFullyLevelled`, `GetWeaponUpgradeCost`), the weapon screen (`WeaponStats`), the upgrade machine (`WeaponUpgradeEntry`) and `WeaponScriptBase`.
- Constants: the `PlayerBalance` asset (speed thresholds, upgrade costs).
- `DaggerChargeLogic`: charges, recharge, `GetRechargeTimeMult`, `GetDaggerDamage`.
- `FS_PlayerChar` (`EnemyWasDamaged`, `Grant XP Via Resource Gen to Weapon`) and `WeaponScriptBase` (`ResourcesGenerated`).
- The game's own text: `nodaggerbelt_tw_message`, `key_daggers_unlock_desc`.
