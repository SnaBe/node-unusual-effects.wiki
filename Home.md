# unusual-effects
A Node.js wrapper for Team Fortress 2's Unusual particle effects.

## Documentation
When you `require()` the module, the [`isUnusual`](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L86), [`findEffectByName`](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L93), [`findEffectById`](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L100), [`getEffectImages`](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L107) and [`getEffectImages`](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L114) functions are returned.
This page lists all parameters and types available for each function.

However, you can also require individual functions and types exported from the module using destructuring.

Below is a `CommonJS` example:
```js
// Only require the getEffectImages function
const { getEffectImages } = require('unusual-effects');
```

A list of exported functions and types is available [here](https://github.com/SnaBe/node-unusual-effects/wiki/Functions-and-Types).

## Functions and Types
Most of the functions use primitive JavaScript types, however, a few use custom interfaces to represent objects and have been made available through TypeScript imports. 

### isUnusual (effect)
* `effect` - Any Unusual effect name (string) or id (Number).

Returns `true` if the `effect` matches any known Unusual effect, otherwise `false`.

### findEffectByName (effect)
* `effect` - The name of the Unusual effect.

Returns the `id` matching the `effect` parameter, otherwise `null`.

### findEffectById (id)
* `id` - The `id` of the Unusual effect.

Returns the `name` of the Unusual effect matching the `id` parameter, otherwise `null`.

### getEffectImages (effect)
* `effect` - Any Unusual effect name (string) or id (Number).

Returns an [GetEffectImagesResponse](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L58) object containing the effect's `name`, `id` and links to the `particle effects` on Backpack.tf, otherwise `null`.

### getEffectFromObject (item)
* `item` - An [EconItem object](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L2) that represents an item within the Steam economy.

Returns an [GetEffectFromObjectResponse](https://github.com/SnaBe/node-unusual-effects/blob/master/index.d.ts#L69) object containing the effect's `name`, `standardized name`, `id` and links to the `particle effects` on Backpack.tf, otherwise `null`.

## Examples
For now, there are some examples available in the [test](https://github.com/SnaBe/node-unusual-effects/tree/master/test/test.js) directory. 

## Support 
Feel free to create an issue if you need to report any bugs or have a suggestion for a new feature.
