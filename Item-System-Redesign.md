## Background
Currently our database allows us to store the following:
- Weapons: Equipped in weapon slot to attack people or do some mining
- Resources: Mined from minables, used for crafting
- Attire: Can be worn and used as armor
We need to expand our database so that we can also hold the following:
- Consumables: Anything that you can eat. Has an age, expiration time, satiety, added conditions, seasoning, etc.
- Liquid Container: Something that you can put liquid inside of, such as spring water, potions, or liquid poison. The weight of the container depends on how full it is, and it has a certain size that determines how many units of a liquid can go inside.
- Item Container: Something like a backpack you can put items inside of to expand inventory. The weight of the container depends on how full it is, and it has a certain capacity that it can carry. You cannot nest item containers inside of other item containers.
- Currency: We call a "chip" the smallest unit of metal extracted from ore (created via smelting). Chips can be used as currency, or they can be combined with other chips to weld into other metal structures. They don't really do much besides this, and all instances are identical.
We need to remake our item system in a way such that it will be easy to make changes later on, as well as make it easy to add additional items over time.

## High Level Design
- To reduce an explosion of common items (items only used in crafting or trading, such as iron-chip) in the database, we will add a quantity attribute that allows us to merge multiple of those item instances into a single item instance.
  - We will compute the weight of this combined item as instance.quantity * item.weight and the size of this combined item as instance.quantity * item.size.
- We will add new classes of items for consumables and liquid containers:
  - Consumable: Has a set expiration time, satiety, base quality
  - Consumable Instance: Has additional quality, age (determined by item creation time), the type of poison it has (if any), and how well cooked it is. Eating food that is too old or not cooked well enough can lead to sickness, which we will introduce later.
  - Container: Has a base size and weight. Putting liquid into a container would not increase the size or weight since it is set (for simplicity's sake).
  - Container Instance: The only thing this has is a reference to a liquid type, and a quantity of the liquid. If the liquid reference is null and the quantity is 0 (both of these are true at the same time), then the container is presumably empty. We also allow for hearty liquids (stews) with increased quality to be put in such containers, as well as poisoned liquids. The quality of the liquid and whether or not it is poisoned can be put in separate fields for the container class.
- Support the !eat command that allows you to consume food in your inventory. If used on a container, it will empty the container instead. Eating will provide the specific benefits provided by that food.
  - Increase HP by a certain amount
  - Increase/decrease endurance by a certain amount
  - The food/drink might have an impairing affect (i.e. alcohol)
  - If the food is poisoned, the player will have poison applied
  - Other conditions may be applied to the user, but the above are the main ones
- Be able to gather food items to eat right away, such as berries

## Technical Design

### Consumable Item Type
Consumable items are those that can be eaten. These items will extend the existing Item model, but adding on the following attributes:
- HP: Amount that the HP changes when eating this item
- Endurance: Amount that the endurance changes when eating this item
- Impairment: General number that decides how drunk the player will become after eating this item
- HP Relief: Makes you numb to certain pain. Eating this item will add a buffer to your HP temporarily, which can help you do tasks better such as fighting or mining. However, your actual HP would not be impacted by this value.
- Endurance Relief: Does this same as HP relief, but for your endurance stat.
- Relief Duration: Determines how many turns before your relief wears out.

### Quantitative Items: Resources
These are items that are nearly identical, so we can represent multiple instances in one instance. Some examples include coins, ore, wheat, and other resources. We can represent these entities as a separate item called "resources". These resources are simpler items that are specifically used for trading and crafting, and nothing else.

Since each individual item might be very small, we will change the size and weight attributes to be floats rather than ints. This will allow us to use arbitrarily small units for size, especially when do quantities. A ResourceInstance will point to a reusable Resource in the database and contain the quantity (but no quality).

We also might want to be able to eat some of these food items - berries should be immediately edible, for example, and the same goes for meat. One berry would probably only recover 1 HP and MAYBE 1 endurance. So we want this to be both a type of resource and type of food. To add support for this, we will introduce some redundancy by having an ConsumableResource type, which has the same attributes as Consumables but will not be of type Consumable. ConsumableResource will inherit Resource.

### Liquids and Containers
Liquids are a type of Consumable that must be put in a container - this could be a bowl, a jar, a pot, etc. The most basic liquid type is water, where 1 unit recovers 1 endurance. This can get complex up to stews, which recover much more stats. Liquids could be considered a type of Resource or even ConsumableResource, but it uses units instead of size and weight.

Liquids will only exist inside a container or inside an Interaction, such as lake or hot spring. Since it will not exist by itself in the world, we will not instantiate instances of Liquids. Instead, we will reference the type of liquid within the Interaction itself or the ContainerInstance, and then attach a quantity to that entity to determine how much of that type of liquid there is. As such, there will be no mixing of liquids allowed. 

Still, we will also allow mixing poisons into a container, which will be difficult to tell. We enable this by adding a separate non-quantified reference to a subclass of Liquid, Poison. Poisons typically have an effect and duration. Typical Poisons will have a potency (how much damage it deals) and how long it will last for. We will probably implement this in conjunction with PlayerConditions, but for now we can assume a Poison will only have damage-per-tick and duration.

### !eat command
Now that we support Consumables and Liquids, we can add the !eat command. When a player uses this on a ConsumableInstance, ConsumableResourceInstance, or (filled) ContainerInstance, the effects of that container will be added to the player, including negative effects, and the item will disappear.
1. Check if the player is in a World zone, and that they are non-incapacitated
2. If the item is a ConsumableInstance, retrieve the HP and endurance stats of the associated Consumable, then delete this instance.
3. If the item is a ConsumableResourceInstnace, do the same as ConsumableInstance, but instead of deleting the instance, reduce the quantity by 1. If the quantity hits 0, we will delete the instance.
4. If the item is a ContainerInstance, check if the container has any fluid in it. If it does, apply the fluid's properties and reduce the volume of the container by 1 unit. If the volume hits 0, remove the fluid reference by setting it to null. If the container had no fluid in it, send a message to the channel stating the container was empty.
5. If the item doesn't match any of these, don't do anything and send a message to the channel.