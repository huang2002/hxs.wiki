# Data Types

## Number

These are all valid numbers in *hxs*:

- `666`
- `3.14`
- `-1011B`

### Number Base

*hxs* accepts numbers with these base suffices:

| Suffix | Meaning     |
|:------:|:------------|
|  `B`   | Binary      |
|  `O`   | Octal       |
|  `D`   | Decimal     |
|  `H`   | Hexadecimal |

Notes:

- Numbers with base suffices are regarded as integers and their decimals will be ignored.
- Sometimes you have to add leading zeros to tell numbers from words.
    For example, `0AH` instead of `AH`.

### Special Numbers

These special numbers are given as built-in variables:

|    Name    | Description                                                                      |
|:----------:|:---------------------------------------------------------------------------------|
| `Infinity` | Positive infinity. (`-Infinity` for negative infinity.)                          |
|   `NaN`    | Not a number. (This occurs when some mathematical issues happen, e.g., `0 / 0`.) |

Note that `NaN` isn't equal to any number, even itself.
(Therefore, `NaN == NaN` is `false`.)

## String

Strings are used to contain a series of characters.
In *hxs*, strings can be defined using single quotes('),
double quotes(") or backquotes(or graves, `),
and all strings can cross multiple lines. For example,

```txt
str0 = 'Here is a string defined by single quotes';
str1 = "A string can contain other quotes like this: `foo`, 'bar'.";
str2 = `
Here's a
multiline
string.
`;
```

Also, all strings can contain escape characters
like `'\n'`(newline character) and `"\t"'`(tab character).
And you can put a backslash at the end of a line
to omit the line wrap in the string:

```txt
"This string contains\
 only one line!";
```

What's special about *hxs* is that there is a third way to define a string:
use a hash sign(`#`) followed by a word to create a string containing that word.
For instance, `#hxs` is equal to `'hxs'`. This makes it convenient to create
short strings that are usually used as variable names:

```txt
@foo(count) {
    str = '';
    for (#i, 0, count) {
        s = String(s, i);
    };
    print('str: ', str);
};
foo(2);
delete(#foo);
```

## Boolean

Booleans are commonly used in logical processing.
There are only two types of booleans: `true` and `false`.
Both of them are defined as built-in variables in *hxs*.

## Null

This is a special data type, which is defined as built-in variable `null` and
means nothing. For instance, when a function doesn't explicitly return anything
(by invoking `return` function inside its body), it implicitly returns `null`.

## Function

Functions do specific processes and can optionally return something.
For example,

```txt
@sum(a, b) {
    return(a + b);
};
a = 1;
b = 2;
c = sum(a + b);
print(a, '+', b, '=', c);
```

See [Basics#Functions](Basics#functions) for more information.

## Array

Arrays are used as containers of value sequences.
In *hxs*, arrays can be defined literally using a pair of braces:

```txt
myArray = [0, '1', [`arrays can contain anything, even arrays!`]];
```

See [Basics#Arrays](Basics#arrays) for more information.

## Dict

Dictionaries map keys(strings) to values(anything).
You can create a dict by using a pair of brackets containing dict entries
in form of `key -> value` pairs (separated by commas):

```txt
{ #a -> 0, #foo -> 'bar' }
```

See [Basics#Dicts](Basics#dicts) for more information.

## Type Convertion

*hxs* provides some built-in functions like `number`, `string` and `boolean`
for basic type conversion. See [Builtins](Builtins) for more information.
