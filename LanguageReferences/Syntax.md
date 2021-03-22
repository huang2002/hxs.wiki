# Syntax

## Introduction

`hxs` uses [`3h-ast`](https://github.com/huang2002/3h-ast)
to tokenize code and generate AST nodes, and interprets them
according to the syntax rules defined in the next section.

Generally speaking, `hxs` regards everything as expressions
and expressions are evaluated from left to right until semicolons appear.
Semicolons indicate the end of current expression evaluation
and evaluation results are dropped so that you can start a new expression.

## Rules

| Pattern               | Action                                                             |
|-----------------------|--------------------------------------------------------------------|
| `<number>`            | Evaluates to a number.                                             |
| `<glob>`              | Evaluates to a string.                                             |
| `<word>`              | Evaluates to the value of corresponding variable.                  |
| `<value> $<word>`     | Stores the value(`<value>`) in specific variable(`<word>`).        |
| `<word>=(...)`        | Assign the value in the paratheses to specific variable(`<word>`). |
| `<value>.<word>`      | Access specific property(`<word>`) of the given dict(`<value>`).   |
| `<value>(...)`        | Invokes specific function(`<value>`) with the given arguments.     |
| `<value>{...}`        | See [Callback Invocation](#callback-invocation).                   |
| `#<word>`             | Evaluates to a string.                                             |
| `@<word>(...) {...}`  | Creates a named function.                                          |
| `@(...) {...}`        | Create an anonymous function.                                      |
| `-<number>`           | Evaluates to the opposite of the given number.                     |
| `-<word>`             | Evaluates to the opposite of the given variable(a number).         |
| `-(...)`              | Evaluates to the opposite of the given value(a number).            |
| `+<number>`           | Evaluates to the given number itself.                              |
| `+<word>`             | Evaluates to the given variable(a number) itself.                  |
| `+(...)`              | Evaluates to the given value(a number) itself.                     |
| `(...)`               | Evaluates to the value in the paratheses.                          |
| `[...]`               | Creates an array containing the values.                            |
| `<value>[...]`        | Performs index access.                                             |
| `{ key: value, ... }` | Creates a dict from given key-value pairs.                         |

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

## Example Code

```txt
greeting_prefix=('hello');

@greet(#name) {
    print(greeting_prefix, name);
};

greet('world');
```
