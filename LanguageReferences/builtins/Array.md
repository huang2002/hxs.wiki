# Array

## create

> Array.create(size?, init=null)

Returns a newly-created array.
You can optionally specify a size and an initial value to fill the array.

## of

> Array.of(data...)

Converts the argument list into an array and returns it.

## clone

> Array.clone(array)

Returns a copy of the given array.

## sizeOf

> Array.sizeOf(array)

Returns the size of the given array.

## set

> Array.set(array, index, value)

Sets the element at specific index in the array to the given value.

## push

> Array.push(array, data...)

Add some data to the end of the array.

## unshift

> Array.unshift(array, data...)

Add some data to the start of the array.

## pop

> Array.pop(array)

Removes the last element of the array and returns it.

## shift

> Array.shift(array)

Removes the first element of the array and returns it.

## slice

> Array.slice(array, start?, end?)

Returns a slice of the given array.
You can optionally specify start index and end index.

## insert

> Array.insert(array, index, data...)

Inserts some data at the given index in the array.

## remove

> Array.remove(array, index, count=1)

Removes some elements at the given index in the array.

## clear

> Array.clear(array)

Empties the given array.

## flat

> Array.flat(arrays, depth=1)

Flatten the given array of arrays.
You can optionally specify the flattening depth.

## unpack

> Array.unpack(array, names, loose=false)

Unpacks the elements in the given array and
stores them in variables specified by `names`.
When option `loose` is false(default),
errors will be raised if there are more names than available values;
otherwise, excess names result in `null` values.

## indexOf

> Array.indexOf(array, value)

Returns the index where the given value occurs in the given array
for the first time. Returns `-1` if the value never occurs.

## lastIndexOf

> Array.lastIndexOf(array, value)

Returns the index where the given value occurs in the given array
for the last time. Returns `-1` if the value never occurs.

## includes

> Array.includes(array, value)

Returns a boolean telling whether the given array includes specific value.

## sort

> Array.sort(array, compareFn?)

Sorts the given array according to the given comparing function.
Two elements are swapped when the comparing function returns a positive value.
The default comparing function sorts elements in ascending order.
(uses `Array.prototype.sort` in JavaScript)
