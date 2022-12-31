## Overview
It is time to rework the combat system for hopefully the final time. This new combat system will be built to be compatible for both Players and Monsters. Once this is finished, we can start working out the more complex enemy AIs that work with the !attack command logic. For now, we focus on melee attacks, but we will begin the discussion of ranged attack here.

### The Four Stats

I've already changed the stats system so there are only four stats that can be leveled up. I'll restate them here since I'm pretty proud of it, but we'll need to wait and see how balanced they turn out.
- HP: How much health you have. The amount of HP you have missing in relation to your maximum HP will have an impact on several actions since it represents how much pain your are experiencing. This makes it strategic to land blows early on an enemy to weaken them for the rest of combat. In general, taking damage usually decreases HP by a fixed number, while healing and boosts increase HP by a percentage. HP also represents hunger, as it will decrease over time, causing you to starve to death if you don't eat for a long time.
- Endurance: How much endurance you have. Endurance is expended for several actions, including crafting and fighting. Unlike HP, endurance recovers over time, although it will recover much faster if you consume food or drink. The proportion between your endurance and max endurance represents exhaustion in a similar way pain is represented with HP.
- Strength: How strong you are. As of now, this influences how much you can carry and how much damage your attacks deal. For example, a player with high strength will consume less endurance during actions than a player with low strength when performing actions with a heavy inventory. We might incorporate this stat in other ways such as crafting and construction later on.
- Mobility: How long you need to spend in a zone before you can move to another one. I removed this stat from the combat calculations from above in favor of evasion skill, but I might add it back in if mobility proves too underpowered. However, it seems it has a wide range of applications, primarily sneaking through zones, speedy travel for long-distance trade, and escaping/pursuing enemies.

### Character Classes

Classes aren't a thing in this game, but using the four stats above, there are several character archetypes that can be derived if you work on building up skills as well that pertain to a class. Here are a few examples of classes you can formulate:
- Swordmaster: A skilled fighter with high sword skill. They are concerned with dealing high amounts of damage using a sword. These players would maximize their sword and fighting skills. For stats, they would max endurance first so they can spam !attack commands without getting too tired. Their secondary stat could be pretty versatile.
- Paladin: A tanky fighter who protects their allies, making use of the guardian skill and maximizing their HP to survive taking hits for their teammates. They would probably also equip heavy armor to reduce the damage they take from attacks further. Besides the guardian skill, they would also be proficient in fighting and other defensive skills.
- Hunter: The class that uses the bow and arrow. This acts more as an occupation, where such players find passive monsters to shoot from afar without being noticed. They can also attack enemies from the backlines without getting hurt, but due to their different skillset, they aren't super great melee fighters, and wouldn't survive long if they got caught by a melee attacker. Hunters could choose what to maximize first, but I think mobility would be most ideal.
- Rogue: This class is also not as much of a combat class, but they would focus on sneaking behind enemy lines, which will make more sense when I introduce the !moves command. Rogues would complete stealth missions, such as picking locks, setting up bombs, or picking up loot. Based on the build, they could also sneak into places to assassinate vulnerable targets like rich merchants. Rogues would definitely max mobility first, and possibly strength or endurance second.
- Berserker: This class is to be feared, but it is high risk + high reward. These players will likely pick up an axe and max strength so they could swing it around as often as a swordmaster would swing their sword. Due to their maxed strength, their attacks deal heavy damage, even to those wearing armor. If you want to increase your survivability, you could even choose to max HP second. But overall, berserkers have the potential to kill you in a single hit, so you best keep your distance from them.

### Calculations

As we did before, we will begin by computing the attack and defense scores before computing the damage of the attack.

The attack and defense score are now solely based on the player's skills rather than using the dexterity and mobility stats, which we have since removed from the game. Pain and exhaustion will also impact these scores. The following is the most basic formula for hit chance:

```
attack_score = (fighting_skill + weapon_skill + weapon.range) * hp_endurance_ratio
defense_score = (fighting_skill + weapon_skill + evasion_skill + weapon.range) * hp_endurance_ratio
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

### Guarding
Guarding is another facet of combat to add some more strategy, and gives a role to tanks. If a player is being guarded, there is a chance that an attack towards that player will be redirected onto their guardian. A player can have multiple guardians to make it harder to get hit, and this gives them an opportunity to recover after being hit, hide and deal damage from the backlines, or watch the battle without being hit. Guardians can level up their guarding skill to decrease the chance of the player they are protecting from getting hit. Guarding also works on entities. Note that if you are really weak, it's probably not a good idea to guard, since you would take damage in lieu of the other person, which could be pretty dangerous.

Here is the calculation to determine the guarding:
```
guarding_base = 0
guardian_scores = [0 for each guardian]
for each guardian:
  ratio = guardian.hp_endurance_ratio
  guardian_scores[guardian] = 20 * ratio + guarding_skill * ratio
  if guarding_base < ratio * 30:
    guarding_base = ratio * 30
add (guarding_base / 4) to each guarding_score
distribution = running_sum(guardian_scores)
r = generate_random_number(1, 100)
if r > all(distribution):
  guarding fails, sorry :(
else:
  take the latest number <= r, select them as the guardian
```

From the above example, there's also the case where the sum of guarding_scores exceeds 100. In this case, we will choose a random number from 1 to the max running_sum and there will be a 0% chance of the player being guarded getting hit.

### Using a Bow

Bows for ranged attacks use an entirely different interface from melee combat. This is because melee and ranged combat are pretty much completely different from each other - if you gave an archer an axe they would have no clue what to do with it unless they leveled up some skill somewhere. We might add more ranged weaponry later, but for now we will just think about bows.

When someone with a bow attacks, they do a ranged attack. This means the lethality will not be like the sharpness of the blade, rather it will determine the speed of the arrow and how much damage it would do when it penetrates an enemy's skin. As for accuracy, this will mostly be up to the archer's individual skill. Starting with the accuracy computation where an archer is attacking, we have:

```
attack_score = (marksmanship_skill + bow_skill) * ((strength - 100) / 4 + 1) * hp_endurance_ratio
defense_score = (evasion_score + [20 if not 1 zone away]) * hp_endurance_ratio
hit_chance = attack_score - defense_score
```

For the above calculation, there is a lot of skill in hitting people, and not much skill can do for avoiding. My rationale is that arrows are fast, flying by much faster than a sword blade coming at you in your face. Still, there's only a 100% of getting hit if you have no evasion, have full HP/endurance, and are exactly 1 zone away. That's not much to worry a skilled archer, though - they'll likely be attacking from afar and hiding behind people for safety, so they can afford to take several shots at you until they finally land the hit. You can see that a bow takes a lot more skill than a sword though, as you don't get the 30% hit chance buffer as you did before, so if you're completely unskilled at using a bow, good luck surpassing 0%, because it won't happen ever.

I also added in a strength bonus, since wielding a bow probably takes some strength to pull the string while aiming. This acts as a multiplier for your attack_score, so having no bow/marksmanship skill will still result in a 0% hit chance. Still, it might be worth it to invest in strength if you already maxed mobility/whatever you decide to max. With maxed strength and bow/marksmanship skill, you are sitting at a 125% base hit chance, which would have a 95% chance of hitting a player with max evasion.

Here's how the damage will be calculated:

```
attack_damage = (bow.lethality + arrow.lethality) * ((strength - 100) / 4 + 1) - defender.armor
```

This is entirely based on the bow and arrow's lethality stats, and it includes the same strength ratio as in the hit chance. So the damage is definitely not as strength based as in melee combat, and you will want to focus on choosing bows and arrows that have high lethality. A plan I have for the future is for arrows to be reusable, dropping into the zone if they miss an enemy, and forcing the enemy to equip it on hit (cause damage if dropped). But the arrow quality and lethality would drop between uses until it eventually breaks.

Bows are good for general hunting on passive enemies such as rabbits, since you can attack them from another zone before they notice, and you can chase them down if you have high mobility. You are still very useful in combat against more aggressive enemies, but you are by no means a fighter, and if a skilled melee enemy gets on you, things will likely not turn out so nice.

### Enemy AI attacks
For a basic enemy to attack, we need to determine when they attack and who they attack. The current design concept is to create a separate Discord bot called monster_bot.py that will run separately. It will run a query every two seconds to run through all the currently enemies with aggro and cause them to attack a target. Each enemy has different attacking styles, which we will store in yaml files like we did for items.

Aggro: When a player attacks an enemy, or when an enemy attacks an enemy, this is detected by listening for the !attack command. This !attack command on the enemy side will not output anything to the server, however, it will simply have a chance at adding aggro. Aggro means that an enemy now sees a certain enemy as hostile and will begin attacking it.

Attack cooldown: We run the loop every two seconds, but for each aggro'd monster, we will check if the event loop number matches the cooldown using mod. If it's off cooldown, the monster will wait more loops before running, but otherwise we will run a !attack command using some of the battle utils. We will just support melee combat for monsters for now, but might add ranged later (goblin archers, for example).

Moving zones: A monster AI may also choose to move zones, either to flee from a player or to chase a player. We will need some logic to help a monster determine if will give up on pursuing a target, or keep on the chase. Monsters also have a mobility stat that will determine how long before they can switch zones. If they want to run away from an enemy, they need to choose a zone to escape to that's the most reasonable. Although the moving zones logic isn't really part of the combat system, it's still good to start thinking of regardless.

## Timeline

1. Introduce a guardians relationship attribute to the Entities model.
2. Create a !guard command that will set a player's guarding_entity_id field to whatever they choose to guard.
3. Create a !unguard command that will set a player's guarding_entity_id field to None.
4. Create the Bow and Arrow classes. Bow should be a subclass of Weapon, and Arrow should be a subclass of Item. The Bow should have an arrow_id field and arrow relationship that resembles the bow that is equipped.
5. Have the !equip command work with arrows: If a bow is equipped, then the arrow will be set to the bow's arrow field.
6. Modify the !unequip command to take off the arrow, or take off both the bow and arrow if you are unequipping a bow with an arrow attached.
6a. Begin introducing the Monster entities once we finalize how the AIs are going to behave. Also start setting up the monster bot.
7. Start on the new combat functions. Create test cases for the attack_scores, defense_scores, attack_damage, and other util functions that won't rely on random chance.
8. Put it all together into the melee attack and ranged attack util functions, which will be called by the attack_logic function.
9. Start adding monsters to things.

## Updates

### Evasion Skill

Evasion is pretty useless right now. Since it has the same scale as both fighting skill and weapon skill when determining the defense score, there's not really any reason to level it up over the other skills. Therefore, we should weigh evasion a bit more heavily when computing defense score to incentivize leveling it up. This should be the go-to stat for people who don't want to learn how to fight, but need way to stay out of danger.

### Weaponless Combat

I added a base of 5 lethality for people who have no weapon equipped. This means it would deal more damage than some weak weapons, such as wooden weapons. I think we should still support weaponless combat in the game, it's just a matter of how to support it. From this, we could devise a monk class that does very little damage, but is good for mediating conflict between parties. The goal of a monk class would be to drain the enemy's endurance from battle without taking too much damage, either through avoiding attacks or tanking them. You could either use your fists or a wooden rod that deals very little damage to tire your enemy out.