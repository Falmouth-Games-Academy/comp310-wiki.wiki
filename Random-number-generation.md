On a deterministic computer such as the NES, deterministic meaning that, at most, only one state can follow another during computation[1], RNG can be hard as there is no other states that can occur, thus true randomness is not achievable, but a pseudo random generator, even though it is technically deterministic[2], can be created to produce numbers that are seemingly random.

Once such method is visible in this code snippet[3]:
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
"What this essentially does is multiply a seed value by 5, then add some other number (in this case, 3). As long as the last number added is prime, it will cycle through all 256 possible values before repeating (including 0, unlike a LSFR). If you want even more randomness, you could have several different RNG subroutines set up that add different prime numbers to create different sequences for different things."[3]








# Sources
[1] - https://www.quora.com/What-is-the-meaning-of-deterministic-and-non-deterministic-in-computer-science

[2] - https://wiki.nesdev.com/w/index.php/Random_number_generator

[3] - http://www.gravelstudios.com/dabadace/post.php?postid=27