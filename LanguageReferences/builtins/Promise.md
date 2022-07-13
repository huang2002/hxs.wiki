# Promise

## __invoke

> Promise.__invoke(initializer)

Create a promise to handle asynchronous results of `initializer`.
The initializer receives two arguments: `resolve(data)` and `reject(reason)`,
one of which should be invoked to mutate the state of the promise.

## then

> promise.then(onResolve, onReject?)

Add specific state handler(s) to the promise and get a new promise.

If the original promise is resolved,
`onResolve` will be invoked with resolved data as the only argument,
and the state of the new promise will depend on what `onResolve` returns.
If it returns a promise, then the new promise will mock its state;
otherwise, the new promise will be resolved with the return value of `onResolve`
if no error occurs and be rejected with any error that emerges.

If the original promise is rejected and `onReject` is provided,
`onReject` will be invoked with rejecting reason as the only argument,
and the state of the new promise will depend on what `onReject` returns.
If it returns a promise, then the new promise will mock its state;
otherwise, the new promise will be resolved with the return value of `onReject`
if no error occurs and be rejected with any error that emerges.

If the original promise is rejected and `onReject` is omitted,
the new promise will also be rejected with the same reason as the original one.

## catch

> promise.catch(onReject)

Similar to `promise.then`, but adds rejection handler only.
If the original promise is resolved,
the returned promise will be resolved with the same data.

## finally

> promise.finally(callback)

Add a handler which will be invoked with no arguments
when the promise is settled(resolved or rejected)
and get a new promise.

The new promise will be rejected with any error occurred in `callback`.
If no error occurs, it will mock the original promise.

## resolve

> Promise.resolve(data)

Create a promise resolved with the given data.

## reject

> Promise.reject(reason)

Create a promise rejected with the given reason.

## all

> Promise.all(promises)

Create a new promise that is resolved when all the given promises are resolved
and is rejected when any of them is rejected.
When all promises are resolved,
the new promise will be resolved with an array containing corresponding data.
If any of them is rejected, the new promise will be rejected with the first rejecting reason.

## any

> Promise.any(promises)

Create a new promise that is resolved when any of the given promises is resolved
and is rejected when all of them are rejected.
When any promise is resolved,
the new promise will be resolved with the same data,
and other promises will be ignored.
If all of the given promises are rejected,
the new promise will be rejected.

## race

> Promise.race(promises)

Create a new promise which mocks the first promise that is settled.

## timeout

> Promise.timeout(milliseconds)

Create a promise that is resolved with `null` after specific milliseconds.
