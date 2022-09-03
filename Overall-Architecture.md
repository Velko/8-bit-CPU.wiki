# Architecture

[[Diagrams/Architecture.svg]]

Diagram features some optional components like _Debug Module_ and _Temp Register_, former is not strictly
necessary for CPUs operation, it is not decided if there will be latter - the current [Instruction set](Instructions) philosophy
does not call for one, but it is easy to include in case that changes.

 There are also _External I/O devices_, which are not core part of the CPU.

## Buses

Ben's original version revolves around single 8-bit bus. This design extends that to 4 (or even 5, if one counts differently):
    
* [Main Bus](Main-Bus) - an 8-bit bus, transferring data between register, ALU, RAM;
* [Address Bus](Address-Bus) - 16-bit bus, replaces Memory Address Register, allowing direct
        connection from address registers (e.g. Program Counter) to RAM address lines;
* [ALU Argument Bus](ALU-Arg-Bus) - 2x8-bit bus, connecting GP registers to ALU inputs. One can consider this 2 buses, for Left and
        Right operand side separately;
* [Flags Bus](Flags-Bus) - connects Flags register to ALU modules. 

## Registers

Ben's version had only 2 [General Purpose Registers](General-Purpose-Register), hardwired to ALU inputs. This design
extends that to 4 (or 5, see note about _Temp Register_). Each register can be used on either side of ALU argument.

Memory Address Register is removed, there's an [Address Bus](Address-Bus) instead. It allows more efficient address
selection for RAM module, as address registers (e.g. [Program Counter](Program-Counter)) needs to just put the address
on to the [Address Bus](Address-Bus), instead of going via [Main Bus](Main-Bus).

To help transfer address data from [Address Bus](Address-Bus) and [Main Bus](Main-Bus) there's a pair of
[Transfer Registers](Transfer-Register). On the [Main Bus](Main-Bus) they appear as separate 8-bit TL and TH registers,
while on [Address Bus](Address-Bus) it is seen as single 16-bit TX register.

To help with relative addressing, there's dedicated [Address Calculator](Address-Calculator). It takes base address from
[Address Bus](Address-Bus), adds an offset from [Main Bus](Main-Bus). Then puts the resulting address back onto the
[Address Bus](Address-Bus).

To help with subroutine calls and returns there's a [Link Register](Link-Register). It stores the return address of the
last call and is used when returning. It is programmer's responsibility to store/restore contents, if if subroutine is
calling another subroutines.

There's for stack there's [Stack Pointer](Stack-Pointer) register. It has an additional capability of incrementing and
decrementing itself.

## ALU and Flags

Instead of having a single ALU module, this design has 4 modules in parallel. Each module takes inputs from
[ALU Argument Bus](ALU-Arg-Bus) and puts the result out to [Main Bus](Main-Bus). In addition to that modules may put
various status bits about the performed operation.

Each module can perform one of possible 2 operations. The modules are:
* Add/Sub - performs addition / subtraction;
* And/Or - calculates logical AND / OR;
* Xor/Not - calculates Exclusive OR / Inverts the argument;
* Shift/Swap - performs Shift Right / Swaps nibbles;

One might have expected dedicated mode for Shift Left, but actually that can be achieved by adding argument to itself.

Flags register is different from Ben's version, as it is connected directly to the [Main Bus](Main-Bus). It calculates
Z and N flags directly from there. Mainly it is do ne to avoid duplicating Zero flag calculation hardware in each ALU module.
Additional bonus here is that flags can be calculated also for non-ALU operations, for example, when loading register
value from RAM.

Carry and oVerflow flags are ALU operation-specific. These are transferred from active ALU module using [Flags Bus](Flags-Bus).

## Input/Output

Instead of having a fixed "output register" or doing a memory-mapped I/O, this design has dedicated I/O register space. Access
to the "outside world" is mediated by [Input/Output Controller](Input-Output-Controller). Current design allows up to 256
I/O ports, grouped 16x16. Planned first implementation will support just 64 ports in 8x8 grouping.

The first candidate for external devices is [Numeric Output Register](Output-Register), but there soon should be others, like
LCD screen, keyboard, etc.

## Debug Module

There are plans for optional, Arduino-based Debug Module. It should have access to both [Main](Main-Bus) and [Address](Address-Bus)
buses, override the Control Logic, inject Clock pulses and switch modes. In other words, have complete control of the hardware.

This module was present in the early stages of the build as Test Module, but it will return. Ability to perform full system
diagnostics and debug software is too powerful to be left out. One might consider it "cheating", as it brings an industrially-built
CPU into the system. Still, the module is optional and CPU is able to operate just fine without it.
