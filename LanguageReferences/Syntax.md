# Syntax

## Introduction

`hxs` uses [`3h-ast`](https://github.com/huang2002/3h-ast)
to tokenize code and generate AST nodes, and the following
syntax rules are based on the AST nodes and a newly defined
type of AST nodes: `InternalValue` nodes, which represent
previously evaluated values.

When `hxs` evaluates some code, it uses `3h-ast` to generate
basic AST nodes and interprets them from left to right like this:

```js
function evalAST(nodes, context) {
    const buffer = [];
    nodes.forEach(node => {
        if (node.type === 'symbol' && node.value === ';') {
            evalAST(buffer, context);
            buffer.length = 0;
            return;
        }
        buffer.push(node);
        for (let i = 0; i < rules.length; i++) {
            if (rules[i].matches(buffer)) {
                const value = rules[i].eval(buffer, context)
                buffer.length = 0;
                buffer.push(new InternalValue(value))
            }
        }
    });
    return buffer[0];
}
```

## Rules

| Pattern               | Action                                                           |
|-----------------------|------------------------------------------------------------------|
| `<number>`            | Evaluates to a number.                                           |
| `<glob>`              | Evaluates to a string.                                           |
| `<word>`              | Evaluates to the value of corresponding variable.                |
| `<value> $<word>`     | Stores the value(`<value>`) in specific variable(`<word>`).      |
| `<value>.<word>`      | Access specific property(`<word>`) of the given dict(`<value>`). |
| `<value>(...)`        | Invokes specific function(`<value>`) with the given arguments.   |
| `<value>{...}`        | See [Callback Invocation](#callback-invocation).                 |
| `#<word>`             | Evaluates to a string.                                           |
| `@<word>(...) {...}`  | Creates a named function.                                        |
| `@(...) {...}`        | Create an anonymous function.                                    |
| `-<number>`           | Evaluates to the opposite of the given number.                   |
| `-<word>`             | Evaluates to the opposite of the given variable(a number).       |
| `-(...)`              | Evaluates to the opposite of the given value(a number).          |
| `+<number>`           | Evaluates to the given number itself.                            |
| `+<word>`             | Evaluates to the given variable(a number) itself.                |
| `+(...)`              | Evaluates to the given value(a number) itself.                   |
| `(...)`               | Evaluates to the last value in the paratheses.                   |
| `[...]`               | Creates an array containing the values.                          |
| `<value>[...]`        | Performs index access.                                           |
| `{ key: value, ... }` | Creates a dict from given key-value pairs.                       |

### Callback Invocation

> &lt;value&gt;{...}

This is a special syntax rule that invokes specific function(`<value>`)
with a callback-like argument. Code inside the brackets are transformed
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
