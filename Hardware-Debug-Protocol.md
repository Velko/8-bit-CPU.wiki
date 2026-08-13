The Hardware Debug Protocol is used to communicate between a Debug module and external control software. It is used by the Unit Testing suite,
Debugger and potentially other programs, to examine the state of the processor and issue direct commands to its modules.

History
-------

It started off as few simple commands, sent to an Arduino-based test module, and has grown to accomodate needs. The specification
is not by any means final, it just describes what is implemented at the moment.


Communications layer
--------------------

The commands are sent and answers received using UDP packets. The emulator listens to port 8888 on loopback device. The response packets are sent
to whichever port a request packet was received last. Additional (possibly Socat maintained) forwarding service is required when Serial-over-USB
ports are used, as provided by Arduino.

The protocol
------------

Communications are always controlled by the client side, sending commands or queries to the Debug module. It then responds with an answer.
Commands consist from a single letter command code, optionally followed by a hexadecimal text representation of a number.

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
|    T     |              | [Stop reason]#T| Clock tick (Primary then Secondary)   |
|    r     | Control Word |                | Read contents of Instruction Register |
|    R     |              | Stop reason    | Switch to Run mode                    |
|    Z     |              |                | Reset hardware                        |
|    W     | List         | #W             | Write memory (batched)                |
|    E     | Channel, Port|                | Register output Endpoint              |


The **Control Word** is a hexadecimal number, specifying which modules should be enabled. The exact meaning of the bits is not defined in
the protocol, it is calculated based on the pins.yaml configuration file, which defines the pinout and on/off states of each module.

The **Stop reason** is a string, describing the reason for stopping the processor. It can be one of:
    * #HLT - processor halted by HLT instruction
    * #BRK - processor stopped by BRK instruction
    * #OUT#<port>#<value> - processor produced an output by writing a byte to an output port

The **T** command is used to issue a clock tick. The response to that is an optional Stop reason message, followed by #T. The Stop reason message is sent only if the tick produced a stop condition (HLT, BRK or output). The #T message is always sent to indicate that the tick command has been completed.

The **W List** argument is a ; separated list of numbers, containing a Control Word for memory write, starting address and arbitary amount of
byte data to be written. The byte values must be in range [0..FF], a value outside this range denotes end of the list. It is recommended
to limit the byte data to ~128 bytes, to not overwhelm the receiver buffer. For the flow control, the response is sent only after the whole
batch is processed. The the sender should wait for it before sending the next batch.

The **Endpoint** command is used to register an output port, which the Debug module will send output data to. The argument consists of a channel number and a port number, separated by a semicolon. The first number is the output channel, and the second number is an UDP port number, that will receive output data sent to an emulated output device. This allows to create a "side channel" for output data, which does not conform to this protocol. For example, it could send raw UART data. Current IO architecture allows to have up to 16 devices (each can have up to 16 sub-ports). The channel number 0 is reserved for the main output port, which is used by default and is expected to conform to the protocol.
