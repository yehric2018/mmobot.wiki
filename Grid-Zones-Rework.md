## Overview

The zones system will be once again reworked. This means all the hard work I put into adding minizones will be completely undone. :( However, I predict the new system will be much easier to maintain and build upon, allowing an easier extensibility for features that are planned for future iterations, including the combat system, enemy AIs, and construction.

The new system will use a grid based system. Each zone will represent a cell in a 2D grid, and will have exactly 4 adjacent zones which represent the nearby cells that a player can move to. However, a player can be restricted from moving between 2 zones if there is a wall or blockade between the zones. Additionally, in later iterations, each zone could have inclines from left to right and from bottom to top which would impact travel times between zones. Finally, rather than giving a unique name for every zone channel in the Discord server, we allow two channels to have the same name, and instead add a unique ID to identify the zone. We will also attach the channel ID from the Discord server so it's easier to obtain the channel itself later.

## Extensibility

Here, I will highlight some additional features that can be implemented given we use a grid-based system instead.

## Movement
One issue with movement before was that there could be the impression that two zones might be different sizes, so it wouldn't make sense to have the same travel time between them. But now the zones are literally the same size, so it's much easier to justify.

As for how movement would work, a player can run a !navigation command to see which directions they can move. This would likely be just north, south, west, and east. From here, the player can issue a direction to move in, given that they have spent enough time in a zone. The time that a player needs to spend in a zone is based on the mobility, along with other factors like remaining HP/endurance, incline (not a huge priority right now), and if you are pushing an interaction (not a huge priority right now). Additionally, if you want to return from the zone you came in, the time you need to spend in the zone is reduced by half.

### Construction
Although construction, the crafting of buildings that modify the properties of a zone, will most likely not be added to the alpha or even beta release, moving to a grid based system actually vastly simplifies the creation of buildings.

Before, by introducing minizones, we would allow players to create their own zone into the world by constructing, say, a house. This would take up space in the current zone and add a new thread-based zone that the player could move into. The issue with this is that by joining a thread, you still have read access to the outside zone, so it could get really confusing to see who is in the current zone and who is in a minizone on the side. I eventually planned to resolve this by just using basic zones instead, and constructing an entire new zone instead of a thread. The issue with this is that each Discord server has a maximum of 500 channels, and even if I left space for 400 additional channels to be made outside of the base zones and split the base zones across different servers, there's still the risk of running out of space within the server.

The grid based system would take a different approach to construction. A simple house consists of four walls and a ceiling over a space. So now instead, a player could choose to take a zone of their choosing and transform it into a house. To do this, we would allow a player to build a wall between two zones, which would effectively block the path to the other zone. We repeat this with the other three adjacent zones so now we can no longer travel to adjacent zones. After this, we can add a door to one or more of the surrounding walls to allow people to enter the enclosed zone. Finally, we construct a roof to the zone. Now we effectively have a house! And if we wanted to build a shelter that was even larger, such as a castle, we could simply build the walls around a larger area. This gives players much more creative freedom when crafting, and it frees us up to have a world with more than 400 zones from the get-go.

### Ranged Combat
This is one of the biggest motivators to switch to a grid-based system. Bow users need a way to differentiate themselves from traditional melee fighters besides just needing to equip an arrow. I had been throwing around the idea of cross-zone combat for quite a while, but with the grid-system, this seems a lot more natural.

The basic gameplay would go like this: An archer can run some sort of !here command, but supply the adjacent zone they want to view as an argument. This will allow them to also see the players that are in that adjacent zone. From here, since the names of players are only one word, we would allow them to attack the player using the name rather than the mention. So the player in the other zone would get sniped, given that the attack hits successfully. We might even allow them to scout two zones out as well if they have sufficient skill in scouting, though two zones would be the sweet spot in terms of bow accuracy.

### AIs
The AIs in this game have the potential to get pretty complex, and simplifying to a grid-based system allows us to add some more nuances to it. Let's take for example the goblin monster. We will build out a goblin camp from the start that will grow out over time into a goblin empire. However, we will also give goblins the ability to wander around if they so wish. But it would be weird to have the goblin venture too far from their starting zone, so we utilize a "wander" attribute for each monster type, which will determine how far the monster can wander off. If it is going to a zone where the Manhattan distance between the destination zone and the monster's spawn zone is greater than the wander value, we will deny them the opportunity to wander there. Additionally, if they were to chase a player around, they would stop chasing them when the player leaves the bubble, and they might be encouraged to flee to a different zone instead to avoid taking damage.

### Climbing
Inclines can make travel difficult, but as a fellow climber myself, this can be more of an opportunity to exercise skill in climbing/hiking. If an incline has a value of 70 in a direction, we might require a player to take a more roundabout way, UNLESS they have a climbing skill that allows them to go up that way. This would take up a lot of endurance to make their way up, and a lot of zone time as well, but it might as well be worth it for players who are hunting for treasure across the world.

### World Map
If we have like 400 zones in the world (which is likely at this point), it would be good to have a visual representation for that, especially since it's easy to get lost nowadays. I will give that job to someone else when the time comes since I'm not a visual designer. But overall, there's so much that can be done by using a grid based system that wasn't possible before, so it's time to move onto the design for the rework.

## Design

### Changing the Zone model in SQL
The current zone model only has two attributes: channel_name and minizone_parent. This model is going to change drastically.
1. An id attribute that uniquely identifies the zone.
2. A channel_id that is also unique, which allows us to retrieve the channel immediately from the Discord client.
3. The channel_name can stay, but it is no longer the primary key.
4. A guild_id in case we have several different servers.
4. The minizone_parent field can go. Bye bye!
5. The coordinates of the zone in the grid. This can be split across two columns (row, col).
6. Metadata on the different directions: north, west, south, and east, and if we can travel from one to the other. This includes walls and inclines, both of which we should detail in fields. We can store foreign keys to adjacent zones here as well. Overall, each direction will need zone ID, nullable wall metadata (wall health, wall type, door presence, lock on door presence), and incline.
7. We can add a roof field as well if we want, which would be very simple. Not super important right now.

(Note: This design means we will have redundant information for two adjacent zones in terms of the wall behavior. This means changes to a wall needs to be updated in two places. One solution is to have a wall_id for the wall metadata instead which is stored in a Walls table, and have the two adjacent zones share the same wall_id. This way, we just update the value once in the Walls table and the change applies to both - the issue is that a wall might not be the same from both sides.)

From here, all database items that originally pointed to our Zones table now need to use the id field as the reference instead. This is mostly just Entities and ZonePaths, but ZonePaths will probably be removed since there's not really any reason to keep it. So we will remove the ZonePaths table and update Entities and we should be good to go.

### !move, !navigation, etc.
These two commands will need to be reworked using the new model since we no longer use ZonePaths. Instead, we query the current Zone and use the north/west/east/south fields to find all the adjacent zones that we can visit. If there is a wall without a door there, we don't allow travel to that zone.

We will likely need to modify several other commands and tests in order to work with the new zone system.

### Populating the Discord IDs of the channels
We need a way to retrieve the Discord IDs for each channel. Fortunately, we have a create_text_channel method that we can call on the Discord client, which returns the channel created. So on initialization of the server, we create the channel before adding it to the SQL database so we know the channel ID beforehand. As such, we will create an initialization script that takes a guild ID and sets up all the zones using our data structure, then stores them in the database.

## Timeline

1. Create an id field to Zones of type String (this is actually an int, so we will need to cast it to an int every time before doing a get_channel call). Also, create a zone_id field to Entities, though we won't create a foreign key reference yet. Finally, create a channel_id field which will hold the discord ID for the channel later on.
2. Find all the places where channel_name is referenced and try to utilize the new id and channel_id fields wherever necessary. Assume that there can now be two channels with the same name.
3. Create a script that will populate the test Discord server with a simple set of zones and populate the MySQL database with the correct information. Do the same with the dev server.
4. Modify the !move and !navigation commands to no longer use minizones.
5. Once minizones and channel_names stop being used, delete minizone_parent and ZonePaths from the database. Additionally, delete the foreign key constraint for Entities, move the primary key on Zones from channel_name to id, and create the new foreign key from Entities.zone_id to Zone.id. We can now delete the zone attribute on Entities.
6. Do any other additional refactoring and simplification.

## Detailed Design

### Walls
A wall can have many forms. The most simple wall is a fence made of wood - which most people can climb over with ease. Meanwhile, many monsters would not be able to cross over, allowing you to herd cattle within fence bounds. Besides this, you can also have a brick wall, which is pretty sturdy if you have skilled masons constructing it. Walls can be upgraded, which will increase their health and armor in response to attacks. This means if the health hits 0, it will be destroyed. Battering rams can be moved to a zone to deal massive damage to walls. Then there are other walls: natural barriers made of stone like in a cave, or a wall of trees that can be torn down. Either way, since a wall exists inside a zone, we should make it an entity.

Additionally, we want to add doors to these walls so players could pass through. This door can be guarded, this we should make it an entity as well. Additionally, it can be locked from one side, meaning someone coming into the zone that has the locked door what not be able to get into the zone without a key. A player or monster should also be able to guard a door from an opposite zone - for example if a door/wall exists in zone A in between zones A and B, the player could guard the door from zone A or zone B. We wouldn't be able to guard from zone B if there is a wall blocking from that side however, even if the wall has a door on its own, we would guard the door in zone B from zone B rather than guard the door in zone A from zone B.

Overall, this calls for a Wall entity to be created. Such a wall entity will include the following fields:
- hp: If this stat reaches 0, the wall is destroyed. You can increase the hp by doing construction, which we will introduce later.
- armor: Reduces the amount of damage this wall takes from attacks. Many natural walls will just have this set to an absurdly high number to ensure we can't break it.
- completion: How close the wall is to completion, which again we will not use until construction.
- wall_type: We might consider adding something here if more metadata is required. We will definitely need this differentiate fences from normal walls.
- door_id: The door itself will be an entity as well.

As of now, we don't need to add any attributes to the Wall model besides making it an entity that can be referenced by the Zone model. From here we can check if the Zone.north_wall_id for example is null or not, then handle doors in a future iteration. Unless I've miscalculated, adding the Wall should not lead to any circular dependencies.

Later on, once we add doors, we can allow players to guard a zone. If a door/wall exists, they guard the door instead of the wall. So we don't refer to it by the entity ID here.