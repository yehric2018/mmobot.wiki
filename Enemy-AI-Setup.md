## Overview

The main point of the MMORPG is to have players venture into dangerous territory across the world and fight powerful monsters for promising rewards. Some of these rewards might include a magical sword or artifact, entry to a temple with a healing fountain, or even freedom from a threat that seems to be ever growing across the world. Whatever the reason is, we need to have monsters to fight to add the challenge and fear of death. This document will iterate through several ideas for the architecture of creating hostile or non-hostile monsters.

## A Basic Monster Model

There will be a wide range of monsters you can find across the world. In general, these monsters will fall under three categories of engagement:
- Passive: These monsters will never fight you, rather they find a way to flee when you initiate any attacks on them.
- Aggressive: These monsters will periodically choose players in the current zone (or eventually nearby zones) to just start fighting randomly. They will also begin attacking you if you attack them first.
- Defensive: These monsters never begin fights on their own, but will begin attacking you if you attack them.

Since there is a wide range of how aggressive a monster is, we can represent their aggression with a number, which acts as the percent chance that a monster will begin attacking if it is not already attacking. Additionally, we will have a boolean flag for whether the monster is passive or active (will it flee or fight back when provoked).

If the monster chooses to be aggressive, they will need a method to decide their victim.
- A smart monster would likely target the strongest player/opponent to weaken them early on
- A bloodthirsty monster would likely target the weakest player/opponent to get an ensured kill
- A bored monster would likely prioritize the player/opponent who has been in the zone for the longest
- A guarding monster would immediately shift their focus towards players who attack whatever they are guarding, such as a door lock or a treasure chest
- Most monsters, however, would just choose a target randomly, or prioritize the player who most recently attacked them

Of course, a monster would increase their number of targets over time, developing aggro against players who seem affiliated with player they already have aggro on. These targeting strategies are all quite different, and a smarter enemy AI would take a combination of these when deciding who to kill. We don't need to overthink it since we know monsters are stupid anyways. But what we can do is assign each monster type their own targeting strategy and vary this across the different monsters, making each battle seem a bit different.

This already gives us a basic model: we don't need to have monsters move between zones quite yet, whether to flee from players or to chase them. To get the monster system up and running, let's just roll with the last targeting strategy: Choose a random player to initialize aggro, then attack whoever attacked you most recently from then on out. We will call this AI the vanilla version.

## High Level Design

We will be creating a new bot called monster_bot.py. This bot will run alongside our other bots, but will handle the logic for autonomous actions by monsters.

### The Basic Monster Model

A monster is a subclass of agent, so each monster has its own HP, endurance, etc. However, monsters don't have their own special subset of skills, rather we will store the fighting and evasion skills directly inside the Monster table as fields. We will probably want an in-memory monster manager like we have for crafting as well to store the basic metadata, but we will allow some variance between monsters, while describing the general properties in a YAML file. Since we plan to move away from keeping static items in the database anyways, we can go ahead and just store all the monsters in-memory.

Besides skills and stats, the Monster will also describe behavior eventually. But for now, we will assume the vanilla strategy for fighting, which includes no zone moving and just does basic attacking (which means archers will be quite OP upon release). We will use the is_active field to determine if the monster is alive - if the HP hits 0, their is_active is set to false and we will likely set their zone to None. The max_hp, max_endurance, strength, and mobility fields will be set to the monster default values. Finally, we ignore guarding_entity_id, inventory_weight, last_move_time, and retreat_direction for now until the AI gets more complex. So as of now, the monster model will actually not need to add much to the Agent model that gets extended - though we will need to override the methods needed to compute fighting scores.

### Spawning Monsters

For now, we will spawn monsters manually. I specifically set up the dragon pit in the corner of the test map so we can try fighting a dragon up there, which will be tough but will try to use for end-game balancing. We already created a script to spawn item instances, so creating the same for monsters shouldn't be too difficult.

### Aggro task

We will have a task looping every 30 or so seconds to pick up aggro on players within the zone. For each iteration of the task, we will do the following:
1. Get all currently active monsters.
2. If the monster has no aggro yet (keep track of this in an in-memory dictionary, where entries will be the reference IDs of monsters who already have aggro), we will roll for the chance of picking a target. If the roll fails, we will skip the monster.
3. If the roll succeeds, the monster will choose a **random target** in the zone to add aggro on. This will add an entry to the aggro dict mapping the reference ID of the monster to a list of players (in this case, we just add a single element which is the Player ID for who is being attacked).
4. Create an !attack command on the Discord bot. Rather than running attack logic here, we will instead keep track of the target who is attacked. If the target happens to be a monster, then we will either shift the monster's aggro to the player who just got attacked, or create aggro on the attacker for the monster who was attacked.

### Doing the attack

Each monster has an attack speed determining how often they attack. For this, we have an attacking task that runs every 2 seconds, and the loop ID will be modded by the monster's attack cooldown. If it's a monster's turn to attack, we will issue something similar to the attack command which will compute the attack score, defense score, and hit damage - all while preparing a message to send to the client in the player's channel. If the monster manages to make the attack, we will update the Player table accordingly and send messages to the channel.

In this step and the one above we also need to do validation checks. For example, ensure the Monster has not been killed yet, and ensure the player who is being attacked has not been incapacitated. Also, make sure in this step to see if the player is currently in the zone or if they have moved away - to check for this, we can add a !move command in the monster bot which updates a dictionary from player name/ID to current zone, and we can constantly check this data structure instead of the main database to see if the monster's target has fled the zone.
