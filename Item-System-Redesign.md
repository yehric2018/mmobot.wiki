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
- We will add new classes of items for consumables, item containers, and liquid containers:
  - Consumable: Has a set expiration time, satiety, base quality
  - Consumable Instance: Has additional quality, age (determined by item creation time), the type of poison it has (if any), and how well cooked it is. Eating food that is too old or not cooked well enough can lead to sickness, which we will introduce later.
  - Container: Has a base size, max size, base weight, whether it is rigid or not, and whether or not it can hold fluid. Rigid containers have a higher base size, but doesn't expand when more items are put into it. Non-rigid containers have smaller base size, and expand when items are put into it.
  - Container Instance: The only thing this has is a reference to a liquid type, and a quantity of the liquid. If the liquid reference is null and the quantity is 0 (both of these are true at the same time), then we can put other item instances in this by including a container_id field in every item instance. We will allow only one or the other: If there are items in the container, we don't allow adding fluid; if there is fluid in the container, we don't allow adding items. You can drink fluid from this instance to replenish endurance instantly.
- We will add a satiety stat. If this stat is within or above the "normal range", you will regenerate hp and endurance at a normal rate. However, being above will make you full, which hinders your mobility and dexterity. Being below will hinder any hp or endurance regeneration. After this, we will need to modify the events_bot to not recover hp or endurance when hungry.