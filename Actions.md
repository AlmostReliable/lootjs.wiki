# Intro
**Actions** are used to change the current loot pool outcome or to trigger effects. You can simply chain multiple **actions** together. For every `Loot Modification`, you need at least one **action**.

# Actions
## `thenAdd(...items)`
Adds one or multiple `items` to the current loot pool. 
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .thenAdd("minecraft:flint");
});
```

## `thenRemove(ingredient)`
Removes all `items` from the current loot pool which matches the given `ingredient`.
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .thenRemove("minecraft:flint");
});
```
## `thenReplace(ingredient, item)`
Replaces all `items` from the current loot pool which match the given `ingredient`.
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .thenReplace("minecraft:flint", "minecraft:diamond");
});
```
In this example, we want to replace flint with diamonds in the gravel loot pool.

## `thenModify(ingredient, callback)`
For every `item` in the current loot pool which matches the given `ingredient`, a callback will be called. **LootJS** will pass the `item` into the `callback` to modify it and return the `item`. Make sure to always return an `item`.
```js
onEvent("lootjs", (event) => {
    event
        .addLootTypeModifier(LootType.ENTITY) 
        .weatherCheck({
            raining: true,
        })
        .thenModify(Ingredient.getAll(), (itemStack) => {
            return itemStack.withCount(itemStack.getCount() * 2);
        });
});
```
In this example, we will double all loot when it's raining.

## `thenExplode(radius, destroy, fire)`
Triggers an explosion on the position where the loot will be dropped. The `items` will not be destroyed. The `radius` can be any number. For `destroy` and `fire` you can pass `true` or `false`.
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .thenExplode(1, false, false);
});
```

## `thenLightningStrike(shouldDamage)`
Triggers a lightning strike on the position where the loot will be dropped. The `items` will not be destroyed. Use `true` or `false` for `shouldDamage`. 
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .thenLightningStrike(false);
});
```

## `thenApply(callback)`
With `thenApply`, you apply a custom callback onto the current loot pool. `LootJS` will provide you the [`LootContextJS`][LootContextJS]. 
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .thenApply((context) => {
            // do whatever you like
            // example: context.level to access the level
        });
});
```

[LootContextJS]: Types#lootcontextjs