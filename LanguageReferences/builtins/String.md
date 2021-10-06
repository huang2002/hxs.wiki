# String

## __invoke

> String.__invoke(parts...)

Joins the given parts and returns a new string as result.
(The parts will be converted into strings automatically.)

## sizeOf

> String.sizeOf(string)

Returns the length of specific string.

## toLowerCase

> String.toLowerCase(string)

Converts all characters in the given string to lower case
and returns a new string as result.

## toUpperCase

> String.toUpperCase(string)

Converts all characters in the given string to upper case
and returns a new string as result.

## slice

> String.slice(string, start = 0, end = String.sizeOf(string))

Returns a slice of the given string.
You can optionally specify start index and end index.

## indexOf

> String.indexOf(string, substring)

Returns the index where the given substring occurs in the given string
for the first time. Returns `-1` if the substring never occurs.

## lastIndexOf

> String.lastIndexOf(string, substring)

Returns the index where the given substring occurs in the given string
for the last time. Returns `-1` if the substring never occurs.

## includes

> String.includes(string, substring)

Returns a boolean telling whether the given string includes specific substring.

## repeat

> String.repeat(string, count)

Returns a string repeating the given one.

## codePointAt

> String.codePointAt(string, index)

Returns the code point at specific index of the string.
