# Basics

## Syntax

See [Syntax](Syntax).

## Data Types

See [DataTypes](DataTypes).

## Variables

Variables are used to store specific values.
In `hxs`, variables are defined using syntax pattern `a = b`:

```txt
myName = 'hxs';
```

Variable names can consist of arbitrary letters, underscores(`_`) and digits,
but they can't start with digits.

After variables are defined, they can be accessed using their names:

```txt
str = 'hello world';
print(str);
```

To check the existence of specific variables, use built-in function `exist`,
which receives a variable name and returns a boolean telling whether the
variable exists:

```txt
print(exist(#null)); `Prints "true".`;
print(exist(#undefined)); `Prints "false".`;
```

To delete a variable, use `delete`:

```txt
str = 'blahblah';
delete(#str);
```

## Functions

To create a function, use syntax `@(...) { ... }`:

```txt
greet = @(prefix, name = 'world') {
    print(prefix, ', ', name, '!');
};
```

Here, arguments are defined in the paretheses as a list of words.
You can also use `argName = defaultValue` to set defaults.

What's more, you can use syntax `restArgs...` to create a rest argument
which creates an array containing all the arguments that follows:

```txt
sum = @(x, rest...) {
    s = x;
    if (sizeOf(rest) > 0) {
        s += invoke(sum, rest);
    };
    return(s);
};
sum(1, 2, 3, 4, 5);
```

Functions can be invoked in two ways:

1. Using a pair of paratheses containing arguments:

    ```txt
    greet('hello', 'hxs');
    greet('hello');
    ```

2. Using a pair of brackets containing a code block
    which internally creates a callback function
    and pass it to the function as the only argument:

    ```txt
    if (true) {
        print('Yes! Process controls are also implemented using functions!');
    };
    ```

Inside each function, there are some pre-defined variables:

| Variable Name | Description                                                                                  |
|:-------------:|:---------------------------------------------------------------------------------------------|
|    `this`     | A value provided by invoker.                                                                 |
|  `arguments`  | An array containing all arguments.                                                           |
|   `return`    | A function which enables you to return some value and/or stops the execution of the function |
|   `forward`   | See below.                                                                                   |

### Forward Variables

By default, functions have separate variable scopes
and all operations inside functions can't modify outside variables.
For example,

```txt
x = 0;
foo = @() {
    x = 1;
    str = 'hi';
};
foo();
```

Here, the variable `x` outside function `foo` is always `0`,
no matter `foo` has been invoked or not, and variable `str`
never exists outside function `foo`.
(Of course, `x` is `1` inside function `foo`.)

If you want some variables to be available outside a function,
you can use `forward` function to forward these variables to the outside:
(This is done immediately and undefined variable names  result in errors.)

```txt
x = 0;
foo = @() {
    x = 1;
    str = 'hi';
    forward([#x, #str]);
};
foo();
```

Now, after function `foo` has been executed, variable `x` becomes `1`
and `str` becomes available both inside and outside the function.

### Expressions

Expressions are actually simplified functions.
They are created using `(argList...) => ( expression )` syntax
and this syntax creates real functions in deed.
The difference is that only `arguments` and `this` is available inside
and the evaluation result of the expression body is returned directly.

Expressions are useful when you just want to create a simple function
which only does some calculation and returns the result. For example,

```txt
double = (x) => (x * 2);
a = [0, 1, 2];
b = Array.map(a, double);
"b becomes [0, 2, 4] now.";
```

Optional arguments (with defaults) are also supported in expressions.

## Arrays

Arrays are commonly used to store a sequence of values.
To create an array, use braces, `Array.create` or `Array.of`:

```txt
arraySize = 3;
initValue = 0;
print([0, 1, 2]);
print(Array.create(arraySize, initValue));
print(Array.of('a', 'b', 'c'));
```

Then, use index access operation to access values at specific index:
(indices starts from 0; negative ones means counting from the last to the first)

```txt
myArray = ['a', 'b', 'c'];
print(myArray[0]); `Prints "a"`;
print(myArray[-1]); `Prints "c"`;
```

Or use `Array.*` functions to modify your array. (See [Array](Array).)

## Dicts

Dicts(Dictionaries) are used to store paired values,
where each key(string) maps to a specific value(anything).

You can create dicts using `{ key: value, ... }` syntax:

```txt
myDict = { #a -> 0, #b -> 'blahblah', };
```

There are many built-in dicts, like namespace `Dict`,
and you can also use `Dict.create` to create a dict:

```txt
anotherDict = Dict.create([
    [#a, 0],
    [#b, 'blahblah'],
]);
```

After a dict is created, use `Dict.set` to set its properties
and use key access syntax or `Dict.get` to get them:

```txt
Dict.set(myDict, #baz, ['a', 'b', 'c']);
print(myDict.a);
print(myDict[#b]);
print(Dict.get(myDict, #baz));
```

See [Dict](Dict) for more APIs.

## Invocable Dict

In `hxs`, a dict can also be invocable
if it has a property called `__invoke`.
(The property `__invoke` must be a function.
If it is not, an error will be raised on invocation.)

For example,

```txt
foo = {
    #__invoke -> @(msg) {
        print('foo.__invoke is invoked: ', msg);
    },
};

foo('hello!'); "foo.__invoke is invoked: hello!";
```
