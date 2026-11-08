# Throwing Weapon List

Part of [Weapons](Weapons): [Main Weapon List](Weapon-List) · [Throwing Weapon List](Throwing-Weapon-List)

Every Throwing Weapon with its numbers, in inventory order. How to read them is on [Weapon Damage](Weapon-Damage#throwing-weapons). Game version: 1.01.05 (patch of 6 November 2026).

- **Damage** is a multiplier of the player character's attack power (0.3 = 30%).
- **Recharge** is the time for one thrown copy to return, before Silver Bangle, Thief's Mask and magic rate.
- **Speed** is the label the item screen shows.
- **Stagger force** sets how much [stagger](Stagger) a hit adds: force × recharge time × 0.2.

| Throwing Weapon | Damage (× attack power) | Recharge (s) | Speed | Stagger force | Damage type | Notes |
|---|---|---|---|---|---|---|
| Throwing Dagger | 0.3 | 5 | Fast | 0.66 | Absolute |  |
| Chakram | 0.4 | 6 | Fast | 1 | (not set) |  |
| Piercing Needle | 0.5 | 8 | Fast | 0.5 | Pierce |  |
| Strange Stone Block | 0.7 | 10 | Average | 12 | Impact |  |
| Solid Stone Block | 0.7 | 10 | Average | 12 | Impact |  |
| Wodaso's Power Cube | 1.1 | 30 | Very Slow | 12 | Magic Fire + Paralysis | area of effect 5 m; paralyzes (2 s); all damage becomes Azure Fire (× 1.2); 1% "jackpot" chance |
| Throwing Axe | ? | ? | Slow | 1.33 | Slash + Impact |  |
| Spiked Ball | 0.5 | 6 | Fast | 1.4 | Pierce + Impact |  |
| Royal Throwing Dagger | ? | 12 | Average | 1 | Absolute |  |
| Occult Knife | 0.8 | 14 | Slow | 1 | Absolute |  |
| Grave Knife | 0.4 | ? | Slow | 0.5 | Disease | inflicts Disease (10 s) |
| Vampiric Blade | 0.3 | 12 | Average | 0.5 | Absolute | hits heal 100% of the damage |
| Poisoned Dirk | 1.1 | 16 | Slow | 0.5 | Poison | all damage becomes Poison (× 1.6) |
| Paralytic Needle | 0.1 | 24 | Very Slow | 1 | Paralysis | paralyzes (0.66 s) |
| Epha Dagger | 0.8 | ? | Slow | 1.2 | Heavy | inflicts Heavy (6 s) |
| Mystical Nut of the White Tree | 0.3 | 20 | Very Slow | 3 | Absolute | enemies it hits: drop chance +200% |
| Bone Blade | 0.4 | 13 | Slow | 0.66 | Weaken | inflicts Weaken (5 s) |
| Okbujo's Gaze | 2 | 20 | Very Slow | 1 | Magic Fire |  |
| High Performance Blade | 0.9 | 9 | Fast | 2 | Pierce + Slash | inflicts Heavy (10 s) |
| Grenade | ? | 20 | Very Slow | 3.33 | Absolute | area of effect 5 m |
| Plasma Knife | 1.7 | 10 | Average | 1 | Absolute | uses 0.25 Energy Cell per throw |
| Mr Quackers | 0.3 | 0.5 | Instant | 5 | Absolute |  |
| Ring of Wind | 0.8 | 8 | Average | 1 | (not set) |  |
| Ring of Fire | 0.5 | 8 | Fast | 1 | Absolute | area of effect 2 m; no Dagger Belt needed |
| Vineshroom | 0.4 | 6 | Fast | 1 | Impact | no Dagger Belt needed |

? Not set in the weapon's data, so the game uses a default that cannot be read from the game files.

## Notes

- "Hits heal 100% of the damage" (Vampiric Blade) works like life steal on Main Weapons: each hit heals the player character for that share of the damage it deals.
- "Enemies it hits: drop chance +200%" (Mystical Nut of the White Tree): a hit marks the enemy, and when it dies its drop roll gets +200%.
- The Strange Stone Block becomes Wodaso's Power Cube when its Epha magic is dispelled (item description).
- What the Power Cube's "jackpot" does was not traced.

## Sources

- Throwing Weapon values: `FS_DaggerStats` assets under `/Game/Items/Weapons/Daggers/`.
- Special effects: each Throwing Weapon's script (`Dagger_Poison_Bp`, `SuperCube_BP`, `Dagger_Vampire_BP`, `BigNut_BP`, `DiseaseDagger_BP`).
