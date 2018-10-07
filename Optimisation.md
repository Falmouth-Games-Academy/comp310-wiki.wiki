# Optimization
## Types of optimization [1]
* Speed optimization(code executes in fewer cycles)
* Size optimization(code takes up fewer bytes)
* Constant-executing-time optimization (code executes in a constant number of cycles no matter what it has to do)
* RAM usage optimization (use as few variables as possible)
## Zero Page[2]  
Every memory address from 0000 to 00FF is called the Zero-page and Is where all of your variables are placed.
The 6502 has a special addressing mode for this memory area. 

### Example code
6 bytes, 8 clock cycles:  
```
300:AD 80 03    LDA $380 ;get value  
303:8D 81 03    STA $381 ;store it elsewhere
```  
4 bytes, 6 clock cycles:  
```
300:A5 80       LDA $80 ;get Zero-page value  
302:85 81       STA $81 ;store it elsewhere
```

## The Stack[2] 
Memory addresses 0100 to 01FF are the location of 6502 stack. The entire stack can be addressed in 9 bits, the stack pointer is 8 bits, you can only set this 8-bit stack pointer using the X register and transfer it using TXS opcode. However, the stack pointer does automatically move items are pushed or popped from the stack. The stack grows downward so it is a good practice to initialize the stack pointer to the top of the stack during reset time. You can do this with this code:

```
300:A2 FF     LDX #$FF ;set pointer to very top of stack
302:9A        TXS
```
code from [4](https://wiki.nesdev.com/w/index.php/Stack)

And to read the stack pointer you also use the X register with the TSX opcode.
The stack never grows so low that it goes into the Zero page, instead, the stack pointer wraps from 0100 back up to 01FF

## Creating a game in in 40 kb
[How we fit an NES game into 40 Kilobytes](https://www.youtube.com/watch?time_continue=677&v=ZWQ0591PAxM)  
This is a great video showing you how a two person team from Berlin, optimized a game they made to fit into a 40Kb NES cartridge, which was the limitations that Super Mario Bros had, when it was first released.
![](https://ksr-ugc.imgix.net/assets/021/900/377/339421c25b9e08a0100689be913589cc_original.png?ixlib=rb-1.1.0&w=680&fit=max&v=1531590507&auto=format&gif-q=50&lossless=true&s=a95e97ec24e4f83b5005e76d367b87b9)
![](https://ksr-ugc.imgix.net/assets/021/900/365/b7df35eadf9f243d8fb642921ac2eab5_original.png?ixlib=rb-1.1.0&w=680&fit=max&v=1531590441&auto=format&gif-q=50&lossless=true&s=8a98e99dbce99b24dc8bbfc7a8121e31)
![](https://ksr-ugc.imgix.net/assets/021/899/918/cf0ef450e08bd77877b0367ab9dd5bde_original.png?ixlib=rb-1.1.0&w=680&fit=max&v=1531586565&auto=format&gif-q=50&lossless=true&s=64e7b014ff3a66dfdab8afbd25f2b130)
### Game features [3]
* Up to 4 simultaneous players
* 8 worlds spanning a total of 26 levels (normal + hard mode)
* Dangerous traps, monsters and bosses
* Secrets!
* Password function
* 40 Kilobytes, fully optimized
* and more...
  
## References

[1] [6502 assembly optimizations](http://wiki.nesdev.com/w/index.php/6502_assembly_optimisations)  
[2] [6502 Tips and Tricks, Joe Holt](https://stardot.org.uk/forums/viewtopic.php?t=5245)  
[3] [Micro Mages: A new game for the NES](https://www.kickstarter.com/projects/morphcat-games/micro-mages-a-new-game-for-the-nes)

[4][https://wiki.nesdev.com/w/index.php/Stack](https://wiki.nesdev.com/w/index.php/Stack)
