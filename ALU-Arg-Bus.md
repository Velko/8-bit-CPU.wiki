The ALU Argument Bus connects [General Purpose Registers](General-Purpose-Register) with modules of [Arithmetic Logic Unit](Arithmetic-Logic-Unit).

It contains 16 wires: 8 for Left Hand Side argument and 8 for Right Hand Side argument of arithmetic or logic operation.

There are only 2 control lines, controlling which register (A, B, C, D) is connected to the Left Hand Side argument part of the bus, it means that
at any time a register is connected.

For the Right Hand Side, there are 3 control lines, meaning that it is possible that wires are floating. There's, however, a "force zero" circuit
that asserts 0 on the bus, when there is no ongoing ALU operation or it does not require RHS argument.
