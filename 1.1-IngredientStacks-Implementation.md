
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

Testing if an ItemStack matches an IngredientStack, for example in `MyRecipe.matches()`:
```java
boolean match = ingredientStacks.get(myIngredientStack).test(inv.getStack(0));
```