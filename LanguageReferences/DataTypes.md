# Data Types

## Number

These are all valid numbers in `hxs`:

- `666`
- `+3.14`
- `-1011B`

### Number Base

By default, numbers are regarded as decimal numbers.
However, `hxs` also accepts numbers with these base suffices:

| Suffix | Meaning     |
|:------:|:------------|
|  `B`   | Binary      |
|  `O`   | Octal       |
|  `D`   | Decimal     |
|  `H`   | Hexadecimal |

Notes:

- Numbers with base suffices are regarded as integers and their decimals are ignored.
- Sometimes you have to add leading zeros to tell numbers from words.
    For example, `0AH` instead of `AH`.

### Special Numbers

These special numbers are given as built-in variables:

|    Name    | Description                                                                    |
|:----------:|:-------------------------------------------------------------------------------|
| `infinity` | Positive infinity. (`-infinity` for negative infinity.)                        |
|   `NaN`    | Not a number. (This occurs when some mathematical issues happen, e.g., `0/0`.) |

## String

Strings are used to be containers of a series of characters.
In `hxs`, strings can be defined using single quotes('),
double quotes(") or backquotes(graves, &grave;),
and all strings can cross multilines. For example,

```txt
'Here is a string defined by single quotes' $str0;
"A string can contain other quotes like this: `foo`, 'bar'." $str1;
`Here's a
multiline
string` $str2;
```

Also, all strings can contain escape characters
like `'\n'`(newline character) and `"\t"'`(tab character).

What's special about `hxs` is that there is a third way of defining string:
using a hash sign(`#`) before a word creates a string containing that word.
For instance, `#hxs` is equal to `'hxs'`. This makes it convenient to create
short strings that are usually used as variable names:

```txt
@foo(#x) {
    print('x=', x);
};
delete(#foo);
```

## Boolean

Booleans are commonly used in logical processing.
There are only two types of booleans: `true` and `false`.
Both of them are defined as built-in variables in `hxs`.

## Null

This is a special data type, which is defined as built-in variable `null` and
means nothing. For instance, when a function doesn't explicitly return anything
(by invoking `return` function), it returns `null`.

## Function

Functions do specific processes and can optionally return something.
In `hxs`, there are two types of functions:

1. Named functions:

    ```txt
    @myFunction(#arg0, #arg1) {
        print('This is a user defined function');
        print('and arg0 and arg1 are arguments');
        print('available only in the function scope.');
        print('arg0 is', arg0)
        print('arg1 is', arg1)
    };
    myFunction('foo', 'bar');
    ```

2. Anonymous functions: (usually used as inline callbacks)

    ```txt
    Array.sort(array, @(#a, #b) { return(substraction(a, b)); }) $sortedArray;
    ```

## Array

Arrays are used as containers of a sequence of values.
In `hxs`, arrays can be defined using a pair of braces:

```txt
[0, '1', [`arrays can contain anything, even arrays!`]] $myArray;
```

## Dict

Dictionaries map keys(of string type) to values(anything).
You can create a dict by using a pair of brackets containing dict entries
in form of `key: value` (separated by commas):

```txt
{ #a: 0, #foo: 'bar' }
```

Also, dicts can be created using `Dict.create` or `Dict.from`.
The former one returns an empty dict
and the latter one accepts an array of arrays containing key-value pairs.

## Type Convertion

You can use built-in functions like `number`, `string` and `boolean`
to do some basic type conversion. See [Builtins](Builtins) for more information.
