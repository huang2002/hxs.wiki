# func_tools

## Introduction

This lib provides some function-related tools.

## invoke

> func_tools.invoke(func, args)

Invoke the given function with specific arguments.
(Similar to `Function.prototype.apply` in JavaScript.)

## combine

> func_tools.combine(functions)

Receives an array of functions and returns a new function
that combines the given ones. For example, given functions `f` and `g`,

```txt
func_tools.combine([f, g]) $h;
```

is equivalent to

```txt
@h() {
    return(
        g(func_tools.invoke(f, arguments))
    );
};
```
