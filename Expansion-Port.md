# Introduction
Both the NES and the Japanese only Famicom utilize an expansion port which allows the use of a wider array of input devices over just using the controller ports as there are far more pins, and thus inputs available to the console[1].

![Famicom Expansion Port](http://www.nintendoworldreport.com/media/27664/4/14.jpg  "Famicom Expansion Port")
As the Famicom has hardwired controllers, unlike the western NES, the expansion port is in a much more accessible position so that additional controllers and such can be connected with ease. However the NES's expansion port is hidden away under a cover that needed to be snapped off to access it (As seen in the image below), this is mostly due to the fact that, as  mentioned before, that the NES has non-hardwired controllers[2], and thus any accessories and other I/O devices released at the time would utilize these ports instead, even though the expansion connector would allow for so many more inputs, it was seen as more of a "backup plan" by Nintendo[1] as they intended to release far fewer peripherals for the NES in the west compared to the slew of exclusive accessories that were released in Japan, such as the 3D System that was never released outside of Japan[3].    

![NES Expansion port](http://www.nintendoworldreport.com/media/27664/4/11.jpg  "NES Expansion port")

# Input
Due to the reasons mentioned in the last section, the Famicom's expansion port only has 15 pins compared to that of the NES's which has 48. The below piece of code shows the pin out of the Famicom port[1] 
```
             /\
            |   \
        GND | 01  \
            |   09 | /OE for joypad 2
      SOUND | 02   |
            |   10 | Out 2 ($4016.2)
        IRQ | 03   |
            |   11 | Out 1 ($4016.1)
Joypad 2 D4 | 04   |
            |   12 | Out 0 ($4016.0, Strobe)
Joypad 2 D3 | 05   |
            |   13 | Joypad 1 D1
Joypad 2 D2 | 06   |
            |   14 | /OE for Joypad 1
Joypad 2 D1 | 07   |
            |   15 | +5V
Joypad 2 D0 | 08  /
            |   /
             \/
```



## References
* [1]https://wiki.nesdev.com/w/index.php/Expansion_port
* [2]https://wiki.nesdev.com/w/index.php/Input_devices
* [3]https://www.engadget.com/2008/05/21/collection-of-strange-and-obscure-famicom-peripherals-controlle/?guccounter=1
