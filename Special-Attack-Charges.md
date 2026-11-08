# Special Attack Charges

Part of [Main Weapons](Main-Weapons): [Main Weapon List](Weapon-List) · [How Weapon Damage Works](Weapon-Damage) · [Special Attack Charges](Special-Attack-Charges) · [Weapon XP](Weapon-XP)

How special attack charges fill, and what each weapon needs. Game version: 1.01.05 (patch of 6 November 2026).

Weapons whose special attack uses charges store **points**. Each charge costs a set number of points (different for each weapon), and a weapon holds up to its maximum number of charges. A weapon gains points in one of two ways:

- **From resources** (`ChargeViaResourceGen`): every time the weapon's hits generate resources, it gains resources × 1.5 points. See [Resource generation](#resource-generation) below.
- **Over time** (`ChargeOverTime`): the weapon gains 0.33 points per second. It does **not** gain anything from resources, so how you fight does not matter. While you have Binding, these weapons lose points instead (slower with Binding resistance).

## Resource generation

Resource-charged weapons fill from **resources**, which your attacks generate when they hit an enemy. The same resources also give [Weapon XP](Weapon-XP). Charges do **not** come from kills, and do **not** depend on how much damage the hit deals.

**Resources per attack** depend on what the attack spends:

| Spent on the attack | Resources |
|---|---|
| Each second of power meter | 1 |
| Each Energy Cell | 10 |

- Area-of-effect hits give half.
- Each attack counts **once**, even when it hits several enemies.
- A "bonus" hit (more of its damage types are weaknesses than resistances) gives +10%; a "resisted" hit gives −10%. See [Damage Types](Damage-Types).
- A charged attack gives a small extra bonus.
- **A special attack that spends charges gives no points**, so a weapon cannot refill itself with its own special attack.
- **Throwing Weapon hits give no points** to your Main Weapon: their resources are credited to the Throwing Weapon.

**Points gained = resources × 1.5 × magic rate.** In practice: about 1.5 points per second of power meter spent on hits, or 15 points per Energy Cell. The enemy does not matter, so any enemy you can hit again and again works.

## Magic rate

Both kinds are multiplied by your **magic rate**: Akumu Amulet +20%, Chill Amulet +10%, Zerkhander and Starlight Blade while held, and Lobster Meals.

## Charges per weapon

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

## Sources

- Special charges: `WeaponScriptBase` (`ResourcesGenerated`, `AddToCharge`, `ApplyCooldownWeaponAbilityPointGen`, `ApplyBindingAbilityPointDegen`) and the `PlayerBalance` asset (`Resource Conversion To Weapon Ability Points` 1.5, `Cooldown Weapon Ability Points Gen / Second` 0.33).
