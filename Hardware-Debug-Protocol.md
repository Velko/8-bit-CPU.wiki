The Hardwware Debug Protocol is used to communicate between a Debug module and external control software. It is used by the Unit Testing suite,
Debugger and potentially other programs, to examine the state of the processor and issue direct commands to its modules.

History
-------

It started off as few simple commands, sent to an Arduino-based test module, and has grown to accomodate needs. The specification
is not by any means final, it just describes what is implemented at the moment.


Communications layer
--------------------

The commands are sent and answers received using a serial communication, either via Serial-over-USB ports as provided by Arduini drivers or
via Socat maintained ones, when an emulator is used.

The protocol
------------

Communications are always controlled by the client side, sending commands or queries to the Debug module. It then responds with an answer.
Commands consist from a single letter code, optionally followed by a decimal text representation of a single number.

| Command  | Argument     | Answer         | Description                           |
| -------- | ------------ | -------------- | ------------------------------------- |
|    I     |     -        | Device string  | Identify                              |
|    A     |  Number      |      -         | Assert to Address Bus                 |
|    a     |     -        | Number         | Read value from Address Bus           | 
|    B     |  Number      |      -         | Assert to Main Bus                    |
|    b     |     -        | Number         | Read value from Main Bus              |
|    s     |     -        | Flags          | Read current flags                    |
|    f     |     -        |      -         | Release buses (cancel A and B)        |
|    O     | Control Word |                | Set all modules to Off state          |
|    M     | Control Word |                | Enable modules according to Control Word argument |
|    N     |              |                | NOP - do nothing                      |
|    c     |              |                | Issue Primary Clock pulse             |
|    C     |              |                | Issue Secondary Clock pulse           |
|    T     |              | #T             | Clock tick (Primary then Secondary)   |
|    r     | Control Word |                | Read contents of Instruction Register |
|    R     |              | Stop reason    | Switch to Run mode                    |
|    Z     |              |                | Reset hardware                        |
|    W     | List* 1      |                | Write memory (batched)                |


The **W** arguments is a ; separated list of numbers, containing a Control Word for memory write, starting address and arbitary amount of
byte data to be written. The byte values must be in range [0..256), a value outside this range denotes end of the list.
