# Peek and Poke

Yarg has two operations for accessing the memory addresses of peripheral registers: `peek(<address>)` and `poke <address>, <value>`.

Target microcontrollers for Yarg provide peripheral registers as memory addresses, so at the lowest level, reading and writing them uses the same instructions as general memory. These operations could be represented the same way as assignment to variables in RAM (ie, '=' and regular variable access).

I want to make these operations prominent in Yarg for two reasons: Firstly, when they are language primitives, their behaviour, or rather the language's behaviour around them, can differ to ordinary reads and writes. This is most important when I consider optimisations, and it can be important that a specific sequence of reads and writes (perhaps with timing constraints too!) are needed to make the hardware work, but might otherwise be optimised away as redundant.

C uses 'volatile' to address this need, and the difference with Yarg is that volatile is a property of the data address, not an operation. I'm not yet sure if it is an important difference, but volatile will have the side effect of making *all* accesses to that data uniform, whereas peek & poke allow the code to describe exactly the operations needed. The hardware cares about the operations, so that is my choice to surface in the language.

There's a second reason to have them, and that is to describe common use cases in a friendly, discoverable, way. For most languages, peripheral register access will never be a common use case (they run in virtual environments where kernels prevent such access by design), whereas for Yarg it is an expected common case.