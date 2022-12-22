This page will give a list of all the possible commands to do in the MMORPG.

## !attack

```
Usage(s):
    !attack <target>
```

The attack command allows for general attacks, usually using a weapon on some other entity. There are several effects of the attack command, based on what the target is.

### Minables
When attack a minable, this causes the player to mine that entity for resources. You can find more information about this in the [mining guide](https://github.com/yehric2018/mmobot/wiki/Mining-Guide).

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