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