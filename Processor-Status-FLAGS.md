# Flags
 Processor status flags (P) come from the flags register, one of six architectural registers within the 6502 CPU family. P is composed of six one bit registers (instructions) which modify one or more bits[1]. 

Each bit in the register represents an action for the CPU to perform. 
1. Bit 0: Carry; 
2. Bit 1: Zero; 
3. Bit 2: Interrupt disable; 
4. Bit 3: Decimal mode; 
5. Bit 4: Clear if interrupt vectoring; (see Note)
6. Bit 5: Always set; (see Note)
7. Bit 6: Overflow; 
8. Bit 7: Negative. 

_Note - These bits are used by to copy information to the stack_

Instructions that save or restore flags store them in bits in the P register:

```
7  bit  0
---- ----
NVss DIZC
|||| ||||
|||| |||+- Carry: 1 if last addition or shift resulted in a carry, or if
|||| |||     last subtraction resulted in no borrow
|||| ||+-- Zero: 1 if last operation resulted in a 0 value
|||| |+--- Interrupt: Interrupt inhibit
|||| |       (0: /IRQ and /NMI get through; 1: only /NMI gets through)
|||| +---- Decimal: 1 to make ADC and SBC use binary-coded decimal arithmetic
||||         (ignored on second-source 6502 like that in the NES)
||++------ s: No effect, used by the stack copy, see note below
|+-------- Overflow: 1 if last ADC or SBC resulted in signed overflow,
|            or D6 from last BIT
+--------- Negative: Set to bit 7 of the last operation
```
[Figure 1](https://wiki.nesdev.com/w/index.php/CPU_status_flag_behavior)

### The B Flag

When referring to the B flag it is important to bear in mind that the CPU's status register does not actually contain a B flag bit. The B flag only exists in the status flag byte that is pushed onto the processor stack [4].
There are four instructions which can be used to change the value of the B flag: NMI (non-maskable interrupt [2]), IRQ (Interrupt request [3]), BRK, PHP. The first two are software instructions and push the B flag to be 1. The second two are hardware interrupts and push the B flag to 0. 


## References
* [1] [CPU Status Flags Behavior](https://wiki.nesdev.com/w/index.php/CPU_status_flag_behavior)
* [2] [Non-Maskable Interrupt](https://wiki.nesdev.com/w/index.php/NMI)
* [3] [Interrupt Request](https://wiki.nesdev.com/w/index.php/IRQ)
* [4] [The B flag](http://nesdev.com/the%20%27B%27%20flag%20&%20BRK%20instruction.txt)