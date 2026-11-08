# Resource Generation

Part of [Mechanics](Mechanics): [Character Stats](Character-Stats) · [Weapon Damage](Weapon-Damage) · [Damage Types](Damage-Types) · [Resource Generation](Resource-Generation) · [Stagger](Stagger) · [Status Effects](Status-Effects)

How attacks generate resources, and how resources become Weapon XP, special attack charges and Grimoire ink. Game version: 1.01.05 (patch of 6 November 2026).

## Resources

The player character's attacks generate **resources** when they hit an enemy. Resources give the Main Weapon XP, fill special attack charges and charge Ultra. They do **not** come from kills, and do **not** depend on how much damage the hit deals.

**Resources per attack** depend on what the attack spends:

| Spent on the attack | Resources |
|---|---|
| Each second of power meter | 1 |
| Each Energy Cell | 10 |
| Each weapon ability point (special attack charges) | 0.5 |

- Area-of-effect hits give half.
- **Throwing Weapon hits** generate resources too (10 per Energy Cell used + 0.1 × the weapon's recharge time), but those resources are credited to the Throwing Weapon: they give **no weapon XP** and **no special charges**. They still count toward Ultra charge.
- Each attack counts **once**, even when it hits several enemies.
- A "bonus" hit (more of its damage types are weaknesses than resistances) gives +10%; a "resisted" hit gives −10%. See [Damage Types](Damage-Types). Damage itself does not matter.
- A charged attack gives a small extra bonus.

## Weapon XP

Main Weapons need **100 weapon XP per level** (see [Weapon Damage](Weapon-Damage) for what levels do).

**Weapon XP = resources × 1.5 × weapon XP multiplier.** The multiplier is 1 + the sum of `WeaponXPIncrease` from accessories: Training Band +50%, Extravagant Hourglass +50%, both +100%. The Preservation Asanawa blocks all weapon XP.

**Spirit Oil** gives the weapon in the player character's hand 250 XP (2.5 levels) directly. Accessory multipliers do not apply to it.

### Farming weapon XP

- **The enemy does not matter.** A starting-area enemy gives the same weapon XP per hit as an endgame enemy. Killing gives nothing extra.
- **What matters is how much power meter (or Energy) the attacks spend on hits.** With full-meter attacks, every weapon earns about 1.5 XP per second of meter spent, whatever its speed: a slow weapon spends more meter per swing but swings less often.
- **Weakness and resistance change XP by only ±10%.** Hitting a weakness is slightly better; it is not worth seeking out tough enemies for it.
- **Hitting a group does not help**, because each attack counts once. A single durable enemy that can be hit again and again without killing it works as well as anything.
- Wear the Training Band and the Extravagant Hourglass for double weapon XP, and use Spirit Oil on the weapon to level. Spirit Oil is cheapest to buy in the shop with Coins; see [Farming](Farming).

## Special attack charges

Weapons whose special attack uses charges store **points**. Each charge costs a set number of points (different for each weapon), and a weapon holds up to its maximum number of charges. A weapon gains points in one of two ways:

- **From resources** (`ChargeViaResourceGen`): every time the weapon's hits generate resources, it gains resources × 1.5 points. See [Resources](#resources) above.
- **Over time** (`ChargeOverTime`): the weapon gains 0.33 points per second. It does **not** gain anything from resources, so the way the player character fights does not matter. While the player character has Binding, these weapons lose points instead (slower with Binding resistance).

- **A special attack that spends charges gives no points**, so a weapon cannot refill itself with its own special attack.

**Points gained = resources × 1.5 × magic rate.** In practice: about 1.5 points per second of power meter spent on hits, or 15 points per Energy Cell.

### Magic rate

Both kinds are multiplied by the player character's **magic rate**: Akumu Amulet +20%, Chill Amulet +10%, Zerkhander and Starlight Blade while held, and Lobster Meals.

### Charges per weapon

"One charge takes" below assumes a magic rate of 1. For resource weapons it is the resources needed (about one per second of power meter spent on hits).

| Weapon | Charges by | Max charges | Points per charge | One charge takes |
|---|---|---|---|---|
| Okbujo's Judgement | resources | 3 | 9 | 6 resources |
| Stone Duck Smasher | resources | 1 | 45 | 30 resources |
| Gius's Reach | resources | 1 | 30 | 20 resources |
| Gius's Judgement | over time | 3 | ? | ? |
| Azure Torch | over time | 2 | ? | ? |
| Splash Hammer | resources | 1 | 18 | 12 resources |
| Wraith Blade | resources | 1 | 20 | 13.3 resources |
| Kintsugi Zweihander | over time | 1 | 50 | 152 s |
| Epha Sword | over time | 1 | 25 | 76 s |
| Occult Spear | over time | 4 | 7 | 21 s |
| Occult Warhammer | over time | 2 | 18 | 55 s |
| Skull Rod | over time | 3 | 7 | 21 s |
| Grave Reaper | resources | 6 | 6 | 4 resources |
| Melting Moon | over time | 3 | 11 | 33 s |
| Sin Keeper's Spear | resources | 1 | 25 | 16.7 resources |
| Blood Moon | resources | 1 | 30 | 20 resources |
| Ripping Talon | resources | 2 | 15 | 10 resources |
| Sipeha's Twisted Heart | over time | 1 | 20 | 61 s |
| Jigeki's Serpent Thrust | resources | 1 | 40 | 26.7 resources |
| Puwema's Blessed Orb | over time | 1 | 60 | 182 s |
| Puwema's Wind Dancer | over time | 4 | 12 | 36 s |
| Jigeki's Rot | over time | 1 | 30 | 91 s |
| Wodaso's Holy Lightning | resources | 2 | 40 | 26.7 resources |
| Sipeha's Void Maul | over time | 3 | 20 | 61 s |
| Okbujo's Silver Garden | over time | 5 | 15 | 45 s |
| Daji the Grasping | over time | 1 | 30 | 91 s |
| Bipoum the Raging | resources | 3 | 25 | 16.7 resources |
| Heavy Rifle | over time | 4 | 15 | 45 s |
| Witch's Scythe | resources | 3 | 12 | 8 resources |
| Bird Flail | over time | 1 | 30 | 91 s |
| Impaled Freak | over time | 1 | 22 | 67 s |
| Virtua Nail-Bat | over time | 1 | 20 | 61 s |
| Voxord | resources | 1 | 20 | 13.3 resources |
| Lamp Mace | over time | 1 | 18 | 55 s |
| Pebble Hammer | over time | 1 | ? | ? |
| BoBladely | over time | 1 | 12 | 36 s |
| Radioactive Blade | over time | 1 | 40 | 121 s |
| Hempie's SVT 38 | over time | 10 | 1 | 3 s |
| Ghost Spear | over time | 1 | ? | ? |
| Starlight Blade | resources | 1 | 15 | 10 resources |
| Hag's Ritual Dagger | over time | 1 | 13 | 39 s |
| Feathered Hooked Falx | over time | 1 | 17 | 52 s |
| Cudgel of Silence | resources | 1 | 25 | 16.7 resources |
| Scythetini | resources | 1 | 15 | 10 resources |
| Dream Weaver's Colossal Syringe | resources | 1 | 15 | 10 resources |
| Lunar Polearm | over time | 1 | 12 | 36 s |

? Not set in the weapon's data; the game's default is not known.

## Grimoire ink

While the player character carries the [Witch's Grimoire](Consumables), resources also fill its quill with ink. Each full ink gives the Grimoire one more use (see the [password list](Consumables#witchs-grimoire-passwords)).

- **Ink points gained = resources × 0.1.** With the **Grimoire Ink Enhancer** (found in the Witch's room in Record of Sin), it is × 0.3, three times as fast.
- **One ink needs 100 points**: about 1,000 resources without the Enhancer, about 333 with it.
- Points stop at 101 and reset to 0 when an ink is made, so extra resources past a full ink are lost.

## Sources

- Weapon XP: `FS_PlayerChar` (`EnemyWasDamaged`, `Grant XP Via Resource Gen to Weapon`, `GrantXPDirectlyToWeapon`, Spirit Oil), `PlayerStatsAndUtils` (`CalculateResourceGenForAttackCost`) and the `PlayerBalance` asset (`Resource Conversion To Weapon XP` 1.5, `Weapon XP Needed Per Level` 100, `WeaponXPOrbAmount` 2.5).
- Special charges: `WeaponScriptBase` (`ResourcesGenerated`, `AddToCharge`, `ApplyCooldownWeaponAbilityPointGen`, `ApplyBindingAbilityPointDegen`) and the `PlayerBalance` asset (`Resource Conversion To Weapon Ability Points` 1.5, `Cooldown Weapon Ability Points Gen / Second` 0.33).
- Grimoire ink: `FS_PlayerChar` (`Grant Grimoire Ink Points Via Resource Gen`) and the `PlayerBalance` asset (`ResourceConversionToGrimoireInk` 0.1, `ResourceConversionToGrimoireInkWithUpgrade` 0.3, `GrimoireInkRequirement` 100).
