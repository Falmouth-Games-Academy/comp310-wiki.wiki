## Abstract
Maintainable code is important as software changes so frequently we need to be able to re - write, update and change existing code[[1]](http://www.basilv.com/psd/blog/2006/the-importance-of-maintainable-software).

## Introduction
Maintainable code should be easy to read, understand, change, change without breaking too much and if it does break it shouldn't be too hard to find to debug[[2]](https://software.ac.uk/resources/guides/developing-maintainable-software).

## Assembly Code Maintainability
Assembly language consists mainly of symbols, numbers and random letters which of course make it impossible to understand by anyone who is not an expert in assembly or didn't write the code themselves[[3]](http://www.sourceformat.com/coding-standard-asm-assembly.htm#HEADING1-405).

## Macros and Subroutines
When programming assembly code, there will be times when lines of code are being repeated. One of the key ways of dealing with this repeated code is through the use of macros and subroutines. If the code you are running needs to have multiple calls that are the exact same you can use a subroutine which will does have a performance penalty in terms of processing but can save large amounts of program memory in the process. [[4]](http://wilsonminesco.com/StructureMacros/) 

Macros are similar to subroutines however, a macro allows for the repeated code to have small changes made. Acting similarly to a function which takes in arguments. This can be useful for performing tasks that need to change based on a variable or if you need to perform the same action multiple time like when moving a sprite.

## References
* [1] http://www.basilv.com/psd/blog/2006/the-importance-of-maintainable-software
* [2] https://software.ac.uk/resources/guides/developing-maintainable-software
* [3] http://www.sourceformat.com/coding-standard-asm-assembly.htm#HEADING1-405
* [4] http://wilsonminesco.com/StructureMacros/
* [5] http://www.promodel.com/onlinehelp/ProModel/80/C-06%20-%20Subroutines%20vs.%20Macros.htm