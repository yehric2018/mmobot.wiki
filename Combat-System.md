When a player issues an !attack command on a monster or another player, this allows them to perform an attack that has a chance to subtract from their target's HP. When a player or monster's HP becomes 0, they become incapacitated or they die - therefore, combat is very valuable for any player.

## Combat Algorithm

### Landing hits

When an !attack command is issued by an attacker on a defender, the attacker has a chance to land a hit on the defender. The `offense_score` resembles the attacker's general ability to land hits on an enemy. The `defense_score` resembles the defender's general ability to avoid incoming attacks. These scores do not have any impact on the damage of the hit, which is calculated later if a hit is scored by the attacker.

The `offense_score` takes the following into account:
- The fighting skill of the attacker
- The dexterity of the attacker
- The mobility of the attacker
- The current HP and endurance of the attacker: Having lower HP and endurance makes it harder to land hits
- The size and weight of the attacker's weapon: Larger weapons raise the offense score, while heavier weapons lower the offense score.
- The strength of the attack: Having greater strength will counteract the impact of wielding a heavier weapon.
- The weight of the attacker's overall inventory: Having a lighter inventory will make the attacker more agile, raising the offense score.
- Time since the attacker's last attack: There is a cooldown after an attack is performed, and if another attack occurs during this cooldown, it is less likely to land.

With these in mind, here is how the offense score is calculated:
```
fighting_skill + dexterity
```
