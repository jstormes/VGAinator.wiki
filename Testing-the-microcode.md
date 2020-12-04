Next it was time to test the microcode.  With the 25.175MHz oscillator in place and the 604x480at60_25.175.bin code loaded into the PROM.  I measured the timings.  

| Part          | Expected             | Actual      |
| ------------- | -------------------- | ----------- |
| Visible area  | 25.422045680238 µs   | 25.417 µs   |
| H Sync pulse  | 3.8133068520357 µs   | 3.833 µs    |
| V Sync pulse  | 0.063555114200596 ms | 0.063583 ms |
| Full Frame    | 60 Hz                | 59.922 Hz   |