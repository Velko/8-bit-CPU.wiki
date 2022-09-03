For input/output computer uses dedicated IN and OUT instructions. A byte argument to these instruction
allows it to access up to 64 (potentially 256) external devices.

There's a dedicated I/O controller, that facilitates the external connections, by exposing buffered
access to the [Main Bus](Main-Bus), as well as decoding the address of the device to 8 (potentially 16)
*rows* and *columns*.

It is expected that *row* signal column selects a device and *column* is used to activate a port within it. For example:
*row* #0 could select [Numeric Output Register](Output-Register). Then *column* #0 writes the number to show, but
*column* #1 switches the display mode.

It is not, however, an obligation to use these control signals exactly this way. Using a bit of external logic, it
should be possible to "pack" the device/port selection more compact, if need arises.