I the more I worked with my existing designs, the more I realized that for stock VGA resolution, I was not able to improve on George Foot's design.  While it will limit some of my other ideas I decided to see how far I could go with George's design.  This was by far the most compact design both in term of binary microcode and breadboard space.

Rather than generate all the VGA signals from George's design.  I want to use it as the core of a timing system for VGA.

```bash
./Testing2_640x480at60_25.175MHz > Testing2_640x480at60_25.175MHz.bin
```

| Part          | Expected             | Measured    |
| ------------- | -------------------- | ----------- |
| Visible area  | 25.422045680238 µs   | 25.417 µs   |
| H Sync pulse  | 3.8133068520357 µs   | 3.833 µs    |
| V Sync pulse  | 0.063555114200596 ms | 0.063542 ms |
| Full Frame    | 60 Hz                | 59.940 Hz   |

![George Foot's VGA circuit design.](https://raw.githubusercontent.com/jstormes/VGAinator/e2448dac4c339acf45233f8ddaacee646da6d60b/KiCad/VGA_Testing2/VGA_Testing2TimingOnly.svg)

![Bread Board with Testing #2](https://github.com/jstormes/VGAinator/blob/main/Pictures/Testing2/VGA_Testing2_timingOnly.jpg?raw=true)

![Monitor with Timing Lock Testing #2](https://github.com/jstormes/VGAinator/blob/main/Pictures/Testing2/Testing2_TimingTestScren1.jpg?raw=true)


```c
#include <stdio.h>

/*
 * [Video Timing Microcode](https://github.com/jstormes/VGAinator/wiki/Not-Quite-a-Computer)
 */

void displayLine() {

    // Display
    for(int i=0; i<(640/16); i++) {
        putchar(0b00001111);
    }

    // Front Porch
    for(int i=0; i<(16/16); i++) {
        putchar(0b00001101);
    }

    // hSync
    for(int i=0; i<(96/16); i++) {
        putchar(0b00001001);
    }

    // Back Porch
    for(int i=0; i<(48/16); i++) {
        putchar(0b00001101);
    }

}

void blankingTime() {

    // Blanking
    for(int i=0;i<(640/16);i++) {
        putchar(0b00001101);
    }

    // Front Porch
    for(int i=0; i<(16/16); i++) {
        putchar(0b00001101);
    }

    // hSync
    for(int i=0;i<(96/16);i++) {
        putchar(0b00001001);
    }

    // Back Porch
    for(int i=0; i<(48/16); i++) {
        putchar(0b00001101);
    }

}

void lastBlankingTime() {

    // Blanking
    for(int i=0;i<(640/16);i++) {
        putchar(0b00001101);
    }

    // Front Porch
    for(int i=0; i<(16/16); i++) {
        putchar(0b00001101);
    }

    // hSync
    for(int i=0;i<(96/16);i++) {
        putchar(0b00001001);
    }

    // Back Porch
    for(int i=0; i<((48/16)-1); i++) {
        putchar(0b00001101);
    }

    // Counter Reset
    putchar(0b00001100);
}

void vSyncLine() {

    // Blanking
    for(int i=0;i<(640/16);i++) {
        putchar(0b00000101);
    }

    // Front Porch
    for(int i=0; i<(16/16); i++) {
        putchar(0b00000101);
    }

    // hSync
    for(int i=0;i<(96/16);i++) {
        putchar(0b00000001);
    }

    // Back Porch
    for(int i=0; i<(48/16); i++) {
        putchar(0b00000101);
    }

}

int main() {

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