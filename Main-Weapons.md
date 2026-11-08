# Main Weapons

The real numbers behind every Main Weapon. Values come from each weapon's stats asset (`FS_WeaponStats`) and from the Blueprint code that uses them. Game version: 1.01.05 (patch of 6 November 2026).

## How weapon damage works

- **Power** on the weapon screen is the weapon's damage multiplier × 10. Power 10 means the weapon hits for 1.0 × your attack power; Power 14 means 1.4 ×. Your attack power is shown on the status screen (base 10, +0.75 per level, +0.75 per Meat Meal, then accessory bonuses; see [Accessories](Accessories)).
- **Special** is the same multiplier for the weapon's special (secondary) attack.
- **Weapon level** adds **+3% Power per level**, shown as "+X%" next to Power. Level 1 gives +0%, level 2 gives +3%, and so on to +24% at level 9. At **MAX** (level 10) the bonus is **+30%**. Weapons with a different maximum level get 3% × their maximum at MAX (for example +75% for the level-25 guest weapons).
- Weapons need **100 weapon XP per level**. How weapons earn XP is under [Weapon XP](#weapon-xp) below.
- **Upgrading** (Ossi's upgrade machine) replaces both multipliers with the **Upgraded** values. After the upgrade the weapon level no longer adds anything. To upgrade a weapon you need:
  1. the weapon at MAX level,
  2. its Data Module brought to Ossi (see the table), and
  3. Coins: Holy 8, Magic 7, Ancient 6, Dark 7, High Tech 9, Siraatsu's 7, Common 5, Otherworldly 9, House Abraon 7, Mundane 5.
- **Speed** on the weapon screen is the time to fill the power meter (charge time). The screen shows the label nearest to it: 2 s Very Fast, 2.5 s Fast, 3 s Average, 4 s Slow, 6 s Very Slow, 7 s Extremely Slow.
- **Damage type** is the type the weapon screen shows. How damage types, enemy resistances, Poison and Azure Fire work is on the [Damage Types](Damage-Types) page.
- Weapons that do not set a value use the game's default: Power 10, speed 3 s (Average), damage type Slash, maximum level 10. The Power and speed defaults are confirmed in game (Ancient Short Sword: Power 10, Average).
- **Evolution**: some weapons turn into another weapon, and two turn into an item (Jar Club, Trident). The table names the result; each weapon's own script decides when it happens.

## Weapon XP

Weapon XP comes from **resources**, which your attacks generate when they hit an enemy. It does **not** come from kills, and it does **not** depend on how much damage the hit deals.

**Resources per attack** depend on what the attack spends:

| Spent on the attack | Resources |
|---|---|
| Each second of power meter | 1 |
| Each Energy Cell | 10 |
| Each second of Throwing Weapon recharge | 0.1 |
| Each weapon ability point (special attack charges) | 0.5 |

- Area-of-effect hits give half.
- Each attack counts **once**, even when it hits several enemies.
- A "bonus" hit (more of its damage types are weaknesses than resistances) gives +10%; a "resisted" hit gives −10%. See [Damage Types](Damage-Types). Damage itself does not matter.
- A charged attack gives a small extra bonus.

**Weapon XP = resources × 1.5 × weapon XP multiplier.** The multiplier is 1 + the sum of `WeaponXPIncrease` from accessories: Training Band +50%, Extravagant Hourglass +50%, both +100%. The Preservation Asanawa blocks all weapon XP.

**Spirit Oil** gives the weapon in your hand 250 XP (2.5 levels) directly. Accessory multipliers do not apply to it.

### Farming weapon XP

- **The enemy does not matter.** A starting-area enemy gives the same weapon XP per hit as an endgame enemy. Killing gives nothing extra.
- **What matters is how much power meter (or Energy) you spend on hits.** With full-meter attacks, every weapon earns about 1.5 XP per second of meter spent, whatever its speed: a slow weapon spends more meter per swing but swings less often.
- **Weakness and resistance change XP by only ±10%.** Hitting a weakness is slightly better; it is not worth seeking out tough enemies for it.
- **Hitting a group does not help**, because each attack counts once. A single durable enemy that you can hit again and again without killing it works as well as anything.
- Wear the Training Band and the Extravagant Hourglass for double weapon XP, and use Spirit Oil on the weapon you want to level.

## Weapons

In inventory order. "Power at MAX" is Power with the full level bonus. "—" in the upgrade columns means the weapon cannot be upgraded.

| Weapon | Power | Power at MAX | Special | Upgraded (Power / Special) | Data Module | Speed (charge time) | Damage type | Notes |
|---|---|---|---|---|---|---|---|---|
| Nyx Thorn Blade | 999 | 999 | 990 | — | — | Very Fast (2 s) | Absolute | level does not change damage |
| Pandora Blade | 5 | 20 | 5 | — | — | Average (3 s) | Slash | max level 100 |
| Holy Sword Endu | 10 | 13 | 11.5 | — | — | Average (3 s) | Slash | evolves into Soul Bound Endu |
| Soul Bound Endu | 13 | 16.9 | 15 | — | — | Average (3 s) | Slash | projectile deals 30% damage |
| True Holy Sword Akunra | 17 | 22.1 | 19.6 | — | — | Average (3 s) | Slash or Absolute | projectile deals 30% damage |
| Okbujo's Judgement | 15 | 19.5 | 27 | — | — | Fast (2.5 s) | Slash or Magic Fire | 3 charges; leaves a flame trail (5 s); 50% of damage as Magic Fire |
| Rusted Short Sword | 7 | 9.1 | 8 | — | — | Average (3 s) | Slash | evolves into Sipeha's Twisted Heart |
| Ancient Short Sword | 10 | 13 | 11 | 16 / 17.1 | Mundane | Average (3 s) | Slash |  |
| Rusted Spear | 5 | 6.5 | 5.8 | — | — | Fast (2.5 s) | Pierce | evolves into Jigeki's Serpent Thrust |
| Common Spear | 8 | 10.4 | 8.8 | 13 / 13.6 | Mundane | Fast (2.5 s) | Pierce |  |
| Wooden Club | 10 | 13 | 11 | — | — | Slow (4 s) | Impact | evolves into Puwema's Blessed Orb |
| Hard Wooden Club | 14 | 18.2 | 16 | 22 / 25 | Mundane | Slow (4 s) | Impact |  |
| Rusted Leaf Blade | 6 | 7.8 | 8 | — | — | Fast (2.5 s) | Pierce + Slash | evolves into Puwema's Wind Dancer |
| Gilded Leaf Blade | 9 | 11.7 | 10* | 14 / 15.5 | Mundane | Fast (2.5 s) | Pierce + Slash |  |
| Rusted Great Morning Star | 10 | 13 | 8 | — | — | Slow (4.5 s) | Pierce + Impact | evolves into Jigeki's Rot |
| Bronze Great Morning Star | 15 | 19.5 | 13 | 23 / 21 | Mundane | Slow (4.5 s) | Pierce + Impact |  |
| Rusted Greatsword | 9 | 11.7 | 5 | — | — | Slow (4 s) | Slash | evolves into Wodaso's Holy Lightning |
| Scaled Greatsword | 14 | 18.2 | 7.5 | 22 / 23.9 | Mundane | Slow (4 s) | Slash |  |
| Rusted Longhammer | 8 | 10.4 | 8 | — | — | Slow (4 s) | Impact | evolves into Sipeha's Void Maul |
| Silver Longhammer | 12 | 15.6 | 13 | 20 / 21 | Mundane | Slow (4 s) | Impact |  |
| Rusted Greataxe | 8 | 10.4 | 8 | — | — | Average (3.5 s) | Slash + Impact | evolves into Okbujo's Silver Garden |
| Black Steel Greataxe | 11 | 14.3 | 12.1 | 18 / 18.8 | Mundane | Average (3.5 s) | Slash + Impact |  |
| Jar Club | 10 | 11.5 | 11 | — | — | Slow (4 s) | Impact | max level 5; at MAX the jar breaks and leaves the Symbol of Jigeki (a Treasure) inside |
| Reinforced Jar Club | 14 | 18.2 | 15.4 | 22 / 23.9 | Mundane | Slow (4 s) | Impact |  |
| Trident | 8 | 9.2 | 9 | — | — | Average (3.5 s) | Pierce | max level 5; at MAX the handle breaks off and the head becomes the Trident Key - Ruby |
| Sturdy Trident | 12 | 15.6 | 13.2 | 19 / 14 | Mundane | Average (3.5 s) | Pierce |  |
| Cestus | 8 | 10.4 | 8 | 13 / 13 | Common | Very Fast (2 s) | Impact |  |
| Silver Needle | 8 | 10.4 | 9 | 13 / 14 | Common | Fast (2.5 s) | Pierce |  |
| Hand Axe | 10 | 13 | 11 | 16 / 17.1 | Common | Average (3 s) | Slash + Impact |  |
| Morning Star | 12 | 15.6 | 12.8 | 19 / 19.8 | Common | Average (3.5 s) | Pierce + Impact |  |
| Black Diamond Claw | 10 | 13 | 10* | 15 / 13 | Common | Fast (2.5 s) | Slash | 15% damage reduction while held |
| Stone Duck Smasher | 19 | 24.7 | 10* | 27 / 14 | Common | Slow (4.5 s) | Impact | 1 charge |
| Gagi's Magic Pot | 8 | 8.5 | 9.4 | 13 / 16 | Common | Average (3.5 s) | Absolute | max level 2 |
| Diamond Blade | 16 | 20.8 | 16 | 24 / 24 | Ancient | Slow (4.5 s) | Slash or Impact |  |
| Spiked Buckler | 13 | 16.9 | 25.7 | 20 / 36 | Ancient | Average (3.5 s) | Pierce + Impact | 20% damage reduction while held |
| Engraved Halberd | 11 | 14.3 | 11 | 17 / 17 | Ancient | Average (3.5 s) | Pierce or Slash |  |
| Wind Rapier | 7 | 9.1 | 3 | 12 / 4.5 | Ancient | Very Fast (2 s) | Pierce + Slash | special attack: 10 stabs |
| Crushing Lance | 23 | 29.9 | 10* | 33 / 15 | Ancient | Very Slow (6 s) | Pierce | charge run speed ×2 |
| Golem Arm Crusher | 37 | 48.1 | 26 | 52 / 36 | Ancient | Extremely Slow (10 s) | Impact | projectile deals 25% damage |
| Holy Sword Unok Replica | 14 | 18.2 | 16 | 20 / 23 | House Abraon | Average (3 s) | Slash | inflicts Heavy (10 s) |
| Gius's Reach | 8.3 | 10.8 | 15 | 13 / 23 | House Abraon | Fast (2.5 s) | Pierce | 1 charge; inflicts Heavy (6 s) |
| Gius's Judgement | 16.5 | 21.4 | 10* | 25 / 15 | House Abraon | Slow (4 s) | Impact | 3 charges; area of effect 4 m |
| Azure Torch | 14 | 18.2 | 13.5 | 23 / 22 | Magic | Slow (5 s) | Magic Fire | 2 charges; light radius 9 m while held |
| Splash Hammer | 15 | 19.5 | 20 | 23 / 31 | Magic | Slow (4.5 s) | Impact | 1 charge; area of effect 5 m |
| Wraith Blade | 8 | 10.4 | 32 | 12 / 48 | Magic | Very Fast (2 s) | Pierce + Slash | 1 charge |
| Kintsugi Zweihander | 16 | 20.8 | 40 | 23 / 58 | Magic | Slow (4.5 s) | Slash | 1 charge; paralyzes (5 s); paralyzes (4 s) |
| Epha Sword | 13 | 16.9 | 30 | 18 / 41 | Magic | Average (3.5 s) | Slash + Heavy | 1 charge; inflicts Heavy (15 s); normal hits inflict Heavy (2 s) |
| Occult Spear | 8 | 10.4 | 8 | 12 / 12.4 | Dark | Fast (2.5 s) | Pierce | 4 charges |
| Occult Warhammer | 12 | 15.6 | 17 | 18 / 26.4 | Dark | Average (3.5 s) | Impact | 2 charges |
| Skull Rod | 8 | 10.4 | 8 | 12 / 12 | Dark | Fast (2.5 s) | Impact or Absolute | 3 charges |
| Grave Reaper | 14 | 18.2 | 5 | 21 / 10 | Dark | Slow (4 s) | Slash | 6 charges; inflicts Disease (10 s) |
| Melting Moon | 8 | 10.4 | 14 | 12 / 21.7 | Dark | Very Fast (2 s) | Pierce + Poison | 3 charges; normal hits: 50% of damage as Poison; special attack: 90% of damage as Poison |
| Sin Keeper's Spear | 15 | 19.5 | 40 | 22 / 29 | Dark | Slow (4 s) | Pierce | 1 charge; inflicts Disease (10 s); special attack: 50% of damage as Poison |
| Vampiric Scimitar | 10 | 13 | 125 | 16 / 200 | Siraatsu's | Average (3 s) | Slash or Absolute | special attack wounds (25%); normal hits heal 20% of the damage |
| Blood Moon | 15 | 19.5 | 12.8 | 23 / 20 | Siraatsu's | Slow (4.5 s) | Impact | 1 charge; special attack heals 100% of the damage; normal hits heal 20% of the damage |
| Ripping Talon | 10 | 13 | 30 | 15 / 41 | Siraatsu's | Very Fast (2 s) | Slash | 2 charges; inflicts Weaken (5 s) |
| Josami Greatsword | 24 | 31.2 | 27.6 | 32 / 36.8 | Siraatsu's | Very Slow (6 s) | Slash |  |
| Josami Mechanical Mace | 19 | 24.7 | 5 | 26 / 7.5 | Siraatsu's | Slow (4 s) | Slash + Impact |  |
| Sipeha's Twisted Heart | 14 | 18.2 | 17.5 | 19 / 23.6 | Holy | Average (3 s) | Absolute | 1 charge; inflicts Disease (10 s); inflicts Weaken (10 s) |
| Jigeki's Serpent Thrust | 11 | 14.3 | 50 | 15 / 54 | Holy | Fast (2.5 s) | Pierce | 1 charge; paralyzes (2 s); special attack: 66.6% of damage as Poison |
| Puwema's Blessed Orb | 18 | 23.4 | 10* | 25 / 14 | Holy | Slow (4 s) | Impact | 1 charge; healing lasts 30 s; heals 5 HP/s |
| Puwema's Wind Dancer | 10 | 13 | 10* | 14 / 14 | Holy | Very Fast (2.200000047683716 s) | Pierce + Slash | 4 charges |
| Jigeki's Rot | 20 | 26 | 40 | 27 / 54 | Holy | Slow (4.5 s) | Pierce + Impact | 1 charge; area of effect 5 m; special attack paralyzes (2 s); special attack: 100% of damage as Poison; normal hits: 10% of damage as Poison; normal hits paralyze (0.5 s) |
| Wodaso's Holy Lightning | 22 | 28.6 | 50 | 31 / 67 | Holy | Slow (5 s) | Slash | 2 charges |
| Sipeha's Void Maul | 12 | 15.6 | 30 | 17 / 35 | Holy | Average (3 s) | Impact | 3 charges |
| Okbujo's Silver Garden | 17 | 22.1 | 26 | 24 / 37.5 | Holy | Slow (4 s) | Slash + Impact | 5 charges |
| Daji the Grasping | 9 | 11.7 | 30 | 13 / 46.5 | Otherworldly | Average (3 s) | Absolute | 1 charge; steals XP from enemies (×1); special attack steals XP (×2) |
| Bipoum the Raging | 18 | 23.4 | 14 | 25 / 19.6 | Otherworldly | Slow (4 s) | Pierce + Impact | 3 charges; special attack: 8 spikes |
| Rabios the Witness | 3.5 | 4.5 | 30 | 5 / 42 | Otherworldly | Average (3 s) | Impact | 0.083 Energy Cell per shot; special attack uses 1 Energy Cell; fire rate 180/min; area of effect 1 m; special attack inflicts Heavy (10 s) |
| Explorer's Cudgel | 24 | 31.2 | 30 | 33 / 42 | Otherworldly | Slow (4 s) | Impact | 0.166 Energy Cell per shot; special attack uses 1 Energy Cell; 20% damage with no Energy; area of effect 7 m |
| Soldier's Shock Blade | 12 | 15.6 | 12 | 18 / 53.8 | High Tech | Average (3.5 s) | Slash | special attack uses 1 Energy Cell; paralyzes (3 s) |
| Machine Hammer | 13 | 16.9 | 30 | 20 / 54.5 | High Tech | Slow (4 s) | Impact | special attack uses 1 Energy Cell |
| Plasma Sword | 14 | 18.2 | 50 | 20 / 62 | High Tech | Average (3 s) | Slash | 0.13 Energy Cell per shot; special attack uses 1 Energy Cell; 10% damage with no Energy |
| Plasma Spear | 10 | 13 | 20 | 15 / 27.8 | High Tech | Fast (2.5 s) | Pierce | 0.07 Energy Cell per shot; special attack uses 0.25 Energy Cell; 10% damage with no Energy |
| Wind Blaster | 4 | 5.2 | 32 | 6 / 49.6 | High Tech | Average (3 s) | Slash | 0.13 Energy Cell per shot; special attack uses 1 Energy Cell; fire rate 300/min; area of effect 4 m |
| Wave Gun | 7 | 9.1 | 27 | 11 / 41.9 | High Tech | Average (3 s) | Impact | 0.25 Energy Cell per shot; special attack uses 1 Energy Cell; area of effect 5 m |
| Shock Rifle | 7 | 9.1 | 7 | 11 / 10* | High Tech | Average (3 s) | Absolute | 0.25 Energy Cell per shot; special attack uses 1 Energy Cell; fire rate 120/min; paralyzes (2 s) |
| Piercing Beam Cannon | 13.5 | 17.6 | 10* | 20 / 23 | High Tech | Average (3 s) | Pierce | 0.5 Energy Cell per shot; fire rate 30/min |
| Heavy Rifle | 2 | 2.6 | 15 | 3 / 23.3 | High Tech | Average (3 s) | Pierce + Slash | 4 charges; 0.063 Energy Cell per shot; fire rate 600/min; area of effect 3 m |
| Iron Fist | 16 | 20.8 | 62 | 25 / 93 | High Tech | Extremely Slow (8 s) | Absolute | 0.5 Energy Cell per shot; special attack uses 1 Energy Cell; area of effect 5 m |
| Witch's Scythe | 11 | 19.3 | 15 | — | — | Average (3.5 s) | Slash + Impact | max level 25; 3 charges; +30% Binding resistance while held |
| Bird Flail | 8 | 14 | 25 | — | — | Fast (2.5 s) | Pierce + Impact | max level 25; 1 charge; area of effect 5 m |
| Impaled Freak | 14 | 24.5 | 27.5 | — | — | Slow (4 s) | Absolute | max level 25; 1 charge; Luck +5 while held |
| Grilled Vegetable Skewer | 18 | 31.5 | 16.5 | — | — | Very Slow (5.5 s) | Pierce or Impact | max level 25; regenerate 1 HP/s while held |
| Virtua Nail-Bat | 10 | 17.5 | 25 | — | — | Average (3 s) | Absolute | max level 25; 1 charge; area of effect 5 m; 5% damage reduction while held |
| Zerkhander | 12 | 21 | 12 | — | — | Slow (4 s) | Slash | max level 25; +10% magic rate while held; Luck +5 while held |
| Voxord | 10 | 17.5 | 25 | — | — | Average (3 s) | Slash + Impact | max level 25; 1 charge; area of effect 5 m |
| Saurian Wing | 11 | 19.3 | 11 | — | — | Average (3 s) | Pierce or Slash | max level 25; +20% Sticky resistance while held |
| Lamp Mace | 12 | 21 | 18 | — | — | Average (3.5 s) | Impact | max level 25; 1 charge; light radius 9 m while held |
| Manroom Cross | 11 | 19.3 | 11 | — | — | Average (3.5 s) | Pierce | max level 25; 50% of damage dealt as Poison |
| Pebble Hammer | 12 | 21 | 12 | — | — | Average (3.5 s) | Impact | max level 25; 1 charge |
| Normal 72 Year Old Blade | 7 | 12.2 | 11 | — | — | Very Fast (2 s) | Pierce or Slash | max level 25; normal hits heal 20% of the damage |
| Ratboy's Zhuge Crossbow | 10 | 17.5 | 10* | — | — | Average (3 s) | Pierce or Impact | max level 25; Luck +5 while held |
| BoBladely | 8 | 14 | 17 | — | — | Fast (2.5 s) | Slash | max level 25; 1 charge; Luck +5 while held; 5% damage reduction while held |
| Radioactive Blade | 10 | 17.5 | 25 | — | — | Average (3 s) | Slash | max level 25; 1 charge; paralyzes (1 s); inflicts Heavy (10 s); inflicts Weaken (4 s) |
| Hempie's SVT 38 | 5 | 8.8 | 5 | — | — | Average (3 s) | Absolute | max level 25; 10 charges; fire rate 130/min; area of effect 3 m; hits heal 10% of the damage |
| Ghost Spear | 9 | 15.7 | 20 | — | — | Average (3 s) | Pierce | max level 25; 1 charge; inflicts Disease (6 s); inflicts Heavy (6 s); +20% Sticky resistance while held |
| Starlight Blade | 10 | 17.5 | 22.5 | — | — | Average (3.5 s) | Slash + Impact | max level 25; 1 charge; 5% damage reduction; 5% damage reduction while held; +5% magic rate while held |
| Hag's Ritual Dagger | 7 | 12.2 | 14 | — | — | Very Fast (2 s) | Pierce + Slash | max level 25; 1 charge; inflicts Disease (10 s); special attack: 50% of damage as Poison |
| Feathered Hooked Falx | 10 | 17.5 | 15 | — | — | Average (3 s) | Pierce + Slash | max level 25; 1 charge; special attack heals 150% of the damage |
| Cudgel of Silence | 14 | 24.5 | 18.7 | — | — | Slow (4 s) | Impact | max level 25; 1 charge; area of effect 5 m; 100% of damage dealt as Poison |
| Scythetini | 14 | 24.5 | 22 | — | — | Slow (4 s) | Slash or Impact | max level 25; 1 charge; inflicts Heavy (8 s); magic fire damage ×1.2000000476837158 |
| Dream Weaver's Colossal Syringe | 8 | 14 | 20 | — | — | Fast (2.5 s) | Pierce | max level 25; 1 charge; Luck +5 while held |
| Detestable Demon's Kanabo | 11 | 19.3 | 11 | — | — | Average (3 s) | Impact | max level 25; normal hits heal 30% of the damage |
| Dusty | 9 | 15.7 | 7 | — | — | Fast (2.5 s) | Impact | max level 25; special attack inflicts Heavy (5 s); 5% damage reduction while held |
| Lunar Polearm | 10 | 17.5 | 10* | — | — | Average (3 s) | Pierce or Slash | max level 25; 1 charge; hits heal 50% of the damage |

\* Not set in the weapon's data, so the game's default is used. The default is assumed to be 10, like the Power default; this is not confirmed in game.

## Notes on special stats

- "While held" effects (damage reduction, light radius, regeneration, Luck, magic rate, resistances) count only while the weapon is in your hand. A held weapon's damage reduction multiplies the damage you take by (1 − value), like an extra accessory.
- "Hits heal X% of the damage" works like the Blood Angel Pendant: each hit heals you for that share of the damage dealt.
- Status durations ("inflicts Heavy (10 s)") are how long the effect lasts on the enemy.
- Area of effect is the radius of the special attack, in metres (100 game units = 1 m).
- Energy weapons use Energy Cells; see Energy Cell recharge on the [Accessories](Accessories) page.
- The Nyx Thorn Blade ignores weapon level: its damage is always the same.

## Sources

- Weapon values: `FS_WeaponStats` assets under `/Game/Items/Weapons/`.
- Weapon XP: `FS_PlayerChar` (`EnemyWasDamaged`, `Grant XP Via Resource Gen to Weapon`, `GrantXPDirectlyToWeapon`, Spirit Oil), `PlayerStatsAndUtils` (`CalculateResourceGenForAttackCost`) and the `PlayerBalance` asset (`Resource Conversion To Weapon XP` 1.5, `Weapon XP Needed Per Level` 100, `WeaponXPOrbAmount` 2.5).
- Formulas: `PlayerStatsAndUtils` (`GetWeaponPrimaryAttackPower`, `GetWeaponLevelAttackPowerMult`, `IsWeaponFullyLevelled`, `GetWeaponUpgradeCost`), the weapon screen (`WeaponStats`), the upgrade machine (`WeaponUpgradeEntry`) and `WeaponScriptBase`.
- Constants: the `PlayerBalance` asset (speed thresholds, upgrade costs).
