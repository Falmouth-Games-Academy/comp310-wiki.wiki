# Project Set Up
## What you will need

In order to start, you'll need to get a couple of different pieces of software, which have been linked below.

[Assembler](https://github.com/edpowley/nesasm/releases)

[Emulator](http://www.fceux.com/web/download.html)

[Sprite Editor](http://www.geocities.jp/yy_6502/yychr/0yychr.html)

Any text editor of your choice.

Once you have downloaded and unpacked these files, you are almost ready to begin. 
Please note on the emulator if you have 2 or more monitors it may only work on the primary screen.

## Things to know to get you going

The first lines of the default code, are used to inform the assembler of the structure of your program. 

```
    .inesprg 1 ; Assign one bank to be program code (16kb)
    .ineschr 1 ; Assign one bank to be sprite data or up to (16kb)
    .inesmap 0 ;
    .inesmir 1 ;
```

Following from that there is the information from the [NESdev wiki](https://wiki.nesdev.com/w/index.php/Init_code) which does a brief explanation of what your program should do when the NES is powered on or switched off.

Unlike modern day programming languages 6502 Assembly code has different instructions and syntax. A list of the instructions can be found [here](https://en.wikibooks.org/wiki/6502_Assembly#Instructions) along with their Opcodes.
  
---------------------------------------------------------
# Discussion
[Heres .waw to .dmc conversion for sound](http://famitracker.com/)  
[Heres a database with NES game music(.nsf format)](https://www.zophar.net/music/nintendo-nes-nsf)  
[An .nsf player](https://www.zophar.net/utilities/nsf/virtuansf.html)                                                   
[62 Tutorials on NES Programming to get you started](https://www.youtube.com/watch?v=XwGj1ciSAtw)
