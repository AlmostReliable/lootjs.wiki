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

## `thenAddWeighted(interval, [...items])` or `thenAddWeighted([...items])`
<span style="color:#FF0000">Only for Minecraft 1.18+</span></br>
Adds one or multiple `items` with weights to the current loot pool. If an `interval` is given, it will roll multiple items based on it. 

Example:</br>
`[3, 10]` is the interval with 3 min and 10 max rolls. LootJS will randomly select a value between min and max.
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .thenAddWeighted([3, 10], [
            Item.of("minecraft:gunpowder").withChance(50),
            Item.of("minecraft:nether_star").withChance(5)
        ]);
});
```

You can also use a `number` only which is then treated as `[n, n]`.
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .thenAddWeighted(5, [
            Item.of("minecraft:gunpowder").withChance(50),
            Item.of("minecraft:nether_star").withChance(5)
        ]);
});
```

If you don't provide an interval, it's equal to `[1, 1]`.
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .thenAddWeighted([
            Item.of("minecraft:gunpowder").withChance(50),
            Item.of("minecraft:nether_star").withChance(5)
        ]);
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

## `thenRollPool(interval, callback)` or `thenRollPool(callback)` 
<span style="color:#FF0000">Only for Minecraft 1.18+</span></br>
Roll a dynamic created pool. The callback provides a pool you can work with. If an `interval` is given, it will roll the pool multiple times.

Example:</br>
`[1, 3]` is the interval with 3 min and 10 max rolls. LootJS will randomly select a value between min and max.
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .thenRollPool([1, 3], (pool) => {
            pool.randomChance(0.30)
                .or((or) => {
                    or.anyBiome("minecraft:jungle");
                    or.lightLevel(0, 7);
                })
                .thenAdd("minecraft:diamond");
        });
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