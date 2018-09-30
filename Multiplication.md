The 6502 architecture has no multiplication instruction, so when the multiplication is needed, an explicit method must be performed.

The simplest method to multiply two positive integers, and easiest to understand, is to loop through an addition function.

In Pseudo code:

'''
int x, y
result = 1
count = 1
Do While count i <= y
    result *= x
loop
return result
'''

[Neil Parker](http://nparker.llx.com/a2/mult.html)

[Nes Dev](https://wiki.nesdev.com/w/index.php/8-bit_Multiply)