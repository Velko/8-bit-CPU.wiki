# Instructions

| Mnemonic | Arguments  | Name  | Description |
| -------- | ---------- | ----- | ----------- |
| NOP      |            | No operation      | Do nothing  |
| LDI      |  rd, imm   | Load immediate | Load immediate into rd |
| ADD      |  rd, r     | | Add r to rd |
| ADC      |  rd, r     | | Add with carry r to rd |
| SUB      |  rd, r     | | Subtract r from rd |
| SBB      |  rd, r     | | Subtract with borrow r from rd |
| AND      |  rd, r     | | Bitwise AND r and rd |
| OR       |  rd, r     | | Bitwise OR r and rd |
| XOR      |  rd, r     | | Bitwise XOR r and rd |
| NOT      |  r         | | Bitwise inversion of r |
| CLR      |  r         | Clear | Set r to 0 |
| INC      |  r         | | Increment r |
| DEC      |  r         | | Decrement r |
| SHR      |  r         | | Shift right r one place |
| ROR      |  r         | | Shift right r one place, take MSB from carry |
| ASR      |  r         | | Arithmetic shift right r one place (copy current MSB to new one) |
| SWAP     |  r         | | Swap nibbles (bits 0..3 and 4..7)
| CMP      |  r0, r1    | | Compare registers, only update flags |
| MOV      |  rd, r     | | Copy value of r to rd |
| OUT      |  r         | | Output value of r to [Numeric Display](Numeric-Display) module |
| COUT     |  r         | | Output value of r to [Character Output](Character-Output) |
| ST       |  addr, r   | | Store value of r at memory address addr |
| STX      |  addr, ri, r | Store indexed | Store value of r at memory address addr+ri |
| LD       |  rd, addr  | | Load value from memory address addr into rd | 
| LDX      |  rd, addr, ri | Load indexed | Load value from memory address addr+ri into rd |
| TSTX     |  addr, ri  | Test indexed | Test value at memory address addr+ri, update Z and N flags |
| JMP      |  addr      | | Unconditional jump to addr |
| BEQ      |  addr      | | Branch if equal |
| BNE      |  addr      | | Branch if not equal | 
| BCS      |  addr      | | Branch if carry set |
| BCC      |  addr      | | Branch if carry clear |
| BMI      |  addr      | | Branch if negative |
| BPL      |  addr      | | Branch if not negative | 
| PUSH     |  r         | | Push value of r on stack |
| PUSHF    |            | | Push value of flags on stack |
| POP      |  rd        | | Pop value from stack into rd |
| POPF     |            | | Pop value from stack into flags |
| CALL     |  addr      | | Call subroutine, place return address into LR |
| RET      |            | | Return from subroutine to address from  LR |
| BRK      |            | | Breakpoint |
| HLT      |            | | Halt the CPU |
| LDR      | rd, ra, imm | Load relative | Load value from memory address ra + imm into rd |
| STR      | ra, imm, r  | Store relative | Store value of r into memory address ra + imm |

Legend:
* **rd** - destination register
* **imm** - 8-bit immediate value
* **r**, **r0**, **r1**  - general purpose register, source
* **ri** - general purpose register, index
* **addr** - 16-bit absolute address 
* **ra** - address register