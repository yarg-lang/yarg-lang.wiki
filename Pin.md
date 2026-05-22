# Pin - C & hardware interoperation

Yarg provides the `pin()` function to obtain an address that can be passed to a hardware register or C function. This has the side effect of telling the garbage collector that a non Yarg object will be using this address. It will therefore not move it.

`unpin()` will be added in future to 'return' an address to the sole control of the garbage collector.

At this time, pin() does not change the lifetime of the object, so if you need it to remain in memory, hold it in a yarg variable for that lifetime.

The address passed back is intended to be used by C or a hardware peripheral. So a function object in yarg will provide the address of C call frame that can be called by code expecting to interoperate with C. Likewise the result of calling pin() with a string parameter is the address of a sequence of bytes that are null-terminated like C.

`pin()` works meaningfully for placeable types, functions and strings.