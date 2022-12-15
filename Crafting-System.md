Crafting is the main way to use materials to construct new items. There are several different types of crafting, but they all use similar systems of calling a craft command with the items that you want to use.

The categories of crafting are:
- Blacksmithing: Creating items out of metals
- Weaving: Creating attire out of silks, cloths, etc
- Cooking: Creating food items that can be eaten
- Masonry: Creating items out of stone
- Carpentry: Creating items out of wood

## Example: Constructing an iron sword
1. Need to have the proper ingredients: 1 iron-sword-billet
2. Run a !craft iron-sword command, listing out all the ingredients you will use
3. If all the proper ingredients are present, the success rate of crafting will be based on the following factors:
    - If the iron-sword-billet was heated very recently, the chance of success will increase greatly
    - If an anvil reference is included in the ingredient list, the chance of success will increase greatly
    - If a hammer is currently equipped, the chance of success will increase greatly
    - Smithing skills and other skills to make the weapon
    - Dexterity will have a big impact on crafting success
    - Being in good physical condition: high HP and high endurance
4. If the crafting is successful, you will lose all the items in your inventory related to that, and you will gain an iron-sword!
5. If the crafting is unsuccessful, you lose approximately 30% of the items you used to craft at random

## Crafting recipes
The items in a crafting recipe fall under 3 categories:
- Components: Items that are used up in the recipe to construct the item.
- Tools: Optional items that are not used up in the recipe and are not required. If they are included, they will increase the chance of recipe success, as well as the quality of the finished item.
- Handheld: An item that you equip in the weapon slot when crafting. If the proper tool is equipped, this will increase the chance of recipe success, as well as the quality of the finished item.
For the iron-sword recipe above, the iron-sword-billet is the only component in the recipe. The anvil is a tool, and the only tool for this recipe. Finally, the handheld is the hammer. The quality of the tool and handheld will both also contribute to the success chance for the recipe.

Each recipe will have a crafting time and crafting difficulty. The time will determine how long you need to craft for, and the difficulty works with your skill level, dexterity, etc. to determine the success rate of the recipe. Crafting time is also variable based on the crafter's skill level.

### Demonstration 1: Crafting a stone-handaxe
We use the stone-handaxe as an example because it is one of the easiest items to craft, and it doesn't require many items.

The player will run a command like `!craft stone-handaxe /abc`. A crafting score will be determined, then we determine if the recipe succeeded or not. Based on the outcome, we will update the player's inventory and update the player on the frontend.
