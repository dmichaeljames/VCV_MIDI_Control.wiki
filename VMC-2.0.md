# Version 2.0 is here!

Now that grad school is over, I actually have some amount of free time, and when I saw that VCVrack had hit 1.0 and added MIDI-MAP, I knew it was time to jump back into this project.

#### What's new?

When I started this project, I was pretty much making things up as I went along. Other people in the VCVrack community were working on similar projects (in fact, MIDILAR is -- I believe -- the fruit of one of the early hardware developer's labor) and some helpful folks mentioned using multiplexers in place of multiple Arduinos.

Version 2.0 is doing just that: dumping multiple Arduinos and using the CD74HC4067 multiplexers to have access to dozens of control pots.

I believe I paid $8 for a Leonardo (which gives us 12 analog inputs, and thus, 12 multiplexers) and the multiplexers were less than $3 each (so I bought 10). Some simple math shows this technically allows for 192 CC devices! Now, the thing is, MIDI only supports 160 CC devices per channel, but that's still an impressive amount of controls for ~$50 in hardware (don't remember what I paid for the pots and knobs, but they were cheap).

#### State of version 2.0

VMC is currently at v2.0.1 as I had to fix an error with the creation of the MIDI message, but with a single MUX and a single pot, it works perfectly. That being said, I now need to connect the remaining 15 pots to the MUX to make sure there is no crosstalk or other odd things happening. Should that go well, I'll wire up two more MUX for a total of 48 CCs and hook it up to my crude control surface.