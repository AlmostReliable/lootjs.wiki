# IntervalJS
Represents an interval between two numbers. Can be access by just using `Interval` in ur code.

## `Interval.between(min, max)`
Returns a new interval with `[min;max]` bounds.
## `Interval.min(min)`
Returns a new interval with `[min;∞]` bounds.
## `Interval.max(max)`
Returns a new interval with `[-∞;max]` bounds.

## `matches(value)` or `matchesSqr(value)`
You also can use `.matches(value)` or `.matchesSqr(value)` to check if a value matches the interval.
```js
const interval = Interval.between(0, 5);
if(interval.matches(3)) {
    console.log("matches");
}
```
# LootContextJS
Holds information for the current loot drop. Is mostly used in [.thenApply()].

## `getType()`
Returns the `LootType`.
## `getPosition()`
## `getEntity()`
Returns an [`EntityJS`] or `null` if no entity exists for the context.
## `getKillerEntity()`
Returns an [`EntityJS`] for the killer or `null` if no entity exists for the context.
## `getPlayer()`
Returns the [`PlayerJS`] or `null` if no player exists for the context. Example for `null` would be if a skeleton shoots a creeper.
## `getDamageSource()`
Returns the [`DamageSourceJS`] or `null` if no source exists.
## `getTool()`
Returns an [`ItemStackJS`] for the `tool`. If no `tool` exists in the context it will return an `empty` item.
## `getDestroyedBlock()`
Returns [`BlockContainerJS`] for block loot. Will be `null` for every other loot type.
## `isExploded()`
Returns `true` if the loot drop happens through an explosion
## `getExplosionRadius()`
Returns the explosion radius. If `isExploded()` returns `false` the radius is 0.
## `getLevel()`
Returns the [`LevelJS`].
## `getServer()`
Returns the [`ServerJS`].
## `getLuck()`
## `getLooting()`
## `lootSize()`
## `addLoot(itemStack)`
## `removeLoot(ingredient)`
## `findLoot(ingredient)`
## `hasLoot(ingredient)`
## `forEachLoot(callback)`
Iterates over each `item` and calls the given `callback` for it.
```js
// callback example
const callback = (item) => {
    console.log(item);
};
```

# EntityPredicateBuilderJS
## `anyType(...types)`
Can also pass in entity tags when using `#` as prefix. Example: `#skeletons`.
## `isOnFire(flag)`
## `isCrouching(flag)`
## `isSprinting(flag)`
## `isSwimming(flag)`
## `isBaby(flag)`
## `isInWater(flag)`
## `isUnderWater(flag)`
## `isMonster(flag)`
## `isCreature(flag)`
## `isOnGround(flag)`
## `isUndeadMob(flag)`
## `isArthropodMob(flag)`
## `isIllegarMob(flag)`
## `isWaterMob(flag)`

## `hasEffect(effect, amplifier)` & `hasEffect(effect)`
## `nbt(json)`
## `matchMount(callback)`
Matching the mount for the current entity. `LootJS` provides a [`EntityPredicateBuilderJS`] for the `callback`
Example for a spider jockey:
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
## `matchTargetedEntity(callback)`
Matching the targeted entity for the current entity. `LootJS` provides a [`EntityPredicateBuilderJS`] for the `callback`
## `matchSlot(slot, ingredient)`
Possible slots:
```
EquipmentSlot.MAINHAND
EquipmentSlot.OFFHAND
EquipmentSlot.FEET
EquipmentSlot.LEGS
EquipmentSlot.CHEST
EquipmentSlot.HEAD
```
# DamageSourcePredicateBuilderJS
## `anyType(...types)`
Possible types are: `"inFire"`, `"lightningBolt"`, `"onFire"`, `"lava"`, `"hotFloor"`, `"inWall"`, `"cramming"`, `"drown"`, `"starve"`, `"cactus"`, `"fall"`, `"flyIntoWall"`, `"outOfWorld"`, `"generic"`, `"magic"`, `"wither"`, `"anvil"`, `"fallingBlock"`, `"dragonBreath"`, `"dryout"`, `"sweetBerryBush"` and other types which may added through other mods.
## `isProjectile(flag)`
## `isExplosion(flag)`
## `doesBypassArmor(flag)`
## `doesBypassInvulnerability(flag)`
## `doesBypassMagic(flag)`
## `isFire(flag)`
## `isMagic(flag)`
## `isLightning(flag)`
## `matchDirectEntity(callback)`
Matching the direct entity. `LootJS` provides a [`EntityPredicateBuilderJS`] for the `callback`
## `matchSourceEntity(callback)`
Matching the source entity. `LootJS` provides a [`EntityPredicateBuilderJS`] for the `callback`


[.thenApply()]: /Actions#thenapplycallback
[`EntityJS`]: https://kubejs.com/wiki/kubejs/EntityJS/
[`PlayerJS`]: https://kubejs.com/wiki/kubejs/PlayerJS/
[`LevelJS`]: https://kubejs.com/wiki/kubejs/WorldJS/
[`ServerJS`]: https://kubejs.com/wiki/kubejs/ServerJS/
[`DamageSourceJS`]: https://kubejs.com/wiki/kubejs/DamageSourceJS/
[`ItemStackJS`]: https://kubejs.com/wiki/kubejs/ItemStackJS/
[`BlockContainerJS`]: https://kubejs.com/wiki/kubejs/BlockContainerJS/
[`EntityPredicateBuilderJS`]: #EntityPredicateBuilderJS