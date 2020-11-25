After building the counter its time to verify it works correctly.

The counter is a set of five 4 bit counters linked together.  The carry out of each stage is linked to the next stage to form one large counter.

When testing I like to start with a 1MHz clock, 1 tick should equal 1 ns.  This makes it easy to verify each output pin is setup correctly.

I don't have an oscilloscope so I use a low cost USB logic analyzer to verify the functionality of the counters.

Some notes on testing.  I test the chips two at a time using the 1MHz oscillator, looking for stability.  I change the logic analyzers frequency to look for spice or noise.  After I do this with the 1MHz I switch to the 25.175MHz oscillator and repeat.  If there are issue I debug until I get a good clean pattern. 

***

![Testing Counter with Logic Analyzer](https://github.com/jstormes/VGAinator/blob/main/Pictures/Counters/CheckingCounters1.png?raw=true)


***

![Using logic analyzer probes on counters](https://github.com/jstormes/VGAinator/blob/main/Pictures/Counters/CheckingCounter2.jpg?raw=true)