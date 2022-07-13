# Time

## now

> Time.now()

Returns current time stamp. (Using `Date.now` in JavaScript implementation.)

## setTimeout

> Time.setTimeout(milliseconds, callback)

Invokes the given callback after specific milliseconds.
A canceler function will be returned,
which can be invoked to cancel the invocation.

## setInterval

> Time.setInterval(milliseconds, callback)

Invokes the given callback at specific interval.
(First invocation will take place after specific milliseconds.)
A canceler function will be returned,
which can be invoked to cancel further invocations.
