# Schematics

[[Schematics/Keyboard.png]]

# Principle of operation

## Clock

The module is driven by it's own clock, 555 timer _U1_ running in astable mode at couple hundred Hz.

## Key Detector

Key detector consists from a 4-bit counter _U2_, which runs continuously from the clock. Counter drives two 2-to-4
decoders _U3A_ and _U3B_.

One decoder _U3A_ pulls low one keypad's column at a time. Second one _U3B_ provides signal for row detection. If
at any point both signals from decoder and keyboard goes low, it means a key is pressed. Using a bunch of OR and AND
gates (_U4_ and _U5_) that is condensed into single active-low *KEY_DOWN* signal.

This signal is used to disable the counter _U2_, stopping it at value that matches the key pressed.

## Control Logic

The module itself is a tiny single-purpose computer on it's own, complete with step counter and control signals.

The step counter _U7_ normally resides in RESET state, controlled by inverted version of *KEY_DOWN* signal. When key
is pressed, the counter is released and starts to count up. Counter drives yet another 2-to-4 decoder, that generates
a sequence of active-low control signals *MOVE_H*, *LOAD_L* and *DONE*. First two drives the Latch part of the module,
but *DONE* is used to halt the step counter.

To improve stability, the decoder is wired in a way that discards first few clock cycles. Also the counter is incremented
on the falling edge of the clock, making the control signals switch in-between the main clock pulses.

## Latch

The latch part consists of two 4-bit D flip-flops (_U9_ and _U10_), acting as a pair of registers (*L* and *H*). They are
controlled by *MOVE_H* and *LOAD_L* signals.

When key was pressed, first the *MOVE_H* is activated. On next clock pulse value from *L* register is copied into *H*.

After that *LOAD_L* makes the *L* register load current value from _Key detector's_ counter.

## Output

The output stage consists of a single 8-channel tri-state buffer _U11_. External circuitry can enable this buffer to read out
values from *L* and *H* registers, combined into a 8-bit value.

