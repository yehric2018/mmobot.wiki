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
    - Pass the lists of ingredients/tools/containers/handhelds into a Recipe.can_create function that returns an endurance number and tells us if the recipe is possible or not
    - If the recipe is possible, we use the used endurance of the recipe to do stat computation
3. This should be enough to add the bot commands that we want