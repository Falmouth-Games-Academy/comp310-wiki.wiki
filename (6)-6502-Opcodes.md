## 6502 assembly programming Instruction Reference

### ADC - Add with carry
ADC adds the contents of a specific memory location to the accumulator together with the carry bit. If overflow occurs the carry flag is set. The carry flag is a condition which is set when the user is performing arithmetic, comparisons or logic shifts[4]. Carry Flags can also be explicitly set and cleared[2]. this enables multiple byte addition to be performed[1].

### AND - logical AND
Logical AND is one of 6502's logical operations. It is performed bit by bit using the contents of the accumulator and the contents of a specific memory location[1][3].

### ASL - arithmetic shift left
The operation shifts all of the bits which are in memory or in the accumulator one bit to the left. bit 7 is placed in the carry flag by this operation.

### BCC - Branch is carry clear
The the carry flag is empty then the program will branch to a different location in code.

### BCS - Branch If Carry Set
Branch to a new area in the code if a displacement is added to the program counter register. This occurs when the carry flag is set. program counter register stores the memory address of the current instruction[6].

### BEQ - Branch If Equal
Branch to new location when carry the zero flag is equal[1]. 

### BIT - Bit Test
This instructions is used to test if one or more bits are set in a target memory location. The mask pattern in A is ANDed with the value in memory to set or clear the zero flag, but the result is not kept.

### BMI - Branch If Minus
Branch to new location if the negative flag is set then add the relative displacement to the counter[1].

### CLC - Clear Carry Flag
Sets the carry flag to 0[1].

### CLD - Clear Decimal Mode
Sets the decimal mode flag to Zero[1].

### CLV - Clear Overflow Flag
Clears the overflow flag[1].

### CMP - Compare
This instruction compares the contents of the accumulator with another memory held value and sets the zero and carry flags as appropriate.

### CPX - Compare X Register
This instruction compares the contents of the X register with another memory held value and sets the zero and carry flags as appropriate.

### SEC - Set Carry Flag
Sets carry flag to one [1].

### STA - Store Accumulator
STA Stores the contents of the Accumulator to a specific memory location and sets the status flag appropriately[3].

### STX - Store X Register
One of 6052's memory operations. It stores the contents of the X's register to a specifc  memory address[3]. 

### STY - Store Y Register
One of 6052's memory operations. It stores the contents of the Y's register to a specifc  memory address[3]. 

### PHA - Push Accumulator
Push accumulator pushes a copy of the accumulator on to the stack.

### RTS - Return from Subroutine
The return from subroutine instruction returns you to the calling routine[1].

### Addition and Subtraction

#### INX - Increment X Register / INY - Increment Y Register
This increments the value stored in the X or Y register by one, and the operation takes 2 CPU cycles to complete.[2]

#### DEX - Decrement X Register / DEY -  Decrement Y Register
This subtracts one from the X or Y registers, and takes 2 CPU cycles to complete. [2]

#### INC - Increment a memory address
This function adds one to the value stored at a specific memory address.
Usage: INC followed by the memory address of the value you want to increment. [5]

#### BRK - Break Instruction
this action is a break function, essentially stopping a function its assigned to. [7]

#### JMP - Jump
Once executed the program will jump to whatever its called to. [7]

#### LSR - Logical Shift Right
This function shifts all bits to the right, giving them a higher value. [7]

### TAX = Transfer Accumulator to X
The transfer accumulator to X operation copies the contents of the accumulator into the X register then sets the flags appropriately[1].

### TAY - Transfer Accumulator to Y
The transfer accumulator to Y operation copies the contents of the accumulator into the Y register then sets the flags appropriately[1].

### TSX Transfer Stack Pointer to X
TSX copies the stack register contents into the X register and set the flags appropriately[1].

### TXA - Transfer X to Accumulator
The Transfer X to accumulator operation copies the X register content into the accumulator and sets the flags appropriately[1].

### TXS = Transfer X to Stack Pointer
The transfer X to stack pointer copies the X register contents into the stack register[1].

### TYA - Transfer Y to Accumulator
The transfer Y to accumulator operation copies the current Y register contents into the accumulator and sets the flags appropriately[1].

## LINKS:
[1][Assembly Instructions](http://www.obelisk.me.uk/6502/reference.html)  
[2][carry flags](http://www.obelisk.me.uk/6502/registers.html#C)  
[3][6503 assembly instructions](https://sites.google.com/site/6502asembly/6502-instruction-set/and)  
[4][6503 register](http://www.obelisk.me.uk/6502/registers.html#C)  
[5][6502 Summary](https://www.dwheeler.com/6502/oneelkruns/6502sum.html)  
[6][program counter](http://www.thealmightyguru.com/Games/Hacking/Wiki/index.php/Program_Counter_Register)  
[7][6502.org Opcodes](http://www.6502.org/tutorials/6502opcodes.html)