(To be completed)

## Introduction
The NES (Nintendo Entertainment System) was released in North America in 1985 and Europe during 1986/1987. The NES was initially released in Japan in 1983 but was known as the 'Family Computer' which was also known as the 'Famicom' from its release date in 1983. Developers had to have a deep understanding of the electronics in order to get even the simplest program working. They were pushing the very limits of what could be done and were driving custom electronics to push only a few thousand pixels to the screen [1]. The NES consists of 3 main parts, the central processing unit (CPU), the picture processing unit (PPU), and the checking integrated circuit (CIC) [2]. There is also an audio processing unit (APU) contained as a sound chip within the CPU [3].

## Architecture Diagram [3]
This diagram shows the components of the NES and its cartridges.

![](https://taywee.github.io/NerdyNights/_images/nesarchitecture.png)

## The CPU - 1.79Mhz [2]
Its 8-bit CPU is a variant of the MOS 6502 microprocessor, which is called the **RP2A03** (NTSC) or **RP2A07** (PAL) depending on the analogue TV colour encoding system used. It is developed by Ricoh, a Japanese imaging and electronics company. 

## The PPU - 5.37Mhz (Not programmable) [2]

## CIC
The CIC is a chip which was installed inside the NES which looks for a similar chip which is contained within official Nintendo game cartridges. These two chips establish a communications protocol which allows the NES to come out of reset mode. This security measure required developers for the NES to purchase a licence for their game from Nintendo [4]. This chip aimed to prevent the sale of pirated games and also allowed for regional lockout of games [5].

## Sound


## Controllers 
The game console's controller is built with ease in mind, featuring a rectangular design with a four button layout, as well as a cross-shaped joypad replacing previous bulkier joysticks.

### Cartridge 
The NES game cartridges could be expanded to a total of 1MB of ROM by using memory banks. However, this requires a 20-bit address but the CPU only allows for 16-bit addressing, in order to do this, you need to switch between multiple memory banks to access more than 64KB. The cartridge contains a CPU ROM, PPU ROM and the CIC chip required for it to run on the NES [2].

### References:
* [1] https://legoaler.wordpress.com/2011/04/10/a-peek-into-the-nes-architecture/
* [2] Reverse emulating the NES to give it SUPER POWERS! - https://www.youtube.com/watch?v=ar9WRwCiSr0&t=283s
* [3] https://taywee.github.io/NerdyNights/nerdynights/nesarchitecture.html
* [4] http://nesdev.com/NESTechFAQ.htm
* [5] https://en.wikipedia.org/wiki/CIC_(Nintendo)