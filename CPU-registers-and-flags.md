## Registers

There's 6 8-bit registers: A-F. There's also **16-bit** ones: G and H.
Register A (also called as Accumulator) is the register where everything 8-bit math related saves.

_**Program Counter**_ (hereinafter referenced as PC) is a.. program counter. It's pointing at the position of which opcode to execute.

_**Stack Pointer**_ (hereinafter referenced as SP) is a number pointing at the position of stack (later about that).

## Flags

There's also register "Status" which holds flags.

Bits 0-3 inclusive are all set to 0

Bit 4 points to skip flag, more on that later.

Bit 5 points to carry flag, it's mostly set when overflow happens, _however_ some instructions set it based on execution.

Bit 6 is subtract flag, it's set when subtracting happens and cleared when adding happens.

Bit 7 is zero flag, mostly set when the result is zero.

## Not bad to include

There's also flags of little-endianness and SRAM affecting, you will probably want to tweak them.