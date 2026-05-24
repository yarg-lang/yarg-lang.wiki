# Place - typed memory addresses

`place` is intended for two use cases: describing the memory map (especially peripheral registers) of the microcontroller and describing the layout of an in memory buffer. This will be useful for file or packet decoding.

`place` provides a way to attach type information to a memory address:

```
place uint32 @x1F000000 register;
```

The name `register` is now a reference to a uint32 value at the address 0x1f000000. Addresses are an explicit type in Yarg, so the notation @ precedes an address. @x is used to describe a hex value for an address.

This becomes more interesting when you combine it with struct, which can describe multiple related items in a group:

```
place struct {} @x1F000000 registers;
```

eg:

```
place struct {
    uint32 register;
    uint32 another_register;
} @x1F000000 registers;
```

Here, `registers.another_register` will refer to a uint32 that is located at @x1f000004.

When combined with the special feature of [struct](Struct) with placeable fields, where fields can be laid out via offsets into a notional byte array, this makes for a convenient description for a register bank:

```
place struct {
  uint32 register1;        // bytes 0x1F000000 - 0x1F000003
  uint32@8 register2;      // bytes 0x1F000008 - 0x1F00000b
  uint32[2] seta;          // bytes 0x1F00000c - 0x1F000013
  uint32@0x18 register3;   // bytes 0x1F000018 - 0x1F00001b
} @0x1F000000 registers;
```

