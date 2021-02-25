# Basics

## Syntax

See [Syntax](Syntax).

## Data Types

See [DataTypes](DataTypes).

## Arithmetic Operations

In `hxs`, arithmetic operations are also implemented by functions:

|     Function Signature      | Description               |
|:---------------------------:|---------------------------|
|     `sum(x0, x1, ...)`      | Returns `x0 + x1 + ...`.  |
| `substraction(x0, x1, ...)` | Returns `x0 - x1 - ...`.  |
|   `product(x0, x1, ...)`    | Returns `x0 * x1 * ...`.  |
|   `quotient(x0, x1, ...)`   | Returns `x0 / x1 / ...`.  |
|         `mod(a, b)`         | Returns `a mod b`.        |
|         `pow(a, b)`         | Returns `a ^ b`($a^{b}$). |

More mathematic functions can be found in the [`math`](math) lib.

## Variables

Variables are used to store specific values.
In `hxs`, there are two ways of defining variables:

1. Use `<value>$<word>` syntax:

    ```txt
    3.14 $pi;
    'a string' $str;
    ```

2. Use `<word>=(...)` syntax: (the paratheses are required)

    ```txt
    age=(18);
    name=('neko');
    ```

3. Use built-in function `set`:

    ```txt
    set('foo', 666);
    set('bar', 999);
    ```

Variable names can consist of arbitrary letters, underscores(`_`) and digits,
but they can't start with digits.

After variables are defined, they can be accessed using their names:

```txt
'hello world' $str;
print(str);
```

To check the existence of specific variables, use built-in function `exist`,
which receives a variable name and returns a boolean telling whether the
variable exists:

```txt
print(exist('null'));
print(exist(#undefined));
```

To delete a variable, use `delete`:

```txt
'blahblah' $str;
delete(#str);
```

## Functions

Functions can be invoked in two ways:

1. Using a pair of paratheses containing arguments:

    ```txt
    print('hello world');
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
|  `arguments`  | An array containing all arguments.                                                           |
|   `return`    | A function which enables you to return some value and/or stops the execution of the function |
|   `forward`   | See below.                                                                                   |

## Forward Variables

By default, functions have separate variable scopes
and all operations inside functions can't modify outside variables.
For example,

```txt
0 $x;
@foo() {
    1 $x;
    'hi' $str;
};
foo();
```

Here, the variable `x` outside function `foo` is always `0`,
no matter `foo` has been invoked or not, and variable `str`
never exists outside function `foo`.
(Of course, `x` is `1` inside function `foo`.)

However, if you want some variables to be available outside a function,
you can use `forward` function to forward these variables to the outside
after current function finishes:

```txt
0 $x;
@foo() {
    forward([#x, #str]);
    1 $x;
    'hi' $str;
};
foo();
```

Now, after function `foo` has been executed, variable `x` becomes `1`
and `str` becomes available both inside and outside the function.

## Arrays

Arrays are commonly used to store a sequence of values.
To create an array, use braces, `Array.create` or `Array.of`:

```txt
3 $arraySize;
0 $initValue;
print([0, 1, 2]);
print(Array.create(arraySize, initValue));
print(Array.of('a', 'b', 'c'));
```

Then, use index access operation to access values at specific index:
(indices starts from 0; negative indices maps to positive ones
counting from the last element to the first)

```txt
print(myArray[0]);
print(myArray[-1]);
```

Or, use `Array.*` functions to modify your array. (See [Array](Array))

## Dicts

Dicts(Dictionaries) are used to store paired values,
where each key(string) maps to a specific value(anything).

You can create dicts using `{ key: value, ... }` syntax:

```txt
aDict=({ #zero: 0, #one: 1, });
```

There are many built-in dicts, like namespace `Dict`,
and you can also use `Dict.create` to create a dict:

```txt
Dict.create([
    [#foo, 0],
    [#bar, '1'],
]) $myDict;
```

After a dict is created, use `Dict.set` to set its properties
and use index access operation or `Dict.get` to get them:

```txt
Dict.set(myDict, 'baz', ['a', 'b', 'c']);
print(myDict.foo);
print(myDict[#bar]);
print(Dict.get(myDict, 'baz'));
```
