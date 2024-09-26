# Registers

## General Purpose registers

There are 4 [General Purpose registers](General-Purpose-Register) exposed for instructions: A, B, C and D. They all are 8-bit registers, can be used on either side of [ALU](Arithmetic-Logic-Unit) operations.

## Program Counter

The [Program Counter](Program-Counter) is a special purpose register that points at current point in program memory. It is a 16-bit register that advances automatically.
It can not be manipulated directly, but jump, branching, subroutine calls and returns modifies it as needed.

## Link Register

The Link Register is a 16-bit special purpose register that receives a return address from Program Counter in subroutine call. The contents of this register are copied back into
Program Counter when returning from subroutine.

If subroutine intends to call another sub-subroutine, it must preserve the current value of LR (by pushing it on to the stack, for example) and restore the value before it
can return to the caller.

## Stack Pointer

The Stack Pointer is a 16-bit register that points to top of memory area used as the stack. It automatically decrements with PUSH instruction and increments with POP. On program
initialization SP has to be loaded with memory address for end of the stack.

Push operation is implemented as decrement, then store. This means that memory at initial address will not be overwritten by first push.

Registers that can be stored to and restored from are: general purpose registers (A, B, C, D), LR. SDP, TDP and Flags.

## Source and Target Data Pointers

A pair of 16-bit registers that are dedicated for sequential memory read and write operations. Instructions for them comes with optional post-load or post-store increment.


## Flags

Flags is a special-purpose 4-bit register that influences execution of conditional branching instructions, carry-dependant ALU operations. The register is updated automatically as a
side-effect for certain [instructions](Instructions).

Register's 4 bits are as follows: VCZN
* **V** - an integer oVerflow was observed at last addition or subtraction operation;
* **C** - Carry/borrow bit produced during last addition or subtraction, bit that was shifted out
* **Z** - the result of last operation was Zero
* **N** - the result of last operatin was Negative
