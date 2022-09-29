## Background

We will refer to an "entity" as a game object that players can interact with in the world. We need entities so we can refer generally to things that we can call !attack on, including players, monster instances, mine-ables, trees, etc. This provides an easy way for us later to read a Entity.type field that will determine how the !attack command is handled. This design will consider the different commands we want to support later on to further motivate the introduction of entities, then we will proceed to consider how the Entity model should be integrated.

### !attack command
The !attack command is not yet implemented, but it is meant to be general purpose command that has different affects based on the entity type. For example:
* Attack a player or monster, leading to a chance to inflict damage on them.
* Attack a rock preferably with a pickaxe to extract rocks/ores.
* Attack a tree preferably with an axe to extract wood, fruit, and other natural resources.
* Some entities can't be attacked, such as plants, interactions, (doors?), (item instances?), etc.

### !info command
The !info command is not yet implemented yet. Eventually it will be used to get more in-depth physical descriptions of people, monsters, events, etc. But we should also be able to use it on item instances - which we weren't initially planning to include as an entity. This creates an issue because when we run !info, we should have a quick way to tell if the query argument is of type item or type entity.

### !guard command

### 