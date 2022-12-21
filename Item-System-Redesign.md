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
- Add an !eat command that allows you to consume food in your inventory. If used on a container, it will empty the container instead. Eating will provide the specific benefits provided by that food.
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

### Quantitative Items
These are items that are nearly identical, so we can represent multiple instances in one instance. Some examples include coins, ore, wheat, and other resources. We can represent these entities as a separate item called "resources". These resources are simpler items that are specifically used for trading and crafting, and nothing else.