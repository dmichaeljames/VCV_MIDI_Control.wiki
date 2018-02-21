# **DAY ZERO**

#### Playing catch-up

As of right now, there are five (5) *ino* files included:
* MIDIcontroller_12_analog.ino
* Leonardo_1.ino
* Leonardo_2.ino
* Leonardo_3.ino
* Leonardo_4.ino

**MIDIcontroller_12_analog.ino** is the default file that was created based off of a mix of code from arduino.cc and code posted by Jakub Mudrák (a member of the VCVrack Facebook User's Group) on Facebook. At this point, it needs to be updated as I changed all of those **if** statements into a **for** loop.

**Leonardo_x.ino** files are specific to **my** project, but if you  like the idea of controlling (8) VCOs, (8) VCFs, (8) VCAs, and (16) ADRs...you might want to take a gander. These files **do** require the use of an Arduino that has the ATmega32u4 chipset (e.g Leonardo) so you can utilize the USB MIDI code.

