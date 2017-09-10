Encoder firmware consist of two parts:
* raw machine code
* [SMEDIA02 container](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/SMEDIA)

First region has machine code interlaced with data like strings, so it is likely that it is loaded as is into operational memory of encoder chip.

Machine code format is described in [ISA](https://github.com/v3l0c1r4pt0r/lkv-wiki/wiki/Instruction-Set-Architecture) for the chip.