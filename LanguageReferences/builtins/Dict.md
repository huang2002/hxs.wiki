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
(Won't invoke `dict.__keys`.)

## entries

> Dict.entries(dict)

Returns defined entries in the given dict as an array of arrays.
(Won't invoke `dict.__keys`.)

## has

> Dict.has(dict, key)

Returns a boolean telling whether the given dict has specific key.
(Won't invoke `dict.__has` or `dict.__keys`.)

## remove

> Dict.remove(dict, key)

Remove specific property whose key equals the given one.
(Won't invoke `dict.__remove`.)

## get

> Dict.get(dict, key)

Gets the value of specific property whose key is equal to the given one.
(Won't invoke `dict.__get`.)

## set

> Dict.set(dict, key, value)

Sets the value of specific property whose key is equal to the given one.
(Won't invoke `dict.__set`.)

## unpack

> Dict.unpack(dict, names, loose = false)

Unpacks the properties in the given dict and
stores them in variables specified by `names`.
When option `loose` is false(default),
errors will be raised if there are more names than available values;
otherwise, excess names result in `null` values.
(`dict.__keys`, `dict.__get` and `dict.__has`(if `loose` is `false`)
will be invoked if available.)

## assign

> Dict.assign(dict, props, allowOverwrite = true)

Assign `props` to `dict`. (Modifies `dict`, but not `props`.)
If `allowOverwrite` is `false`,
then only properties that are not defined in `dict`
but are defined in `props` will be assigned.
(`props.__keys`, `props.__get`, `dict.__set`
and `dict.__has`(if `allowOverwrite` is `false`)
will be invoked if available.)
