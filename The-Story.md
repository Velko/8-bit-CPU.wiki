The Story
=========

It all started by an idea of building a simple computer, similar to [one built by Ben Eater](https://eater.net/8bit). Me
being me, I did not wanted to build an exact replica, just loosely follow the architecture.

I did not wanted it to be an all-breadboard build, merely use them for testing out things and then design PCBs for each
module. There were several ideas, how the modules could be connected, I even drafted a pinout specification using ribbon
cable. Much too soon.

Clock
=====

So I ordered a bunch of chips, breadboards and other parts and got cracking. Had some fun building a Clock module.
Learned some lessons about floating inputs and current-limiting resistors. Even on my first module I could not
restrain myself from doing things slightly differently. Instead of using 555 timer in bi-stable mode, I built an
SR-latch out of NOR gates.

Display module and EEPROM writer
================================

For the next step I wanted to challenge myself a bit and build something more complex. My build order was opposite of
Ben's - I got the multiplexing part first. Also, instead of using JK flip-flop to build a 2-bit counter, I just used
161 instead. Since I could not get any 28C16 EEPROMs, I went for 28C64.

After that I had a whole lot of fun building EEPROM programmer. There I also had few modifications. First - I used
Arduino's internal SPI device to send addresses to shift registers. It [appears to be 15x faster](http://softsolder.wordpress.com/2009/07/18/arduino-hardware-assisted-spi-synchronous-serial-data-io/).

Then I changed data layout in EEPROM. I liked it better that all 4 digits for a number are located next to each other,
rather than scattered around the whole memory. Obviously, 7-segment displays do not care, from which address bits came
from, but I do.

Sketch for digits was completely different. I used a bunch of preprocessor defines to make it easier to adjust segment
mapping to bits. There also was no need for hand-crafted calculations for 100s place, 10s place and 1s place, I use
sprintf() instead. And since my EEPROM is bigger, I additionally encoded numbers in hex and oct mode. In fact there's
room for 4 more modes, but currently those are unused.


Register
========

Building a register module was mostly uneventful.


PCBs
====

I wanted to be able to plug the modules into breadboard. I went for a board size, a bit shorter than half of a 
breadboard (so that 2 of them could be inserted) and allows some rows on the top and bottom for wiring.
