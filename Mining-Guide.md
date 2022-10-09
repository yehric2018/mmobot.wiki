Minables are entities in the world that contain special materials, which can be used for crafting hard items such as weapons, armor, and tools. Players can mine these minables to extract such materials. Typically mining is done with a pickaxe, which offers the greatest efficacy when mining - although mining can be done with other resources as well.

## Mining Algorithm

### Number of resources extracted

When a player mines a minable, they have a chance to extract a certain number of resources during that one attack on the minable. The `mining_score` resembles a player's chance to receive resources, which is given by the following equation:

```
player_strength * (player_endurance / player_max_endurance) + pickaxe_strength + non_pickaxe_strength / 4 + luck
```

From the `mining_score`, a random number is then chosen from the uniform distribution [0, `mining_score`]. The random number chosen is divided by 20 to determine the number of resources mined during that attack.

### Type of resources extracted
Once a number of resources is chosen, the minable will give random types of resources. The chance for each random resource is based on the composition of the minable. These are the types of resources that can be mined, ordered from most common to rarest (typically):
- Stone
- Iron
- Coal
- Silver
- Gold
- Diamond
- Platinum
Players with higher luck also have a decreased chance of getting stone. The amount of stone ignored from the overall composition is given by the equation: `(luck - 1) * 4`. Compared to the entire composition, this will not make much of a difference.