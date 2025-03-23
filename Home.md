yarg-lang is intended as a playground for me to experiment with some dynamic language ideas for [microcontrollers](https://en.wikipedia.org/wiki/Microcontroller).

## Inspirations

  - [Micropython](https://micropython.org) - for the initial idea of dynamic languages on microcontrollers
  - [Lua](https://www.lua.org) - for single threaded concurrency models
  - [Go](https://go.dev) - for the overall approach to resource consumption and multi-threaded concurrency
  - Lox - The demonstration language from [Crafting Interpreters][cibook]. The cyarg implementation started as the bytecode vm c implementation, clox.

## Status

I've currently got sort of working:

  - run on the Raspberry Pi Pico family
  - blink manipulates GPIO with Yarg library
  - Host image tool, hostyarg
  - Some [concurrency ideas](Concurrency)
  - Some basic HW manipulation (register read/write).

## Side Projects

Along the way, I've created separate projects for some of the building blocks, so they are clearly reusable outside of proto-lang:

 - [clox-pico](https://github.com/jhmcaleely/clox-pico): A minimal port of clox from [Crafting Interpreters][cibook] to the Pico.
 - [littlefs-pico](https://github.com/jhmcaleely/littlefs-pico): A simple port of littlefs to pico, including host uf2 image generation.


[cibook]: https://craftinginterpreters.com/