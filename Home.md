Yarg is a dynamic language for [microcontroller](https://en.wikipedia.org/wiki/Microcontroller) firmware creation.

As a dynamic language that supports modern language features, Yarg includes multitasking primitives, closures and a garbage collector. It supports these alongside low level features like documented memory layouts for integer types and operations ('peek' and 'poke') to access memory mapped peripherals. It is intended to provide the convenience of Python without sacrificing the low level access of C, so that a Microcontroller project can be completed exclusively in Yarg. Tooling is included to produce images for distribution/production.

## Status

We've currently got working:

  - run on the Raspberry Pi Pico or a host PC.
  - Host image tool, [`yarg`](Hostyarg)
  - [register read/write](PeeknPoke), with memory mapped peripherals described as 'structs' of named registers.
  - [Concurrency primitives](Concurrency)
  - A [Type system](Types).
  - The beginnings of a library for Interrupts, GPIO, UART and Timers. Also the Raspberry Pi RP2040 PIO.
  - The beginnings of interoperation with C libraries included in the firmware.
  - 'hello_led' and 'hello_button' demonstrate hardware access and concurrency.
  - test intrinsics to simulate interrupt behaviour (currently host only)

## Samples

[`yarg\specimen`](https://github.com/jhmcaleely/yarg-lang/tree/main/yarg/specimen) contains a range of samples of Yarg that demonstrate language features.

Several are annotated in this wiki: [annotated samples](Samples)

## Inspirations

  - [Micropython](https://micropython.org) - for the initial idea of dynamic languages on microcontrollers
  - [Lua](https://www.lua.org) - for single threaded concurrency models
  - [Go](https://go.dev) - for the overall approach to resource consumption and multi-threaded concurrency
  - Lox - The demonstration language from [Crafting Interpreters][cibook]. The cyarg implementation started as the bytecode vm c implementation, clox.

## Side Projects

Along the way, I've created separate projects for some of the building blocks, so they are clearly reusable outside of yarg-lang:

 - [clox-pico](https://github.com/jhmcaleely/clox-pico): A minimal port of clox from [Crafting Interpreters][cibook] to the Pico.
   - Customising Lox for the Pico: A [how-to](clox-pico-howto) and [presentation](clox-pico-pres). Maybe you want to make your own language like Yarg?
 - [littlefs-pico](https://github.com/jhmcaleely/littlefs-pico): A simple port of littlefs to pico, including host uf2 image generation.


[cibook]: https://craftinginterpreters.com/
[clox-pico-howto]: https://transmissionbegins.com/ToT/2025/06/13/customising-the-language-lox-for-the-pico/
[clox-pico-pres]: https://transmissionbegins.com/ToT/2025/06/13/customising-lox-at-raspberry-pint-london/