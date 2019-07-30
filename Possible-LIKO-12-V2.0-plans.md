Hello everyone,
Here, in this document, I'll write about the ideas I've thought about for LIKO-12 V2.0 !

# Starting by the Engine:
The current engine of LIKO-12 V1.0.1 is not really bad, it has been cleaned up multiple times, optimizations were made where possible, and comments were written.

But still, it still doesn't give the ability to _embed LIKO-12 into a LÖVE game_, that's one of the things to do for V2.0

# The peripherals:
It's thought that a C/C++ port of LIKO-12 (or into any other language/framework) would be good for devices with lower specifications like the RaspberryPi, and this means that the Engine + The Peripherals + The BIOS will have to be ported, while anything inside of LIKO-12's VM (The OS) would work in all the ports without modifications.

This means that some existing peripheral features that could be implemented in the OS side would be better removed and left for the OS to implement them, here I'll list some of the ones I thought about removing: