Up to this point I have been happy just getting a solid background color.  But now I want to start slicing up the screen.  

In this next set of test, I wanted to create an 8 bit video system where the screen is sliced vertically.  

I started by taking the previous VGA timing circuit and attaching a 74ACT138 3-line to 8-line decoder the 74ACT161 high speed counter.  This gave me 8 timing pulses I could use to trigger something else.

That something else is 74HCT166 8-Bit Parallel-In/Serial-Out Shift Register.  I also attached the clock signal to the 166.  This will load 8-bits (1 byte) every 8 clocks.  Then it will shift through those bit once every full clock cycle.  I attached the red and green VGA signals though resistors to the serial out of the sift register.  For the inputs to the shift register I used 8 single pole double throw (SPDT) switches to be my "byte" of data. 

Basically, every 8 clock, the values of the switches will be sent to the CGA monitor as the red and green signal.  To keep from sending color signal during the blanking I attached the reset of the 166 to the video enable line from our VGA Timing circuit. 

I did not need to change any microcode.

![8 Bit VGA Slice Circuit](https://raw.githubusercontent.com/jstormes/VGAinator/c42b512fae8fa932315d81bbf166def7cd312ded/KiCad/VGA_Testing2/VGA_Testing2_8BitSlice.svg)  

![Bread Board of 8 Bit VGA Slice Circuit ](https://github.com/jstormes/VGAinator/blob/main/Pictures/Testing2/Testin2_8bitSlice.jpg?raw=true)

![Output of 8 Bit VGA Slice Circuit with two switches "On"](https://github.com/jstormes/VGAinator/blob/main/Pictures/Testing2/Testing2_8bitSliceScreen1.jpg?raw=true)