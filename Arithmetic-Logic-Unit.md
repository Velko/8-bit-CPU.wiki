The purpose of ALU is to perform arithmetic or bit-logic operations on provided inputs.

# Features and design

In Ben's original design, ALU was able to perform only addition and subtraction on two 8-bit arguments.

My version extends it with number of operations, expected in full-fledged processor: AND, OR, XOR, NOT, SHR. Addition of
Carry-In also creates a number of useful operations: ADC, SBB, INC, DEC.

Instead of using popular all-in-one ALU chips (74xx181), the ALU is a combination of several modules, connected in parallel.

## Arithmetic Unit

The Arithmetic Unit is an ALU module, that performs addition and subtraction. It is the equivalent of whole ALU circuit in
Ben's design. There are, however, some changes and additions.

* circuit for Z flag calculation is moved to [Flags register](Flags-Register);
* additional circuitry for V flag calculation;
* carry-in for easier chaining longer calculations;

## Logic Unit

## Shift Unit