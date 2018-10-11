# PPU Scrolling

Before reading up on scrolling backgrounds one should first become familiar with how backgrounds work using the Picture Processing Unit here [[Backgrounds]]. PPU scrolling is the method of moving the displayed portion of the screen in order to display a much larger area than the standard 256x240 pixel screen. If you look at games like Super Mario Bros and similar platformer games you can see they are many screens wide. a tutorial on on how to program scrolling backgrounds can be [found here [3]](http://nintendoage.com/forum/messageview.cfm?catid=22&threadid=36958)

Normally, a program writes to two PPU registers to set the scroll position in its NMI (Non-maskable interrupt) handler. The first thing you do is find the X and Y coordinates of the upper left corner of the visible area that will be seen by the camera. After that you write the X coordinate to PPUSSCROLL ($2005), then you write the Y coordinate to the PPUSCROLL. After you have defined the the coordinates you then write the starting page (high order bit of X and Y) to bits 0 and 1 of PPUCTRL ($2000). [[1]](https://wiki.nesdev.com/w/index.php/PPU_scrolling)

The scroll position written to PPUSCROLL is applied at the end of vertical blanking, which happens just before rendering begins, therefore these writes need to occur before the end of the vblank. Also, because of writes to the PPUADDR ($2006) register, this can overwrite the scroll position. The two writes to PPUSCROLL need to happed after any updates to VRAM using PPUADDR. [[1]](https://wiki.nesdev.com/w/index.php/PPU_scrolling)


## Coarse X Increment for Wrapping around

```

if ((v & 0x001F) == 31) // if coarse X == 31
  v &= ~0x001F          // coarse X = 0
  v ^= 0x0400           // switch horizontal nametable
else
  v += 1                // increment coarse X

```

## Y Increment for Wrapping around

```
if ((v & 0x7000) != 0x7000)        // if fine Y < 7
  v += 0x1000                      // increment fine Y
else
  v &= ~0x7000                     // fine Y = 0
  int y = (v & 0x03E0) >> 5        // let y = coarse Y
  if (y == 29)
    y = 0                          // coarse Y = 0
    v ^= 0x0800                    // switch vertical nametable
  else if (y == 31)
    y = 0                          // coarse Y = 0, nametable not switched
  else<br/>
    y += 1                         // increment coarse Y
  v = (v & ~0x03E0) | (y << 5)     // put coarse Y back into v
```

## References
* [1] [PPU Scrolling Nesdev](https://wiki.nesdev.com/w/index.php/PPU_scrolling)
* [2] [[Backgrounds]]
* [3] [Tutorial for background scrolling](http://nintendoage.com/forum/messageview.cfm?catid=22&threadid=36958)