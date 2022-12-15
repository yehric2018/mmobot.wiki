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
  - OPTIONAL: A way to make certain recipes take longer to craft than others (as of now, crafting will be instant)
- Once the crafting command is run, a crafting score is computed using the player's skills, stats, and crafting items. The crafting score resembles the chance of the recipe succeeding.
- If the crafting fails, each component in the recipe has a 30% chance of being lost/destroyed.
- If the crafting succeeds, each component in the recipe is destroyed, and a new item is added to the user's inventory (or dropped on the ground if it is too big).