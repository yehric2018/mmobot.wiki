## Overview

There are two main ways to obtain items/resources in the game (crafting doesn't count since you utilize items you already have). These two methods are:
1. Killing a monster and getting drops from them.
2. Extracting the items from a resource pool.

For the first method, all we need to do is populate the monster's inventory when they spawn. Upon death, we already have them programmed to drop their inventory, so we can just give them all the loot they will drop beforehand. So in summary, this should already be taken care of.

The second method includes the following resource pools:
1. Mines that you run !mine on with a pickaxe to extract rocks, minerals, and ores.
2. Trees that you run !chop on with an axe to extract wood.
3. Fields that you run !harvest on with a scythe to extract crops, food, plants, etc.
4. Water Sources that you run !fish on with a fishing rod to extract fish.

We already introduced mining to the game, which requires using the !attack command on a Minable. The issue with this is that it is not scalable to include other resources we might want to introduce later (for example, previous gemstones). Additionally, this model was built without the other resource pools in mind, so we might want to adjust them to all use a common model in order to make it easy to add more varied resource pools later on. Additionally, each type of ResourcePool should include some extensibility so we can add more fine-grained functionality to each one. With the restatement of resource pools up above, I believe the process of resource extraction has been greatly simplified.

## Design

### Database

The ResourcePool class will live as a table in the database called `ResourcePools` that extends interaction. This means that there should be a unique name for each ResourcePool, and we would be able to get more information later on. The ResourcePool class will have 4 subclasses: MineSource, TreeSource, FieldSource, and WaterSource - all of which does not add on new columns in addition to ResourcePool, but allows us to extend upon each type later on by creating a table for each.

The ResourcePool table doesn't include any new columns for now, either. However, it will utilize some relationships based on the next table we introduce.

The Yields table will be introduced to store data on what resources can be yielded from each resource pool. This will include the following columns.
- pool_id: The primary key to the resource pool this points to.
- item_id: The id of the item that can be extracted from this pool.
- amount: A float that represents the quantity that exists in this resource pool.
- fixed_regen_rate: How much the amount will be increased in a 24 hour period. Usually this is a smaller number in favor of percent_regen_rate.
- percent_regen_rate: The percentage at which the amount is multiplied within a 24 hour time span. This will also be a float. This means when a resource runs out completely, it is unlikely to be replenished, encouraging people to conserve the resources in a given pool.

Then, ResourcePool will have a relationship to Yields so we can pull all the resources that are yielded by that ResourcePool. Note that the Yields table can, and often will, have rows where the item_id is None. This will represent the chance of getting nothing from the resource.

### Commands

We will remove mining from the !attack command and put it in a separate !mine command. This command should be very similar to the other commands for !fish, !harvest, and !chop. The main gist of the functionality is:
1. Check if the player has a proper weapon for the job equipped. If they do, we can subtract from the estimated endurance cost.
2. Check if we have enough endurance to use the endurance cost up. If not, display an error and return.
3. Compute an extraction score. This will based the player's strength, the equipped weapon, and the skill level in that area. This determines how many resources you get to extract.
4. For each try you get from the extraction score, check the ResourcePool's yields and compute a running sum array based on the resource composition (including None values in item_id). Select a random number from the total composition and find where it lies in the composition array.
5. If it lands in the None zone for item_id, no resources are extracted in this try. Finish the remaining tries.
6. If it lands in any other zone with a non-None item_id, create a new instance of that item and put it in your inventory, displaying a success method. Decrement the Yields.amount field by 1.
7. Once all tries are used up, make sure to subtract the endurance cost and commit the results back to the database.

Since we need to generalize this for all four types, we can supply extra parameters to the resource extraction function. These parameters would take in the required skill and the optional weapon type. The rest should be available from just the player info and the ResourcePool info from the database.

### Regeneration Job

This part is optional for now, since we don't expect the need to regenerate resources as of now. We can add a quick job in our events_bot.py that will run through all the ResourcePools in the database and increment the amounts based on percentages. We can also check for ResourcePools that are completely depleted and remove them from the database. We can have a job that searches for seeds in the zone, which could spawn new ResourcePools (mostly just trees and fields).