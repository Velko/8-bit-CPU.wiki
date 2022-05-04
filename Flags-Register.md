The purpose of Flags register is to store some information about previous instruction results. CPU can use
this information to take different paths of program execution.

# Design

In Ben's original design, Flags register was a part of the ALU module. This version places the Flags as
independent module, that is connected to the [Main Bus](Main-Bus).


# Layout

[[Symbols/Flags.png]]

# Schematics

[[Schematics/Flags.png]]

# Revisions
* v1.0 - initial build
* v2.0 - fixed footprints, Carry-In as pass-through (board was never manufactured)
* v2.1 - re-routed as 4-layer board
