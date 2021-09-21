# Instructions

| Mnemonic | Arguments    | Name                | Description |
| -------- | ------------ | ------------------- | ----------- |
| NOP      |              | No operation        | Do nothing  |
| LDI      | rd, imm      | Load immediate      | Load immediate into rd |
| ADD      | rd, r        | Add                 | Add r to rd |
| ADC      | rd, r        | Add with carry      | Add with carry r to rd |
| SUB      | rd, r        | Subtract            | Subtract r from rd |
| SBB      | rd, r        | Subtract with borrow| Subtract with borrow r from rd |
| AND      | rd, r        | And                 | Bitwise AND r and rd |
| OR       | rd, r        | Or                  | Bitwise OR r and rd |
| XOR      | rd, r        | Exclusive OR        | Bitwise XOR r and rd |
| NOT      | r            | Invert              | Bitwise inversion of r |
| CLR      | r            | Clear               | Set r to 0 |
| INC      | r            | Increment           | Increment r |
| DEC      | r            | Decrement           | Decrement r |
| SHR      | r            | Shift right         | Shift right r one place |
| ROR      | r            | Rotate right        | Shift right r one place, take MSB from carry |
| ASR      | r            | Arith. shift right  | Arithmetic shift right r one place (copy current MSB to new one) |
| SWAP     | r            | Swap                | Swap nibbles (bits 0..3 and 4..7)
| CMP      | r0, r1       | Compare             | Compare registers, only update flags |
| MOV      | rd, r        | Move                | Copy value of r to rd |
| OUT      | r            | Output              | Output value of r to [Numeric Display](Numeric-Display) module |
| COUT     | r            | Character output    | Output value of r to [Character Output](Character-Output) |
| ST       | addr, r      | Store               | Store value of r at memory address addr |
| STX      | addr, ri, r  | Store indexed       | Store value of r at memory address addr + ri |
| LD       | rd, addr     | Load                | Load value from memory address addr into rd | 
| LDX      | rd, addr, ri | Load indexed        | Load value from memory address addr + ri into rd |
| TSTX     | addr, ri     | Test indexed        | Test value at memory address addr + ri, update Z and N flags |
| JMP      | addr         | Jump                | Unconditional jump to addr |
| BEQ      | addr         | Branch if equal     | Jump to addr if Z flag is set | 
| BNE      | addr         | Branch if not equal | Jump to addr if Z flag is clear | 
| BCS      | addr         | Branch if carry     | Jump to addr if C flag is set | 
| BCC      | addr         | Branch if no carry  | Jump to addr if C flag is clear | 
| BMI      | addr         | Branch if negative  | Jump to addr if N flag is set | 
| BPL      | addr         | Branch if positive  | Jump to addr if N flag is clear | 
| PUSH     | r            | Push                | Decrement SP and put value of r on stack |
| PUSHF    |              | Push Flags          | Decrement SP and put value of flags on stack |
| POP      | rd           | Pop                 | Load value from stack into rd and increment SP |
| POPF     |              | Pop Flags           | Load value from stack into flags and increment SP  |
| CALL     | addr         | Call subroutine     | Jump to addr, place return address into LR |
| RET      |              | Return              | Jump to address in LR |
| BRK      |              | Breakpoint          | Switch the clock to manual mode |
| HLT      |              | Halt                | Stop the clock |
| LDR      | rd, ra, imm  | Load relative       | Load value from memory address ra + imm into rd |
| STR      | ra, imm, r   | Store relative      | Store value of r into memory address ra + imm |

Legend:
* **rd** - destination register
* **imm** - 8-bit immediate value
* **r**, **r0**, **r1**  - general purpose register, source
* **ri** - general purpose register, index
* **addr** - 16-bit absolute address 
* **ra** - address register