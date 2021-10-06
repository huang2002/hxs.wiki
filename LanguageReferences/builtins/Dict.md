# Dict

## __invoke

> Dict.__invoke(entries?)

Returns a dict containing given entries.
The entries must be a array of arrays,
each of which contains a key(string) and a value.
(Returns an empty dict if there are no entries given.)

## clone

> Dict.clone(dict)

Returns a copy of the given dict.

## keys

> Dict.keys(dict)

Returns defined keys in the given dict as an array of strings.

## entries

> Dict.entries(dict)

Returns defined entries in the given dict as an array of arrays.

## has

> Dict.has(dict, key)

Returns a boolean telling whether the given dict has specific key.

## set

> Dict.set(dict, key, value)

Sets the value of specific property whose key is equal to the given one.

## unpack

> Dict.unpack(dict, names, loose = false)

Unpacks the properties in the given dict and
stores them in variables specified by `names`.
When option `loose` is false(default),
errors will be raised if there are more names than available values;
otherwise, excess names result in `null` values.

## remove

> Dict.remove(dict, key)

Remove specific property whose key equals the given one.

## assign

> Dict.assign(dict, props, allowOverwrite = true)

Assign `props` to `dict`. (Modifies `dict`, but not `props`.)
If `allowOverwrite` is `false`,
then only properties that are not defined in `dict` but are defined in `props` are set.

## diff

> Dict.diff(target, reference)

Returns a new dict containing the entries in `target`
that are different from `reference`.
