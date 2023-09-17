# Wiring Summary


| Module         | C0     | C1     | C2      | C3    | M_Bus | F_Bus | Arg_L | Arg_R | A_Bus | Control | Clk & Rst | Dbg |
| -------------- | ------ | ------ | ------- | ----- | ----- | ----- | ------| ----- | ----- | ------- | ----------| --- |
| GP Register    | MB-Out | MB-In  | Arg-L   | Arg-R |  RW   |       |   W   |   W   |       |         |     R     |     |
| ALU Add/Sub    | MB-Out | Sub    |         |       |  RW   |  VCZ  |   R   |   R   |       |         |           |     |
| ALU And/Or     | MB-Out | Or     |         |       |  RW   |   Z   |   R   |   R   |       |         |           |     |
| ALU Xor/Not    | MB-Out | Not    |         |       |  RW   |   Z   |   R   |   R   |       |         |           |     |
| ALU Shift/Swap | MB-Out | Swap   |         |       |  RW   |  CZ   |   R   |       |       |         |           |     |
| Flags          | MB-Out | MB-In  | Calc    | C-In  |  RW   |  VCZ  |       |       |       |    W    |     R     |     |
| Instr Register |        | MB-In  |         |       |       |       |       |       |       |    W    |     R     |     |
| Prog. Counter  | AB-Out | AB-In  | Inc     |       |       |       |       |       |  RW   |         |     R     |     |
| Ret Address    | AB-Out | AB-In  |         |       |       |       |       |       |  RW   |         |     R     |     |
| Stack Pointer  | AB-Out | AB-In  | Inc     | Dec   |       |       |       |       |  RW   |         |     R     |     |
| Transfer-L     | AB-Out | AB-In  | MB-Out  | MB-In |  RW   |       |       |       |  RW   |         |     R     |     |
| Transfer-H     | AB-Out | AB-In  | MB-Out  | MB-In |  RW   |       |       |       |  RW   |         |     R     |     |
| Addr. Calc     | AB-Out | In     | Signed  |       |  R    |       |       |       |  W    |         |     R     |     |
| Memory         | MB-Out | Write  |         |       |       |       |       |       |  R    |         |     R     |     |
| I/O controller | Dev-In | To-Dev | Addr-In |       |  RW   |       |       |       |       |         |     R     |     |
| Debug          |        |        |         |       |  RW   |       |       |       |  RW   |    R    |    RW     |  W  |
| Clock & Reset  | Halt   | Brk    |         |       |       |       |       |       |       |         |     W     |  R  |
| Step counter*  | Reset  | Ext    |         |       |       |       |       |       |       |    W    |     R     |     |
| Control logic  |        |        |         |       |       |       |       |       |       |    R    |     R     |  R  |


# Obsevations and ideas

* Arg_L and Arg_R never intersects with A_Bus - can use same physical layout
* Can merge IR with Flags? Needs extra control line
* Can merge Transfer-L and H, needs 2 extra control lines
* Separate step-counter module? Could also be merged with IR

# Debug

Debug module should be able to take over the control of the device.
* Switch Clock between step and run modes
* Inject clock pulses and reset signals:
    * command Clock & Reset module
    * order it to disengage and provide the signals itself
* Deactivate Control ROMs and inject own Control Words
* Read & write Main and Address busses
