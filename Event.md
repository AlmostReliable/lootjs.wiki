# Intro
LootJS provides the `lootjs` KubeJS event to create your loot modifications or for other stuff. The event is server-sided and can be reloaded by invoking `/reload`.<br>
To learn more about KubeJS events, please refer to their [wiki](https://kubejs.com/).
```js
onEvent("lootjs", (event) => {
    // your code
});
```

# Functions
## `addBlockLootModifier(...blocks)`
Adds a new loot modifier for blocks.<br>
The function returns a `builder` object so you can add [`conditions`][conditions] and [`actions`][actions].
```js
onEvent("lootjs", (event) => {
    event
        .addBlockLootModifier("minecraft:gravel")
        .randomChance(0.3)
        .thenAdd("minecraft:gunpowder");
});
```

## `addEntityLootModifier(...entities)`
Adds a new loot modifier for entities.<br>
The function returns a `builder` object so you can add [`conditions`][conditions] and [`actions`][actions].
```js
onEvent("lootjs", (event) => {
    event
        .addEntityLootModifier("minecraft:creeper")
        .thenAdd("minecraft:gunpowder");
});
```

## `addLootTableModifier(...values)`
Adds a new loot modifier for loot tables. You can use multiple loot table ids or use a regular expression for `values`.<br>
The function returns a `builder` object so you can add [`conditions`][conditions] and [`actions`][actions].
```js
onEvent("lootjs", (event) => {
    // by id
    event
        .addLootTableModifier("minecraft:entities/creeper")
        .randomChance(0.3)
        .thenAdd("minecraft:gunpowder");

    // by regular expression
    event
        .addLootTableModifier(".*creeper.*")
        .randomChance(0.3)
        .thenAdd("minecraft:gunpowder");
});
```

## `addLootTypeModifier(...types)`
Adds a new loot modifier for a loot type. You can also use multiple `LootType`'s for `types`.

Valid loot types are:
```
LootType.UNKNOWN
LootType.BLOCK
LootType.ENTITY
LootType.CHEST
LootType.FISHING
LootType.GIFT
```

The function returns a `builder` object so you can add [`conditions`][conditions] and [`actions`][actions].
```js
onEvent("lootjs", (event) => {
    event
        .addLootTableModifier(LootType.ENTITY) // or multiple LootType.BLOCK, LootType.ENTITY ...
        .randomChance(0.3)
        .thenAdd("minecraft:gravel");
});
```

## `enableLogging()`
Enables the [log output](https://github.com/AlmostReliable/lootjs-forge#-enable-logging-for-loot-modifications).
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

## `removeGlobalModifier(...values)`
Remove one or multiple global loot modifiers from other mods. Can be used to prevent mods from adding their own loot through global loot. This will not work if the mod adds their items directly into the loot tables.<br>
You can pass multiple loot tables or mod ids.
```js
onEvent("lootjs", (event) => {
    event.removeGlobalModifier("examplemod:example_loot_change"); // by location
    event.removeGlobalModifier("@examplemod"); // by mod id. Use `@` as prefix
});
```

## `disableLootModification(...values)`
Disables the [loot modification](https://github.com/AlmostReliable/lootjs-forge#-disable-loot-tables-for-loot-modifications) for given `values`.<br>
`values` can be resource locations for the loot table or a regular expression.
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