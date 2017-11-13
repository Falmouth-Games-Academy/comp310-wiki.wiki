# Potential Issues with the NMI handler
The PPU draws one frame of the screen and then pauses for Vertical Blanking (VBlanking) this is where the next frame is generated. The NMI handler notifies the program when the PPU has gone into VBlanking so the program can update the graphics while the PPU isn't under strain. 
A common issue with side scrolling on the NES is the NMI handler routine taking too long. This leads to the background not scrolling and updating correcting.

The video linked below (Video showing side scrolling NES games) shows some of the side scrolling games from the NES(Nintendo Entertainment system). This video shows an several examples of what you are talking about. If you note the side of the screen which the user is running towards often the colour pallet does not load properly and there is very distinct flickering.[2]


# Improvements within side-scrolling games  
In the early 1990's John Carmack and Tom Hall made an adaptive tile refresh system.Which they tested on a Super Mario 3 clone. This allowed for games to have smoother side-scrolling as appose to earlier games which would have problems loading in the background. This shows a real innovation within the side-scrolling environment.[3]   
While it was tested on a Mario clone this improvement only tested on computers with the an EGA card. It was not implemented on the NES itself.

# CHR Banking:
CHR banking can be used to create more complex and interesting backgrounds. This allows parts of the background to scroll independently of one another:

![CHR Banking](http://dd9g2bzl0r741.cloudfront.net/metal-storm-bg.gif)![CHR Banking 2](http://dd9g2bzl0r741.cloudfront.net/ninjas-in-field.gif)

# Colour Palettes
Before putting any graphics on screen, you first need to set the color palette. There are two separate palettes, each 16 bytes. One palette can be used for the background, and the other for sprites.

![Colour Palettes](https://taywee.github.io/NerdyNights/_images/palette.png)

The colour in address $0D is a bad colour and should not be used.

# A useful tutorial 
This tutorial provides a description on how scrolling works and how to program a basic scrolling background.

[Advanced Nerdy Nights #3: Horizontal Background Scrolling](http://nintendoage.com/forum/messageview.cfm?catid=22&threadid=36958)

## Links:  
[1] [NESdev wiki page on background scrolling](https://wiki.nesdev.com/w/index.php/PPU_scrolling)  
[2] [Video showing side scrolling NES games](https://www.youtube.com/watch?v=ltuRuGM271Q)  
[3] [Masters Of Doom](https://dl.acm.org/citation.cfm?id=862057)  
[4] [CHR Banking in NES games](http://www.dustmop.io/blog/2015/12/18/nes-graphics-part-3/)
[5] [NES Colour Palettes](https://taywee.github.io/NerdyNights/nerdynights/colorpalettes.html)