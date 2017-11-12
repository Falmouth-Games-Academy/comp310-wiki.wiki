In the 6502 there are specific memory addresses that refer to certain registers, for example the NES had just 2 KB of RAM, at addresses $0000 to $0800. The rest of the address space was for accessing the PPU, the APU, the game cartridge, input devices, etc.

There's also address mirrors, for example, $1000 to $1800 mirrors the RAM at $0000 to $0800. Writing to $1000 is equivalent to writing to $0000.

 
CPU Memory map:<br />
    __________________________________________<br />
0000| System RAM                               |<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|__________________________________________|<br />
0800| Mirrors of $0000-$07ff                   |<br />
&nbsp;&nbsp;&nbsp;&nbsp;|__________________________________________|<br />
2000| NES PPU registers                        |<br />
    |__________________________________________|<br />
2008| Mirrors of $2000-$2007                   |<br />
    |__________________________________________|<br />
4000| 2A03 registers                           |<br />
    |__________________________________________|<br />
4018| Area controlled by mapper                |<br />
    | Some of the more complex mappers'        |<br />
    | registers appear here.                   |<br />
    |__________________________________________|<br />
6000| Extra work RAM on cartridge              |<br />
    | Some boards power this RAM with a        |<br />
    | battery to allow for saving the game.    |<br />
    | Other boards may map ROM here.           |<br />
    |__________________________________________|<br />
8000| Cartridge program ROM                    |<br />
    |__________________________________________|<br />


PPU Memory Map:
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

Sourced from:
[Medium](https://medium.com/@fogleman/i-made-an-nes-emulator-here-s-what-i-learned-about-the-original-nintendo-2e078c9b28fe)
[Everything2](https://everything2.com/title/NES+memory+map)