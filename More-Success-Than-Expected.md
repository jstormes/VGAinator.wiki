So this is a quick post as I have had much more success than expected.

The first time I wired up the slice and dice circuit, it worked.  Sort of...

I got a screen that "Smeared" at the top of the screen, but otherwise showed the expected ASCII characters.

I knew the timing should be fine as the original timing circuit was still in use.  So I suspected the breadboard and wires were causing the circuit to pick up stray signals.  Up till now I was able to keep all the high speed signals very close together on the breadboard.  But now I was sending the 25.175MHz signal all the way across the board.  

To help mitigate the stray signals, I wrapped the clock wire in a grounding wire to help isolate the clock.  It worked and I got a clean screen with my ASCII glyph repeated across the screen.

Setting the switches to the ASCII value give that ASCII character:  

[ASCII](https://www.ascii-code.com/)

I will post the working schematic later. EDIT: Schematics are up.

![Working "ASCII glyph" generator](https://github.com/jstormes/VGAinator/blob/main/KiCad/DliceAndDice/VGA_Testing2_8BitSliceAndDice.svg) 

My "Fix":

![Fix 1](https://github.com/jstormes/VGAinator/blob/main/Pictures/SliceAndDice/FixForSignalSmear1.jpg?raw=true)   

![Fix 2](https://github.com/jstormes/VGAinator/blob/main/Pictures/SliceAndDice/FixForSignalSmear2.jpg?raw=true)  

The working breadboard circuit:

![Working Slice and Dice Breadboard](https://github.com/jstormes/VGAinator/blob/main/Pictures/SliceAndDice/BreadboardCircutForSliceAndDice.jpg?raw=true)

The screen:

![More success than Expected Screen](https://github.com/jstormes/VGAinator/blob/main/Pictures/SliceAndDice/MoreSuccessThanExpected.jpg?raw=true)