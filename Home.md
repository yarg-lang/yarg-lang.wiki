proto-lang is intended as a playground for me to experiment with some dynamic language ideas for [microcontrollers](https://en.wikipedia.org/wiki/Microcontroller).

The language started as lox from [Crafting Interpreters](https://craftinginterpreters.com/), and the implementation is based on the bytecode vm c implementation, clox.

I've extended it to:

  - run on the Raspberry Pi Pico family
  - Add some [concurrency ideas](Concurrency)

Tools:

 - clox-pico: The port of 'vanilla' clox to the pico can be seen in the [clox-pico](https://github.com/jhmcaleely/clox-pico) repository.
 - [littlefs-pico](https://github.com/jhmcaleely/littlefs-pico): A simple port of littlefs to pico, including host uf2 image generation.

