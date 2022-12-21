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

### Consumable Resource Instances
We want certain items to be both consumable and quantifiable. For example, one might gain a large number of berries in their inventory at a time, which have no variance at all. This is represented a bit differently from a ResourceInstance because we need to attribute a food to it so it can be eaten, but also it is different from a ConsumableInstance because we assign a quantity to it. Therefore, we will have our ResourceInstance class include instances of consumable resources so they can include the quantity attribute. The main difference is that the referenced item will now be of type Consumable. Each Consumable will have a is_unique field that is False if it is a Resource, and this determines if it can be combined with other instances of the Consumable. Since the item_id field on ItemInstance can point to any instance of Item, we should be able to substitute either a Resource or a Consumable here. We would just need to ensure that the following is enforce:
1. A ResourceInstance will only ever point to a Resource or a Consumable.
2. A Consumable can only be referenced by a ConsumableInstance and a ResourceInstance.

### Liquids and Containers
Liquids are a type of Consumable that must be put in a container - this could be a bowl, a jar, a pot, etc. The most basic liquid type is water, where 1 unit recovers 1 endurance. This can get complex up to stews, which recover much more stats. Liquids could be considered a type of Resource or even ConsumableResource, but it uses units instead of size and weight.

Liquids will only exist inside a container or inside an Interaction, such as lake or hot spring. Since it will not exist by itself in the world, we will not instantiate instances of Liquids. Instead, we will reference the type of liquid within the Interaction itself or the ContainerInstance, and then attach a quantity to that entity to determine how much of that type of liquid there is. As such, there will be no mixing of liquids allowed. 

Still, we will also allow mixing poisons into a container, which will be difficult to tell. We enable this by adding a separate non-quantified reference to a subclass of Liquid, Poison. Poisons typically have an effect and duration. Typical Poisons will have a potency (how much damage it deals) and how long it will last for. We will probably implement this in conjunction with PlayerConditions, but for now we can assume a Poison will only have damage-per-tick and duration.

### !eat command
Now that we support Consumables and Liquids, we can add the !eat command. When a player uses this on a ConsumableInstance, ConsumableResourceInstance, or (filled) ContainerInstance, the effects of that container will be added to the player, including negative effects, and the item will disappear.
1. Check if the player is in a World zone, and that they are non-incapacitated
2. If the item is a ConsumableInstance, retrieve the HP and endurance stats of the associated Consumable, then delete this instance.
3. If the item is a ContainerInstance, check if the container has any fluid in it. If it does, apply the fluid's properties and reduce the volume of the container by 1 unit. If the volume hits 0, remove the fluid reference by setting it to null. If the container had no fluid in it, send a message to the channel stating the container was empty.
4. If the item doesn't match any of these, don't do anything and send a message to the channel.

### Later on: Item Containers
After a lot of pondering on whether item containers are too complex to include or not, I have decided we are going to include them. However, the only types of item containers will be large containers that are not stored in the inventory. These will differ from accessories like backpacks or sheaths that simply increase your max inventory space.

An example of such a item container would be a barrel or a chest. A barrel would be an Interaction that acts like a massive fluid container, but it can also store items in it. Similarly, a treasure chest stores only items inside of it, but it also can be locked. These containers have a max size that they can include, and they may or may not be portable. A chest would likely not be portable, as would a wardrobe. But a wagon or barrel are both something you might want to move around. So we need a way to move such an object (probably equipping it in the weapon/hand slot) - once this is done, the user will be slowed down by the weight of the item container until it is unequipped/dropped. By slowdown, this means it takes longer to move through zones, and it is harder to dodge attacks. Strength will play the largest factor in how much you are slowed down by carrying these, and how much endurance it drains. However, all of these are things we can deal with later - we will worry about these item containers later.

## Tasks Breakdown
1. Resources and ResourceInstances
  - Change all the current items in items.db to resources (since they are mined)
  - Introduce the new Resource model that inherits from Item, but shouldn't add any additional fields
  - Introduce copper-coin, silver-coin, and gold-coin to the resources
  - Modify the setup_static.py script to properly initialize Resources
  - Create the new ResourceInstance class, which adds on a quantity attribute
2. Utilize Resource listing format
  - Modify !drop, !give, !inventory, and !pickup to utilize the new formatting for Resources
  - New formatting example: iron-ore (10)
  - For !drop, allow the player to supply an argument that includes the amount of a resource that should be dropped (if none provided, we only drop one of them in the inventory)
  - For !give, allow the player to supply a number for the amount of a resource to give (if none provided, we only give one)
  - For !inventory, list out the quantity for each resource (can also do reference number still)
  - For !pickup, allow the player to supply a number for how many of a resource to pickup (if none provided, just pickup one)
3. Consumables
  - Introduce a new subclass of the Item model, Consumable, with the attributes listed above that determine how much you get back when consumed
  - Create a new consumables.db that includes some examples of Consumables
  - In consumables.db, have both a ConsumableResource and a unique Consumable
  - Initialize the new Consumables in setup_static.py
4. Add the ConsumableInstance classes
  - Can just be the same as ItemInstance and WeaponInstance for now - we might add some more fields later so it's good to separate now
5. Add the Fluid model as a subclass of Consumable, and a ContainerInstance class
  - Fluid class doesn't have any additional fields, might set the is_fluid field to True. Size and weight are set to 0
  - Introduce PoisonFluid as a subclass of Fluid
  - FluidContainer will have a max_volume field which indicates how many units of fluid can be held in it
  - FluidContainerInstance will have a volume field that cannot surpass the FluidContainer's max_volume field. This field will determine how many units of fluid is held in the container
  - FluidContainerInstance will have a reference field to a Fluid if the volume > 0, otherwise it will reference null
  - Have a poison reference field that allows this fluid to be poisoned. If the poison field is null, the container is not poisoned.
6. !eat command