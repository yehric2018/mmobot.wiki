## Background/Motivation
In order to add a larger sense of realism in the MMORPG, as well as give much more to explore in the game besides just fighting, I will be introducing an immersive crafting experience to the game. This will allow players to excel in the game not only in fighting, but also in more peaceful aspects that will be essential to surviving in the dangerous world.

The crafting system is universal in that every type of crafting will utilize the same crafting interface with the !craft command. However, different items will require vastly different sets of ingredients, as well as require different skills to be successful in crafting.

## Requirements
- Running the !craft command should take the product as the first argument, followed by a variable list of arguments including all the recipe items
- The !craft command should allow recipe items to be provided in any order
- Have an easy way to add new recipes for items, as well as be able to read recipes (possibly on the Wiki)
- Recipes need to include the following:
  - List of components
  - List of tools and how they will factor into the success rate
  - List of handhelds and how they will factor into the success rate
  - Assessment of how certain skills factor into the success rate
  - A baseline difficulty for each recipe

## Demonstrations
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

### Demonstration 3: Crafting a small-cottage
Here is how you would create a small-cottage, which would act as a minizone once constructed.
- Components: large-brick-wall * 4, stone-roof, wood * 10, chimney
- Tools: None
- Handheld: None
- Baseline:
- Skill(s): masonry, carpentry
There may be several other recipes available for this specific structure. Once constructed, rather than going into inventory, the new small-cottage will show up as a minizone that players can go inside. This recipe is not necessarily finished - we might want to add a door later on, or have a way to repair the cottage later if it gets damaged. As such, it would be useful to include an upgrade command, which allows the small-cottage to take in extra material to change some features of it. We won't expect this structure to get damaged easily (unless a large monster comes in and knocks it over, or if someone crafts a battering ram to destroy it), but a simpler house like a tent made of sticks would have a much harder time.

Another issue with such structures that take a long time to build is that we may want to increment on it over time for the initial construction. The same may go for other items as well. This would allow us to create an initial structure and continue adding bricks to it rather than build the structure all at once. Therefore, we should add support to create some sort of base structure that gets upgraded to the small-cottage after a while. This base structure would already take up space in the surrounding zone such that upgrading it would not modify the space taken up by it. And if we want, we could later destroy the structure to free the space up again. An advantage of allowing such upgrading is that it can allow for collaborative crafting, where multiple people are working on the same recipe at once.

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
  - OPTIONAL: A way to make certain recipes take longer to craft than others (as of now, crafting will be instant)
- Once the crafting command is run, a crafting score is computed using the player's skills, stats, and crafting items. The crafting score resembles the chance of the recipe succeeding.
- If the crafting fails, each component in the recipe has a 30% chance of being lost/destroyed.
- If the crafting succeeds, each component in the recipe is destroyed, and a new item is added to the user's inventory (or dropped on the ground if it is too big).

## High-Level Design
### Recipe Files and CraftingManager
We will add a new directory in our static data directory that contains several different recipe files. This will be a nested directory so it's easy to find the recipes we want, and the file itself will be designated for a specific item, containing parse-able metadata about the recipes for that item. Upon starting up our bot or any program that needs to read these recipes, we will initialize a CraftingManager that reads through this entire directory and constructs an in-memory data structure for the recipes. We do this because it would be overly complex to store such complex recipes within the MySQL database, which has lots of schema rigidity.

### Crafting Utils
Next up, we need to add some crafting util functions to compute a crafting score. This will specifically be for the !craft command rather than the !upgrade command, which we will figure out more of later on. The !craft command requires us to examine the base ingredients of the recipe to make sure they are all included, as well as any tools that are used during the crafting process. After this, we will use the recipe skills and other factors to determine the success rate of the recipe, which will be fed into an RNG to determine if the crafting was successful.

## Dependencies
Based on the above demonstrations and high-level design, this project will take a LONG time to implement, mostly due to the wide variety of items in the game. We want to make sure to allow support for most of the items we want ahead of time so we don't need to worry about large-scale redesigns to our crafting architecture later. As such, we must split it into smaller chunks so we can iterate over time to make progress towards an immersive crafting system.
- Gathering: Be able to pick up various resources from fields and trees, such as berries and wheat which would be used in recipes. This is going to be very similar to mining, except you don't really need an item for it (although your chances of success will improve if you have a knife equipped).
- Chopping Trees: You can chop down trees within a grove to extract a large amount of wood or resources all at once. Not that doing this will likely slow down the production of wood and other resources from that grove, and if all trees in that grove cease to exist, the grove will no longer yield any resources.
- Consuming Items: We want to be able to ensure we can consume the items that we craft, so we will start by generating consumable items in the world and having a player pick it up and use/eat it. Eating food should add several other things as well - increasing HP and endurance, increasing HP and endurance regeneration, and adding some positive/negative conditions to the user, such as getting sick from eating old bread or gaining a morale boost. First things first, we need to actually add food items to the database with the proper stats. After this, we can add a !use or !eat command that will allow us to consume the food.
- Satiety Meter/Death: We added fighting to the game, but you still can't die once your HP reaches 0. We first need to implement the process of incapacitation and death. But also, in order to raise the economic stakes of the world, we should add a satiety meter. This satiety meter will go down over time, but you can increase it by consuming food items. If your satiety meter goes to 0, you will be incapacitated, followed by death. There will be a normal zone for satiety where no effects are added, but being too full or too hungry can decrease other functions.