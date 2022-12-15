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

When the craft command gets executed by a player, we begin by searching up the recipe they provided. This recipe will likely be listed out in a file specifically for stone-handaxe, which will list out all the possible recipes for stone-handaxe. For now, stone-handaxe will have two recipes:
- Recipe 1:
  - Components: 2 stone
  - Tools: None
  - Handheld: None
  - Baseline: 30
  - Skill(s): Knapping * 1.0 (This means having 0 knapping skill will result in a 30% chance of success, while 30 knapping skill will result in a 60% chance of success)
- Recipe 2:
  - Components: 1 stone
  - Tools: None
  - Handheld: Knife/Handaxe (If a knife/handaxe is equipped, add the item's craft bonus to the crafting score. The stone-handaxe has a craft score of 60)
  - Baseline: 0
  - Skill(s): Knapping * 1.0 (This means having 0 knapping skill will result in 0% + knife craft chance of success, while 30 knapping skill will result in 30% + knife craft chance of success)

If a single stone is provided for the craft command, then the first recipe will be executed. If two stones are provided, then the second recipe will be executed. In this case, it's better to do recipe 2 if you have the right handheld, but recipe 1 will be good if you have several stones with no handhelds available.

The bot will match the ingredients to a recipe, then use the included items to compute the crafting score, which will be done in a separate utility function. This will require us to pull up the player's stats and skills from the database to include in our calculations. Once this is run, we run RNG to figure out if the crafting was successful or not.

This is an example of knapping, which is a very simple type of crafting. As such, the knapping skill maxes at 30. We also need to introduce a KNAPPING_SCORE_RATIO that will determine how much a knapping skill point will increase the crafting score by. For now, the score ratio is 1.0.

### Demonstration 2: Crafting sourdough-bread
Here is the main recipe for sourdough-bread:
- Components: dough
- Tools: oven
- Handheld: None
- Baseline: 0
- Skill(s): Baking, Cooking
Fun Fact: You can make dough by mixing flour and bread. You can make flour using wheat.

Cooking is MUCH more complex than knapping. Some extra complexity that cooking entails includes:
- The quality of the food depends on the quality of the ingredients
- Other factors of the ingredients affects the quality of the food: in this case, giving the dough time to rise over time will lead to better bread)
- Extra ingredients can be added to the bread to make it taste better, such as salt, or we can add poison to the dough potentially to kills someone with the bread
Therefore, cooking is probably something we should implement later - although we should plan for the introduction of cooking.

### Demonstration 3: Crafting a brick-house

### Demonstration 4: Crafting an iron-axe
Here is the recipe for the iron-axe:
- Components: iron-axe-head * 1, wooden-axe-handle * 1
- Tools: None
- Handheld: None
- Baseline: 50
Skill(s): hafting (A very simple skill that maxes at 5 skill points. Each skill point increases the success rate by 10%, so skill ratio is 10)

### Demonstration 5: Crafting a scholars-robe
Here is the recipe for the scholars-robe, a robe intended to be worn by more wealthy players:
- Components: silk-thread * 15, leather * 2, purple-snail-dye, golden-dye
- Tools: None
- Handheld: None
- Baseline: 0 (or a negative number, since this is a more difficult recipe)
- Skill(s): weaving, dyeing
This one is pretty self-explanatory - the only added complexity is that the skill of the crafter will also determine the quality of the finished product, just like food. The quality of the ingredients will not impact the final product much since we don't anticipate the ingredients will even have a quality attribute.