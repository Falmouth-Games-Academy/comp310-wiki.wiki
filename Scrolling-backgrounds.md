# PPU Scrollinng

PPU scrolling is the method of moving the displayed portion of the screen in order to display a much larger area than the standard 256x240 pixel screen. If you look at games like Super Mario Bros and similar platformer games you can see they are many screens wide. 

## Coarse X Increment for Wrapping around

`if ((v & 0x001F) == 31) // if coarse X == 31<br/>
  v &= ~0x001F          // coarse X = 0<br/>
  v ^= 0x0400           // switch horizontal nametable<br/>
else<br/>
  v += 1                // increment coarse X`<br/>

## Y Increment for Wrapping around

`if ((v & 0x7000) != 0x7000)        // if fine Y < 7<br/>
  v += 0x1000                      // increment fine Y<br/>
else<br/>
  v &= ~0x7000                     // fine Y = 0<br/>
  int y = (v & 0x03E0) >> 5        // let y = coarse Y<br/>
  if (y == 29)<br/>
    y = 0                          // coarse Y = 0<br/>
    v ^= 0x0800                    // switch vertical nametable<br/>
  else if (y == 31)<br/>
    y = 0                          // coarse Y = 0, nametable not switched<br/>
  else<br/>
    y += 1                         // increment coarse Y<br/>
  v = (v & ~0x03E0) | (y << 5)     // put coarse Y back into v`<br/>

## References
* [1] [PPU Scrolling Nesdev](https://wiki.nesdev.com/w/index.php/PPU_scrolling)