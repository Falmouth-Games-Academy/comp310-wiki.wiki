In the 6502 there are specific memory addresses that refer to certain registers, for example the NES had just 2 KB of RAM, at addresses $0000 to $0800. The rest of the address space was for accessing the PPU, the APU, the game cartridge, input devices, etc.

There's also address mirrors, for example, $1000 to $1800 mirrors the RAM at $0000 to $0800. Writing to $1000 is equivalent to writing to $0000.

CPU Memory map:<br />
```
     __________________________________________
0000| System RAM                               |
    |__________________________________________|
0800| Mirrors of $0000-$07ff                   |
    |__________________________________________|
2000| NES PPU registers                        |
    |__________________________________________|
2008| Mirrors of $2000-$2007                   |
    |__________________________________________|
4000| 2A03 registers                           |
    |__________________________________________|
4018| Area controlled by mapper                |
    | Some of the more complex mappers'        |
    | registers appear here.                   |
    |__________________________________________|
6000| Extra work RAM on cartridge              |
    | Some boards power this RAM with a        |
    | battery to allow for saving the game.    |
    | Other boards may map ROM here.           |
    |__________________________________________|
8000| Cartridge program ROM                    |
    |__________________________________________|
```
 
PPU Memory Map:<br />
```
     __________________________________________
0000| Pattern table 0                          |
    |__________________________________________|
1000| Pattern table 1                          |
    |__________________________________________|   _____ _____
2000| Nametable 0                              |  |     |     |
    |__________________________________________|  |  0  |  1  |
2400| Nametable 1                              |  |_____|_____|
    |__________________________________________|  |     |     |
2800| Nametable 2                              |  |  2  |  3  |
    |__________________________________________|  |_____|_____|
2c00| Nametable 3                              |
    |__________________________________________|
3000| Mirror of $2000-$2eff                    |
    |__________________________________________|
3f00| Palette                                  |
    |__________________________________________|
3f20| Mirrors of $3f00-$3f1f                   |
    |__________________________________________|
```

Sourced from:
[Medium](https://medium.com/@fogleman/i-made-an-nes-emulator-here-s-what-i-learned-about-the-original-nintendo-2e078c9b28fe)
[Everything2](https://everything2.com/title/NES+memory+map)