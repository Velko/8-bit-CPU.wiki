# Architecture

Ben's original version revolves around single 8-bit bus. This design extends that to 4 (or even 5, if one counts differently):
    
* [Main Bus](Main-Bus) - an 8-bit bus, transferring data between register, ALU, RAM;
* [Address Bus](Address-Bus) - 16-bit bus, replaces Memory Address Register, allowing direct
        connection from address registers (e.g. Program Counter) to RAM address lines;
* [ALU Argument Bus](ALU-Arg-Bus) - 2x8-bit bus, connecting GP registers to ALU inputs. One can consider this 2 buses, for Left and
        Right operand side separately;
* [Flags Bus](Flags-Bus) - connects Flags register to ALU modules. 

[[Diagrams/Architecture.svg]]

Diagram features some optional components like _Debug Module_ and _Temp Register_, former is not strictly
necessary for CPUs operation, it is not decided if there will be latter - the current [Instruction set](Instructions) philosophy
does not call for one, but it is easy to include in case that changes.

 There's also _External I/O devices_, which are not core part of the CPU.
 