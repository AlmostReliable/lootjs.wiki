# Intro
**Actions** are used to change the current loot pool outcome or to trigger effects. You can simply chain multiple **actions** together. For every `Loot Modification` you need at least one **action**.

# Functions
## `thenAdd(...items)`
Add one or multiple `items` to the current loot pool. 
```js
onEvent("lootjs", (event) => {
    event
        .addModifierForLootTable("minecraft:blocks/gravel")
        .thenAdd("minecraft:flint");
});
```

## `thenRemove(ingredient)`
Removes all `items` from the current loot pool which matches the given `ingredient`
```js
onEvent("lootjs", (event) => {
    event
        .addModifierForLootTable("minecraft:blocks/gravel")
        .thenRemove("minecraft:flint");
});
```
## `thenReplace(ingredient, item)`
Replace all `items` from the current loot pool which matches the given `ingredient`

Example, for gravel we want to replace flint with diamonds:
```js
onEvent("lootjs", (event) => {
    event
        .addModifierForLootTable("minecraft:blocks/gravel")
        .thenReplace("minecraft:flint", "minecraft:diamond");
});
```
## `thenModify(ingredient, callback)`
For every `item` in the current loot pool which matches the given `ingredient`, callback will be called. **LootJS** will pass the `item` into the `callback` to modify it and return the new `item`. Make sure to always return an `item`.

Example, where we will double all loot when it's raining:
```js
onEvent("lootjs", (event) => {
    event
        .addModifierForType(LootType.ENTITY) 
        .weatherCheck({
            raining: true,
        })
        .thenModify(Ingredient.getAll(), (itemStack) => {
            return itemStack.withCount(itemStack.getCount() * 2);
        });
});
```

## `thenExplode(radius, destroy, fire)`
Triggers an explosion on the position where the loot will be dropped. The `items` will not be destroyed. The `radius` can be any number. For `destroy` and `fire` you can pass `true` or `false`
```js
onEvent("lootjs", (event) => {
    event
        .addModifierForLootTable("minecraft:blocks/gravel")
        .thenExplode(1, false, false);
});
```
## `thenLightningStrike(shouldDamage)`
Triggers a lightning strike on the position where the loot will be dropped. The `items` will not be destroyed. Use `true` or `false` for `shouldDamage`. 
```js
onEvent("lootjs", (event) => {
    event
        .addModifierForLootTable("minecraft:blocks/gravel")
        .thenLightningStrike(false);
});
```
## `thenApply(callback)`
With `thenApply` you apply a custom callback onto the current loot pool. `LootJS` will provide you the [`LootContextJS`][LootContextJS]. 
```js
onEvent("lootjs", (event) => {
    event
        .addModifierForLootTable("minecraft:blocks/gravel")
        .thenApply((context) => {
            // do whatever you like
            // example: context.level to access the level
        });
});
```

[LootContextJS]: Types#lootcontextjs