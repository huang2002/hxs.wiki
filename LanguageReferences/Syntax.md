# Syntax

## Introduction

*hxs* uses [`3h-ast`](https://github.com/huang2002/3h-ast)
to tokenize code and generate AST nodes, and interprets them
according to the syntax rules defined in the next section.

Generally speaking, *hxs* regards everything as expressions
and expressions should be separated by semicolons.

## Rules

|                      Pattern                      | Description                                                                          |
|:-------------------------------------------------:|:-------------------------------------------------------------------------------------|
|            `@(argList...) { body... }`            | Create an anonymous function.                                                        |
|        `@funcName(argList...) { body... }`        | Create a named function. (equal to `funcName = @(argList...) { body... }`)           |
|         `(argList...) => ( expression )`          | Create an inline expression.                                                         |
|                    `dict.key`                     | Property access. (Invokes `dict.__get` if available.)                                |
|                    `value:key`                    | Shortcut syntax. (See [Shortcut Syntax](#shortcut-syntax))                           |
|              `invocable(argList...)`              | Normal invocation.                                                                   |
|                  `(expression)`                   | Expression evaluation.                                                               |
|    `dict[key]`,`array[index]`,`string[index]`     | Property/Element access. (Invokes `dict.__get` if available.)                        |
|            `[element0, element1, ...]`            | Array creation.                                                                      |
|              `invocable { body... }`              | Callback invocation. (See [Callback Invocation](#callback-invocation))               |
|              `{ key -> value, ... }`              | Dict creation. (See [Dict Creation](#dict-creation))                                 |
|                      `#word`                      | Single-word string creation. (e.g., `#i` equals `'i'`)                               |
|                     `a ** b`                      | Exponent. ($a^b$)                                                                    |
| `a + b`, `a - b`, `a * b`, `a / b`, `a % b`, `-x` | Addition/Substraction/Product/Division/Mod/Opposite number.                          |
|        `a < b`,`a > b`, `a <= b`, `a >= b`        | Comparison. (Numbers only.)                                                          |
|                `a == b`, `a != b`                 | Comparison. (Any value; invokes [magic methods](Basics#magic-methods) if available.) |
|               `a === b`, `a !== b`                | Comparison. (Any value; never invokes magic methods.)                                |
|           `a << b`,`a >> b`, `a >>> b`            | Left shift/Right shift/Unsigned right shift. (Bit operation.)                        |
|         `a & b`, `a \| b`, `a ^ b`, `~x`          | And/Or/Xor/Not. (Bit operation.)                                                     |
|            `a && b`, `a \|\| b`, `!x`             | And/Or/Not. (Boolean operation.)                                                     |
|                     `a ?? b`                      | Evaluates to `a` if `a != null`; otherwise, evaluates to `b`.                        |
|                      `a = b`                      | Simple assignment. (See [Assignment](#assignment))                                   |
|                     `a += b`                      | Performs `a = a + b`.                                                                |
|                     `a -= b`                      | Performs `a = a - b`.                                                                |
|                     `a *= b`                      | Performs `a = a * b`.                                                                |
|                     `a /= b`                      | Performs `a = a / b`.                                                                |
|                     `a %= b`                      | Performs `a = a % b`.                                                                |
|                     `a **= b`                     | Performs `a = a ** b`.                                                               |
|                     `a &= b`                      | Performs `a = a & b`.                                                                |
|                     `a \|= b`                     | Performs `a = a \| b`.                                                               |
|                     `a ^= b`                      | Performs `a = a ^ b`.                                                                |
|                     `a <<= b`                     | Performs `a = a << b`.                                                               |
|                     `a >>= b`                     | Performs `a = a >> b`.                                                               |
|                    `a >>>= b`                     | Performs `a = a >>> b`.                                                              |
|                     `a &&= b`                     | Performs `a = a && b`.                                                               |
|                    `a \|\|= b`                    | Performs `a = a \|\| b`.                                                             |
|                     `a ??= b`                     | Performs `a = a ?? b`.                                                               |

### Assignment

> foo = bar

Additional to simple variable assignment,
property assignment is also available in *hxs*.
To set the property of a dict,
use `dict[key] = value` or `dict.foo = bar`,
which invokes `dict.__set` if available,
or set the property directly otherwise.

If you want to set properties without invoking `dict.__set`,
use [`Dict.set`](Dict#set).

### Dict Creation

> { key -> value, ... }

To create a dict, use a pair of brackets
and put your dict entries inside them,
where entries can be

- Key-value pairs: `#foo -> 'bar'`;
- Name-only shortcuts: `#baz`(equal to `#baz -> baz`);
- Function shortcuts: `@func(...) { ... }`(equal to `#func -> @(...) { ... }`);
- Expansion of another dict: `...dict`(See [Expansion Syntax](#expansion-syntax)).

### Callback Invocation

> invocable {...}

This is a special syntax rule
that invokes specific invocable with a single callback.
Code inside the brackets will be transformed into a callback,
which will be passed to the invocable as the only argument.
The callback is similar to an anonymous function,
but there are no separate variable scopes
and pre-defined variables/functions like `arguments` and `return`.

This helps implement many functionalities in *hxs*, such as process control:

```txt
if (condition) {
    doSomething();
};
```

### Shortcut Syntax

> value:key

This syntax provides a shortcut to invoke specific methods
defined on built-in dicts for certain types.

Internally, it decides which built-in dict to use first
according to what `value` is:

- If `value` is a number, use `Number`;
- If `value` is a string, use `String`;
- If `value` is a function, use `Function`;
- If `value` is a array, use `Array`;
- If `value` is a dict, use `Dict`;
- Otherwise, raise a type error.

Then, access the original function indicated by `key`.
(If the property is not a function, a type error will be raised.)

Finally, returns a new function which acts like the original function
except that the given `value` is always inserted as the first argument.

Here are some examples:

```txt
print(16:toString(2));                      "Prints: 10000";
print('abcdef':slice(1, -1));               "Prints: bcde";
print([0, 1, 2, 3]:slice(1, -1):sizeOf());  "Prints: 2";

o = {};
o:set(#foo, 0);
o:set(#bar, 1);
"`o` becomes { #foo -> 0, #bar -> 1 }.";
```

## Argument Syntax

When defining argument list in functions/expression,
you can use the following patterns:

|    Pattern    | Description                                                                  |
|:-------------:|:-----------------------------------------------------------------------------|
|     `arg`     | Normal argument. (required)                                                  |
|    `opt?`     | Optional argument. (default to `null`)                                       |
| `opt = value` | Optional argument. (with explicit defaults)                                  |
|   `rest...`   | Rest argument. (Creates an array containing all the arguments that follows.) |

## Expansion Syntax

Expansion syntax is a special syntax
which enables you to use syntax `...arrayOrDict`
to expand an array or dict in current place:

- In function invocation:

    ```txt
    args = ['hello', ' ', 'world'];
    print(...args, '!');
    ```

- In array creation:

    ```txt
    a = [1, 2];
    b = [0, ...a];
    ```

- In dict creation:

    ```txt
    foo = { #a -> 0 };
    bar = { ...foo, #b -> 1 }
    ```

## Example Code

```txt
@greet(greeting, name = 'world') {
    print(greeting, ' ', name);
};

greet('hello'); `Prints "hello world".`;
```
