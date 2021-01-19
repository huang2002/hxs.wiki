# math

## Introduction

This lib provides some mathematical constants and functions.

## Constants

| Name | Description                                                         |
|:----:|:--------------------------------------------------------------------|
| `PI` | The ratio of the circumference of a circle to its diameter. ($\pi$) |
| `E`  | Euler's number, the base of natural logarithms. ($e$)               |

## random

> math.random()

Returns a random number(decimal) between 0 and 1.

## sign

> math.sign(x)

Returns `1` if `x` is positive;
Returns `0` if `x` equals zero;
Returns `-1` otherwise.

## floor

> math.floor(x)

Returns the greatest integer less than or equal to `x`.

## ceil

> math.ceil(x)

Returns the smallest integer greater than or equal to `x`.

## round

> math.round(x)

Returns the nearest integer to `x`.

## sqrt

> math.sqrt(x)

Returns the square root of `x`.

## min

> math.min(numbers)

Returns the minimum value in the given array of numbers.
(Returns `infinity` if an empty array is given.)

## max

> math.max(numbers)

Returns the maximum value in the given array of numbers.
(Returns `-infinity` if an empty array is given.)

## sum

> math.sum(numbers)

Returns the sum of the given numbers.
(Returns `0` if an empty array is given.)

## mean

> math.mean(numbers)

Returns the mean of the given numbers.
(Throws an error if an empty array is given.)

## log

> math.log(a, b)

Returns $\log_a b$.

## ln

> math.ln(x)

Returns $\ln x$

## lg

> math.lg(x)

Returns $\lg x$

## trigonometric functions

| Function Signature | Description       |
|:------------------:|:------------------|
|      `sin(x)`      | Returns $\sin x$. |
|      `cos(x)`      | Returns $\cos x$. |
|      `tan(x)`      | Returns $\tan x$. |
|      `csc(x)`      | Returns $\csc x$. |
|      `sec(x)`      | Returns $\sec x$. |
|      `cot(x)`      | Returns $\cot x$. |

## inverse trigonometric functions

| Function Signature | Description            |
|:------------------:|:-----------------------|
|     `asin(x)`      | Returns $\arcsin x$.   |
|     `acos(x)`      | Returns $\arccos x$.   |
|     `atan(x)`      | Returns $\arctan x$.   |
|     `acsc(x)`      | Returns $\csc^{-1} x$. |
|     `asec(x)`      | Returns $\sec^{-1} x$. |
|     `acot(x)`      | Returns $\cot^{-1} x$. |

## hyperbolic functions

| Function Signature | Description                  |
|:------------------:|:-----------------------------|
|     `sinh(x)`      | Returns $\sinh x$.           |
|     `cosh(x)`      | Returns $\cosh x$.           |
|     `tanh(x)`      | Returns $\tanh x$.           |
|     `csch(x)`      | Returns $\frac{1}{\sinh x}$. |
|     `sech(x)`      | Returns $\frac{1}{\cosh x}$. |
|     `coth(x)`      | Returns $\coth x$.           |

## inverse hyperbolic functions

| Function Signature | Description                       |
|:------------------:|:----------------------------------|
|     `asinh(x)`     | Returns $\sinh^{-1} x$.           |
|     `acosh(x)`     | Returns $\cosh^{-1} x$.           |
|     `atanh(x)`     | Returns $\tanh^{-1} x$.           |
|     `acsch(x)`     | Returns $\sinh^{-1} \frac{1}{x}$. |
|     `asech(x)`     | Returns $\cosh^{-1} \frac{1}{x}$. |
|     `acoth(x)`     | Returns $\coth^{-1} x$.           |
