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

### findEffectByName (effect)
* `effect` - The name of the Unusual effect.

Returns the `id` matching the `effect` parameter, otherwise `null`.

### findEffectById (id)
* `id` - The `id` of the Unusual effect.

Returns the `name` of the Unusual effect matching the `id` parameter, otherwise `null`.

### getEffectFromObject (item)
* `item` - An [EconItem object](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L2) that represents an item within the Steam economy.

Returns a [GetEffectFromObjectResponse](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L69) object containing the effect's `name`, `standardized name`, `id` and links to the `particle effects` on Backpack.tf, otherwise `null`.

## Examples
For now, there are some examples available in the [test](https://github.com/SnaBe/node-unusual-effects/blob/master/test/test.js) directory. 

## Support 
Feel free to create an issue if you need to report any bugs or have a suggestion for a new feature.
