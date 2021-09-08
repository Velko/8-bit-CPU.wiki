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
* carry-in input;
* carry-in and carry-out can be adjusted for subtraction. There are 2 conventions used by processors: _subtract with borrow_ 
  (used by Z80, x86, AVR architectures) and _subtract with carry_ (by 6502, ARM and PowerPC). There's a solder jumper on the
  board, that has to be be filled for either _Z80_ or _6205_ mode. Former inverts the carry-in and carry-out, when subtraction
  is performed. Latter passes it through as-is.

### Revisions
* v1.0 - initial build
* v1.1 - fixed footprints (board was never manufactured)
* v1.2 - re-routed as 4-layer board

## Logic Unit

The Logic Unit is an ALU module, that performs bitwise AND and OR operations. Module itself does not produce any flags,
delegating Z and N calculations to [Flags register](Flags-Register).

### Revisions
* v1.0 - initial build

## Shift Unit

The Shift Unit is an ALU module, performing shift-right and nibble swap operations. Shift operation takes carry-in and produces
a carry-out. Z and N calculations are delegated to [Flags register](Flags-Register).

Module uses only Left Hand Side argument input. The RHS input header is reduced to 2 unconnected pins. It is included only for
mechanical support of the board.

It may seem strange that alternate function is nibble swap instead of shift-left. Same result as from shift-left can be
obtained using ADD operation, making it redundant. The nibble-swap was chosen as "interesting and probably useful" alternative,
basically because it is present in AVR instruction set.

### Revisions
_Not manufactured yet_


## Inversion Unit

The Inversion Unit is an ALU module, performing XOR and NOT operations. While XOR uses both inputs, NOT uses only Left Hand Side
argument input, ignoring the other one.

Module itself does not produce any flags, delegating Z and N calculations to [Flags register](Flags-Register).

### Revisions
_Not manufactured yet_
