Hello everyone,
Here, in this document, I'll write about the ideas I've thought about for LIKO-12 V2.0 !

# Starting by the Engine:
The current engine of LIKO-12 V1.0.1 is not really bad, it has been cleaned up multiple times, optimizations were made where possible, and comments were written.

But still, it still doesn't give the ability to _embed LIKO-12 into a LÖVE game_, that's one of the things to do for V2.0

# The peripherals:
It's thought that a C/C++ port of LIKO-12 (or into any other language/framework) would be good for devices with lower specifications like the RaspberryPi, and this means that the Engine + The Peripherals + The BIOS will have to be ported, while anything inside of LIKO-12's VM (The OS) would work in all the ports without modifications.

This means that some existing peripheral features that could be implemented in the OS side would be better removed and left for the OS to implement them, here I'll list some of the ones I thought about removing:

## GPU:

### print, printCursor, printBackspace
Those functions, provide terminal-like for the OS, it's really handy, and used by the whole OS, the problem is, that's implemented in the GPU side, any port of LIKO-12 will have to re-implement this terminal printing system...

I'll mostly remove them from the GPU, and implement them in the OS side.

> But, what about normal printing ?

Yes, I'll still remove the `print` function, but instead, I'll finish the fonts system, and so the OS would call something like `font:draw(x,y,text,....)`

### pushColor, popColor, pushPalette, popPalette
Those are too silly stacks functions, they could be easily implemented by the OS, the OS could also allow reading the length of the stack, and doing some hacking in it.

### Cursor (improvement):
The current system stores the created cursors in a hidden table within the GPU, which means games could manipulate the system's cursors, and if the game made it's open cursors, they could conflict with other games ones....

So what would be better to do, is to make a "cursor" object, which works like images, but for cursors instead.

## CPU:
> This peripheral contains most of miscellaneous functions that LIKO-12 would use.

Meh, this has to change, the CPU doesn't really do miscellaneous stuff, it's just me who didn't know where to implement the X miscellaneous function, so decided to throw it into the CPU.

### cprint, getSaveDirectory, clearClipboard, clearClipboard, openAppdata, clipboard, isMobile, getHostOS
All those misc functions will be moved into the BIOS

### getFPS
This really must be a GPU functions......

### rawPullEvent, triggerEvent, sleep, reboot, shutdown, pullEvent, clearEStack
Those functions will stay in the CPU.