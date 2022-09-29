## Background

We will refer to an "entity" as a game object that players can interact with in the world. We need entities so we can refer generally to things that we can call !attack on, including players, monster instances, mine-ables, trees, etc. This provides an easy way for us later to read a Entity.type field that will determine how the !attack command is handled. This design will consider the different commands we want to support later on to further motivate the introduction of entities, then we will proceed to consider how the Entity model should be integrated.

### !attack command
The !attack command is not yet implemented, but it is meant to be general purpose command that has different affects based on the entity type. For example:
* Attack a player or monster, leading to a chance to inflict damage on them.
* Attack a rock preferably with a pickaxe to extract rocks/ores.
* Attack a tree preferably with an axe to extract wood, fruit, and other natural resources.
* Some entities can't be attacked, such as plants, interactions, (doors?), (item instances?), etc.

### !examine command
The !examine command is not yet implemented yet.

### !guard command

### 