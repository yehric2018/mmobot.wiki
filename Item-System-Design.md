## Background
The item system allows players to carry items that can have special effects. There are several nuances with the item system that will be needed to make this game feel more realistic. We should take all of these nuances into consideration to figure out the best design for the system going forward.

### Items in Inventory
Players have a fixed maximum "size" of their inventory. This means the sum of the carried items in their inventory cannot exceed this number. This limit is consistent for all players unless they have a bag/container equipped as an accessory, which can increase the maximum size limit. Monsters are also able to carry this kind of equipment, and additional items with them.

Additionally, each item has a weight. While there is no limit to how many items you can carry, having too heavy of an inventory will reduce your mobility and endurance, making it more difficult to do things. This weight penalty is reduced by having a higher strength stat.

There are three types of equip-able items: Weapons, attire, and accessories. Even if equipped, these items will start be considered part of your inventory.

When a player or monster dies, other players can loot their inventory.

### Dropped Items
Items don't need to be on a person, we can have "dropped items" in any zone that can be picked up by any player. Players that have an item in their inventory can run a !drop command to turn the current item into a dropped item. There is not really an difference between dropped items and inventory items - they are in essence the same item instance as before.

### Arrows
People who use a bow and arrow can equip their bow, then equip an arrow in their bow to fire at an enemy. Therefore, we need to add support for equipping an arrow only when a bow is equipped.

Additionally, when a target is hit, the arrow should be "taken" by the target, but not as part of their inventory. This is akin to having an arrow stuck in your body. The player can "drop" the arrow in their body, which will inflict additional damage to them, and when they die, other players can loot the arrow from them. This gives archers a way to retrieve and reuse an arrow once it's been shot. The quality of the arrow might not be as good once it hits a target.

### Fluids
Fluids include things like potions, waters, and toxins. They require an external container like a glass jar or a vial in order to be carried. This would likely be stored in the inventory as a container item, but it would give you a description of what is inside the container (unless it's empty of course). As of now, it might be too complicated to make the fluid take up additional weight if added to a container, so we won't consider that for now.

### Poisoning items
Weapons and fluid containers can be poisoned by using a poison item on them. Once used, we keep track of what kind of toxin was placed into the item, and people who consume the container or are hit by the weapon should be inflicted with the poison status.

### Referencing Items in commands
When running a !give command, !use command, !get command, or a !drop command, how do we know which item is being referred to? This can get confusing: Suppose in one zone we have a desert-scimitar in Player1's inventory, 2 desert-scimitars dropped in the zone, and a desert-scimitar on dead Player2's body that can be looted. So if someone were to run `!get desert-scimitar`, which desert-scimitar are they referring to? There may be a case where a player doesn't care which one they pick up, and it just chooses one at random. That is more complex and we can implement such functionality later. For now, we should have a way to select a specific item instance to pick up. This will allow users to know exactly what item they are interacting with when running a command so they don't make mistakes.

## Design
To account for all these issues, we need to make each item instance more complex. As such, we will introduce the ItemInstance model, which can be subclassed to allow for various other instances. This gives our original many-to-many relationship much more capabilities, as before it was limited to representing all item instances the same.

### ItemInstance
ItemInstance highlights the existence of an item at a particular location - either in an agent's inventory or dropped in a zone. When the ItemInstance is moved from one location to another, the field of the owning user or zone name is changed to null, allowing that row entry to be invalidated. Therefore, it would never get queried when we are searching for all the items in a zone or inventory.

ItemInstance will include the following fields:
- player_name: A foreign key that points to the name of the player whose inventory this ItemInstance is a part of. Exactly one of player_name and zone_name must be non-null.
- zone_name: A foreign key that points to the name of the zone this ItemInstance is dropped in. Exactly one of player_name and zone_name must be non-null.
- item_id: The id of the item that this ItemInstance is a type of.
- reference_id: An id that will help to uniquely identify this ItemInstance. This will form a unique constraint with item_id.
- nickname: This will be set to None for now and will be optional. Later if we want to add functionality for nicknaming items in an inventory, we can add a unique constraint of (nickname, player_name) so players can name their items.

With these changes, player inventories will become a collection of ItemInstances instead of Items. Additionally, we will append '-(reference_id)' to the end of every ItemInstance name in the game so it can be uniquely identified.

### WeaponInstance
WeaponInstance is a subclass of ItemInstance. It is used to represent equip-able weapons while also including other statistics such as weapon condition, if it's poisoned, or if it has an arrow equipped with it, which the WeaponInstance will have a foreign key to reference. Another option is to make a subclass of WeaponInstance, BowInstance, which would separately handle the arrow.

### ArrowInstance
ArrowInstance is a subclass of ItemInstance. Like weapons, arrows also have a condition and can be poisoned.

### FluidContainerInstance
FluidContainerInstance is a subclass of ItemInstance that represents a fluid container that can hold fluid inside of it. Extra fields this has includes a reference to a Fluids table that determines the type of fluid inside (if there is any), and what kind of poison the fluid container might have inside of it. Note there is a distinct difference fluid container and container, as container pertains to a type of accessory that can hold more items.

## Project Dependencies
We need to create a general model that will encapsulate both Players and Monsters. We also need to finish defining the Zone model.