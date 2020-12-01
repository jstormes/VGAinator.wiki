So with George Foot's design as inspiration I modified the "Fast Counter" and split it into a high speed and low speed section.  I drove the low speed counters from the 3rd bit from high speed counters.  This had the effect of dividing the source clock by 8.  

I then attached the output of the low speed counters to the address lines of a programmable ROM.  This would count though the ROMs addresses in order.  

Next, I latched the output of the ROM into a 74374 Octal Flip Flop (8bit register) using the inverse of the divided clock.  This gave the ROM 1/4th of the source clock (~6.3MHz or 158ns) to stabilize it's output.

![Breadboard of Timing with ROM, original counters](https://github.com/jstormes/VGAinator/blob/main/Pictures/Counters/ROM_test1_breadboard.jpg?raw=true)

![Programmable Counter A Schematic](https://raw.githubusercontent.com/jstormes/VGAinator/38c041318c8409628ccf26412a4fa6db6b4491ca/KiCad/FastCounter/ProgrammableCounterA/ProgrammableCounterA.svg)

George's design used the carry out of the high speed counter rather than the 1/8th clock.  While this technique would work for 1/16th timing, it would not work for 1/8th timing, so I had to add a inverter (7404) to the design.  

The key to this design is getting very exact signals out of our circuit.  So a Horizontal sync should last 96ticks at 25.175MHz or 3.813 usec.  So to test that I could get this timing I tested in two ways.  

The first way was to put a 25.175MHz oscillator in the circuit and set the 12th character in the ROM to 0, causing the low speed counter to reset at the end of the 12th count.  With the logic analyzer set to it's maximum of 24MHz I monitored how long it took for the low speed timers to reset.  If the circuit did what I wanted, I should get my 3.813 usec time.

![ROM Programming](https://github.com/jstormes/VGAinator/blob/main/Pictures/Counters/ROM_test1.png?raw=true)

![Timing](https://github.com/jstormes/VGAinator/blob/main/Pictures/Counters/ROM_test1_timing.png?raw=true)

