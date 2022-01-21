# Intro
Besides [Actions](/Actions) you can use conditions to filter. If a condition fails, no actions will be triggered after the failing condition. You also can chain multiple conditions to apply more filters to your loot modifier.

# Conditions
## `matchLoot(ingredient, exact)`
Matching the loot pool by given `ingredient`. 

`exact` is optional and does not need to be passed. The default value is `false`. If `exact` is `true` all items in the current loot pool needs to match the `ingredient`
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:cow")
        .matchLoot("minecraft:leather")
        .thenAdd("minecraft:carrot");
});
```
## `matchMainHand(ingredient)`
Matching the players main hand by given `ingredient`. 
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("#forge:ores")
        .matchMainHand(Item.of("minecraft:netherite_pickaxe").ignoreNBT())
        .thenAdd("minecraft:gravel");
});
```
## `matchOffHand(ingredient)`
Matching the players off hand by given `ingredient`. 
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("#forge:ores")
        .matchOffHand(Item.of("minecraft:netherite_pickaxe").ignoreNBT())
        .thenAdd("minecraft:gravel");
});
```
## `matchEquip(slot, ingredient)`
Matching the players equipment `slot` by given `ingredient`. 

Possible slots:
```
EquipmentSlot.MAINHAND
EquipmentSlot.OFFHAND
EquipmentSlot.FEET
EquipmentSlot.LEGS
EquipmentSlot.CHEST
EquipmentSlot.HEAD
```
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("#forge:ores")
        .matchEquip(EquipmentSlot.MAINHAND, Item.of("minecraft:netherite_pickaxe").ignoreNBT())
        .thenAdd("minecraft:gravel");
});
```
## `survivesExplosion()`
Returns true if the destroyed `Block` survived an explosion

```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .survivesExplosion()
        .thenAdd("minecraft:gravel");
});
```
## `timeCheck(period, min, max)` & `timeCheck(min, max)`
Check for game time, which is the age of the world in game ticks. 

From [Minecraft Wiki]: `period`-> *"If present, the game time is first reduced modulo the given number before being checked against. Setting this to 24000 causes the checked time to be equal to the current daytime."*

```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .timeCheck(24000, 0, 9000) // good morning
        .thenAdd("minecraft:diamond");
});
```
## `weatherCheck(value)`
Weather check for `rain` and `thunder`. `Value` syntax: 
```js
{
    raining: true, // or false
    thundering: true // or false
}
```
If you just use one, the other one will be ignored.

```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .weatherCheck({
            raining: true,
        })
        .thenAdd("minecraft:diamond");
});
```
## `randomChance(value)`
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .randomChance(0.3) // 30%
        .thenAdd("minecraft:diamond");
});
```
## `randomChanceWithLooting(value, looting)`
Random chance with a looting multiplier. More on [Minecraft Wiki]
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .randomChanceWithLooting(0.3, 2) // 30% 
        .thenAdd("minecraft:diamond");
});
```
## `randomChanceWithEnchantment(enchantment, [chances])`
Random chance with enchantment. More on [Minecraft Wiki] for `table_bonus`
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .randomChanceWithEnchantment("minecraft:looting", [0, 0.1, 0.5, 1]) 
        .thenAdd("minecraft:diamond");
    
    /*
        [0, 0.1, 0.5, 1]:
          0% for no looting
         10% for looting 1
         50% for looting 2
        100% for looting 3
    */
});
```
## `biome(...biomes)`
Checks for given biomes. If multiple `biomes` given, *<u>all biomes must match</u>*. With prefix `#` you can pass biome tags, so it's possible to check if a biome is `cold` for an example.  
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .biome("minecraft:jungle") 
        .thenAdd("minecraft:diamond");
});
```
## `anyBiome(...biomes)`
Checks for given biomes. If multiple `biomes` given, *<u>at least one biome must match</u>*. With prefix `#` you can pass biome tags, so it's possible to check if a biome is `cold` for an example.  
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .anyBiome("minecraft:jungle", "minecraft:ocean") 
        .thenAdd("minecraft:diamond");
});
```
## `anyDimension(...dimensions)`
Checks for given dimensions. If multiple `dimensions` given, *<u>at least one dimension must match</u>*. 
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .anyDimension("minecraft:nether") 
        .thenAdd("minecraft:diamond");
});
```
## `anyStructure([structures], exact)`
Checks for given structure. You have to pass the structures as an array like in the example.

If `exact` is `true` it will check if the player is inside the structure parts (Like houses in a village).

If `exact` is `false` it will just check if the player is inside the structure bounds.
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .anyStructure(["minecraft:stronghold", "minecraft:village"], false) 
        .thenAdd("minecraft:diamond");
});
```
## `lightLevel(min, max)`

```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .lightLevel(0, 15) 
        .thenAdd("minecraft:diamond");
});
```
## `killedByPlayer()`
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .killedByPlayer() 
        .thenAdd("minecraft:diamond");
});
```
## `matchEntity(callback)`
Matches against the entity which died, opened the chest or destroyed the block. `LootJS` will provide [`EntityPredicateBuilderJS`][EntityPredicateBuilderJS] in ur callback to match against the entity.
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .matchEntity((entity) => {
            // Your code. Check EntityPredicateBuilderJS for more information
        }) 
        .thenAdd("minecraft:diamond");
});
```
## `matchDirectKiller(callback)`
Matches against the immediate causer of the killer, e.g. the arrow entity and not the shooter. `LootJS` will provide [`EntityPredicateBuilderJS`][EntityPredicateBuilderJS] in ur callback to match against an entity.
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .matchDirectKiller((entity) => {
            // Your code. Check EntityPredicateBuilderJS for more information
        }) 
        .thenAdd("minecraft:diamond");
});
```
## `matchKiller(callback)`
Matches against the killer. `LootJS` will provide [`EntityPredicateBuilderJS`][EntityPredicateBuilderJS] in ur callback to match against an entity.
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .matchKiller((entity) => {
            // Your code. Check EntityPredicateBuilderJS for more information
        }) 
        .thenAdd("minecraft:diamond");
});
```
## `matchPlayer(callback)`
Matches against the player. If a player kills a player it will checks against the killer. `LootJS` will provide [`EntityPredicateBuilderJS`][EntityPredicateBuilderJS] in ur callback to match against an entity.
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .matchPlayer((player) => {
            // Your code. Check EntityPredicateBuilderJS for more information
        }) 
        .thenAdd("minecraft:diamond");
});
```
## `matchDamageSource(callback)`
Matches against the damage source. `LootJS` will provide [`DamageSourcePredicateBuilderJS`][DamageSourcePredicateBuilderJS] in ur callback to check against.
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .matchDamageSource((source) => {
            // Your code. Check DamageSourcePredicateBuilderJS for more information
        }) 
        .thenAdd("minecraft:diamond");
});
```
## `distanceToKiller(interval)`
For the interval use [`IntervalJS`][IntervalJS].
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .distanceToKiller(Interval.min(25)) 
        .thenAdd("minecraft:diamond");
});
```
## `not(callback)`
Add a `condition` through the callback which will be negate.
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .not((n) => {
            n.biome("minecraft:jungle")
        })
        .thenAdd("minecraft:diamond");
});
```
## `or(callback)`
Add multiple `condition` through the callback which. Will return `true` when *<u>one</u>* condition returns `true`.
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .or((or) => {
            or.biome("minecraft:jungle").anyDimension("minecraft:nether");
        })
        .thenAdd("minecraft:diamond");
});
```
## `and(callback)`
Add multiple `condition` through the callback which. Will return `true` when *<u>all</u>* conditions return `true`.
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .and((and) => {
            and.biome("minecraft:jungle").distanceToKiller(Interval.min(25));
        })
        .thenAdd("minecraft:diamond");
});
```

## `customCondition(json)`
Add a custom condition through json.
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .customCondition({
            condition: "minecraft:survives_explosion"
        })
        .thenAdd("minecraft:diamond");
});
```

[Minecraft Wiki]: https://minecraft.fandom.com/wiki/Predicate
[EntityPredicateBuilderJS]: Types#EntityPredicateBuilderJS
[DamageSourcePredicateBuilderJS]: Types#DamageSourcePredicateBuilderJS
[IntervalJS]: Types#IntervalJS