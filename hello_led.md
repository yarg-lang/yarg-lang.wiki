# `hello_led`

A traditional hello world for embedded devices is to turn on an LED. There are a few ways to do this in Yarg, and `hello_led` does so by directly manipulating exactly the registers it needs. If you want a higher level approach, try [`blinky`](blinky).

## Overview

[`yarg/specimen/hello_led.ya`](https://github.com/jhmcaleely/yarg-lang/blob/main/yarg/specimen/hello_led.ya):
```
// the memory locations we need, see rp2040 datasheet: 
// https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf

const NUM_BANK0_GPIOS = 30;

place struct {
    muint32@0x014 gpio_out_set;
    muint32@0x024 gpio_oe_set;
    } 0xd0000000 sio_hw;

place struct {
    struct {
        muint32 status;
        muint32 ctrl;
        }[NUM_BANK0_GPIOS] gpio;
    } 0x40014000 io_bank0;

// the built in LED on a Pico.
const pico_led = 0d25;
const gpio_field = 0x1 << pico_led;

// minimally configure a GPIO, assuming core was reset first.
const GPIO_FUNC_SIO = 0d5;

poke io_bank0.gpio[pico_led].ctrl, GPIO_FUNC_SIO;
poke sio_hw.gpio_oe_set, gpio_field;


// turn the LED on.
poke sio_hw.gpio_out_set, gpio_field;
```

## Line by Line

Taking it line by line:

```
// the memory locations we need, see rp2040 datasheet: 
// https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf
```
`//` introduces a comment that runs to the end of the line. This example targets the Pico development board, which uses the RP2040 microcontroller from Raspberry Pi.

```
const NUM_BANK0_GPIOS = 30;
```

`const` introduces a variable that can only be initialised, and never changed. This one is the integer 30. Note the semi-colon at the end of the line, required at the end of a statement. These may be removed in some future version, as they are fairly unfashionable these days.

```
place struct {
    muint32@0x014 gpio_out_set;
    muint32@0x024 gpio_oe_set;
    } 0xd0000000 sio_hw;
```

The `place` declaration also creates a variable, and this one will be of a specific type (`struct {...}`) and will be stored at a specific location in the memory map, in this case `0xd00000000`. There will be no RAM allocated, and the rp2040 makes registers appear at this address. Finally, the name `sio_hw` is given to the variable.

Considering the location, `0x` ensures the value can be written in hexadecimal, and will be stored as an unsigned integer.

Coming back to `struct {}` this is a way to declare a set of variables that will be sequential in memory. these can be of any type, but if the type is 'placeable', the layout in memory is documented. type names starting 'm' (machine) are placeable, so the two fields in this structure are 32bit unsigned integers, which exactly matches the memory exposed by a register.

Fields appear in structs sequentially from the start, and can be offset by an amount (creating voids of unaddressable memory in the gaps). in this case, gpio_out_set is a register at offset 0x14 and gpio_oe_set is at 0x24. These offsets are directly listed in the data sheet.

```
place struct {
    struct {
        muint32 status;
        muint32 ctrl;
        }[NUM_BANK0_GPIOS] gpio;
    } 0x40014000 io_bank0;
```

`struct` fields can be container types like other structs. If all members are 'placeable', then the struct will also have a memory layout that is documented (broadly, all m- types are placed contiguously in memory). Here we see a struct that describes two registers (status & ctrl), and then declares an array of them that will be 30 (NUM_BANK0_GPIOS) elements big. We don't actually need 'status' in this code, so we could equivalently write:

```
place struct {
    struct {
        muint32@0x4 ctrl;
        }[NUM_BANK0_GPIOS] gpio;
    } 0x40014000 io_bank0;
```
but I'd rather not think about declaring offsets in this case, and get the compiler to compute them all for me.

```
// the built in LED on a Pico.
const pico_led = 0d25;
const gpio_field = 0x1 << pico_led;

// minimally configure a GPIO, assuming core was reset first.
const GPIO_FUNC_SIO = 0d5;
```
Three more constants. The first will be an unsigned integer, due to the `0d` prefix. Note that `<<` is only defined for unsigned m- types.

```
poke io_bank0.gpio[pico_led].ctrl, GPIO_FUNC_SIO;
```
`poke` will write a 32bit unsigned integer value to an address in memory, guaranteeing that the write will occur, and occur only once (this is intended as a guarantee against future code optimisers).

We can see how the addresses can be calculated by the compiler, while we get to use a name as the software authors/readers: `io_bank0.gpio[pico_led].ctrl` will select the 25th pair of gpio control registers, and write to the `ctrl` register a value (5) that will set it up for GPIO use.

```
poke sio_hw.gpio_oe_set, gpio_field;


// turn the LED on.
poke sio_hw.gpio_out_set, gpio_field;
```
Finally, these two `poke` instructions complete the peripheral configuration, and then write a 1 to the 25th bit of `sio_hw.gpio_out_set` to actually light the led.

