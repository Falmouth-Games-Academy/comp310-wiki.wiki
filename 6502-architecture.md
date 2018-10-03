## Introduction
The 6502 is an 8-bit microprocessor created in 1975. It quickly became popular as it was the cheapest microprocessor on the market, and one of the fastest, at that time[[1]](https://research.swtch.com/6502). The processor is little-endian for the most part, although some registers e.g. the PPUADDR is big-endian (is this the only one? need to look into this, also why? was this a convention for the time?), with the ability to handle 64kb of memory at a time[[2]](http://www.obelisk.me.uk/6502/architecture.html). The general registers that can be directly controlled are A, X and Y. There are other 8 bit registers that can be accessed such as the status register and stack pointer. The program counter is different though being 16 bits wide, this means that the processor can access memory for $0000 to $ffff, this totals to 65536 bytes[[3]](https://safiire.github.io/blog/2015/03/29/creating-sound-on-the-nes/).

## MOS Technologies

![6502 Mircoprocessor Pin Description](http://www.hobbyprojects.com/microprocessor_systems/images/6502.gif)[[4]](http://www.hobbyprojects.com/microprocessor_systems/6502_CPU.html)

## 6502 Registers

### Program Counter
 The program counter is a 16bit register which stores the address of the next instruction the processor should execute.
 During execution, the program counter will update automatically as it processes instructions. Certain instructions will change the state of this register. For example, JMP.

###
 

## References
[1]https://research.swtch.com/6502

[2]http://www.obelisk.me.uk/6502/architecture.html

[3] https://safiire.github.io/blog/2015/03/29/creating-sound-on-the-nes/

[4] http://www.hobbyprojects.com/microprocessor_systems/6502_CPU.html

[5] https://www.commodore.ca/commodore-history/the-rise-of-mos-technology-the-6502/