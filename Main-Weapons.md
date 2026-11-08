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
| Each weapon ability point (special attack charges) | 0.5 |

- Area-of-effect hits give half.
- **Throwing Weapons give no weapon XP.** Their hits generate resources (for Ultra charge), but the game skips weapon XP for them, and the XP does not go to your Main Weapon either.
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

## Special attack charges

Weapons whose special attack uses charges store **points**. Each charge costs a set number of points (different for each weapon), and a weapon holds up to its maximum number of charges. A weapon gains points in one of two ways:

- **From resources** (`ChargeViaResourceGen`): every time the weapon's hits generate resources (see [Weapon XP](#weapon-xp)), it gains resources × 1.5 points. Hits from a special attack that spent charges give no points. So these weapons charge faster when your attacks spend more power meter or Energy.
- **Over time** (`ChargeOverTime`): the weapon gains 0.33 points per second. It does **not** gain anything from resources, so how you fight does not matter. While you have Binding, these weapons lose points instead (slower with Binding resistance).

Both kinds are multiplied by your **magic rate**: Akumu Amulet +20%, Chill Amulet +10%, Zerkhander and Starlight Blade while held, and Lobster Meals.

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

## Weapons

Grouped by the Data Module that upgrades them; within each group, in inventory order. "Power at MAX" is Power with the full level bonus.

<table>
<tr><th>Weapon</th><th>Power</th><th>Power at MAX</th><th>Special</th><th>Upgraded (Power / Special)</th><th>Speed (charge time)</th><th>Damage type</th><th>Notes</th></tr>
<tr><th colspan="8" align="left">Holy Data Module (upgrade costs 8 Coins)</th></tr>
<tr><td>Sipeha's Twisted Heart</td><td>14</td><td>18.2</td><td>17.5</td><td>19 / 23.6</td><td>Average (3 s)</td><td>Absolute</td><td>1 charge; inflicts Disease (10 s); inflicts Weaken (10 s)</td></tr>
<tr><td>Jigeki's Serpent Thrust</td><td>11</td><td>14.3</td><td>50</td><td>15 / 54</td><td>Fast (2.5 s)</td><td>Pierce</td><td>1 charge; paralyzes (2 s); special attack: 66.6% of damage as Poison</td></tr>
<tr><td>Puwema's Blessed Orb</td><td>18</td><td>23.4</td><td>10*</td><td>25 / 14</td><td>Slow (4 s)</td><td>Impact</td><td>1 charge; healing lasts 30 s; heals 5 HP/s</td></tr>
<tr><td>Puwema's Wind Dancer</td><td>10</td><td>13</td><td>10*</td><td>14 / 14</td><td>Very Fast (2.200000047683716 s)</td><td>Pierce + Slash</td><td>4 charges</td></tr>
<tr><td>Jigeki's Rot</td><td>20</td><td>26</td><td>40</td><td>27 / 54</td><td>Slow (4.5 s)</td><td>Pierce + Impact</td><td>1 charge; area of effect 5 m; special attack paralyzes (2 s); special attack: 100% of damage as Poison; normal hits: 10% of damage as Poison; normal hits paralyze (0.5 s)</td></tr>
<tr><td>Wodaso's Holy Lightning</td><td>22</td><td>28.6</td><td>50</td><td>31 / 67</td><td>Slow (5 s)</td><td>Slash</td><td>2 charges</td></tr>
<tr><td>Sipeha's Void Maul</td><td>12</td><td>15.6</td><td>30</td><td>17 / 35</td><td>Average (3 s)</td><td>Impact</td><td>3 charges</td></tr>
<tr><td>Okbujo's Silver Garden</td><td>17</td><td>22.1</td><td>26</td><td>24 / 37.5</td><td>Slow (4 s)</td><td>Slash + Impact</td><td>5 charges</td></tr>
<tr><th colspan="8" align="left">Magic Data Module (upgrade costs 7 Coins)</th></tr>
<tr><td>Azure Torch</td><td>14</td><td>18.2</td><td>13.5</td><td>23 / 22</td><td>Slow (5 s)</td><td>Magic Fire</td><td>2 charges; light radius 9 m while held</td></tr>
<tr><td>Splash Hammer</td><td>15</td><td>19.5</td><td>20</td><td>23 / 31</td><td>Slow (4.5 s)</td><td>Impact</td><td>1 charge; area of effect 5 m</td></tr>
<tr><td>Wraith Blade</td><td>8</td><td>10.4</td><td>32</td><td>12 / 48</td><td>Very Fast (2 s)</td><td>Pierce + Slash</td><td>1 charge</td></tr>
<tr><td>Kintsugi Zweihander</td><td>16</td><td>20.8</td><td>40</td><td>23 / 58</td><td>Slow (4.5 s)</td><td>Slash</td><td>1 charge; paralyzes (5 s); paralyzes (4 s)</td></tr>
<tr><td>Epha Sword</td><td>13</td><td>16.9</td><td>30</td><td>18 / 41</td><td>Average (3.5 s)</td><td>Slash + Heavy</td><td>1 charge; inflicts Heavy (15 s); normal hits inflict Heavy (2 s)</td></tr>
<tr><th colspan="8" align="left">Ancient Data Module (upgrade costs 6 Coins)</th></tr>
<tr><td>Diamond Blade</td><td>16</td><td>20.8</td><td>16</td><td>24 / 24</td><td>Slow (4.5 s)</td><td>Slash or Impact</td><td></td></tr>
<tr><td>Spiked Buckler</td><td>13</td><td>16.9</td><td>25.7</td><td>20 / 36</td><td>Average (3.5 s)</td><td>Pierce + Impact</td><td>20% damage reduction while held</td></tr>
<tr><td>Engraved Halberd</td><td>11</td><td>14.3</td><td>11</td><td>17 / 17</td><td>Average (3.5 s)</td><td>Pierce or Slash</td><td></td></tr>
<tr><td>Wind Rapier</td><td>7</td><td>9.1</td><td>3</td><td>12 / 4.5</td><td>Very Fast (2 s)</td><td>Pierce + Slash</td><td>special attack: 10 stabs</td></tr>
<tr><td>Crushing Lance</td><td>23</td><td>29.9</td><td>10*</td><td>33 / 15</td><td>Very Slow (6 s)</td><td>Pierce</td><td>charge run speed ×2</td></tr>
<tr><td>Golem Arm Crusher</td><td>37</td><td>48.1</td><td>26</td><td>52 / 36</td><td>Extremely Slow (10 s)</td><td>Impact</td><td>projectile deals 25% damage</td></tr>
<tr><th colspan="8" align="left">Dark Data Module (upgrade costs 7 Coins)</th></tr>
<tr><td>Occult Spear</td><td>8</td><td>10.4</td><td>8</td><td>12 / 12.4</td><td>Fast (2.5 s)</td><td>Pierce</td><td>4 charges</td></tr>
<tr><td>Occult Warhammer</td><td>12</td><td>15.6</td><td>17</td><td>18 / 26.4</td><td>Average (3.5 s)</td><td>Impact</td><td>2 charges</td></tr>
<tr><td>Skull Rod</td><td>8</td><td>10.4</td><td>8</td><td>12 / 12</td><td>Fast (2.5 s)</td><td>Impact or Absolute</td><td>3 charges</td></tr>
<tr><td>Grave Reaper</td><td>14</td><td>18.2</td><td>5</td><td>21 / 10</td><td>Slow (4 s)</td><td>Slash</td><td>6 charges; inflicts Disease (10 s)</td></tr>
<tr><td>Melting Moon</td><td>8</td><td>10.4</td><td>14</td><td>12 / 21.7</td><td>Very Fast (2 s)</td><td>Pierce + Poison</td><td>3 charges; normal hits: 50% of damage as Poison; special attack: 90% of damage as Poison</td></tr>
<tr><td>Sin Keeper's Spear</td><td>15</td><td>19.5</td><td>40</td><td>22 / 29</td><td>Slow (4 s)</td><td>Pierce</td><td>1 charge; inflicts Disease (10 s); special attack: 50% of damage as Poison</td></tr>
<tr><th colspan="8" align="left">High Tech Data Module (upgrade costs 9 Coins)</th></tr>
<tr><td>Soldier's Shock Blade</td><td>12</td><td>15.6</td><td>12</td><td>18 / 53.8</td><td>Average (3.5 s)</td><td>Slash</td><td>special attack uses 1 Energy Cell; paralyzes (3 s)</td></tr>
<tr><td>Machine Hammer</td><td>13</td><td>16.9</td><td>30</td><td>20 / 54.5</td><td>Slow (4 s)</td><td>Impact</td><td>special attack uses 1 Energy Cell</td></tr>
<tr><td>Plasma Sword</td><td>14</td><td>18.2</td><td>50</td><td>20 / 62</td><td>Average (3 s)</td><td>Slash</td><td>0.13 Energy Cell per shot; special attack uses 1 Energy Cell; 10% damage with no Energy</td></tr>
<tr><td>Plasma Spear</td><td>10</td><td>13</td><td>20</td><td>15 / 27.8</td><td>Fast (2.5 s)</td><td>Pierce</td><td>0.07 Energy Cell per shot; special attack uses 0.25 Energy Cell; 10% damage with no Energy</td></tr>
<tr><td>Wind Blaster</td><td>4</td><td>5.2</td><td>32</td><td>6 / 49.6</td><td>Average (3 s)</td><td>Slash</td><td>0.13 Energy Cell per shot; special attack uses 1 Energy Cell; fire rate 300/min; area of effect 4 m</td></tr>
<tr><td>Wave Gun</td><td>7</td><td>9.1</td><td>27</td><td>11 / 41.9</td><td>Average (3 s)</td><td>Impact</td><td>0.25 Energy Cell per shot; special attack uses 1 Energy Cell; area of effect 5 m</td></tr>
<tr><td>Shock Rifle</td><td>7</td><td>9.1</td><td>7</td><td>11 / 10*</td><td>Average (3 s)</td><td>Absolute</td><td>0.25 Energy Cell per shot; special attack uses 1 Energy Cell; fire rate 120/min; paralyzes (2 s)</td></tr>
<tr><td>Piercing Beam Cannon</td><td>13.5</td><td>17.6</td><td>10*</td><td>20 / 23</td><td>Average (3 s)</td><td>Pierce</td><td>0.5 Energy Cell per shot; fire rate 30/min</td></tr>
<tr><td>Heavy Rifle</td><td>2</td><td>2.6</td><td>15</td><td>3 / 23.3</td><td>Average (3 s)</td><td>Pierce + Slash</td><td>4 charges; 0.063 Energy Cell per shot; fire rate 600/min; area of effect 3 m</td></tr>
<tr><td>Iron Fist</td><td>16</td><td>20.8</td><td>62</td><td>25 / 93</td><td>Extremely Slow (8 s)</td><td>Absolute</td><td>0.5 Energy Cell per shot; special attack uses 1 Energy Cell; area of effect 5 m</td></tr>
<tr><th colspan="8" align="left">Siraatsu's Data Module (upgrade costs 7 Coins)</th></tr>
<tr><td>Vampiric Scimitar</td><td>10</td><td>13</td><td>125</td><td>16 / 200</td><td>Average (3 s)</td><td>Slash or Absolute</td><td>special attack wounds (25%); normal hits heal 20% of the damage</td></tr>
<tr><td>Blood Moon</td><td>15</td><td>19.5</td><td>12.8</td><td>23 / 20</td><td>Slow (4.5 s)</td><td>Impact</td><td>1 charge; special attack heals 100% of the damage; normal hits heal 20% of the damage</td></tr>
<tr><td>Ripping Talon</td><td>10</td><td>13</td><td>30</td><td>15 / 41</td><td>Very Fast (2 s)</td><td>Slash</td><td>2 charges; inflicts Weaken (5 s)</td></tr>
<tr><td>Josami Greatsword</td><td>24</td><td>31.2</td><td>27.6</td><td>32 / 36.8</td><td>Very Slow (6 s)</td><td>Slash</td><td></td></tr>
<tr><td>Josami Mechanical Mace</td><td>19</td><td>24.7</td><td>5</td><td>26 / 7.5</td><td>Slow (4 s)</td><td>Slash + Impact</td><td></td></tr>
<tr><th colspan="8" align="left">Common Data Module (upgrade costs 5 Coins)</th></tr>
<tr><td>Cestus</td><td>8</td><td>10.4</td><td>8</td><td>13 / 13</td><td>Very Fast (2 s)</td><td>Impact</td><td></td></tr>
<tr><td>Silver Needle</td><td>8</td><td>10.4</td><td>9</td><td>13 / 14</td><td>Fast (2.5 s)</td><td>Pierce</td><td></td></tr>
<tr><td>Hand Axe</td><td>10</td><td>13</td><td>11</td><td>16 / 17.1</td><td>Average (3 s)</td><td>Slash + Impact</td><td></td></tr>
<tr><td>Morning Star</td><td>12</td><td>15.6</td><td>12.8</td><td>19 / 19.8</td><td>Average (3.5 s)</td><td>Pierce + Impact</td><td></td></tr>
<tr><td>Black Diamond Claw</td><td>10</td><td>13</td><td>10*</td><td>15 / 13</td><td>Fast (2.5 s)</td><td>Slash</td><td>15% damage reduction while held</td></tr>
<tr><td>Stone Duck Smasher</td><td>19</td><td>24.7</td><td>10*</td><td>27 / 14</td><td>Slow (4.5 s)</td><td>Impact</td><td>1 charge</td></tr>
<tr><td>Gagi's Magic Pot</td><td>8</td><td>8.5</td><td>9.4</td><td>13 / 16</td><td>Average (3.5 s)</td><td>Absolute</td><td>max level 2</td></tr>
<tr><th colspan="8" align="left">Otherworldly Data Module (upgrade costs 9 Coins)</th></tr>
<tr><td>Daji the Grasping</td><td>9</td><td>11.7</td><td>30</td><td>13 / 46.5</td><td>Average (3 s)</td><td>Absolute</td><td>1 charge; steals XP from enemies (×1); special attack steals XP (×2)</td></tr>
<tr><td>Bipoum the Raging</td><td>18</td><td>23.4</td><td>14</td><td>25 / 19.6</td><td>Slow (4 s)</td><td>Pierce + Impact</td><td>3 charges; special attack: 8 spikes</td></tr>
<tr><td>Rabios the Witness</td><td>3.5</td><td>4.5</td><td>30</td><td>5 / 42</td><td>Average (3 s)</td><td>Impact</td><td>0.083 Energy Cell per shot; special attack uses 1 Energy Cell; fire rate 180/min; area of effect 1 m; special attack inflicts Heavy (10 s)</td></tr>
<tr><td>Explorer's Cudgel</td><td>24</td><td>31.2</td><td>30</td><td>33 / 42</td><td>Slow (4 s)</td><td>Impact</td><td>0.166 Energy Cell per shot; special attack uses 1 Energy Cell; 20% damage with no Energy; area of effect 7 m</td></tr>
<tr><th colspan="8" align="left">House Abraon Data Module (upgrade costs 7 Coins)</th></tr>
<tr><td>Holy Sword Unok Replica</td><td>14</td><td>18.2</td><td>16</td><td>20 / 23</td><td>Average (3 s)</td><td>Slash</td><td>inflicts Heavy (10 s)</td></tr>
<tr><td>Gius's Reach</td><td>8.3</td><td>10.8</td><td>15</td><td>13 / 23</td><td>Fast (2.5 s)</td><td>Pierce</td><td>1 charge; inflicts Heavy (6 s)</td></tr>
<tr><td>Gius's Judgement</td><td>16.5</td><td>21.4</td><td>10*</td><td>25 / 15</td><td>Slow (4 s)</td><td>Impact</td><td>3 charges; area of effect 4 m</td></tr>
<tr><th colspan="8" align="left">Mundane Data Module (upgrade costs 5 Coins)</th></tr>
<tr><td>Ancient Short Sword</td><td>10</td><td>13</td><td>11</td><td>16 / 17.1</td><td>Average (3 s)</td><td>Slash</td><td></td></tr>
<tr><td>Common Spear</td><td>8</td><td>10.4</td><td>8.8</td><td>13 / 13.6</td><td>Fast (2.5 s)</td><td>Pierce</td><td></td></tr>
<tr><td>Hard Wooden Club</td><td>14</td><td>18.2</td><td>16</td><td>22 / 25</td><td>Slow (4 s)</td><td>Impact</td><td></td></tr>
<tr><td>Gilded Leaf Blade</td><td>9</td><td>11.7</td><td>10*</td><td>14 / 15.5</td><td>Fast (2.5 s)</td><td>Pierce + Slash</td><td></td></tr>
<tr><td>Bronze Great Morning Star</td><td>15</td><td>19.5</td><td>13</td><td>23 / 21</td><td>Slow (4.5 s)</td><td>Pierce + Impact</td><td></td></tr>
<tr><td>Scaled Greatsword</td><td>14</td><td>18.2</td><td>7.5</td><td>22 / 23.9</td><td>Slow (4 s)</td><td>Slash</td><td></td></tr>
<tr><td>Silver Longhammer</td><td>12</td><td>15.6</td><td>13</td><td>20 / 21</td><td>Slow (4 s)</td><td>Impact</td><td></td></tr>
<tr><td>Black Steel Greataxe</td><td>11</td><td>14.3</td><td>12.1</td><td>18 / 18.8</td><td>Average (3.5 s)</td><td>Slash + Impact</td><td></td></tr>
<tr><td>Reinforced Jar Club</td><td>14</td><td>18.2</td><td>15.4</td><td>22 / 23.9</td><td>Slow (4 s)</td><td>Impact</td><td></td></tr>
<tr><td>Sturdy Trident</td><td>12</td><td>15.6</td><td>13.2</td><td>19 / 14</td><td>Average (3.5 s)</td><td>Pierce</td><td></td></tr>
<tr><th colspan="8" align="left">Cannot be upgraded</th></tr>
<tr><td>Nyx Thorn Blade</td><td>999</td><td>999</td><td>990</td><td>—</td><td>Very Fast (2 s)</td><td>Absolute</td><td>level does not change damage</td></tr>
<tr><td>Pandora Blade</td><td>5</td><td>20</td><td>5</td><td>—</td><td>Average (3 s)</td><td>Slash</td><td>max level 100</td></tr>
<tr><td>Holy Sword Endu</td><td>10</td><td>13</td><td>11.5</td><td>—</td><td>Average (3 s)</td><td>Slash</td><td>evolves into Soul Bound Endu</td></tr>
<tr><td>Soul Bound Endu</td><td>13</td><td>16.9</td><td>15</td><td>—</td><td>Average (3 s)</td><td>Slash</td><td>projectile deals 30% damage</td></tr>
<tr><td>True Holy Sword Akunra</td><td>17</td><td>22.1</td><td>19.6</td><td>—</td><td>Average (3 s)</td><td>Slash or Absolute</td><td>projectile deals 30% damage</td></tr>
<tr><td>Okbujo's Judgement</td><td>15</td><td>19.5</td><td>27</td><td>—</td><td>Fast (2.5 s)</td><td>Slash or Magic Fire</td><td>3 charges; leaves a flame trail (5 s); 50% of damage as Magic Fire</td></tr>
<tr><td>Rusted Short Sword</td><td>7</td><td>9.1</td><td>8</td><td>—</td><td>Average (3 s)</td><td>Slash</td><td>evolves into Sipeha's Twisted Heart</td></tr>
<tr><td>Rusted Spear</td><td>5</td><td>6.5</td><td>5.8</td><td>—</td><td>Fast (2.5 s)</td><td>Pierce</td><td>evolves into Jigeki's Serpent Thrust</td></tr>
<tr><td>Wooden Club</td><td>10</td><td>13</td><td>11</td><td>—</td><td>Slow (4 s)</td><td>Impact</td><td>evolves into Puwema's Blessed Orb</td></tr>
<tr><td>Rusted Leaf Blade</td><td>6</td><td>7.8</td><td>8</td><td>—</td><td>Fast (2.5 s)</td><td>Pierce + Slash</td><td>evolves into Puwema's Wind Dancer</td></tr>
<tr><td>Rusted Great Morning Star</td><td>10</td><td>13</td><td>8</td><td>—</td><td>Slow (4.5 s)</td><td>Pierce + Impact</td><td>evolves into Jigeki's Rot</td></tr>
<tr><td>Rusted Greatsword</td><td>9</td><td>11.7</td><td>5</td><td>—</td><td>Slow (4 s)</td><td>Slash</td><td>evolves into Wodaso's Holy Lightning</td></tr>
<tr><td>Rusted Longhammer</td><td>8</td><td>10.4</td><td>8</td><td>—</td><td>Slow (4 s)</td><td>Impact</td><td>evolves into Sipeha's Void Maul</td></tr>
<tr><td>Rusted Greataxe</td><td>8</td><td>10.4</td><td>8</td><td>—</td><td>Average (3.5 s)</td><td>Slash + Impact</td><td>evolves into Okbujo's Silver Garden</td></tr>
<tr><td>Jar Club</td><td>10</td><td>11.5</td><td>11</td><td>—</td><td>Slow (4 s)</td><td>Impact</td><td>max level 5; at MAX the jar breaks and leaves the Symbol of Jigeki (a Treasure) inside</td></tr>
<tr><td>Trident</td><td>8</td><td>9.2</td><td>9</td><td>—</td><td>Average (3.5 s)</td><td>Pierce</td><td>max level 5; at MAX the handle breaks off and the head becomes the Trident Key - Ruby</td></tr>
<tr><td>Witch's Scythe</td><td>11</td><td>19.3</td><td>15</td><td>—</td><td>Average (3.5 s)</td><td>Slash + Impact</td><td>max level 25; 3 charges; +30% Binding resistance while held</td></tr>
<tr><td>Bird Flail</td><td>8</td><td>14</td><td>25</td><td>—</td><td>Fast (2.5 s)</td><td>Pierce + Impact</td><td>max level 25; 1 charge; area of effect 5 m</td></tr>
<tr><td>Impaled Freak</td><td>14</td><td>24.5</td><td>27.5</td><td>—</td><td>Slow (4 s)</td><td>Absolute</td><td>max level 25; 1 charge; Luck +5 while held</td></tr>
<tr><td>Grilled Vegetable Skewer</td><td>18</td><td>31.5</td><td>16.5</td><td>—</td><td>Very Slow (5.5 s)</td><td>Pierce or Impact</td><td>max level 25; regenerate 1 HP/s while held</td></tr>
<tr><td>Virtua Nail-Bat</td><td>10</td><td>17.5</td><td>25</td><td>—</td><td>Average (3 s)</td><td>Absolute</td><td>max level 25; 1 charge; area of effect 5 m; 5% damage reduction while held</td></tr>
<tr><td>Zerkhander</td><td>12</td><td>21</td><td>12</td><td>—</td><td>Slow (4 s)</td><td>Slash</td><td>max level 25; +10% magic rate while held; Luck +5 while held</td></tr>
<tr><td>Voxord</td><td>10</td><td>17.5</td><td>25</td><td>—</td><td>Average (3 s)</td><td>Slash + Impact</td><td>max level 25; 1 charge; area of effect 5 m</td></tr>
<tr><td>Saurian Wing</td><td>11</td><td>19.3</td><td>11</td><td>—</td><td>Average (3 s)</td><td>Pierce or Slash</td><td>max level 25; +20% Sticky resistance while held</td></tr>
<tr><td>Lamp Mace</td><td>12</td><td>21</td><td>18</td><td>—</td><td>Average (3.5 s)</td><td>Impact</td><td>max level 25; 1 charge; light radius 9 m while held</td></tr>
<tr><td>Manroom Cross</td><td>11</td><td>19.3</td><td>11</td><td>—</td><td>Average (3.5 s)</td><td>Pierce</td><td>max level 25; 50% of damage dealt as Poison</td></tr>
<tr><td>Pebble Hammer</td><td>12</td><td>21</td><td>12</td><td>—</td><td>Average (3.5 s)</td><td>Impact</td><td>max level 25; 1 charge</td></tr>
<tr><td>Normal 72 Year Old Blade</td><td>7</td><td>12.2</td><td>11</td><td>—</td><td>Very Fast (2 s)</td><td>Pierce or Slash</td><td>max level 25; normal hits heal 20% of the damage</td></tr>
<tr><td>Ratboy's Zhuge Crossbow</td><td>10</td><td>17.5</td><td>10*</td><td>—</td><td>Average (3 s)</td><td>Pierce or Impact</td><td>max level 25; Luck +5 while held</td></tr>
<tr><td>BoBladely</td><td>8</td><td>14</td><td>17</td><td>—</td><td>Fast (2.5 s)</td><td>Slash</td><td>max level 25; 1 charge; Luck +5 while held; 5% damage reduction while held</td></tr>
<tr><td>Radioactive Blade</td><td>10</td><td>17.5</td><td>25</td><td>—</td><td>Average (3 s)</td><td>Slash</td><td>max level 25; 1 charge; paralyzes (1 s); inflicts Heavy (10 s); inflicts Weaken (4 s)</td></tr>
<tr><td>Hempie's SVT 38</td><td>5</td><td>8.8</td><td>5</td><td>—</td><td>Average (3 s)</td><td>Absolute</td><td>max level 25; 10 charges; fire rate 130/min; area of effect 3 m; hits heal 10% of the damage</td></tr>
<tr><td>Ghost Spear</td><td>9</td><td>15.7</td><td>20</td><td>—</td><td>Average (3 s)</td><td>Pierce</td><td>max level 25; 1 charge; inflicts Disease (6 s); inflicts Heavy (6 s); +20% Sticky resistance while held</td></tr>
<tr><td>Starlight Blade</td><td>10</td><td>17.5</td><td>22.5</td><td>—</td><td>Average (3.5 s)</td><td>Slash + Impact</td><td>max level 25; 1 charge; 5% damage reduction; 5% damage reduction while held; +5% magic rate while held</td></tr>
<tr><td>Hag's Ritual Dagger</td><td>7</td><td>12.2</td><td>14</td><td>—</td><td>Very Fast (2 s)</td><td>Pierce + Slash</td><td>max level 25; 1 charge; inflicts Disease (10 s); special attack: 50% of damage as Poison</td></tr>
<tr><td>Feathered Hooked Falx</td><td>10</td><td>17.5</td><td>15</td><td>—</td><td>Average (3 s)</td><td>Pierce + Slash</td><td>max level 25; 1 charge; special attack heals 150% of the damage</td></tr>
<tr><td>Cudgel of Silence</td><td>14</td><td>24.5</td><td>18.7</td><td>—</td><td>Slow (4 s)</td><td>Impact</td><td>max level 25; 1 charge; area of effect 5 m; 100% of damage dealt as Poison</td></tr>
<tr><td>Scythetini</td><td>14</td><td>24.5</td><td>22</td><td>—</td><td>Slow (4 s)</td><td>Slash or Impact</td><td>max level 25; 1 charge; inflicts Heavy (8 s); magic fire damage ×1.2000000476837158</td></tr>
<tr><td>Dream Weaver's Colossal Syringe</td><td>8</td><td>14</td><td>20</td><td>—</td><td>Fast (2.5 s)</td><td>Pierce</td><td>max level 25; 1 charge; Luck +5 while held</td></tr>
<tr><td>Detestable Demon's Kanabo</td><td>11</td><td>19.3</td><td>11</td><td>—</td><td>Average (3 s)</td><td>Impact</td><td>max level 25; normal hits heal 30% of the damage</td></tr>
<tr><td>Dusty</td><td>9</td><td>15.7</td><td>7</td><td>—</td><td>Fast (2.5 s)</td><td>Impact</td><td>max level 25; special attack inflicts Heavy (5 s); 5% damage reduction while held</td></tr>
<tr><td>Lunar Polearm</td><td>10</td><td>17.5</td><td>10*</td><td>—</td><td>Average (3 s)</td><td>Pierce or Slash</td><td>max level 25; 1 charge; hits heal 50% of the damage</td></tr>
</table>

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
- Special charges: `WeaponScriptBase` (`ResourcesGenerated`, `AddToCharge`, `ApplyCooldownWeaponAbilityPointGen`, `ApplyBindingAbilityPointDegen`) and the `PlayerBalance` asset (`Resource Conversion To Weapon Ability Points` 1.5, `Cooldown Weapon Ability Points Gen / Second` 0.33).
- Weapon XP: `FS_PlayerChar` (`EnemyWasDamaged`, `Grant XP Via Resource Gen to Weapon`, `GrantXPDirectlyToWeapon`, Spirit Oil), `PlayerStatsAndUtils` (`CalculateResourceGenForAttackCost`) and the `PlayerBalance` asset (`Resource Conversion To Weapon XP` 1.5, `Weapon XP Needed Per Level` 100, `WeaponXPOrbAmount` 2.5).
- Formulas: `PlayerStatsAndUtils` (`GetWeaponPrimaryAttackPower`, `GetWeaponLevelAttackPowerMult`, `IsWeaponFullyLevelled`, `GetWeaponUpgradeCost`), the weapon screen (`WeaponStats`), the upgrade machine (`WeaponUpgradeEntry`) and `WeaponScriptBase`.
- Constants: the `PlayerBalance` asset (speed thresholds, upgrade costs).
