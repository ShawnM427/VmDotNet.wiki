# Registers

The VmDotNet processor has 5 registers: **A**, **B**, **X**, **Y**, and **D**. Registers are where the processor stores working values. Currently the plan is to re-write the mnemonics and registers to add more registers addressed with less mnemonics, so this page will not be accurate for long.

## Registers A and B
Both registers **A** and **B** are 8-bit registers. This means that they can only store a single byte. These registers are tied to the [**D** register](https://github.com/ShawnM427/VmDotNet/wiki/Registers#D-Register). Modifying the **A** or **B** registers will modify the **D** register, and modifying the **D** register will modify both the **A** and **B** registers. Here is an image to demonstrate:

![Figure 1](https://github.com/ShawnM427/VmDotNet/blob/master/WebAssets/D_Register.png)

## Register D
As noted above, register **D** is a combination of registers **A** and **B**. This lets us modify both registers at once, as well as use it to determine the individual bytes of a word for memory storage.

## Registers X and Y
These registers are Word registers, as in they store a full Word value. In the VmDotNet VM, this is sixteen bits. These are some of the more important registers, as they determine how much storage space we can have for app and program data. A 16-bit word means that we can only access 2^16 bytes worth of data, or about 65,000 bytes. These may eventually be upgraded to 32-bit registers in future versions.