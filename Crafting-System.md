Crafting is the main way to use materials to construct new items. There are several different types of crafting, but they all use similar systems of calling a craft command with the items that you want to use.

Some categories of crafting include:
- Blacksmithing: Creating items out of metals
- Weaving: Creating attire out of silks, cloths, etc
- Cooking: Creating food items that can be eaten
- Masonry: Creating items out of stone
- Carpentry: Creating items out of wood

## Example: Constructing an iron sword
1. Need to have the proper ingredients: 1 iron-sword-billet
2. Run a !craft iron-sword command, listing out all the ingredients you will use, as well as any tools used
3. A crafting score will be determined, which is how much endurance you will lose from crafting the item. The crafting score is determined by:
  - Base recipe difficulty
  - Skill levels demanded by the recipe (having higher skill level will decrease the endurance used)
  - Tools utilized: In this case, providing an anvil and having a hammer equipped will greatly decrease the amount of endurance lost)
4. After the crafting is finished, you lose endurance and gain an iron-sword in your inventory. For the iron-sword, this is generally a very arduous task and will use up lots of endurance.

## Crafting recipes
The items in a crafting recipe fall under 3 categories:
- Ingredients: Items that are used up in the recipe to construct the item.
- Tools: Optional items that are not used up in the recipe and are not required. If they are included, they will increase the chance of recipe success, as well as the quality of the finished item.
- Handheld: An item that you equip in the weapon slot when crafting. If the proper tool is equipped, this will increase the chance of recipe success, as well as the quality of the finished item.
For the iron-sword recipe above, the iron-sword-billet is the only ingredient in the recipe. The anvil is a tool, and the only tool for this recipe. Finally, the handheld is the hammer. The quality of the tool and handheld will both also contribute to the success chance for the recipe.

When !craft is used, the player will lose some endurance based on the difficulty of the recipe. You can run a !craftinfo command to get information on recipes, including how much endurance it will take you at the moment. Once !craft is used, the endurance is lost, the ingredients are used up, and the new item is created, replacing the first ingredient provided in your recipe list.
