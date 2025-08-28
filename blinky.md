# `blinky`

Blinky is a higher level 'hello led' example that will work (in due course) on any Pico board as is, and many other boards with an LED attached to GPIO pins, so long as the GPIO number is correctly declared.

For a lower level version, see [`hello_led`](hello_led).

## Overview

[`yarg\specimen\blinky.ya`](https://github.com/jhmcaleely/yarg-lang/blob/main/yarg/specimen/blinky.ya)
```
import("gpio");

gpio_init(pico_led);
gpio_set_direction(pico_led, GPIO_OUT);

var n = 6;
bool state = false;

while (n > 0) {
    state = !state;
    gpio_put(pico_led, state);
    sleep_ms(0d500);
    n = n - 1;
}
```
Blinky will flash the built in LED 3 times (6 cycles of on then off). 

## Line by Line

Taking it line by line:

```
import("gpio");
```
`import` loads a yarg file, appending '.ya' and consulting the filesystem in ROM alongside the yarg language implementation itself. Use the `hostyarg` tool to manipulate this filesystem.

```
gpio_init(pico_led);
gpio_set_direction(pico_led, GPIO_OUT);
```
Two function calls into the "gpio" library that initialise the requested GPIO (`pico_led` is also declared as 25 in the gpio library, for convenience), and set it to an output pin.

```
var n = 6;
bool state = false;
```
Two variables, one which can only be a boolean ('state').

```
while (n > 0) {
```
Initiates a loop that will repeat until n is 0 or less.

```
    state = !state;
```
Toggle the state we ask the LED to be in (true for on, false for off).

```
    gpio_put(pico_led, state);
```
Turn the LED on or off.

```
    sleep_ms(0d500);
```
pause execution (idling the CPU, saving energy) for 500 ms. 500 is declared as an unsigned quantity (`0d` prefix).

```
    n = n - 1;
```
decrement n by one, before we loop again.

```
}
```
closes the while loop, and as the end of the script, yarg will present its REPL over the serial port (USB and UART1 in the case of the Pico).