After building the counter its time to verify it works correctly.

The counter is a set of 5 4 bit counters linked together.  The carry out of each stage is linked to the next stage to form one large counter.

When testing I like to start with a 1MHz clock, 1 tick should equal 1 ns.  This makes it easy to verify each output pin is setup correctly.

I don't have an oscilloscope so I use a low cost USB logic analyzer to verify the functionality of the counters.


***

![Testing Counter with Logic Analyzer](https://github.com/jstormes/VGAinator/blob/main/Pictures/Counters/CheckingCounters1.png?raw=true)


***

![Using logic analyzer probes on counters](https://github.com/jstormes/VGAinator/blob/main/Pictures/Counters/CheckingCounter2.jpg?raw=true)