## Bounding Box Collision Detection:
One method for collision detection in 6502 on the NES is to use bounding boxes. This can be done by comparing positions of two objects and seeing if they intersect. The code below shows the code to move a sprite left the character position is loaded and compared the the wall position and if they intersect the code branches to the done label.

There are two ways of going about this:
1:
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
2:
```
  ; Check collision
  LDA $0210 ; bullet Y
  SEC
  SBC $0218 ; enemy y
  CLC
  ADC #4
  BMI UpdateBulletDone ; Branch if bulletY - enemyY + 4 < 0
  SEC
  SBC #8
  BPL UpdateBulletDone ; branch if bulletY - enemyY - 4 > 0
  
  LDA $0213 ; bullet X
  SEC
  SBC $0218 ; enemy X
  CLC
  ADC #4
  BMI UpdateBulletDone ; Branch if bulletX - enemyX + 4 < 0
  SEC
  SBC #8
  BPL UpdateBulletDone ; branch if bulletX - enemyX - 4 > 0
  
  LDA #0
  STA bulletIsActive ; kill the bullet
  STA $0210
  STA $0211
  STA $0212
  STA $0213
```
Code (2) was provided by Ed 

A check collision method was done by dougfraker in NesDoug 

3:
```
_CheckCollision:
;note PTR is the same as TEMP and TEMP+1

	sta PTR
	stx PTR+1 ;set up a pointer to the first object
	jsr popax
	sta PTR2
	stx PTR2+1 ;set up a pointer to the second object
	
	;move the stuct elements to TEMP+2...TEMP+9
	ldy #0
	lda (PTR),y
	sta TEMP+2
	lda (PTR2), y
	sta TEMP+6
	iny
	lda (PTR),y
	sta TEMP+3
	lda (PTR2), y
	sta TEMP+7
	iny
	lda (PTR),y
	sta TEMP+4
	lda (PTR2), y
	sta TEMP+8
	iny
	lda (PTR),y
	sta TEMP+5
	lda (PTR2), y
	sta TEMP+9
```


[1] [Nerdy Nights Tutorial](http://nintendoage.com/forum/messageview.cfm?catid=22&threadid=8747)
[2] [NesDougs Method](https://nesdoug.com/2017/08/09/sprite-collision-and-controllers)