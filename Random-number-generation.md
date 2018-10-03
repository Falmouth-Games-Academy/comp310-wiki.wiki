# Random Number Generation

On a deterministic computer [[1]](https://en.wikipedia.org/wiki/Deterministic_system) such as the Nintendo Entertainment System (NES), deterministic meaning that, at most, only one state can follow another during computation[[2]](https://www.quora.com/What-is-the-meaning-of-deterministic-and-non-deterministic-in-computer-science), A truly random number generator (RNG) in such a system can be hard as there are no other states that can occur, thus true randomness is not achievable. However, despite the deterministic nature of the NES a pseudo-random number generator (PRNG) can be used [[3]](https://wiki.nesdev.com/w/index.php/Random_number_generator), which allows for the numbers to be selected which have seemingly no discernible pattern. In the case of the NES or more specifically the 6502 a linear-feedback shift register (LFSR) is one such example of how you could create a PRNG. 

Once such method is visible in this code snippet[[4]](http://www.gravelstudios.com/dabadace/post.php?postid=27):
```
LDA seed
ASL A
ASL A
CLC
ADC seed
CLC
ADC #03
STA seed
```   
"What this essentially does is multiply a seed value by 5, then add some other number (in this case, 3). As long as the last number added is prime, it will cycle through all 256 possible values before repeating (including 0, unlike an LSFR). If you want even more randomness, you could have several different RNG subroutines set up that add different prime numbers to create different sequences for different things."[4]

## Linear feedback shift register

This method utilises *bit shifting* to create a sequence of values that fill the register with every possible value (except 0) *[3]*. Similar to multiplication methods, the nature of binary bit shifting can be taken advantage of to generate new values in novel ways. In this shown case, the series of bits is rotated using the **ROL** instruction, which uses the carry flag to store and rotate the shifted in bit with the previous shifted out bit. The shift is not immediate as the contents of the carry flag act as an additional step between the values moving *[5]*. This only increases the illusion of randomness, giving a sequence of 65535 numbers before repeating *[3]* calculated as 256<sup>2</sup> - 1 (for the zero value).
```
prng:
    LDX #8     ; iteration count (generates 8 bits)
    LDA seed+0
prng_1:
    ASL A       ; shift the register
    ROL seed+1
    BCC prng_2
    EOR #$2D   ; apply XOR feedback whenever a 1 bit is shifted out
prng_2:
    DEX
    BNE prng_1
    STA seed+0
    CMP #0     ; reload flags
    RTS
``` 

*[6]* adapted from *[3]*

---







# Sources
[1] - https://en.wikipedia.org/wiki/Deterministic_system

[2] - https://www.quora.com/What-is-the-meaning-of-deterministic-and-non-deterministic-in-computer-science

[3] - https://wiki.nesdev.com/w/index.php/Random_number_generator

[4] - http://www.gravelstudios.com/dabadace/post.php?postid=27

[5] - http://www.obelisk.me.uk/6502/reference.html#ROL

[6] - Associate Professor Edward Powley - YouTube live coding sessions, (video 8, 18:00)[https://youtu.be/GnI4A0vuAEs?list=PL2HikuFNR54jAZuUqhlzq8WbZug7oDi5K&t=1079]