# Version 2.0 is here!

Now that grad school is over, I actually have some amount of free time, and when I saw that VCVrack had hit 1.0 and added MIDI-MAP, I knew it was time to jump back into this project.

#### What's new?

When I started this project, I was pretty much making things up as I went along. Other people in the VCVrack community were working on similar projects (in fact, MIDILAR is -- I believe -- the fruit of one of the early hardware developer's labor) and some helpful folks mentioned using multiplexers in place of multiple Arduinos.

Version 2.0 is doing just that: dumping multiple Arduinos and using the CD74HC4067 multiplexers to have access to dozens of control pots.

#### Parts list (prices are PER ITEM)

Arduino Leonardo R3 ($8)
CD74HC4067 MUX ($3)
10k Linear Pot ($0.55)
Knob ($0.65)

In total, you're looking at ~$23 for each bank of 16 encoders. If you go for the full 160 (max MIDI controls per channel) you're at about $240. That's not CHEAP, but that is a **LOT** of encoders (and about the cost of one...MAYBE two eurorack modules).

Now, I sourced most of this before I knew what I was doing, so you can replace the Leonardo with a Pro Micro (saves you $5) and I'm **sure** you can find pots cheaper if you really look (not to mention, knob costs are based on style).

#### State of version 2.0

VMC is currently at v2.0.1 as I had to fix an error with the creation of the MIDI message, but with a single MUX and a single pot, it works perfectly. That being said, I now need to connect the remaining 15 pots to the MUX to make sure there is no crosstalk or other odd things happening. Should that go well, I'll wire up two more MUX for a total of 48 CCs and hook it up to my crude control surface.

I have a feeling that when mapping, the means by which the MUX cycles might cause an issue, so I **might** have to add a hold switch/button combo to step through the inputs so you can map them, but we'll see.