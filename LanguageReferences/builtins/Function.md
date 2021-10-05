# Function

## isInvocable

> Function.isInvocable(target)

Returns `true` if `target` is invocable
(either a function or a dict with property `__invoke`);
returns `false` otherwise.

## invoke

> Function.invoke(invocable, args = null, thisArg = null)

Invoke the given invocable with specific arguments(args) and `thisArg`.
(`args` can be null, which means no arguments.)

## bind

> Function.bind(invocable, thisArg)

Bind the `this` argument of the given invocable to a specific value.
(A new function will be returned
and `this` will always be the value of `thisArg` inside it;
this won't affect the original invocable.)
