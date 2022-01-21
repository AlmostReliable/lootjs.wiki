# Intro
LootJS provides a KubeJS event `lootjs` to create your loot modification or for other stuff. The event is server sided and can be reloaded through `/reload`. To learn more about KubeJS events please refer to their [wiki](https://kubejs.com/).

```js
onEvent("lootjs", (event) => {
    // your code
});
```

# Methods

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

You can pass either the resource location from the loot table or a mod id.
```js
onEvent("lootjs", (event) => {
    event.removeGlobalModifier("examplemod:example_loot_change"); // by location
    event.removeGlobalModifier("@examplemod"); // by mod id. Use `@` as prefix
});
```