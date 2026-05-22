# Peek and Poke

Yarg has two operations for accessing the memory addresses of peripheral registers: `peek(<address>)` and `poke <address>, <value>;`.

`peek(<address>)`: reads exactly once from the register at the location specified by address. Returns the value read, in the same format as the underlying register supplies. For a 32 bit register, this would be uint32.

`poke <address>, <value>;`: writes exactly once to the register at the location specified by address. <value> must be in a range convertible without loss to the format expected by the register, e.g. a uint32.

Target microcontrollers for Yarg provide peripheral registers as memory addresses, so at the lowest level, reading and writing them uses the same instructions as any other location in memory. These operations could be represented the same way as assignment to variables in RAM (ie, '=' and regular variable access).

These operations are prominent in Yarg for two reasons: Firstly, when they are language primitives, their behaviour, or rather the language's behaviour around them, can differ to ordinary reads and writes. Secondly, they provide clarity about how to discover and access hardware. 

The type of access is most important when I consider optimisations by the language implementation. It can be important that a specific sequence of reads and writes (perhaps with timing constraints too!) are required to make the hardware work. A typical optimiser might choose to optimise away apparently redundant reads or writes.

C uses 'volatile' to address this need, which is declares as a property of the data address, not an operation on the address. The default use of volatile will have the side effect of making *all* accesses to that data uniform, and the behaviour of not optimising away apparently verbose sequences emerges from this. peek & poke, on the other hand, allow the code to express exactly the operations needed. The hardware cares about the intent to read or write, and there are often side effects from one or both, so that is what I want to capture in the language. I believe that this will allow clearer implementation of optimisation strategies over time.

The second reason to have them is to describe common use cases in a friendly, discoverable, way. For most languages, peripheral register access will never be a common use case (they run in virtual environments where kernels prevent such access by design), whereas for Yarg it is an expected common case.