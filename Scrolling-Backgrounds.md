The PPU draws one frame of the screen and then pauses for Vertical Blanking (VBlanking) this is where the next frame is generated. The NMI handler notifies the program when the PPU has gone into VBlanking so the program can update the graphics while the PPU isn't under strain. 
A common issue with side scrolling on the NES is the NMI handler routine taking too long. This leads to the background not scrolling and updating correcting.

The video linked below (Video showing side scrolling NES games) shows some of the side scrolling games from the NES(Nintendo Entertainment system). This video shows an several examples of what you are talking about. If you note the side of the screen which the user is running towards often the colour pallet does not load properly and there is very distinct flickering.

  
## Links:  
[NESdev wiki page on background scrolling](https://wiki.nesdev.com/w/index.php/PPU_scrolling)  
[Video showing side scrolling NES games](https://www.youtube.com/watch?v=ltuRuGM271Q)