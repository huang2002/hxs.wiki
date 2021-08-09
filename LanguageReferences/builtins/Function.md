# Function

## invoke

> Function.invoke(function, args = null, thisArg = null)

Invoke the given function with specific arguments(args) and `thisArg`.
(`args` can be null, which means no arguments.)

## bind

> Function.bind(function, thisArg)

Bind the `this` argument of the given function to a specific value.
(A new function is returned
and `this` will always be the value of `thisArg` inside it;
this won't affect the original function.)
