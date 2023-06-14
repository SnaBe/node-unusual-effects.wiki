# unusual-effects
A Node.js wrapper for Team Fortress 2's Unusual particle effects.

## Documentation
When you `require()` the module, the [`isUnusual`](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L100), [`getAllEffects`](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L106), [`getEffectById`](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L113), [`getEffectByName`](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L120), [`getEffectsByType`](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L127), [`getEffectsBySeries`](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L134) and [`getEffectFromObject`](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L141) functions are returned.
This page lists all parameters and types available for each function.

However, you can also require individual functions and types exported by the module using destructuring.

Below is a `CommonJS` example:
```js
// Only require the getEffectByName function
const { getEffectByName} = require('unusual-effects');
```

A list of exported functions and types is available [here](https://github.com/SnaBe/node-unusual-effects/wiki#functions-and-types).

## Functions and Types
Most of the functions use primitive JavaScript types, however, a few use custom interfaces to represent objects and have been made available through TypeScript imports. 

### isUnusual (effect)
Check if a String or Number is an Unusual effect.
* `effect` - Any Unusual effect name or id.

Returns true if the specified `effect` matches any known Unusual effect, otherwise, false.

### getAllEffects()
Get all the Unusual effects currently available in-game.

Returns an array of [Unusual effect objects](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L12).

### getEffectById (id)
Get the Unusual effect whose `id` property matches the specified string or number.
* `id` - The `id` of the Unusual effect.

Returns an [Unusual effect object](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L12) matching the specified `id`, or null if no matching Unusual was found.

### getEffectByName (effect)
Get the Unusual effect whose `name` property matches the specified string.
* `effect` - The `name` of the Unusual effect.

Returns an [Unusual effect object](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L12) matching the specified `effect`, or null if no matching Unusual was found.

### getEffectsByType (type)
Get all the Unusual effects whose `type` property matches the specified string.
* `type` - The `type` of in-game item that an Unusual effect is associated with.

Returns an array of [Unusual effect objects](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L12) matching the specified `type`.

### getEffectsBySeries (series)
Get all the Unusual effects whose `series` property matches the specified string.
* `series` - The series of crates or cases that an Unusual effect is associated with.

Returns an array of [Unusual effect objects](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L12) matching the specified `series`.

### getEffectFromObject (item)
Get an Unusual effect from an [`EconItem`](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L39) object.
* `item` - An [`EconItem`](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L39) object that represents an item within the Steam economy.

Returns an [Unusual effect object](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L12) matching the specified `item`, or null if no matching Unusual was found.

## Examples
For now, there are some examples available in the [test](https://github.com/SnaBe/node-unusual-effects/blob/master/test/test.js) directory. 

## Support 
Feel free to create an issue if you need to report any bugs or have a suggestion for a new feature.
