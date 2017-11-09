## Bounding Box Collision Detection:
One method for collision detection in 6502 on the NES is to use bounding boxes. This can be done by comparing positions of two objects and seeing if they intersect. The code below shows the code to move a sprite left the character position is loaded and compared the the wall position and if they intersect the code branches to the done label.
```
ReadLeft: 
    LDA buttons1			; player 1 left arrow
    AND #CONTROLLER_LEFT		; only look at bit 0
    BEQ .Done				; branch to .Done if button is not pressed
    LDA characterXPosition		; Loads characterXPosition		
    CMP #LEFTWALL			; Compare to LEFTWALL
    BCC .Done				; Branch to Done
    LDA playerX				; load sprite X position
    SEC					; make sure carry flag is set
    SBC #$01				; A = A - 1
    STA playerX				; Save to playerX
.Done:					; Handling this button is done
```

[1] [Nerdy Nights Tutorial](http://nintendoage.com/forum/messageview.cfm?catid=22&threadid=8747)