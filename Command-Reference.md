This page will give a list of all the possible commands to do in the MMORPG.

## !attack

```
Usage(s):
    !attack <target>
```

The attack command allows for general attacks, usually using a weapon on some other entity. There are several effects of the attack command, based on what the target is.

### Minables
When attack a minable, this causes the player to mine that entity for resources. You can find more information about this in the [mining guide](https://github.com/yehric2018/mmobot/wiki/Mining-Guide).

## !craft

```
Usage(s):
    !craft <item to craft> <ingredient 1> <ingredient 2> ...
```

The craft command allows you to construct new items out of the ones in your inventory. See the crafting guide for more information.

The first argument provided is the name of the argument you want to craft.

All the arguments after the first are the reference IDs for the items you want to use in the crafting. This includes ingredients for the recipe and tools present in the zone that will be used for the recipe. You should not include weapons that will be used for the construction (i.e. hammers, axes, knives) - instead you should equip the item before crafting.

If you do not have enough endurance to craft the recipe, the craft will fail with an error. If you want to expend some HP to make up for the remaining endurance cost, use !craftx instead.

## !craftx
```
Usage(s):
    !craft <item to craft> <ingredient 1> <ingredient 2> ...
```

This is the same as the craft command. However, if you are low on endurance, this command will allow you to spend HP in addition to endurance for crafting the item. If you have enough endurance for the recipe and use !craftx, no HP is used up.


## !drop
```
Usage(s):
    !drop <item id>
    !drop <item name>
    !drop <inventory index>
```

The drop command removes the designated item from the player's inventory and moves it as part of the outside zone. If the dropped item is currently equipped, the item will become unequipped.

## !eat
```
Usage(s):
    !eat <food>
    !eat <container>
    !eat <container> <units>
```

The eat command will allow you to consume food in your inventory, which will cause you to recover some stats. If eating food from a container, you can indicate how many units to eat at a time - if no units are provided, you will eat a single eat from the container.

## !equip
```
Usage(s):
    !equip <item id>
    !equip <item name>
    !equip <inventory index>
```

The equip command will move an equip-able item from your inventory to the corresponding equipment slot (only weapons for now). This only works for items that are currently in your inventory and are able to be equipped.

## !give
```
Usage(s):
    !give <player_name> <item id>
    !give<player_name> <item name>
    !give<player_name> <inventory index>
```

Give an item in your current inventory to a designated other player.

## !here
```
Usage(s):
    !here
```

Displays information about the current zone - including navigation, interactions, and loot.

## !inventory
```
Usage(s):
    !inventory
```

List out the items currently in your inventory.

## !move
```
Usage(s):
    !move <zone_name>
```

Moves the player from the current zone to an adjacent zone.

## !name

## !navigation
```
Usage(s):
    !navigation
```

Display the names of zones that are reachable from the zone the player is currently in.

## !pickup

## !unequip