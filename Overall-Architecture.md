# Architecture

Ben's original version revolves around single 8-bit bus. This design extends that to 4 (or even 5, if one counts differently):
    
* [Main Bus](Main-Bus) - an 8-bit bus, transferring data between register, ALU, RAM;
* [Address Bus](Address-Bus) - 16-bit bus, replaces Memory Address Register, allowing direct
        connection from address registers (e.g. Program Counter) to RAM address lines;
* [ALU Argument Bus](ALU-Arg-Bus) - 2x8-bit bus, connecting GP registers to ALU inputs. One can consider this 2 buses, for Left and
        Right operand side separately;
* [Flags Bus](Flags-Bus) - connects Flags register to ALU modules. 

[[Diagrams/Architecture.svg]]

Diagram features some optional components like _Debug Module_ and _Character I/O_, former is not strictly necessary for CPUs operation,
latter is not fully formulated and exists as a virtual character-output port only.