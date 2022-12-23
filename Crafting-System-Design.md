## Background
The Crafting System will allow players to create new items using the resources scattered across the MMORPG world. This will give players things to do outside of just combat, which will be implemented after this.

## Requirements
- Create a !craftinfo command that takes in an item and lists recipes for that item, as well as the min/max endurance spent (based on tools provided)
- Create a !craft command that takes the recipe for the item and the provided items, then creates the item while taxing the player's endurance
  - If the player doesn't have enough endurance, the crafting fails early, and we will suggest using !craftx instead
- Create a !craftx command that does the same as !craft, but ignores warnings about using up more than the player's endurance

## High Level Design
We will begin by creating an in-memory ItemManager that stores all the craftable items and their recipes. We can do this because this is static data that will only be changed on the development side, so we shouldn't expect any inconsistencies. We will eventually transition all the static data (except for zones) outside of the MySQL database. The ItemManager will act as a quick hashmap to retrieve stats and recipes without having to go through the pain of joins in the database. After the ItemManager is in-place, we can do in-memory joins instead of database joins.

The next step is to begin developing crafting utils. We will need the following functions:
1. Determine how much endurance will be used up by a given recipe for a specific player
    - We look at the recipe itself and excess skill in any required skills to get the base endurance used
    - Subtract the tool/handheld amounts to see the new endurance
    - Return the endurance as an int
2. Given a list of ingredient/tool reference IDs, determine if everything needed for a recipe is provided
    - For each ingredient/tool, find the corresponding static item and divide the provided items into ingredient/tool/container/handheld
    - Pass the lists of ingredients/tools/containers/handhelds into a Recipe.can_craft function that returns an endurance number and tells us if the recipe is possible or not
    - If the recipe is possible, we use the used endurance of the recipe to do stat computation
3. This should be enough to add the bot commands that we want

## Detailed Design

### Recipe Class
The Recipe class will store all the metadata for each recipe. These Recipes will be stored in memory within the ItemManager when the command_bot starts up. The Recipe class has the following functionality:
- Store metadata for the recipe, including base endurance, ingredients, tools, handhelds, etc.
- can_craft function that takes in ingredients/tools/containers/handhelds as 4 separate lists, as well as the player. This returns an endurance number representing how much energy the recipe will take up. If they cannot create the recipe (don't have the right ingredients), or if there are excess ingredients, this function will return -1. If this is the case, we should also provide a list of the ingredients that are missing so we can display them to the user later. We will make sure the endurance number is always positive if the player has the correct ingredients.
- embed: Function that returns an embed that can display this recipe to people in the Discord server

### ItemManager Class
The ItemManager class will store all information of items in a dictionary, where the keys will be the item IDs and the values will be Items themselves. We will also store a list of all the recipes for each item (which can be empty). The main functions this ItemManager needs to support is:
- can_craft: Similar to the Recipe class, but it will run through every recipe for the given item and determine if at least one of them is possible. If multiple recipes are possible (which is unlikely), it will choose the recipe with the least endurance expended.
- recipes_embed: Function that returns an embed that can display all recipes for a given item to people in the Discord server

### Crafting Utils
Some util functions to provide include:
- A function to separate the list of arguments into four lists: ingredients, tools, handhelds, containers
  - We will need to get the whole inventory and zone loot to search for tools in particular
  - Handheld will just check the equipped weapon id and the inventory
  - Ingredients and containers must be in your inventory
- A function to determine if the crafting will sap HP, and if it would kill the player given they used !craftx
- A function that combines all this logic:
  - Separate the ingredients into the four lists
  - Pass the list into ItemManager.can_craft to determine how much endurance is used up
  - If doing !craft, compare the endurance to the current_endurance. If you will lose HP, cancel the crafting.
  - For both !craft and !craftx, check if you will die from crafting this. If you will die, cancel the crafting.
  - Once we are safe to go, subtract the endurance (and maybe HP), delete all the ingredients (but not the tools or handheld), and add the new item to the inventory.

### Crafting commands
- The !craft command and !craftx will use the same crafting util function, but will supply something different for a use_hp argument.
- The !craftinfo command will take in an item, then call the function made in ItemManager to get the embeds for the command