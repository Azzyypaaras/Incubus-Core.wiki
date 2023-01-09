Incubus Core supplies a new variant for recipe ingredient to be used by mods, called **IngredientStacks**.

Features:
* Item and Tag matching (similar to vanillas Ingredient)
* Count matching
* NBT matching

# Examples
A hypothetical recipe of the mod `mymod:example_recipe` that uses IngredientStacks as input

## Example 1: Requiring a # of input items
This example snows requiring 2 snowballs as ingredient.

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

## Example 2: Matching NBT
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

# Implementation

Using IngredientStacks is straigtforward. Instead of serializing an ingredient in your RecipeSerializer, you serialize IngredientStacks instead via the helper methods in `RecipeParser`.

## Serializing & Deserializing

Serializing a single IngredientStack:
```java
JsonObject ingredientStackObject = JsonHelper.getObject(jsonObject, "center_ingredient");
IngredientStack ingredientStack = RecipeParser.ingredientStackFromJson(ingredientStackObject );
```

Serializing a list of IngredientStacks:
```java
JsonArray ingredientArray = JsonHelper.getArray(jsonObject, "ingredients");
List<IngredientStack> ingredientStacks = RecipeParser.ingredientStacksFromJson(ingredientArray, ingredientArray.size());
```

Serializing & Deserializing an IngredientStack in your recipe serializer to and from a PacketByteBuf:
```java
@Override
public void write(PacketByteBuf packetByteBuf, MyRecipe recipe) {
	recipe.centerIngredient.write(packetByteBuf);
	[...]
}

@Override
public MyRecipe read(Identifier identifier, PacketByteBuf packetByteBuf) {
	IngredientStack centerIngredient = IngredientStack.fromByteBuf(packetByteBuf);
	[...]
}
```