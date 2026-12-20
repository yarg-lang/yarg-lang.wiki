# Roadmap (to 1.0?)

Yarg needs work in these areas to be usable more widely (not in any particular order):

* gc predictability
* 'wfi' (wait for interrupt) based sync (ie, off when idle)
* rp2350 (pico2) ARM (in progress)
* bugfixing
* enough c interop to reuse tcp/ip, WiFi and Bluetooth libraries 
* optimisations
  * (done) reduce allocations in type system
  * (done) reduce allocations in bigint (int) implementation
  * (done) conways-life iterates at reasonable speed
* (done) ';' abolition
* (done) Error handling in the language
* (done) struct scope/copying (aka pass by value)
* (done) clear behaviour on 32 & 64 bit builds (only address literals differ in yarg code)
* (done) struct alignment for non-placed objects
* (done) 'rom' images - XIP code from flash memory

Other items (after 1.0?)

* namespaces
* a more complete type system
* continue; break; other customary looping operations
* defer, for operations as a function returns.
* c interop
* documentation and examples
* n-core support on host
* RP2350 (pico2) RISC-V
* more complete unicode support
* repl code/compile/run cycle from IDE/host