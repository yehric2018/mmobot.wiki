When a player issues an !attack command on a monster or another player, this allows them to perform an attack that has a chance to subtract from their target's HP. When a player or monster's HP becomes 0, they become incapacitated or they die - therefore, combat is very valuable for any player.

## Combat Algorithm

### Landing hits

When an !attack command is issued by an attacker on a defender, the attacker has a chance to land a hit on the defender. The `offense_score` resembles the attacker's general ability to land hits on an enemy. The `defense_score` resembles the defender's general ability to avoid incoming attacks. These scores do not have any impact on the damage of the hit, which is calculated later if a hit is scored by the attacker.

The `offense_score` takes the following into account:
- The fighting skill of the attacker
- The dexterity of the attacker
- The mobility of the attacker
- The current HP and endurance of the attacker: Having lower HP and endurance makes it harder to land hits
- The type of weapon: Weapons generally have a better a better attack score and will offer a bonus
  - Swords: + 40
  - Daggers: + 10
  - Axes: + 20
- The strength of the attack: Having greater strength will counteract the impact of carrying heavier items
- The weight of the attacker's overall inventory: Having a lighter inventory will make the attacker more agile, raising the offense score.
- Time since the attacker's last attack: There is a cooldown after an attack is performed based on the weapon's weight, and if another attack occurs during this cooldown, it is less likely to land.
- The luck of the attacker has a small impact

With these in mind, here is how the offense score is calculated:
```
attack_score = 2.0 * fighting_skill + 0.45 * dexterity + 0.15 * mobility + weapon_bonus + luck
attack_score = floor(1.0, endurance / max_endurance) * floor(1.0, hp / max_hp) * attack_score
```
