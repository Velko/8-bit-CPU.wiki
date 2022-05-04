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
SR-latch out of NOR gates. Instead of adding additional chip for OR gates, I re-used remaining NORs to get the same
result.

Later I realized that instead of using 2 AND + NOR + NOT, I can "merge" the signals using 3 NAND gates. And use 556 timer
to reduce chip count even further.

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

Building a register module was mostly uneventful. It's just 74HC245, pair of 74HC173 and some LEDs. What can go wrong?

Still, here I had an idea that I could use Arduino to test the module thoroughly. The plan was to build a big all-in-one
sketch, that checks module(s) and reports if something does not behave as expected.

Program Counter
===============

Right from the start I knew I want PC to be at least 8 bits. So I built it using 2 74HC161 counters. Built it now, because
I did not want to build another copy of Register. Will temporarily use this as "B" register for ALU input.


ALU & Flags
===========

The next in line was ALU. As I had plans for future expansion, I decided to build flags register separately, and take input
for Zero flag calculation from Main Bus, not from adder outputs directly. Then I can check anything on the Bus for 0.

Then I also want Carry-in. It is very useful, when one has to calculate values wider than 8 bits. Simply add lowest bytes,
store Carry, then use it as additional input for next upper byte and so on.

Then there's subtraction. Turns out the carry may have different approaches there, I chose to implement it as [Borrow](https://en.wikipedia.org/wiki/Carry_flag) bit.
Basically it means that the bit should be inverted on input and output.

On top of that I decided to also implement [oVerflow](https://en.wikipedia.org/wiki/Overflow_flag) flag. It could be handy in
signed arithmetic.

There's one more low-hanging fruit: Negative flag, which basically is bit 7 of the ALUs output.

As a result I built an ALU that supports Add/Subtract with or without Carry/Borrow and Flags register with 4 flags: C, V, Z, N.

While trying to wire up the thing for testing, I discovered that Arduino has not enough pins to drive all the control lines. Solution
was easy - add some 74HC595 serial-to-parallel shift registers and wire them to Arduino's SPI unit.

Extended my testing sketch to run various arithmetic scenarios and check the results. To know if flags are calculated properly,
I used some AVR assembly code to pull them from Arduino's flag register. Arduino's core is also a CPU, featuring flags register,
so if my ALU and Arduino calculates exact results from same arguments, it must be correct.



PCBs #1
=======

I wanted to be able to plug the modules into breadboard. I went for a board size, a bit shorter than half of a 
breadboard (so that 2 of them could be inserted) and allows some rows on the top and bottom for wiring.

As the ALU board contains the most chips, I started with that, to see if the size is viable. I had to put parts on
both sides, routing was a nightmare. In retrospect I shouldn't have tortured myself with 2-layer board.

For registers I actually did some straight-to-PCB re-design, adding second-stage latches and dual ALU outputs.
Flags was not that bad, but still not a walk in the park. Here I also added an option to output and load flag bits
to and from the bus - it may be useful if I wanted to save/restore or otherwise manipulate them directly.

Once the boards were finished, ordered and arrived, I had to solder them. Turns out, SMD soldering is easier than
it may seem. At least when using 0805 and SOIC parts. Encountered some design errors, but nothing too bad.

ALU block v2
============

Now I had a pair of registers, ALU and Flags implemented on breadboard-compatible PCBs. The breadboard-only build took
4 breadboards, now the number is reduced to 2. There's potential for more features, but temporarily I wired it to behave
exactly as breadboard version (fixed ALU inputs, etc.)

Here I found out that my testing approach, using one "megasketch" that covers everything was not such a bright idea. Sure,
it could tell that everything is fine or detect that something is not. But when it comes down to detecting the cause,
it was not too helpful. The common approach is to write more tests to narrow it down, ability to do that quickly is the key.
Waiting for Arduino to re-flash and run all the tests over and over was too tiresome.

I came up with alternative approach: write an Arduino sketch that receives low-level commands and do the rest of the logic
PC-side in Python. Wrote some "client" utilities for manual testing and re-implemented tests using Python unit-test
frameworks. First I tried built-in _unittest_ module, later switched to _pytest_ as there are more useful features.

Python-assembly
===============

For tests I had already started to write convenience functions, like _ldi()_ (load immediate), _add()_, etc. sending
appropriate sequence of commands to Arduino to achieve the desired operation. And then it hit me: those functions looks
a lot like assembly instructions, and sequence of commands is actually microcode.

I decided that it would be nice to pack the sequences of commands in a Python arrays or something, so that they can be later
used to generate microcode ROMs.

Memory
======

Instead of using exotic 74189 memory chips I decided to go with a "regular" 62256 SRAM. One difference is that it has
capacity for 32 KiB, but I can always tie the extra address lines to GND. Another thing is that there are bi-directional
data pins (in contrast, 74189 has separate in and out data pins). It took some time to figure out the correct controls,
but it works very well with 74HC245, which is bi-directional buffer.

For Memory Address Register, I just used another of my register boards. Since I'm not planning to do any manual DIP-switch
programming, I connected it directly. When there will be memory programming, it will have to go through MAR and Main Bus.

Obviously, I could extend my test suite with memory system checks.

Sieve of Eratosthenes
=====================


I had both memory and ALU block connected to my Arduino test module, in total: a pair of GP registers, ALU, Flags and RAM.
The Output module also could be easily connected. I got a feeling that there is enough hardware to do something more
interesting. It can do any kind of calculations, store and recall data, even show some numbers to the "user". Only there
is no control circuitry. However, it was connected to Arduino and Python code in my test suite already did all sorts of
manipulations.

So, why not to try implement some sort of algorithm? Fibonacci sequence felt too simple, so I took an inspiration from
James Sharman and decided to implement Sieve of Eratosthenes.

I started with "reference implementation" in C, once that worked, started to translate it to my Python-assembly. Very
interesting process, as along the way I had to "invent" necessary instructions and ways to handle loops and jumps.

Generating machine code
=======================

I was very proud of my Prime Sieve program, but it would be more interesting if I could somehow convert it into machine
code binary. So I could run it on my computer, when it's capable.

I came to idea about different "backends". One can execute my _add()_, _jmp()_ and other Python-assembly functions directly
on hardware. Another one could just write appropiate bytes into a file.

There's a catch, however. The code is executed in loops, and there are conditionals. I do not need any of that, just run straight
through the program and write down what's called. By using Python AST module, I managed to "flatten" the program structure and place
additional markers to make that possible.


Instruction fetch
=================

There's program binary to load into memory. I need a Program Counter to keep track of current location and Instruction Register to
fetch the instruction into.

I had already built a breadboard with counters, I used it as register B temporarily. Now it's time to take it out from a drawer and
wire in for intended purpose.

Then there's Instruction Register. In my architecture the instruction opcode is full 8 bits. There's no immediate constant embedded
in the instruction byte. That simplifies things a bit, because now there's no need for IR to output anything back to Bus, ever.

As a result, I could simply use another of my Register boards for the purpose, just keep the extra controls disconnected.

The value in Instruction Register together with Flags is what drives the Control Logic. Before I start to build that part, I'd like
to emulate the behaviour using Arduino. So, I need a way to read the value from the IR. I decided to wire 74HCT165 parallel-to-serial
shift register (I had unused one lying in my drawer) to read the value of IR through the SPI channel.

Once that was wired up, I wrote a piece of code to emulate the behaviour of the Control Logic. I could say, that from this point
my build could run machine code on itself. Just the Control Logic was an emulation.


ROM & Bootloader
================

I was not in mood for any DIP-switch memory programming. Besides, my best demo program - Sieve of Eratosthenes was about 180 bytes long.
Entering it would be tiresome and error-prone.

Instead I decided to add another EEPROM to the Memory module. This EEPROM should contain the code. But how do I run the code from
EEPROM and also be able to use RAM?

When playing with Chip Enable signals, I constructed a mode, where all reads comes from EEPROM, but all writes goes into RAM.
A write-only memory does not sound very useful, piece of code that can run using registers only can copy contents from EEPROM into RAM.

Then I can switch back to "normal mode" for program execution.


Quarter-clock
=============

Standalone run
==============

In-Arduino emulator
===================

ALU backplane and PCB updates
=============================

CustomASM
=========

Memory architecture experiments
===============================

Transfer register & Logic Unit
==============================

Emulator in Verilog
===================

Extended opcodes
================

IDE & Debugger
==============
