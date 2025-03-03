proto-lang is intended as a playground for me to experiment with some dynamic language ideas for [microcontrollers](https://en.wikipedia.org/wiki/Microcontroller).

The language started as lox from [Crafting Interpreters][cibook], and the implementation is based on the bytecode vm c implementation, clox.

I've extended it to:

  - run on the Raspberry Pi Pico family
  - Add some [concurrency ideas](Concurrency)

## Side Projects

 - [clox-pico](https://github.com/jhmcaleely/clox-pico): A minimal port of clox from [Crafting Interpreters][cibook] to the Pico.
 - [littlefs-pico](https://github.com/jhmcaleely/littlefs-pico): A simple port of littlefs to pico, including host uf2 image generation.


[cibook](https://craftinginterpreters.com/)