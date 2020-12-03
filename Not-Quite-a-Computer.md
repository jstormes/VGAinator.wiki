What we have build is a NQC (Not Quite a Computer).

We have a counter that will divide a clocked signal by eight, and at a given multiple of 8 count reset with precise timing.  

The counter gives us a sequence, and the "loop bit" gives us iteration.  These are two of three things needed to build a computer, with the third being selection.  So we have a NQC :).  

Now for the theory of where I am going.  

If we look at a VGA signal, and squint our eyes, it looks like a mixed digital and analog protocol.  The Horizontal and Vertical sync signals are pure digital, even being 0 and 5 volt.  Like most digital signals, the key is making sure your timing is correct.  We now have a programmable timer we can use to count to an exact count.  When we use a good oscillator we can get very good timing. 

![VGA Timimg](https://www.digikey.com/eewiki/download/attachments/15925278/signal_timing_diagram.jpg?version=1&modificationDate=1368216804290&api=v2)

[VGA Timing from Digi-Key Created by Scott Larson](https://www.digikey.com/eewiki/pages/viewpage.action?pageId=15925278)  



By using the two bits off the 74HC374 we can generate a full VGA "frame" of sync data.  

Now we have a video timing circuit.  We can use this as the beginning of graphics system to drive a VGA monitor.