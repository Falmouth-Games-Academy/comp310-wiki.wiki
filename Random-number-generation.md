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








# Sources
[1] - https://en.wikipedia.org/wiki/Deterministic_system

[2] - https://www.quora.com/What-is-the-meaning-of-deterministic-and-non-deterministic-in-computer-science

[3] - https://wiki.nesdev.com/w/index.php/Random_number_generator

[4] - http://www.gravelstudios.com/dabadace/post.php?postid=27