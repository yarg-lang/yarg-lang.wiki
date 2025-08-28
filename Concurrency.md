The microcontroller I am currently experimenting with (The Raspberry Pi Pico family) has two clear needs for concurrent software execution:

  - It manages hardware and other events via CPU interrupts, which can come at any time. The function run in response will displace into whatever is currently executing on the CPU.

  - It offers two CPU cores, which can both execute instructions at the same time.

The chip contains a boot sequence in ROM, but otherwise offers software the 'bare metal' of the chip. I'm building on the Pico C SDK, which offers a rich C runtime, and extensions to interact with the many peripherals on the chip.

Notably not included is an OS, so there is no scheduler or the concept of a thread.

I'd like to use a language that supports this concurrency, so that it is easier to reason about it. I'm inspired by:

 - Co-routines, for example those in Lua
 - Go, and it's model of Goroutines & Channels

I believe I need to extend both. Both lack an explicit model for interrupt service routines (although, perhaps they *could* be goroutines?). Lua only supports co-operative concurrency, so would not use both cores by default.

My objective is to write software that makes use of interrupts to trigger activity, but is otherwise in a low power state. Along the way, I'd like to be able to model co-operatively scheduled concurrent tasks within the language, and make use of both cores for compute when needed. It may be useful to divide the problem domain across cores, with some minimal communication between them.

My initial implementation provides a function 'make_routine' that can create a stack to call functions within. The first argument is the function to call (any function), and the second is a boolean to set if the routine will run in Interrupt context. Eventually, the language runtime will perform additional checks before running code in an interrupt context.

Once created, the routine can be passed to one of three functions to start it:
 * a native function that installs it as an ISR (timer currently)
 * resume(routine). This calls it directly as a co-routine, returning when the routine completes or calls yield.
 * start(routine). This calls it on core1, completing immediately, and allowing the routine to run in parallel.

When the function has been called by resume, yield can be used to suspend the co-routine before a return. resume() can be used to restart immediately after the yield.

A channel is a single value that can be exchanged between routines. send() and receive() block while exchanging the value, and share() and peek() act in a non-blocking fashion. share() and peek() are explicitly intended for use from ISR contexts, where blocking is not desirable. An overflow flag is set if share() is called when a value already exists. Although intended for ISR routines, they can be called anywhere polling is desirable.