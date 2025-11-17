# `hello_button`

`hello_button` demonstrates how to respond to an interrupt, while continuing to run, or idling until something occurs.

## Hardware

This code assumes an LED (and resistor) is connected to GPIO 3, and a button is connected between ground and GPIO 2.

## Overview

[`yarg\specimen\hello_button.ya`](https://github.com/jhmcaleely/yarg-lang/blob/main/yarg/specimen/hello_button.ya)
```
import("gpio");

// GPIO pins to use
const led_io = 0d12;
const button_io = 0d11;

fun button_routine(gpio, chan) {

    const core = coreNum();

    fun gpio_events() {
        const events8 = peek(io_bank0.proc[core].ints[gpio >> 0d3]);
        const events = events8 >> (0d4 * (gpio % 0d8));
        return events;
    }

    fun gpio_response() {
        const events = gpio_events();
        gpio_acknowledge_irq(gpio, events);
        share(chan, events);
    }

    return make_routine(gpio_response, true);
}

// intialise a GPIO for an LED.
gpio_init(led_io);
gpio_set_direction(led_io, GPIO_OUT);

// set up the response routine as an address we can install in the IRQ peripheral
var button_channel = make_channel();

var button_handler_routine = button_routine(button_io, button_channel);
var button_handler_address = pin(button_handler_routine);

gpio_init(button_io);
irq_add_shared_handler(io_irq_bank0, button_handler_address, 0d0);

// enable interrupts for this gpio
gpio_set_irq_enabled(button_io, GPIO_IRQ_EDGE_FALL | GPIO_IRQ_EDGE_RISE, true);
irq_set_enabled(io_irq_bank0, true);

while (true) {
    bool state;
    var events = receive(button_channel);
    if (events == GPIO_IRQ_EDGE_FALL) {
        state = false;
    } else if (events == GPIO_IRQ_EDGE_RISE) {
        state = true;
    }
    gpio_put(led_io, state);
}
```

## Line by Line

```
import("gpio");
```
Imports a library. The GPIO library also pulls in some lower level libraries.

```
// GPIO pins to use
const led_io = 0d12;
const button_io = 0d11;
```
Sets up constants for the GPIO's we will connect an LED and button to later.

```
fun button_routine(gpio, chan) {
```
declares a function that will take two parameters. One is intended to be a GPIO number (an integer), and one is a channel (a concurrency primitive).

```
    const core = coreNum();
```
The library function coreNum() returns 0 or 1, depending on which of the Pico's cores the code is called from. 0 is the default.

```
    fun gpio_events() {
```
Within button_routine we can declare the first of two local functions. This will perform generic handling of GPIO registers, for the core and gpio we are using.

```
        const events8 = peek(io_bank0.proc[core].ints[gpio >> 0d3]);
        const events = events8 >> (0d4 * (gpio % 0d8));
```
This function looks up the value of a register (`io_bank0.proc[core].ints[gpio >> 0d3]`) and then shifts the result, if needed to the low 4 bits of events. These values are from a bank of registers, where each GPIO has 4 bits used for signals.

```
    }
  
    fun gpio_response() {
        const events = gpio_events();
```
Another local function, and this one takes no parameters so it can be used directly as an interrupt handler. It first calls the generic handling we created above.

```
        // acknowledge the irq to the peripheral, and signal the requesting routine.
        gpio_acknowledge_irq(gpio, events);
```
This library function writes to a register, so the interrupt is acknowledged (and cleared).

```
        share(chan, events);
```
`share` writes a value to the channel supplied. It is non-blocking, so works well in an interrupt routine. It could overflow if more interrupts occur than are later receive()'d. Accounting for that is left to another example (the overflow is recorded in a channel).

```
    }
```
closes out the local function.

```
    return make_routine(gpio_response, true);
```
Functions can be returned as values (they are 'first class'), and in this case are passed as a parameter to make_routine. Note how the locally declared function has referred to variables from the enclosing scope. The language arranges for those values to be retained a used by the local function when it is called (functions can be 'closures').

A routine is a concurrency primitive that provides a separate execution stack for the supplied function. This means it is independent of the script, and when the interrupt occurs it can run without disturbing the main script. routines ('co-routines' in generic language terms) have a number of other uses, as well as interrupt processing.

The second parameter to make_routine, `true`, signals that this routine will be used in an interrupt context. Future versions of Yarg will do some checking so that functions like new which may fail in an interrupt context are not called.

```
}
```
closes out button_routine.

```
// intialise a GPIO for an LED.
gpio_init(led_io);
gpio_set_direction(led_io, GPIO_OUT);
```
These lines declare some constants, and use library functions to set up the GPIO the LED is connected to.

```
// set up the response routine as an address we can install in the IRQ peripheral
var button_channel = make_channel();
```
Create the channel primitive we will use to signal data from the interrupt to the main loop below.

```
var button_handler_routine = button_routine(button_io, button_channel);
```
Call the function above to create a function we can call in an interrupt routine when an interrupt fires.

```
var button_handler_address = pin(button_handler_routine);
```
Before we pass this routine to the interrupt peripheral we need the actual address that the function starts at. This is provided by `pin()`.

```
gpio_init(button_io);
```
Initialise the GPIO the button is wired to.

```
irq_add_shared_handler(IO_IRQ_BANK0, button_handler_address, 0d0);
```
Provide the address of the function to call when the interrupt fires. The shared handler C function allows other Pico C SDK libraries (such as TinyUSB, used for serial) to co-operate with Yarg. Over time, I will define this as part of the C FFI.

```
// enable interrupts for this gpio
gpio_set_irq_enabled(button_io, GPIO_IRQ_EDGE_FALL | GPIO_IRQ_EDGE_RISE, true);
irq_set_enabled(IO_IRQ_BANK0, true);
```
Enabling interrupts is a two-stage process on rp2040. First configure the events the GPIO peripheral should fire interrupts for, and then ask the interrupt peripheral to actually fire when they occur.


```
while (true) {
```
Enter a loop we that never terminates.

```
    bool state;
```
The default value of an unintialised variable is well defined, and for bool it is false.

```
    var events = receive(button_channel);
```
Make a blocking call to recieve data from the channel. The CPU will idle here until the interrupt (gpio_interrupt above) signals data is present in the channel.


```
    if (events == GPIO_IRQ_EDGE_FALL) {
        state = false;
    } else if (events == GPIO_IRQ_EDGE_RISE) {
        state = true;
    }
```
Compare the supplied events to constants declared in the GPIO library, to determine what has happened. Is the button being pressed down, or released upward?

```
    gpio_put(led_io, state);
```
Turn the LED On or off, depending on the state of the button.

```
}
```
closes out the loop.