# Yarg Types

Yarg tracks types for variables and values (Yarg is 'strongly typed'). Variables are (by default) declared to accept any type, and can have different types assigned to them during their lifetime. This is the behaviour you might expect coming from Python. Yarg additionally supports types that are documented to match the needs of the platform (such as a 32bit unsigned integer) so that data can be sent to hardware in an expected layout.

Note: This area of the language is under development, in order to add conveniences in the syntax, and optimisations in the implementation.

Yarg's types:

* any
* bool
* float64
* int8
* uint8
* int16
* uint16
* int32
* uint32
* int64
* uint64
* string (utf-8 unicode)
* address (a 'raw' machine memory address)
* function
* class
* instance of class
* routine (aka 'coroutine')
* channel
* pointer (address + type information)
* array (currently fixed in size)
* struct

It is the intention to add an unsized integer type (aka 'bignum') so that sizing is never a concern by default. Also on the todo list are some more aggregate types, likely dynamic arrays, maps and lists.

The actual representation of types is either opaque (and reserved to the language implementation) or documented so that memory layout can be understood and shared with hardware devices. Documented types are known as 'placeable' in the implementation. Currently these are:

* float64
* int8
* uint8
* int16
* uint16
* int32
* uint32
* int64
* uint64
* address

String will likely join this list, perhaps with multiple possible encodings (ascii, utf-8, other...)

The two aggregate types: array and struct can contain members of any type (including 'any'). If they only contain placeable types, then they are in turn placeable, and have a documented in-memory layout. Currently this is the layout provided by the platform's C compiler.

for some types, `pin()`, can be used to get a machine address. In the case of the placeable types, this is the address of the data in memory. In the case of a routine, this is an executable entry point (with C semantics) that can be passed to the interrupt peripheral for IRQ servicing.

Code that provides libraries for general use will use the any type, and allow the compiler/interpreter to optimise as needed. Code that needs to interact with hardware will use the placeable types, so that data exactly matches the expectation of the hardware.