# Nintendo Entertainment System Architecture

<kbd>
  <img src="text-align:middle"><img src ="https://www.zoolert.com/images/nesclassicediton.pin.jpg">
</kbd>
_______
    
<kbd>
  <img src="text-align:middle"><img src ="http://www.nesmuseum.com/images/nesboard.png">
</kbd>

#### Above are the images which show the NES consoles exterior and its internal components.

## NES input
The NES had several peripheral devices including; Power Pad, Zapper lightgun, LaserScope, Power glove and the standard NES controller [1] ([(3) Accessories and Addons](https://github.com/Falmouth-Games-Academy/comp310-wiki/wiki/(3)-Accessories-and-Addons)). All NES units were sold with a standard controller[3]. This is because it was a universal controller necessary for all NES games. Even  the majority of games that used other peripherals needed them for navigating menus[4]. Where as other peripherals were only associated with select games like the Zapper[4]. The console came with two general purpose ports located on the front of the console, then NES also contained an output port required for some peripheral devices[1].
During the creation of the NES controllers silicon prices were dropping causing the manufacturer to instead put in a silicon microchip. Instead of the 9 cables it was cheaper to use 6 cables and a silicon 4020 micro chip[11].

## NES Game Pak/ Cartridges    
There were a variety of NES cartridges produced. The main two were the NES and Famicom cartridge types which both had a different number of pins and the NES cartridge was almost twice the size. There were also other variants with more storage for larger games such as Metal Slader Glory which required an 8-megabit cart. Other variants had more memory to allow for 4 way background scrolling [9][10].

## NES Lockout Chip
The NES has a lock out chip to prevent games that have not been approved by Nintendo from playing on the machine. Some unofficial games would send out a voltage spike that would temporarily disable the chip allowing the game to play until the console was reset[12].

## Design Flaws
Deliberate designing of the cartidge socket for the NES had a major flaw in it. The Zero insertion force(ZIF) cartridge socket which was meant to resemble the loading of a VCR worked well when the pins in the cartridge were clean and dust free. The problem with this is that it wasn't truley zero force so after multiple insertions and removals the contact pins would slightly bend while also pushing the cartridges ROM board backing into itself[13].

## NES Hardware Specs
### CPU(6502)
The 6502 processor is a single core chip that runs at 1.79 MHz, and the PAL NES runs at 1.66 MHz[5].

### Memory
The NES had a total of 2KB of RAM, and another 2KB dedicated for Video memory [6].

#### NES CPU Memory Map:

| Address range | Size  | Device |
| ------------- |:-------------:| -----:|
| $0000-$07FF | $0800 | 2KB internal RAM (See table below for what can go in here) |
| $0800-$0FFF | $0800 | Mirrors of $0000-$07FF |
| $1000-$17FF | $0800 | Mirrors of $0000-$07FF |
| $1800-$1FFF | $0800 | Mirrors of $0000-$07FF |
| $2000-$2007 | $0008 | NES PPU Registers |
| $2008-$3FFF | $1FF8 | Mirrors of $2000-2007 (repeats every 8 bytes) |
| $4000-$4017 | $0018 | NES APU and I/O registers. |
| $4018-$401F | $0008 | APU and I/O functionality that is normally disabled. |
| $4020-$FFFF | $BFE0 | Cartridge space. |

#### Sample RAM map:

| Address range | Size  | What can go in there |
| ------------- |:-------------:| -----:|
| $0000-$000F | 16 bytes   | Local variables and function arguments. |
| $0010-$00FF | 240 bytes  | Global variables accessed most often, including certain pointer tables. |
| $0100-$019F | 160 bytes  | Data to be copied to nametable during next vertical blank.  |
| $01A0-$01FF | 96 bytes   | Stack |
| $0200-$02FF | 256 bytes  | Data to be copied to OAM during next vertical blank. |
| $0300-$03FF | 256 bytes  | Variables used by sound player, and possibly other variables. |
| $0400-$07FF | 1024 bytes | Arrays and less-often-accessed global variables. |




## Links:   
[1] [Input Devices](https://wiki.nesdev.com/w/index.php/Input_devices)     
[2] [CIC Lockout Chip](https://wiki.nesdev.com/w/index.php/CIC_lockout_chip)      
[3] [Standard NES controller](https://wiki.nesdev.com/w/index.php/Standard_controller)    
[4] [Zapper](https://wiki.nesdev.com/w/index.php/Zapper)  
[5] [NES CPU](https://wiki.nesdev.com/w/index.php/CPU)  
[6] [Cyberiapc](http://www.cyberiapc.com/vgg/nintendo_nes.htm)  
[7] [Sample RAM Map](https://wiki.nesdev.com/w/index.php/Sample_RAM_map)  
[8] [CPU Memory Map](https://wiki.nesdev.com/w/index.php/CPU_memory_map)  
[9] [Cart types](http://nesdev.com/rom.txt)  
[10] [NES Cart pins](https://wiki.nesdev.com/w/index.php/Limitations)  
[11][NES Controller deconstruction](http://digg.com/video/man-systematically-disassembles-nes-controller-explains-how-it-works)  
[12][NES lockout chip issues](https://news.ycombinator.com/item?id=1059572)
[13][No More Blinkies](http://www.vintagecomputing.com/index.php/archives/13)