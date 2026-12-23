# `hello_led`

A traditional hello world for embedded devices is to turn on an LED. There are a few ways to do this in Yarg, and `hello_led` does so by directly manipulating exactly the registers it needs. If you want a higher level approach, try [`blinky`](blinky). This particular sample is based on [`yarg/specimen/hello_led_pico.ya`](https://github.com/yarg-lang/yarg-lang/blob/main/yarg/specimen/hello_led_pico.ya):, and runs on the Raspberry Pi Pico. For the Pico 2 version, see [`yarg/specimen/hello_led_pico2.ya`](https://github.com/yarg-lang/yarg-lang/blob/main/yarg/specimen/hello_led_pico2.ya)

## Overview

[`hello_led_pico.ya`](https://github.com/yarg-lang/yarg-lang/blob/main/yarg/specimen/hello_led_pico.ya):
```
// the memory locations we need, see rp2040 datasheet: 
// https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf
// which pin is wired to the on-board LED - Pico Datasheet
// https://pip.raspberrypi.com/documents/RP-008307-DS

var NUM_BANK0_GPIOS = 30

place struct {
    uint32@0x014 gpio_out_set
    uint32@0x024 gpio_oe_set
    } @xd0000000 sio_hw

place struct {
    struct {
        uint32@4 ctrl
        }[NUM_BANK0_GPIOS] gpio
    } @x40014000 io_bank0

// the built in LED on a Pico.
var pico_led = 25

// minimally configure a GPIO, assuming core was reset first.
var GPIO_FUNC_SIO = 5
poke io_bank0.gpio[pico_led].ctrl, GPIO_FUNC_SIO
poke sio_hw.gpio_oe_set, 1 << uint32(pico_led)

// turn the LED on.
poke sio_hw.gpio_out_set, 1 << uint32(pico_led)
```

## Line by Line

Taking it line by line:

```
// the memory locations we need, see rp2040 datasheet: 
// https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf
// which pin is wired to the on-board LED - Pico Datasheet
// https://pip.raspberrypi.com/documents/RP-008307-DS
```
`//` introduces a comment that runs to the end of the line. This example targets the Pico development board, which uses the RP2040 microcontroller from Raspberry Pi.

```
var NUM_BANK0_GPIOS = 30
```

`var` introduces a variable. This one is called NUM_BANK0_GPIOS and has the integer value 30.

```
place struct {
    uint32@0x014 gpio_out_set
    uint32@0x024 gpio_oe_set
    } @xd0000000 sio_hw
```

The `place` declaration also creates a variable, and this one will be of a specific type (`struct {...}`) and will be stored at a specific location in the memory map, in this case `@xd00000000`. There will be no RAM allocated. The rp2040 makes registers appear at this address. Finally, the name `sio_hw` is given to the variable.

Considering the location, `@x` denotes a machine address, described in hexadecimal.

Coming back to `struct {}` this is a way to declare a set of variables that will be sequential in memory. these can be of any type, but if the type is 'placeable', the layout in memory is documented. The two fields in this structure are 32bit unsigned integers, which exactly matches the memory exposed by a register.

Fields appear in structs sequentially from the start, and can be offset by an amount (creating voids of unaddressable memory in the gaps). in this case, gpio_out_set is a register at offset 0x14 and gpio_oe_set is at 0x24. These offsets are directly listed in the data sheet.

```
place struct {
    struct {
        uint32@4 ctrl
        }[NUM_BANK0_GPIOS] gpio
    } @x40014000 io_bank0
```

`struct` fields can be container types like other structs. If all members are 'placeable', then the struct will also have a memory layout that is documented (broadly, all machine sized types are placed contiguously in memory). Here we see a struct that describes a register, ctrl, that is 4 bytes into the base address of the structure. It then declares an array of them that will be 30 (NUM_BANK0_GPIOS) elements big.

```
// the built in LED on a Pico.
var pico_led = 25

// minimally configure a GPIO, assuming core was reset first.
var GPIO_FUNC_SIO = 5
```

Two more variables. The first of which corresponds with the GPIO wired to the Pico board's onboard LED. The second is a number we need to write into the SIO hardware's register to get GPIO functionality.

```
poke io_bank0.gpio[pico_led].ctrl, GPIO_FUNC_SIO
```
`poke` will write a 32bit unsigned integer value to an address in memory, guaranteeing that the write will occur, and occur only once (this is intended as a guarantee against future code optimisers).

We can see how the addresses can be calculated by the compiler, while we get to use a name as the software authors/readers: `io_bank0.gpio[pico_led].ctrl` will select the 25th pair of gpio control registers, and write to the `ctrl` register a value (5) that will set it up for GPIO use.

```
poke sio_hw.gpio_oe_set, 1 << uint32(pico_led)


// turn the LED on.
poke sio_hw.gpio_out_set, 1 << uint32(pico_led)
```
Finally, these two `poke` instructions complete the peripheral configuration, and then write a 1 to the 25th bit of `sio_hw.gpio_out_set` to actually light the led.

