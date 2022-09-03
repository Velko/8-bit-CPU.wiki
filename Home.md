# Homebrew 8-bit-CPU

The CPU is inspired by [series of videos](https://eater.net/8bit) by Ben Eater, but there are
[numerous changes and upgrades](The-Story), making the design to drift more and more away from the original. 

# Architecture

[Overall Architecture](Overall-Architecture)

# Modules
* [General Purpose Register](General-Purpose-Register)
* [Arithmetic Unit](Arithmetic-Logic-Unit#arithmetic-unit) - part of ALU, performing additions and subtractions
* [Logic Unit](Arithmetic-Logic-Unit#logic-unit) - part of ALU, performing bitwise AND and OR operations
* [Shift Unit](Arithmetic-Logic-Unit#shift-unit) - part of ALU, performing shift and nibble swap operations
* [Inversion Unit](Arithmetic-Logic-Unit#inversion-unit) - part of ALU, performing bitwise XOR and NOT operations
* [Flags Register](Flags-Register)
* [Program Counter](Program-Counter)
* [Transfer Register](Transfer-Register)
* [Address Calculator](Address-Calculator)
* [Stack Pointer](Stack-Pointer)
* [Link Register](Link-Register)
* [Numeric Output Register](Output-Register)

# Programming model
* [Registers](Registers)
* [Instruction set](Instructions)
* [Input/Output](Input-Output)

