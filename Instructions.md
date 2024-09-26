# Instructions

| Mnemonic | Arguments    | Name                | Flags | Cycles | Description |
| -------- | ------------ | ------------------- | ----- | ------ | ----------- |
| NOP      |              | No operation        |       |    1   | Do nothing  |
| LDI      | rd, imm      | Load immediate      |       |    1   | Load immediate into rd |
| HLT      |              | Halt                |       |    1   | Stop the clock |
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
| CMP      | r0, r1       | Numeric Compare     | VCZN  |    1   | Compare (subtract) registers, only update flags |
| MOV      | rd, r        | Move                |       |    1   | Copy value of r to rd |
| OUT      | imm, r       | Output              |       |    2   | Output value of r to port #imm |
| IN       | r, imm       | Input               |       |    2   | Input value from port #imm to r |
| ST       | addr, r      | Store               |       |    3   | Store value of r at memory address addr |
| STX      | addr, ri, r  | Store indexed ****  |       |    4   | Store value of r at memory address addr + ri |
| LD       | rd, addr     | Load                |   ZN  |    3   | Load value from memory address addr into rd | 
| LDX      | rd, addr, ri | Load indexed  ****  |   ZN  |    4   | Load value from memory address addr + ri into rd |
| TSTX     | addr, ri     | Test indexed ****   |   ZN  |    4   | Test value at memory address addr + ri, update Z and N flags |
| JMP      | addr         | Jump                |       |  2/3*  | Unconditional jump to addr |
| BEQ      | addr         | Branch if equal     |       | 1/2/3**| Jump to addr if Z flag is set |
| BNE      | addr         | Branch if not equal |       | 1/2/3**| Jump to addr if Z flag is clear |
| BCS      | addr         | Branch if carry     |       | 1/2/3**| Jump to addr if C flag is set |
| BCC      | addr         | Branch if no carry  |       | 1/2/3**| Jump to addr if C flag is clear |
| BMI      | addr         | Branch if negative  |       | 1/2/3**| Jump to addr if N flag is set |
| BPL      | addr         | Branch if positive  |       | 1/2/3**| Jump to addr if N flag is clear |
| PUSH     | r            | Push                |       | 2/3*** | Decrement SP and put value of r on stack |
| PUSHF    |              | Push Flags          |       |    2   | Decrement SP and put value of flags on stack |
| POP      | rd           | Pop                 |       | 1/3*** | Load value from stack into rd and increment SP |
| POPF     |              | Pop Flags           | VCZN  |    1   | Load value from stack into flags and increment SP  |
| CALL     | addr         | Call subroutine     |       |  3/4*  | Jump to addr, place return address into LR |
| RET      |              | Return              |       |    1   | Jump to address in LR |
| BRK      |              | Breakpoint          |       |    1   | Switch the clock to manual mode |
| LEA      | addr, ra     | Load address        |       |    3   | Load address into address register |
| LDR      | rd, ra, imm  | Load relative ****  |   ZN  |    3   | Load value from memory address ra + imm into rd |
| STR      | ra, imm, r   | Store relative **** |       |    3   | Store value of r into memory address ra + imm |
| LCMP     | r0, r1       | Logical Compare     |   ZN  |    1   | AND registers, only update flags |
| LPI      | r, ra        | Load + pointer inc. |   ZN  |    1   | Load from address in *ra* and increment *ra* afterwards |
| ADDI     | r, imm       | Add immediate       | VCZN  |    2   | Add Immediate |
| ADCI     | r, imm       | Add imm. with carry | VCZN  |    2   | Add Immediate with carry |
| SUBI     | r, imm       | Subtract immediate  | VCZN  |    2   | Subtract Immediate |
| CMPI     | r, imm       | Compare immdiate    | VCZN  |    2   | Compare (subtract) imm. from register, only update flags |
| SBBI     | r, imm       | Sub. imm. borrow    | VCZN  |    2   | Subtract Immediate with Borrow |
| ANDI     | r, imm       | AND with immediate  |   ZN  |    2   | AND register with immediate |
| ORI      | r, imm       | OR with immediate   |   ZN  |    2   | OR register with immediate |
| XORI     | r, imm       | XOR with immediate  |   ZN  |    2   | XOR register with immediate |

Notes:
* fetch stage for each instruction takes one additional cycle;
* \* assembler automatically chooses between relative and absolute jump/call target address. Relative is faster and
  takes less program space but has short (+/- 128 byte) target range. Absolute can reach all address space;
* \** branch not taken is shorter by 1 cycle, rules about relative/absolute target selection also applies;
* *** longer when saving/restoring 16-bit address register;
* **** LDX, STX uses index as unsigned, LDR, STR - as signed

Legend:
* **rd** - destination register
* **imm** - 8-bit immediate value
* **r**, **r0**, **r1**  - general purpose register, source
* **ri** - general purpose register, index
* **addr** - 16-bit address
* **ra** - address register
