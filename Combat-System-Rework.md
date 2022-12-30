## Overview
It is time to rework the combat system for hopefully the final time. This new combat system will be built to be compatible for both Players and Monsters. Once this is finished, we can start working out the more complex enemy AIs that work with the !attack command logic. For now, we focus on melee attacks, but we will begin the discussion of ranged attack here.

### Calculations

As we did before, we will begin by computing the attack and defense scores before computing the damage of the attack.

The attack and defense score are now solely based on the player's skills rather than using the dexterity and mobility stats, which we have since removed from the game. Pain and exhaustion will also impact these scores. The following is the most basic formula for hit chance:

```
attack_score = (fighting_skill + weapon_skill) * hp_endurance_ratio + weapon.range
defense_score = (fighting_skill + weapon_skill + evasion_skill) * hp_endurance_ratio + weapon.range
hit_chance = 30 + (attack_score - defense_score)
```

Of course, we will add in other factors as well later on, but this will suffice for now. Two completely new players in the game with the same weapon will each have a 30% chance of hitting each other. Note that over time you can build up your evasion skill in order to increase your ability to dodge as well, and attack_score doesn't offer such a bonus. For reference, a completely maxed player with 50 fighting skill and 50 sword skill would have a (30 + (120 - 20)) = 130% chance of hitting a new player who also has a sword. Give them a spear and they'll have a 140% chance, and even with an axe they still have over a 100% chance.

Players also have the option to flee a battle by doing a move command. In this sense, mobility can be useful since it will allow you to get away from a battle more quickly. You can imagine a player with much higher mobility than another can change zones fast enough such that a pursuer cannot catch up, but the same could be said about a high mobility pursuer who can stay on their target's tail.

If the attack lands, it will deal damage to the other player. As of right now, the damage dealt is quite significant: a sword's base lethality is 40, which is half of a standard player's health. This can be multiplied by a player's strength, and weakened by players in pain or exhausted. Here is how we will compute damage for now:

```
attack_damage = (weapon.lethality * (strength / 100) * hp_endurance_ratio) - defender.armor
```

So a player with maxed strength and full HP/endurance wielding an iron sword with lethality = 40 could deal 80 damage to a non-armored enemy. As for armor, this is pretty much entirely determined by the attire a player is wearing and maybe shields. There is no implicit armor stat in the game, which makes HP quite important. As you can see, you can die in just a few hits in this game, so it's probably safe to wear armor if it's available. Armor is not impacted by pain/exhaustion in any way, fortunately, but I will likely introduce durability to armor and weapons soon, which could cause them to break or weaken over time.

These are the basic computations we will be performing in the attack command on another Agent. For monsters, they will have their own fighting skill in lieu of fighting + weapon skills that might not a max limit, and their weapon lethality would be a fixed number for the weapon type as well. However, utilizing polymorphism, we should be able to substitute monsters or players into the function, and even support a monster attacking a monster, since our calculations are relatively simple.

## Guarding
Guarding is another facet of the game.