## Introduction
The 6502 is an 8-bit microprocessor created in 1975. It quickly became popular as it was the cheapest microprocessor on the market, and one of the fastest, at that time[[1]](https://research.swtch.com/6502). The cost of other processors at the time was around $200, whereas the 6502 cost fraction of that at $25[9]. Likely because of this, the 6502 and its variants went on to be the standard chip in some of the most iconic electrical devices. Apple II, the Commodore PET, the Commodore 64, and the BBC Micro[9] to name a few. The drastic cost reduction was said to come from a different manufacturing process that yields ten times more usable chips than its competitors.


The processor is little-endian for the most part, although some registers e.g. the PPUADDR is big-endian (is this the only one? need to look into this, also why? was this a convention for the time?), with the ability to handle 64kb of memory at a time[[2]](http://www.obelisk.me.uk/6502/architecture.html). The general registers that can be directly controlled are A, X and Y. There are other 8 bit registers that can be accessed such as the status register and stack pointer. The program counter is different though being 16 bits wide, this means that the processor can access memory for $0000 to $ffff, this totals to 65536 bytes[[3]](https://safiire.github.io/blog/2015/03/29/creating-sound-on-the-nes/).

## MOS Technologies
The engineers that went onto creating the 6502 first worked for Motorola, but when they were old to stop work on the more affordable microprocessor the group of engineers moved to MOS Technologies[[4]](https://www.commodore.ca/commodore-history/the-rise-of-mos-technology-the-6502/). In 1976 they built the first single board computer to show the capabilities of the 6502 microprocessor[[5]](https://www.commodore.ca/commodore-products/productscsg-mos-commodore-kim-1-history-pictures/).

![KIM - 1](https://upload.wikimedia.org/wikipedia/commons/6/6a/Kim-1-computer.jpg)

[_Figure 1_ [6]](https://en.wikipedia.org/wiki/KIM-1#/media/File:Kim-1-computer.jpg)

## Architecture
![6502 Mircoprocessor Pin Description](http://www.hobbyprojects.com/microprocessor_systems/images/6502.gif)

[_Figure 2_ [7]](http://www.hobbyprojects.com/microprocessor_systems/6502_CPU.html)

Figure 2 shows the input/ output pins of the 6502 microprocessor.

![6502 architecture diagram](http://bucarotechelp.com/computers/architecture/images/6502_block.jpg)

[_Figure 3_ [8]](http://bucarotechelp.com/computers/architecture/82112201.asp)

Figure 3 is a basic diagram of the 6502 architecture.

## References
* [1]https://research.swtch.com/6502

* [2]http://www.obelisk.me.uk/6502/architecture.html

* [3] https://safiire.github.io/blog/2015/03/29/creating-sound-on-the-nes/

* [4] https://www.commodore.ca/commodore-history/the-rise-of-mos-technology-the-6502/

* [5] https://www.commodore.ca/commodore-products/productscsg-mos-commodore-kim-1-history-pictures/

* [6] https://en.wikipedia.org/wiki/KIM-1#/media/File:Kim-1-computer.jpg

* [7] http://www.hobbyprojects.com/microprocessor_systems/6502_CPU.html

* [8] http://bucarotechelp.com/computers/architecture/82112201.asp

* [9]https://spectrum.ieee.org/tech-history/silicon-revolution/chip-hall-of-fame-mos-technology-6502-microprocessor