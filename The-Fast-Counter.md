The heart of the VGAinator, a fast counter.  

Note I say a fast counter, with fast being a relative term.  

If you search the web for "VGA Computer Display Monitor Timing" you will find many sites that will give you a "pixel clock" for the various resolutions.   This clock is basically how fast your counters need to work for a given VGA resolution.  for the standard 640x480@60Hz the pixel clock need to be 25.174 MHz. So your counters need to be fast enough to count at the speed of the pixel clock.  

While speed is one factor synchronous vs. asynchronous also starts to become an issue.  In reading "TTL Cookbook" by Don Lancaster about asynchronous counters:

>  "The ripple or settling time may be a good fraction of a microsecond long or longer.  During this time, any decoded intermediate state will be invalid, and decoding spikes, called glitches, may be present."  

Later in describing synchronous counters: 

> "All properly enable stages change simultaneously, and glitches are not normally produced."

In my experiments, this was also observed, with the asynchronous producing odd glitches that made the VGA outputs unstable.  

Finally, as a coder, after you find a a library that does what you need, you just download it.  But with real TTL chips, you have to find real chips in stock.  In addition, you need logic that is fast enough to support your application.  After, lots of research and lurking on Reddit's electronics subreddits the 74ACT161 and 74ACT163 looked to be my ideal counters.  I found the 74ACT161 and 74ACT163 counters in stock at several online suppliers and  the documentation PDFs indicated they would fast enough to support the 25.175MHz clock. 

Some final notes about speed, it is not enough to be "fast enough".  You counters, being the start of the logic, need to be much faster.  If you think about the entire circuit, it must respond in the 25.174 MHz (~39ns) time, not just he counters.  So the faster your timers reach a final state, the more time the rest of the circuit has to reach it's final state.  I found that by using very fast 74ACT counters (80 MHz rated), I could get away with slower logic later in the circuit.

***

<p align="center">
  <img width="460" height="300" src="https://github.com/jstormes/VGAinator/blob/main/Pictures/Counters/FastCount1.png?raw=true">
</p>

![Fast Counters with oscillator on breadboard](https://github.com/jstormes/VGAinator/blob/main/Pictures/Counters/FastCount1.png?raw=true)

***

![Fast Counter with oscillator schematic](https://raw.githubusercontent.com/jstormes/VGAinator/7653d22048767c459bbe5e35102f5c521e25cb9a/KiCad/FastCounter/FastCount1/FastCount1.svg)