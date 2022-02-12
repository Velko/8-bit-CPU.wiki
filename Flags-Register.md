The purpose of Flags register is to store some information about previous instruction results. CPU can use
this information to take different paths of program execution.

# Design

In Ben's original design, Flags register was a part of the ALU module. This version places the Flags as
independent module, that is connected to the [Main Bus](Main-Bus).


# Layout

[[Symbols/Flags.png]]

# Schematics

[[Schematics/Flags.png]]