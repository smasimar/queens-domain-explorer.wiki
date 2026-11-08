# How Throwing Weapons Work

Part of [Throwing Weapons](Throwing-Weapons): [Throwing Weapon List](Throwing-Weapon-List) · [How Throwing Weapons Work](Throwing-Weapon-Mechanics)

Game version: 1.01.05 (patch of 6 November 2026).

## Damage

- **Damage = your attack power × the weapon's damage multiplier.** Attack power is the same value Main Weapons use (base 10, +0.75 per level, +0.75 per Meat Meal, then accessory, Disease and Berserk effects; see [Accessories](Accessories)).
- The Main Weapon you hold does not change Throwing Weapon damage, and Throwing Weapons have no levels or upgrades.
- Damage types and enemy resistances work as on the [Damage Types](Damage-Types) page. Some Throwing Weapons convert their damage: the Poisoned Dirk turns all of it into Poison (× 1.6) and Wodaso's Power Cube turns all of it into Azure Fire (× 1.2).

## Charges and recharge

- **You can throw as many at once as you own.** Each copy of a Throwing Weapon in your inventory is one charge.
- **Thrown weapons return one at a time.** Each charge takes the weapon's recharge time; the next one starts when the previous one is back. Refilling from empty takes recharge time × number of copies.
- **Recharge time = base × recharge multipliers ÷ magic rate.**
  - The multipliers are the product of every equipped `DaggerChargeTimeMult`: Silver Bangle 0.75 and Thief's Mask 0.8, both 0.6.
  - Magic rate also speeds it up: Akumu Amulet +20%, Chill Amulet +10%, Zerkhander and Starlight Blade while held, and Lobster Meals.
- The **Speed** label on the item screen is set per weapon in its data (Instant, Fast, Average, Slow, Very Slow). The table on the [Throwing Weapon List](Throwing-Weapon-List) also gives the real recharge time.

## The Dagger Belt

You need the **Dagger Belt** to equip Throwing Weapons ("The Dagger Belt is required to equip Throwing Weapons"). Two do not need it: the Ring of Fire and the Vineshroom.

## What Throwing Weapons do not do

- **No weapon XP.** Throwing Weapon hits generate resources (10 per Energy Cell used + 0.1 × the recharge time), but no weapon gets XP from them. See [Weapon XP](Weapon-XP).
- **No special charges for your Main Weapon.** The resources are credited to the Throwing Weapon, so your Main Weapon's [special attack charges](Special-Attack-Charges) do not fill.
- They **do** count toward **Ultra charge**.

## Sources

- `DaggerChargeLogic`: charges, recharge, `GetRechargeTimeMult`, `GetDaggerDamage`.
- `FS_PlayerChar` (`EnemyWasDamaged`, `Grant XP Via Resource Gen to Weapon`) and `WeaponScriptBase` (`ResourcesGenerated`).
- The game's own text: `nodaggerbelt_tw_message`, `key_daggers_unlock_desc`.
