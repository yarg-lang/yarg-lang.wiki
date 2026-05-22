# Numbers

## Integers

Number Literals can be supplied directly:

`67`

They are unbounded in size, so `36893488147419103231` would also be a perfectly reasonable literal.


`0x` can be used as a prefix to describe a hexadecimal number, which is assumed to be unsigned:

`0xFFFFFFFF` -> unsigned integer.


`0b` can be used to prefix a binary number:

`0b0110000`

Integer Numbers have the type `int`.

If you need an integer with a specific size, a set of explicitly sized types are available:

`int8`, `uint8`, `int16`, `uint16`, `int32`, `uint32`, `int64`, `uint64`


## Floating point

Floating point numbers are represented as a float64, and are any number with a decimal point:

`0.456` -> 64bit float.

`0.0` -> 64bit float.

Currently the type of a float64 is `mfloat64`. m stands for machine, and will be removed in the future.

## Conversion

Numbers can be converted with an operator that is their type, so `uint8()` will convert a number to an 8bit byte that is an unsigned integer.

Operators are:

`int8()`, `uint8()`
`int16()`, `uint16()`
`int32()`, `uint32()`
`int64()`, `uint64()`
`mfloat64()`

## Addresses

Machine addresses (32bit on Pico, 64bit on the host build) are represented with the address type. These can be typed with the `@x` prefix, using hexadecimal:

`@x8000a000`


