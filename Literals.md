# Literals
Literals are used to define hard-coded values for registers, as well as labels for the jump commands.

Literals in VmDotNet assembler are preceded by the literal delimiter (`#`). A literal can be either a value or a label, depending on the mnemonic. Here is a handy table for how literals are defined:

|  Prefix  |  Type       |  Sample     |
|----------|-------------|-------------|
| -none-   | Decimal     | #12345      |
| -none-   | Label       | #FooBar     |
| 0x       | Hexidecimal | #0x00FF     |
| 0b       | Binary      | #0b00110010 |
| 0d       | Decimal     | #0d12345    |