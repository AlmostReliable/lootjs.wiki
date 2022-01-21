# Intro
LootJS provides a KubeJS event `lootjs` to create your loot modification or for other stuff. The event is server sided and can be reloaded through `/reload`. To learn more about KubeJS events please refer to their [wiki](https://kubejs.com/).

```js
onEvent("lootjs", (event) => {
    // your code
});
```

# Functions
## `addModifierForLootTable(String... values)`
Add a new loot modifier for loot tables. You can use multiple loot table ids or using a regex for `values`. 

The function returns a `builder` object where you can add [`conditions`][conditions] and [`actions`][actions]
```js
onEvent("lootjs", (event) => {
    event
        .addModifierForLootTable("minecraft:entities/creeper")
        .randomChance(0.3)
        .thenAdd("minecraft:gunpowder");

    // or regex
    event
        .addModifierForLootTable(".*creeper.*")
        .randomChance(0.3)
        .thenAdd("minecraft:gunpowder");
});
```

## `addModifierForType(LootType... values)`
Add a new loot modifier for a loot type. You can also use multiple `LootType`'s for `values`. Valid loot types are:
```
LootType.UNKNOWN
LootType.BLOCK
LootType.ENTITY
LootType.CHEST
LootType.FISHING
LootType.GIFT
```

The function returns a `builder` object where you can add [`conditions`][conditions] and [`actions`][actions]
```js
onEvent("lootjs", (event) => {
    event
        .addModifierForLootTable(LootType.ENTITY) // or multiple LootType.BLOCK, LootType.ENTITY ...
        .randomChance(0.3)
        .thenAdd("minecraft:gravel");
});
```
## `enableLogging()`
Enables the [log output](https://github.com/AlmostReliable/lootjs-forge#-enable-logging-for-loot-modifications)
```js
onEvent("lootjs", (event) => {
    event.enableLogging();
});
```
## `getGlobalModifiers()`
Returns a list of all registered global loot modifiers from other mods.
```js
onEvent("lootjs", (event) => {
    const modifiers = event.getGlobalModifiers();
    modifiers.forEach((modifier) => {
        console.log(modifier)
    });
});
```
## `removeGlobalModifier(String... values)`
Remove one or multiple global loot modifiers from other mods. Can be used to prevent mods from adding their own loot through global loot. This will not work if the mod adds their items directly into the loot tables.

You can pass either multiple loot table or mod ids.
```js
onEvent("lootjs", (event) => {
    event.removeGlobalModifier("examplemod:example_loot_change"); // by location
    event.removeGlobalModifier("@examplemod"); // by mod id. Use `@` as prefix
});
```
## `disableLootModification(String... values)`
Disables the [loot modification](https://github.com/AlmostReliable/lootjs-forge#-disable-loot-tables-for-loot-modifications) for given `values`.

`values` can be resource locations for the loot table or a regex.
```js
onEvent("lootjs", (event) => {
    onEvent("lootjs", (event) => {
    // all leaves disabled via regex
    event.disableLootModification(/.*:blocks\/.*_leaves/);
    
    // disable bats
    event.disableLootModification("minecraft:entities/bat");
});
```

[conditions]: https://github.com/AlmostReliable/lootjs-forge/wiki/Conditions
[actions]: https://github.com/AlmostReliable/lootjs-forge/wiki/Actions