The 6502 architecture has no multiplication instruction, so when the multiplication is needed, an explicit method must be performed.

The simplest method to multiply two positive integers, and easiest to understand, is to loop through an addition function.

In pseudo code:

```
int m, n
result = 0
count = 1
Do While count <= m
    result += n
loop
return result
```
Or in assembly language:
```
; Multiply positive integers m and n
    LDA #0        ; Start with a zero value in the accumulator register
    LDX #m        ; Load into the X register the amount of times to loop
    CLC           ; Ensure the carry flag is clear to ensure that an additional increment isn't performed [1]
Loop:
    ADC #n        ; Add the value of n to the accumulator register
    DEX           ; Decrement the X register
    BNE Loop      ; If the zero flag has _not been set by the DEX (X!=0), then branch to Loop:
    STA $result   ; Result is now stored in the accumulator register
```

[1] *Andrew John Jacobs* - [Obelisk personal web page](http://www.obelisk.me.uk/6502/algorithms.html)

[Neil Parker](http://nparker.llx.com/a2/mult.html)

[Nes Dev](https://wiki.nesdev.com/w/index.php/8-bit_Multiply)