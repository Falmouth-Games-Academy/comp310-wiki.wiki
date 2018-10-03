# 6502 Registers

## **PC** Program Counter
 The program counter is a 16bit register which stores the address of the next instruction the processor should execute.
 During execution, the program counter will update automatically as it processes instructions. Certain instructions will change the state of this register. For example, JMP.[1]

## **P** Processor Status

This register contains the state of the processor after the last instruction was executed. This register is an 8bit register with each bit acting as a flag to denote different states. To read the processor status it must first be pushed onto the stack with the PHP command or by causing an interrupt.[2] 

To read more about each bit and the flags they represent see [[Processor Status FLAGS]]
 







[1] http://www.obelisk.me.uk/6502/registers.html
[2] http://codebase64.org/doku.php?id=base:6502_registers