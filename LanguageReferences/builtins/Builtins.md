# Builtins

## help

> help(target)

Returns the help information of specific target.

## Built-in Variables

|    Name    |   Type    |
|:----------:|:---------:|
|   `true`   | `boolean` |
|  `false`   | `boolean` |
| `infinity` | `number`  |
|   `null`   |  `null`   |
|   `NaN`    | `number`  |

## Built-in Dicts

These built-in dicts are actually namespaces with separate documentations:

|   Name   | Documentation Link |
|:--------:|:------------------:|
| `String` |  [String](String)  |
| `Array`  |   [Array](Array)   |
|  `Dict`  |    [Dict](Dict)    |

## import

> import(libName)

Returns specific lib. (Expect a string as lib name.)

## if/for/while

See [Process Control](ProcessControl).

## set/get/exist/delete

See [Basics#Variables](Basics#variables)

## typeOf

> typeOf(value)

Returns strings(`'number'`/`'string'`/`'boolean'`/`'function'`/`'null'`/`'array'`/`'dict'`)
according to the type of the given value.

## print

> print(data...)

Print all arguments to the console. (using `console.log` in JavaScript)

## sum/substraction/product/quotient/mod/pow

See [Basics#Arithmetic Operations](Basics#arithmetic-operations).

## gt/gte/lt/lte/eq/not/and/or

See [Process Control#Conditional Judgment](ProcessControl#conditional-judgment).

## number

> number(value)

Built-in function `number` converts the given value to a number
according to the following rules:

- If the value is already a number, return it as is;
- If the value is a string, try to parse it as a number
- If the value is a boolean, return `1` if it is `true` and return `0` otherwise;
    and return the result(`NaN` if it can't be parsed as a number);
- Return `NaN` otherwise.

## string

> string(value)

Built-in function `string` converts the given value to a string
according to the following rules:

- If the value is already a string, wrap it with proper quotes and return it;
- If the value is a number, return its default string representation;
- If the value is a boolean, return `'true'` if it is `true` and return `'false'` otherwise;
- If the value is an array, return it in `(size: X)[...]` format;
- If the value is a function, return `'<function>'`;
- If the value is a dict, return `'<dict>'`;

## boolean

> boolean(value)

Built-in function `boolean` converts the given value to a boolean
according to the following rules:

- If the value is already a boolean, return it as is;
- If the value is a number, return `false` if it is zero and return `true` otherwise;
- If the value is a string, return `false` if it is empty and return `true` otherwise;
- Return `true` otherwise(function/array/dict).
