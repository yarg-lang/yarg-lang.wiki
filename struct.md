# `struct`

wip: `struct` works well for placeable objects, and is in use for machine register descriptions. It needs work to support arbitrary members (padding needs to be added), and for lifetime clarity (struct's should work like go and be copied when passed to a new scope).

`struct` is a way to group some variables together as fields of a single variable. It has special features when all of the fields are placeable, allowing arbitrary placement of fields in memory.


```
var struct {
  x;
  y;
} point;

point.x = 5;
point.y = "y axis";
```

As with variables, fields can be typed, restricting them to holding that specific type:

```
var struct {
  bool test;
  int amount;
} tests;

tests.test = false;
tests.amount = 10;
```

When all of structs fields are placeable, they are assumed to be laid out on a notional byte array, with each field starting immediately after its predecessor. Note that this will ignore any alignment requirements. An offset can be supplied, to satisfy alignment requirements manually, or to implement a particular memory map.


```
var struct {
   uint32 first;
   uint32 second;
   uint32@12 fourth;
} sequence;
```

first will be at offset 0, second at 4 and fourth at 12. sequence will certainly occupy the same space in memory as a uint32[4] object.

Constants after @ can be specified as a number, so 12 is decimal, and 0xc is hex, denoting the same offset.



