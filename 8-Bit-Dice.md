So this time I wanted to slice the screen horizontally.  This was a bit more difficult as there was no horizontal counter.  To overcome this I used 3 pins of the VGA Timing Circuit as a counter.  This required an update to the microcode.

After that it was just a matter of moving the signals to used the new counter pins from the timing circuit.  I also used the vertical sync as the clock for the 166 and had to add an or gate to keep the color signal from being in the wrong place in the timing.  This caused the first 8 lines to not have clock thus no line at the top.  But this is more of a proof of concept for the next steps, so rather than fix it,  I just let it be.

Next, we will Slice and Dice to create a glyph...

![8 Bit VGA Dice Circuit](https://raw.githubusercontent.com/jstormes/VGAinator/c17a5d581c817906e571fb194028bfd14e51ca87/KiCad/VGA_Testing2/VGA_Testing2_8BitDice.svg)

![8 Bit Dice Breadboard Circuit](https://github.com/jstormes/VGAinator/blob/main/Pictures/Testing2/Testing2_8BitDice.jpg?raw=true)

![8 Bit VGA Dice Screen](https://github.com/jstormes/VGAinator/blob/main/Pictures/Testing2/Testing2_8BitDiceScreen1.jpg?raw=true)

```c
#include <stdio.h>

/*
 * [Video Timing Microcode](https://github.com/jstormes/VGAinator/wiki/Not-Quite-a-Computer)
 */

unsigned int line=0;
unsigned char line_cnt=0;

void displayLine() {


    // This is very bad design.  Global Variable and spooky action at a distance.
    line_cnt = line;
    line_cnt = line_cnt<<4;
    line_cnt = line_cnt&0b01110000;

    // Display
    for(int i=0; i<(640/16); i++) {
        putchar(0b00001111|line_cnt);
    }

    // Count ahead
    line++;
    line_cnt = line;
    line_cnt = line_cnt<<4;
    line_cnt = line_cnt&0b01110000;

    // Front Porch
    for(int i=0; i<(16/16); i++) {
        putchar(0b00001101|line_cnt);
    }

    // hSync
    for(int i=0; i<(96/16); i++) {
        putchar(0b00001001|line_cnt);
    }

    // Back Porch
    for(int i=0; i<(48/16); i++) {
        putchar(0b00001101|line_cnt);
    }

}

void blankingTime() {

    // Blanking
    for(int i=0;i<(640/16);i++) {
        putchar(0b00001101|line_cnt);
    }

    // Front Porch
    for(int i=0; i<(16/16); i++) {
        putchar(0b00001101|line_cnt);
    }

    // hSync
    for(int i=0;i<(96/16);i++) {
        putchar(0b00001001|line_cnt);
    }

    // Back Porch
    for(int i=0; i<(48/16); i++) {
        putchar(0b00001101|line_cnt);
    }

}

void lastBlankingTime() {

    // Blanking
    for(int i=0;i<(640/16);i++) {
        putchar(0b00001101|line_cnt);
    }

    // Front Porch
    for(int i=0; i<(16/16); i++) {
        putchar(0b00001101|line_cnt);
    }

    // hSync
    for(int i=0;i<(96/16);i++) {
        putchar(0b00001001|line_cnt);
    }

    // Back Porch
    for(int i=0; i<((48/16)-1); i++) {
        putchar(0b00001101|line_cnt);
    }

    // Counter Reset
    putchar(0b00001100|line_cnt);
}

void vSyncLine() {

    // Blanking
    for(int i=0;i<(640/16);i++) {
        putchar(0b00000101|line_cnt);
    }

    // Front Porch
    for(int i=0; i<(16/16); i++) {
        putchar(0b00000101|line_cnt);
    }

    // hSync
    for(int i=0;i<(96/16);i++) {
        putchar(0b00000001|line_cnt);
    }

    // Back Porch
    for(int i=0; i<(48/16); i++) {
        putchar(0b00000101|line_cnt);
    }

}

int main() {

    line = 0;

    // Display Scan Lines
    for(int j=0;j<480;j++) {
        displayLine();
    }

    // Front Porch Scan Lines
    for(int j=0;j<10;j++) {
        blankingTime();
    }

    // vSync Scan Lines
    for(int j=0;j<2;j++) {
        vSyncLine();
    }

    // Back Porch Scan Lines
    for(int j=0;j<32;j++) {
        blankingTime();
    }

    // Last Blanking Scan Line
    lastBlankingTime();

    return 0;
}

```