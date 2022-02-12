The main purpose of the register is to load and store 8-bit values, output them on [Main Bus](Main-Bus) or [ALU Argument Bus](ALU-Arg-Bus).

# Features

In Ben's original design, register consisted from a pair of 74LS173 D flip-flops to store 8 bits of data and 74LS245 buffer to mediate output to
the [Main Bus](Main-Bus). Additionally there were 8 LEDs to show the current data stored. [ALU](Arithmetic-Logic-Unit) inputs were hardwired
directly to internal state of 2 registers.

My version follows the same basic structure (although it is a PCB and uses 74HC- series logic). However, there are improvements on how registers
are connected to the [ALU](Arithmetic-Logic-Unit).

## Double-latching

Instead of allowing to "tap" into the register's internal state, there's additional stage of D flip-flops, loading values from primary register on
[Inverted Clock](Clock). This allows register to load a new value on raising edge of the clock, but still provide the previous value to
the [ALU](Arithmetic-Logic-Unit). This way the output of [ALU](Arithmetic-Logic-Unit) remains unchanged, regardless if it was loaded into one
of registers, supplying the input.



## Dual ALU output

Another update is that [ALU](Arithmetic-Logic-Unit) inputs are not directly connected to registers, but there's [ALU Argument Bus](ALU-Arg-Bus).
Register output to this bus is mediated by pair of 74HC245 buffers. This allows registers to remain disconnected and, when needed, supply input
values for either input of the ALU (or even both simultaneously). Since registers are normally disconnected, it allows for any number of 
directly-accessible registers. 


# Layout

Board is 62.2 x 21.6 mm, with pin headers placed on the back, so that it can be plugged into a breadboard. It occupies 24 x 8 point rectangle,
taking up a bit less than a half of breadboard and allowing 2 rows on the top and bottom for wiring.

The pinout is as follows (all pins, except 35 and 36, shows their physical location):
[[Symbols/Register.png]]

* **OUT** - enable output to the [Main Bus](Main-Bus);
* **LOAD** - load from the [Main Bus](Main-Bus). The actual load will occur on rising edge of CLK;
* **L_OUT** - enable output on Left Argument side of [ALU Argument Bus](ALU-Arg-Bus);
* **R_OUT** - enable output on Right Argument side of [ALU Argument Bus](ALU-Arg-Bus);
* **CLK** - clock input;
* **CLK'** - (pin 6) input of inverted clock;
* **RESET** - clear the register;
* **R0..7** - output to the Right Argument side of [ALU Argument Bus](ALU-Arg-Bus);
* **L0..7** - output to the Left Argument side of [ALU Argument Bus](ALU-Arg-Bus);
* **BUS0..7** - connection to the [Main Bus](Main-Bus);
* **VCC** and **GND** - power supply connections. Pins 33, 34, 35, 36 are arranged in a 2x2 layout, pin 35 occupying same column as 33. Similarly for VCC;

# Schematics

[[Schematics/Register.png]]

# Revisions
* v1.0 - initial build
