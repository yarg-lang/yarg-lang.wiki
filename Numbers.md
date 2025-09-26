# Numbers

## Integers

Number Literals can be supplied directly:

`67`

And the default representation of this will be a signed 32bit integer.

`0x` can be used as a prefix to describe a hexadecimal number, which is assumed to be unsigned:

`0xFFFFFFFF` -> 32bit unsigned integer.

`0x1FFFFFFFF` -> 64 bit unsigned integer.

If the number can be respresented in 32 bits, it will be. Otherwise a 64bit unsigned integer will be used. The letters a-f are case insensitive.

`0b` can be used to prefix a binary number, which must fit in a 32bit unsigned integer:

`0b0110000`


`0d` ('decimal') can be used to prefix an unsigned integer represented as base 10:

`0d27` -> 27 as a 32bit unsigned integer.

`0x`, `0b` and `0d` can be typed in either case (so `0X`, `0B` and `0D` also work).

## Floating point

Floating point numbers are represented as a float64, and are any number with a decimal point:

`0.456` -> 64bit float.

`0.0` -> 64bit float.

Numbers can be converted with an operator that is their type, so `uint8()` will convert a number to an 8bit byte that is an unsigned integer.

Operators are:

`int8()`, `uint8()`
`int16()`, `uint16()`
`int32()`, `uint32()`
`int64()`, `uint64()`
`float64()`

## Addresses

Machine addresses (32bit on Pico, 64bit on the host build) are represented with the address type. These can be typed with the `@x` prefix, using hexadecimal:

`@x8000a000`


