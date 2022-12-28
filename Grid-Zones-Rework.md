## Overview

The zones system will be once again reworked. This means all the hard work I put into adding minizones will be completely undone. :( However, I predict the new system will be much easier to maintain and build upon, allowing an easier extensibility for features that are planned for future iterations, including the combat system, enemy AIs, and construction.

The new system will use a grid based system. Each zone will represent a cell in a 2D grid, and will have exactly 4 adjacent zones which represent the nearby cells that a player can move to. However, a player can be restricted from moving between 2 zones if there is a wall or blockade between the zones. Additionally, in later iterations, each zone could have inclines from left to right and from bottom to top which would impact travel times between zones. Finally, rather than giving a unique name for every zone channel in the Discord server, we allow two channels to have the same name, and instead add a unique ID to identify the zone. We will also attach the channel ID from the Discord server so it's easier to obtain the channel itself later.

## Extensibility

Here, I will highlight some additional features that can be implemented given we use a grid-based system instead.

## Movement

### Construction
Although construction, the crafting of buildings that modify the properties of a zone, will most likely not be added to the alpha or even beta release, moving to a grid based system actually vastly simplifies the creation of buildings.

Before, by introducing minizones, we would allow players to create their own zone into the world by constructing, say, a house. This would take up space in the current zone and add a new thread-based zone that the player could move into. The issue with this is that by joining a thread, you still have read access to the outside zone, so it could get really confusing to see who is in the current zone and who is in a minizone on the side. I eventually planned to resolve this by just using basic zones instead, and constructing an entire new zone instead of a thread. The issue with this is that each Discord server has a maximum of 500 channels, and even if I left space for 400 additional channels to be made outside of the base zones and split the base zones across different servers, there's still the risk of running out of space within the server.

The grid based system would take a different approach to construction. A simple house consists of four walls and a ceiling over a space. So now instead, a player could choose to take a zone of their choosing and transform it into a house. To do this, we would allow a player to build a wall between two zones, which would effectively block the path to the other zone. We repeat this with the other three adjacent zones so now we can no longer travel to adjacent zones. After this, we can add a door to one or more of the surrounding walls to allow people to enter the enclosed zone. Finally, we construct a roof to the zone. Now we effectively have a house! And if we wanted to build a shelter that was even larger, such as a castle, we could simply build the walls around a larger area. This gives players much more creative freedom when crafting, and it frees us up to have a world with more than 400 zones from the getgo.

### Ranged Combat

### AIs

### Climbing

### World Map