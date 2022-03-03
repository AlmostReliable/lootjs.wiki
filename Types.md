# Enums
### Equipment Slots
```
EquipmentSlot.MAINHAND
EquipmentSlot.OFFHAND
EquipmentSlot.FEET
EquipmentSlot.LEGS
EquipmentSlot.CHEST
EquipmentSlot.HEAD
```
### Loot Types
```
LootType.UNKNOWN
LootType.BLOCK
LootType.ENTITY
LootType.CHEST
LootType.FISHING
LootType.GIFT
```

# IntervalJS
Represents an interval between two numbers. Can be accessed by using `Interval` in ur code.<br>
All bounds are **exclusive**.

## Creation
### `Interval.between(min, max)`
Returns a new interval between the `[min;max]` bounds.
### `Interval.min(min)`
Returns a new interval with a minimum bound up to infinity.
### `Interval.max(max)`
Returns a new interval with a maximum bound down to negative infinity.

## Functions
### `matches(value)` or `matchesSqr(value)`
Checks if a value matches the interval.
```js
const interval = Interval.between(0, 5);
if(interval.matches(3)) {
    console.log("matches");
}
```

## Side note
Functions of LootJS that use `Interval` support simplified statements:
- `Interval.between(min, max)` is equal to `[min, max]`
- `Interval.min(min)` is equal to `[min]` or just a simple integer `min`

# LootContextJS
Holds information for the current loot drop. Is mostly used for [.thenApply()].

### `getType()`
Returns the [`LootType`](https://github.com/AlmostReliable/lootjs-forge/wiki/Types/_edit#loot-types).

### `getPosition()`

### `getEntity()`
Returns an [`EntityJS`] or `null` if no entity exists for the context.

### `getKillerEntity()`
Returns an [`EntityJS`] for the killer or `null` if no entity exists for the context.

### `getPlayer()`
Returns a [`PlayerJS`] or `null` if no player exists for the context. An example for `null` would be that a Skeleton shoots a Creeper.

### `getDamageSource()`
Returns a [`DamageSourceJS`] or `null` if no source exists.

### `getTool()`
Returns an [`ItemStackJS`] for the `tool`. If no `tool` exists in the context, it will return an `empty` item.

### `getDestroyedBlock()`
Returns a [`BlockContainerJS`] for block loot. Will be `null` for every other loot type.

### `isExploded()`
Returns `true` if the loot drop happens by an explosion.

### `getExplosionRadius()`
Returns the explosion radius. If `isExploded()` returns `false`, the radius is 0.

### `getLevel()`
Returns the [`LevelJS`].

### `getServer()`
Returns the [`ServerJS`].

### `getLuck()`

### `getLooting()`

### `lootSize()`

### `addLoot(itemStack)`

### `removeLoot(ingredient)`

### `findLoot(ingredient)`

### `hasLoot(ingredient)`

### `forEachLoot(callback)`
Iterates over each `item` and calls the given `callback` for it.
```js
// callback example
const callback = (item) => {
    console.log(item);
};
```

# EntityPredicateBuilderJS
### `anyType(...types)`
Entity tags can also be passed when using `#` as a prefix. Example: `#skeletons`.

### `isOnFire(flag)`

### `isCrouching(flag)`

### `isSprinting(flag)`

### `isSwimming(flag)`

### `isBaby(flag)`

### `isInWater(flag)`

### `isUnderWater(flag)`

### `isMonster(flag)`

### `isCreature(flag)`

### `isOnGround(flag)`

### `isUndeadMob(flag)`

### `isArthropodMob(flag)`

### `isIllegarMob(flag)`

### `isWaterMob(flag)`

### `hasEffect(effect, amplifier)` & `hasEffect(effect)`

### `nbt(json)`

### `matchMount(callback)`
Matching the mount for the current entity. `LootJS` provides an [`EntityPredicateBuilderJS`] for the `callback`.
```js
onEvent("lootjs", (event) => {
    event
        .addLootTypeModifier([LootType.ENTITY])
        .matchEntity((entity) => {
            entity.anyType("#skeletons");
            entity.matchMount((mount) => {
                mount.anyType("minecraft:spider");
            });
        })
        .thenAdd("minecraft:magma_cream");
});
```
This example shows a Skeleton riding a Spider, also known as a spider jockey.

### `matchTargetedEntity(callback)`
Matching the targeted entity for the current entity. `LootJS` provides a [`EntityPredicateBuilderJS`] for the `callback`.

### `matchSlot(slot, ingredient)`
Returns `true` if the [`slot`](https://github.com/AlmostReliable/lootjs-forge/wiki/Types/_edit#equipment-slots) contains the specified `ingredient`.

# DamageSourcePredicateBuilderJS
### `anyType(...types)`
Returns `true` if at least one `type` matches. Possible types are: `"inFire"`, `"lightningBolt"`, `"onFire"`, `"lava"`, `"hotFloor"`, `"inWall"`, `"cramming"`, `"drown"`, `"starve"`, `"cactus"`, `"fall"`, `"flyIntoWall"`, `"outOfWorld"`, `"generic"`, `"magic"`, `"wither"`, `"anvil"`, `"fallingBlock"`, `"dragonBreath"`, `"dryout"`, `"sweetBerryBush"` and there might be more types added by other mods.

### `isProjectile(flag)`

### `isExplosion(flag)`

### `doesBypassArmor(flag)`

### `doesBypassInvulnerability(flag)`

### `doesBypassMagic(flag)`

### `isFire(flag)`

### `isMagic(flag)`

### `isLightning(flag)`

### `matchDirectEntity(callback)`
Matching the direct entity. `LootJS` provides a [`EntityPredicateBuilderJS`] for the `callback`.

### `matchSourceEntity(callback)`
Matching the source entity. `LootJS` provides a [`EntityPredicateBuilderJS`] for the `callback`.


[.thenApply()]: /Actions#thenapplycallback
[`EntityJS`]: https://kubejs.com/wiki/kubejs/EntityJS/
[`PlayerJS`]: https://kubejs.com/wiki/kubejs/PlayerJS/
[`LevelJS`]: https://kubejs.com/wiki/kubejs/WorldJS/
[`ServerJS`]: https://kubejs.com/wiki/kubejs/ServerJS/
[`DamageSourceJS`]: https://kubejs.com/wiki/kubejs/DamageSourceJS/
[`ItemStackJS`]: https://kubejs.com/wiki/kubejs/ItemStackJS/
[`BlockContainerJS`]: https://kubejs.com/wiki/kubejs/BlockContainerJS/
[`EntityPredicateBuilderJS`]: #EntityPredicateBuilderJS