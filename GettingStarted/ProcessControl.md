# Process Control

## Conditional Judgment

Before introducing the process control stuff,
you need to know some built-in functions
that helps you do conditional judgment:
(Each of them returns a boolean)

| Function Signature | Description                                                                                     |
|:------------------:|:------------------------------------------------------------------------------------------------|
| `gt(x0, x1, ...)`  | Tells whether `x0 > x1 > ...`. (Greater Than)                                                   |
| `gte(x0, x1, ...)` | Tells whether `x0 >= x1 >= ...`. (Greater Than or Equal)                                        |
| `lt(x0, x1, ...)`  | Tells whether `x0 < x1 < ...`. (Less Than)                                                      |
| `lte(x0, x1, ...)` | Tells whether `x0 <= x1 <= ...`. (Less Than or Equal)                                           |
| `eq(x0, x1, ...)`  | Tells whether `x0 = x1 = ...`. (Equal)                                                          |
| `neq(x0, x1, ...)` | Tells whether `x0`, `x1`... are different to each other. (Not Equal)                            |
|    `not(bool)`     | Returns the opposite of the given boolean. (`true` becomes `false` and `false` becomes `true`.) |
| `and(b0, b1, ...)` | Returns `true` if all provided booleans are `true`; returns `false` otherwise.                  |
| `or(b0, b1, ...)`  | Returns `false` if all provided booleans are `false`; returns `true` otherwise.                 |
|   `xor(b0, b1)`    | Returns `true` only if the two provided booleans are different.                                 |

## if

> if (condition0) { ... } (condition1) { ... } ...;

In `hxs`, you can use built-in function `if` to perform conditional judgment
so that you can do some operations on certain conditions:

```txt
if (condition0) {
    print('`condition0` is `true`');
} (condition1) {
    print('`condition0` is `false` but `condition1` is `true`');
} (true) {
    print('all conditions above are `false`');
};
```

The above example is equivalent to the JavaScript code below:

```js
if (condition0) {
    console.log('`condition0` is `true`');
} else if (condition1) {
    console.log('`condition0` is `false` but `condition1` is `true`');
} else {
    console.log('all conditions above are `false`');
}
```

## for

> for (cursorName, start, end, step?) { ... };

In `hxs`, you can use built-in function `for` to perform basic iteration
so that you can easily repeat some operations several times:

```txt
for (#index, 0, 10, 2) {
    print('index=', index);
};
```

The above example is equivalent to the JavaScript code below:

```js
for (let index = 0; index < 10; index += 2) {
    console.log('index=', index);
}
```

Notes:

- The cursor variable is only available inside the iteration callback;
- The step parameter can be omitted and its default value is `+1` or `-1`
    based on `start` and `end`.

## while

> while (condition) { ... };

In `hxs`, you can use built-in function `while` to perform conditional loop
so that you can repeat some operations as long as the given condition is `true`:

```txt
1 $s;
while (lt(s, 10)) {
    print('s=', s);
    product(s, 2) $s;
};
```

The above example is equivalent to the JavaScript code below:

```js
let s = 1;
while (s < 10) {
    console.log('s=', s);
    s = s * 2;
}
```

## Loop Control

Inside a `for`/`while` loop, you can use the following built-in functions
to control the loop process:

| Function Signature | Description                       |
|:------------------:|:----------------------------------|
|    `continue()`    | Skip current iteration.           |
|     `break()`      | Exit the entire loop immediately. |
