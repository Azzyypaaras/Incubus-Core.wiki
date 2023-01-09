Incubus Core supplies a new variant for recipe ingredient to be used by mods, called **IngredientStacks**.

Features:
* Item and Tag matching (similar to vanillas Ingredient)
* Count matching
* NBT matching

# Examples: Requiring a # of input items
A hypothetical recipe of the mod `mymod:example_recipe` that uses IngredientStacks as input. This first example shows requiring 2 snowballs as ingredient.

```json
{
  "type": "mymod:example_recipe",
  "input": {
    "item": "minecraft:snowball",
    "count": 2
  },
  "output": "minecraft:ice"
}
```

Similar to vanilla ingredients, you can also use the `tag` keyword to require items with a set item tag, in this case "minecraft:pickaxes".

```json
{
  "type": "mymod:example_recipe",
  "input": {
    "tag": "minecraft:pickaxe",
    "count": 2
  },
  "output": "minecraft:ice"
}
```