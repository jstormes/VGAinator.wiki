So to Slice and Dice the video signal, I needed something to slice and dice the signal with.  So I created a quick and dirty ASCII character ROM program.

This program stores the "characters" in a C include file then creates the ROM image from the array in the include file.

The include file looks like:

```c

char ascii[256][8][8] = {

	{ // 0x00
		"        ",
		"        ",
		"        ",
		"        ",
		"        ",
		"        ",
		"        ",
		"        ",
	},
	{ // 0x01
		"        ",
		"        ",
		"        ",
		"        ",
		"        ",
		"        ",
		"        ",
		"        ",
	},

...

// Upper Case dec 64, hex 40
	{ // 0x40
		"  ****  ",
		" **  ** ",
		" ** *** ",
		" ** *** ",
		" **     ",
		" **   * ",
		"  ****  ",
		"        ",
	},
	{ // 0x41
		"   **   ",
		"  ****  ",
		" **  ** ",
		" ****** ",
		" **  ** ",
		" **  ** ",
		" **  ** ",
		"        ",
	},
	{ // 0x42
		" *****  ",
		" **  ** ",
		" **  ** ",
		" *****  ",
		" **  ** ",
		" **  ** ",
		" *****  ",
		"        ",
	},
	{ // 0x43
		"  ****  ",
		" **  ** ",
		" **     ",
		" **     ",
		" **     ",
		" **  ** ",
		"  ****  ",
		"        ",
	},

...

```

The program to convert the include array into ROM data:

```c
//
// Created by jstormes on 1/20/2021.
//

#include <stdio.h>
#include "charset1.h"

int main(){

    unsigned char byte=0;

    for (int i=0; i<=255; i++) {
        for (int j=0; j<=7; j++) {

            byte = 0b00000000;
            for (int k=0; k<=7; k++) {

                if (ascii[i][j][k]=='*') {
                    byte=byte<<1;
                    byte=byte|0b00000001;
                }
                else {
                    byte=byte<<1;
                }

            }
            putchar(byte);
        }
    }

}

```

To generate the ROM:

```bash
./charset1 > charset1.bin
```