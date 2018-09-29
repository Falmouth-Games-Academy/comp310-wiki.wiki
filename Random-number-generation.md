On a deterministic computer such as the NES, deterministic meaning that, at most, only one state can follow another during computation[1], RNG can be hard as there is no other states that can occur, thus true randomness is not achievable, but a pseudo random generator, even though it is technically deterministic[2], can be created to produce numbers that are seemingly random.

Once such method is visible in this code snippet:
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









# Sources
[1] - https://www.quora.com/What-is-the-meaning-of-deterministic-and-non-deterministic-in-computer-science
[2] - https://wiki.nesdev.com/w/index.php/Random_number_generator