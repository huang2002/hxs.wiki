# Process Control

## if

> if (condition0) { ... } (condition1) { ... } ...;

In *hxs*, you can use built-in function `if` to perform conditional judgment
so that you can do some operations on certain conditions:

```txt
if (condition0) {
    print('`condition0` is `true`.');
} (condition1) {
    print('`condition0` is `false` but `condition1` is `true`.');
} (true) {
    print('all conditions above are `false`.');
};
```

The above example is equivalent to the JavaScript code below:

```js
if (condition0) {
    console.log('`condition0` is `true`.');
} else if (condition1) {
    console.log('`condition0` is `false` but `condition1` is `true`.');
} else {
    console.log('all conditions above are `false`.');
}
```

## for

> for (iteratorName, begin, end, step?) { ... };

In *hxs*, you can use built-in function `for` to perform basic iteration
so that you can easily repeat some operations several times:

```txt
for (#index, 0, 10, 2) {
    print(index, ' '); `Prints "0 2 4 6 8 "`;
};
```

The above example is equivalent to the JavaScript code below:

```js
for (let index = 0; index < 10; index += 2) {
    console.log(index + ' ');
}
```

Notes:

- The cursor variable is only available inside the iteration callback;
- The step parameter can be omitted and its default value is `1` or `-1`
    based on `begin` and `end`.

## while

> while (condition) { ... };

In *hxs*, you can use built-in function `while` to perform conditional loop
so that you can repeat some operations as long as the given condition is `true`:

```txt
s = 1;
while (s < 10) {
    s *= 2;
};
print(s);
```

The above example is equivalent to the JavaScript code below:

```js
let s = 1;
while (s < 10) {
    s *= 2;
}
console.log(s);
```

## Loop Control

Inside each `for`/`while` loop, you can use the following built-in functions
to control the loop process if needed:

| Function Signature | Description                       |
|:------------------:|:----------------------------------|
|    `continue()`    | Skip current iteration.           |
|     `break()`      | Exit the entire loop immediately. |

## Error Handling

Errors occur when something goes wrong.
You can also raise errors on demand using `raise`:

```txt
@greet(name) {
    if (typeOf(name) != 'string') {
        raise('expect a string as name!');
    };
    print('hello, ', name, '!');
};
```

To handle errors, use `try`:

```txt
try {
    greet(someone);
} (err) {
    "Here `err` stores the error message we received.";
    print('Oops!');
    print(err);
};
```

Note that `raise` will terminate the execution of current context,
and the error will bubble up until it is caught by `try`.
If an error cannot be caught, the whole program will terminate.
