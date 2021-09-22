# Instructions

| Mnemonic | Arguments    | Name                | Flags | Cycles | Description |
| -------- | ------------ | ------------------- | ----- | ------ | ----------- |
| NOP      |              | No operation        |       |    1   | Do nothing  |
| LDI      | rd, imm      | Load immediate      |       |    1   | Load immediate into rd |
| ADD      | rd, r        | Add                 | VCZN  |    1   | Add r to rd |
| ADC      | rd, r        | Add with carry      | VCZN  |    1   | Add with carry r to rd |
| SUB      | rd, r        | Subtract            | VCZN  |    1   | Subtract r from rd |
| SBB      | rd, r        | Subtract with borrow| VCZN  |    1   | Subtract with borrow r from rd |
| AND      | rd, r        | And                 |   ZN  |    1   | Bitwise AND r and rd |
| OR       | rd, r        | Or                  |   ZN  |    1   | Bitwise OR r and rd |
| XOR      | rd, r        | Exclusive OR        |   ZN  |    1   | Bitwise XOR r and rd |
| NOT      | r            | Invert              |   ZN  |    1   | Bitwise inversion of r |
| CLR      | r            | Clear               |       |    1   | Set r to 0 |
| INC      | r            | Increment           | VCZN  |    1   | Increment r |
| DEC      | r            | Decrement           | VCZN  |    1   | Decrement r |
| SHR      | r            | Shift right         |  CZN  |    1   | Shift right r one place |
| ROR      | r            | Rotate right        |  CZN  |    1   | Shift right r one place, take MSB from carry |
| ASR      | r            | Arith. shift right  |  CZN  |    2   | Arithmetic shift right r one place (copy current MSB to new one) |
| SWAP     | r            | Swap                |  CZN  |    1   | Swap nibbles (bits 0..3 and 4..7)
| CMP      | r0, r1       | Compare             | VCZN  |    1   | Compare registers, only update flags |
| MOV      | rd, r        | Move                |       |    1   | Copy value of r to rd |
| OUT      | r            | Output              |       |    1   | Output value of r to [Numeric Display](Numeric-Display) module |
| COUT     | r            | Character output    |       |    1   | Output value of r to [Character Output](Character-Output) |
| ST       | addr, r      | Store               |       |    3   | Store value of r at memory address addr |
| STX      | addr, ri, r  | Store indexed       |       |    4   | Store value of r at memory address addr + ri |
| LD       | rd, addr     | Load                |   ZN  |    3   | Load value from memory address addr into rd | 
| LDX      | rd, addr, ri | Load indexed        |   ZN  |    4   | Load value from memory address addr + ri into rd |
| TSTX     | addr, ri     | Test indexed        |   ZN  |    4   | Test value at memory address addr + ri, update Z and N flags |
| JMP      | addr         | Jump                |       |    3   | Unconditional jump to addr |
| BEQ      | addr         | Branch if equal     |       |  2/3*  | Jump to addr if Z flag is set | 
| BNE      | addr         | Branch if not equal |       |  2/3*  | Jump to addr if Z flag is clear | 
| BCS      | addr         | Branch if carry     |       |  2/3*  | Jump to addr if C flag is set | 
| BCC      | addr         | Branch if no carry  |       |  2/3*  | Jump to addr if C flag is clear | 
| BMI      | addr         | Branch if negative  |       |  2/3*  | Jump to addr if N flag is set | 
| BPL      | addr         | Branch if positive  |       |  2/3*  | Jump to addr if N flag is clear | 
| PUSH     | r            | Push                |       |  2/3** | Decrement SP and put value of r on stack |
| PUSHF    |              | Push Flags          |       |    2   | Decrement SP and put value of flags on stack |
| POP      | rd           | Pop                 |       |  1/3** | Load value from stack into rd and increment SP |
| POPF     |              | Pop Flags           | VCZN  |    1   | Load value from stack into flags and increment SP  |
| CALL     | addr         | Call subroutine     |       |    4   | Jump to addr, place return address into LR |
| RET      |              | Return              |       |    1   | Jump to address in LR |
| BRK      |              | Breakpoint          |       |    1   | Switch the clock to manual mode |
| HLT      |              | Halt                |       |    1   | Stop the clock |
| LDR      | rd, ra, imm  | Load relative       |   ZN  |    3   | Load value from memory address ra + imm into rd |
| STR      | ra, imm, r   | Store relative      |       |    3   | Store value of r into memory address ra + imm |

Notes:
* fetch stage for each instruction takes one additional cycle
* \* 3 when branch taken
* ** 3 when saving/restoring 16-bit address register

Legend:
* **rd** - destination register
* **imm** - 8-bit immediate value
* **r**, **r0**, **r1**  - general purpose register, source
* **ri** - general purpose register, index
* **addr** - 16-bit absolute address 
* **ra** - address register
