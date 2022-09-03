The purpose of Flags register is to store some information about previous instruction results. CPU can use
this information to take different paths of program execution.

# Design

In Ben's original design, Flags register was a part of the ALU module. This version places the Flags as
independent module, that is connected to the [Main Bus](Main-Bus).

There are 4 flags in the CPU: Carry, Zero, Negative and oVerflow. Flags register calculates N and Z flags
from value on the [Main Bus](Main-Bus). If applicable, C and V flags are received from active
[ALU](Arithmetic-Logic-Unit) module via [Flags Bus](Flags-Bus).

Flags register defines status of C and V wires on the [Flags Bus](Flags-Bus) by pulling them to the current
value using resistors. This way, it retains same values for these flags, if no [ALU](Arithmetic-Logic-Unit)
module asserts new value.

Flags register also can output current flags value on the (4 lowest bits of) [Main Bus](Main-Bus) and load it back from there.
This enables it for external manipulations, like saving it on the stack and restoring back.

As flags output is connected to the microcode ROMs in [Control Logic](Control-Logic), it is important that
it changes only on the rising clock of the Inverted clock. For this, Flags register employs same double-latching
technique as [General Purpose Register](General-Purpose-Register#double-latching).

# Layout

[[Symbols/Flags.png]]

# Schematics

[[Schematics/Flags.png]]

# Revisions
* v1.0 - initial build
* v2.0 - fixed footprints, Carry-In as pass-through (board was never manufactured)
* v2.1 - re-routed as 4-layer board
