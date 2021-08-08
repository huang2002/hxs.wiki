# Syntax

## Introduction

`hxs` uses [`3h-ast`](https://github.com/huang2002/3h-ast)
to tokenize code and generate AST nodes, and interprets them
according to the syntax rules defined in the next section.

Generally speaking, `hxs` regards everything as expressions
and expressions should be separated by semicolons.

## Rules

|                      Pattern                      | Description                                                 |
|:-------------------------------------------------:|:------------------------------------------------------------|
|            `@(argList...) { body... }`            | Create an inline function.                                  |
|         `(argList...) => ( expression )`          | Create an inline expression.                                |
|                    `dict.key`                     | Property access.                                            |
|              `function(argList...)`               | Normal function invocation.                                 |
|                  `(expression)`                   | Expression evaluation.                                      |
|    `dict[key]`,`array[index]`,`string[index]`     | Property/Element access.                                    |
|            `[element0, element1, ...]`            | Array creation.                                             |
|              `function { body... }`               | Callback invocation. (See [below](#callback-invocation))    |
|              `{ key -> value, ... }`              | Dict creation.                                              |
|                      `#word`                      | Single-word string creation. (e.g., `#i` equals `'i'`)      |
|                     `a ** b`                      | Exponent. ($a^b$)                                           |
| `a + b`, `a - b`, `a * b`, `a / b`, `a % b`, `-x` | Addition/Substraction/Product/Division/Mod/Opposite number. |
|        `a < b`,`a > b`, `a <= b`, `a >= b`        | Comparison. (Numbers only.)                                 |
|                `a == b`, `a != b`                 | Comparison. (Any value.)                                    |
|                 `a << b`,`a >> b`                 | Left shift/Right shift. (Bit operation.)                    |
|         `a & b`, `a \| b`, `a ^ b`, `~x`          | And/Or/Xor/Not. (Bit operation.)                            |
|            `a && b`, `a \|\| b`, `!x`             | And/Or/Not. (Boolean operation.)                            |
|                      `a = b`                      | Simple assignment.                                          |
|                     `a += b`                      | Performs `a = a + b`.                                       |
|                     `a -= b`                      | Performs `a = a - b`.                                       |
|                     `a *= b`                      | Performs `a = a * b`.                                       |
|                     `a /= b`                      | Performs `a = a / b`.                                       |
|                     `a %= b`                      | Performs `a = a % b`.                                       |
|                     `a **= b`                     | Performs `a = a ** b`.                                      |
|                     `a &= b`                      | Performs `a = a & b`.                                       |
|                     `a \|= b`                     | Performs `a = a \| b`.                                      |
|                     `a ^= b`                      | Performs `a = a ^ b`.                                       |
|                     `a <<= b`                     | Performs `a = a << b`.                                      |
|                     `a >>= b`                     | Performs `a = a >> b`.                                      |
|                     `a &&= b`                     | Performs `a = a && b`.                                      |
|                     `a ||= b`                     | Performs `a = a || b`.                                      |

### Callback Invocation

> function {...}

This is a special syntax rule that invokes specific function
with a single callback. Code inside the brackets are transformed
into a callback and are passed to the function as the only argument.
The callback is similar to an anonymous function,
but there are no separate variable scopes
and pre-defined variables/functions like `arguments` and `return`.

This helps implement many functionalities in `hxs`, such as process control:

```txt
if (condition) {
    doSomething();
};
```

## Argument Syntax

When defining argument list in functions/expression,
you can use the following patterns:

|    Pattern    | Description                                                                  |
|:-------------:|:-----------------------------------------------------------------------------|
|     `arg`     | Normal argument. (required)                                                  |
| `opt = value` | Optional argument. (with defaults)                                           |
|   `rest...`   | Rest argument. (Creates an array containing all the arguments that follows.) |

## Expansion Syntax

Expansion syntax is a special syntax
which enables you to use syntax `...array_or_dict`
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
greet = @(greeting, name = 'world') {
    print(greeting, ' ', name);
};

greet('hello'); `Prints "hello world".`;
```
