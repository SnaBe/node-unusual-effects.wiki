### isUnusual(effect)
* effect - Any Unusual effect name or id.

Returns true if the `effect` matches any known Unusual effect, otherwise `false`.

### findEffectByName (effect)
* effect - The name of the Unusual effect.

Returns the id matching the `effect` parameter, otherwise `null`. 

### findEffectById (id)
* id - The id of the Unusual effect.

Returns the name of the Unusual effect matching the `id` parameter, otherwise `null`.

### getEffectImages (effect)
* effect - Any valid Unusual effect name or id.

Returns an object containing the effect's name, id and images.

### getEffectFromObject (item)
* item - An EconItem object that represents an item within the Steam Economy. 

Returns an object containing the available details for the Unusual effect, otherwise `null`.