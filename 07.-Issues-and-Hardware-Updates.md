# Hardware Issues

My code works, I know that, but I'm having an issue with pots being noisy or not working at all. I'm sure I'm making some mistakes as I have no real experience with any of this. 

I'm assuming a couple of issues:

* ~~Need caps leading into the multiplexer to cut the noise~~
* ~~Using a separate power supply and not relying on the 5V lead from the Arduino~~

Also:

* I currently have the power lead chained from one pot to the next, etc; I have a feeling this is a **bad** idea. I'm going to rewire the power leads to come from a single source the to each pot **individually** and see if that fixes the pots not responding.

EDIT: This was, in fact, the issue. Once I ran power leads to each of the pots, everything worked as expected.

# Change to hardware

* Replaced the 5k pots with 10k pots
* Replaced the Leonardos with Pro Micros