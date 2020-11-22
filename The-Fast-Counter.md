The heart of the VGAinator, and many VGA circuits seems to be a fast counter.  

Note I say a fast counter, with fast being a relative term.  

If you search the web for "VGA Computer Display Monitor Timing" you will find many sites that will give you a "pixel clock" for the various resolutions.   This clock is basically how fast your counters need to work for a given VGA resolution.  for the standard 640x480@60Hz the pixel clock need to be 25.174 Mhz. So your counters need to be fast enough to count at the speed of the pixel clock.  

While speed is one factor synchronous vs. asynchronous also starts to become an issue.  In reading "TTL Cookbook" by Don Lancaster about asynchronous counters:

>  "The ripple or settling time may be a good fraction of a microsecond long or longer.  During this time, any decoded intermediate state will be invalid, and decoding spikes, called glitches, may be present."  

Later in describing synchronous counters: 

> "All properly enable stages change simultaneously, and glitches are not normally produced."

In my experiments, this was also observed, with the asynchronous producing odd glitches that made the VGA outputs unstable.  

 

