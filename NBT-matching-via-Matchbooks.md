# NBT Matching
IngredientStacks use a `Matchbook` to match NBT. `IncubusMatches` contains all available ways to match nbt. Those predefined match types should suffice for most use cases, but you are always free to create your own.

A `Matchbook` can contain a list of nbt requirements that can be combined via `and` / `or`.


## Example: Matching NBT
This example snows requiring a Snowball enchanted with Sharpness 2-5 as ingredient.

```json
{
  "type": "mymod:example_recipe",
  "input": {
    "item": "minecraft:snowball",
    "matchbook": {
      "mode": "AND",
      "matches": [
        {
          "type": "enchantment",
          "key": "Enchantments",
          "minLevel": 2,
          "maxLevel": 5,
          "enchantmentId": "minecraft:sharpness"
        }
      ]
    }
  },
  "output": "minecraft:ice"
}
```
