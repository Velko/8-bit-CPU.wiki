
# Layout

[[Symbols/TransferRegister.png]]

# Schematics

[[Schematics/TransferRegister.png]]

# Notes

It was not possible to fit all required components/connections on one board for full 16-bit transfer.
2 of such boards has to be used, one for LOW, another for HIGH byte. The purpose of the board should be
configured while soldering as follows:

* LOW board, populate only 8 rightmost Address Bus pins, bridge 2 solder jumpers on the bottom;
* HIGH board, populate 8 leftmost Address Bus pins; for additional mechanical support can also populate
  2 rightmost Address Bus pins, but make sure that solder jumpers are left open;

# Revisions
* v1.0 - initial build
* v1.1 - fix ALOAD/MLOAD selection, 2 jumpers for HIGH/LOW (board yet to manufacture)
