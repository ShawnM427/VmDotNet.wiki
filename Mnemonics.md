# What are Mnemonics?
Mnemonics are the building blocks of the VmDotNet assembly language. They are the operators that get converted (almost) directly to bytecode. Each mnemonic has a unique identifier and corresponding byte code. At compilation time, the SourceCrawler will analyze the assembly and convert it to it's corresponding byte code.

## Mnemonic List
|  Code  |  Parameters          |  Bytecode  | Description 
| -------|----------------------|------------|---------------------------------------
|  LDA   | Byte                 | 0x01       | Loads a byte value into the **A** register
|  LDX   | Word                 | 0x02       | Loads a word value into the **X** register
|  STA   | Register             | 0x03       | Stores the value in memory at the register location provided into register **A**. <br> *Ex* if **X** holds `0x000F`, then `STA ,X` will store the value at memory location `0x000F` into register **A**
|  END   |                      | 0x04       | Indicates the end of the program, this must be followed by the location to start execution at. <br> *EX* `END START `  
|  CMPA  | Byte                 | 0x05       | Compares the value in register **A** to the given value and stores the result in the comparison flag
|  CMPB  | Byte                 | 0x06       | Compares the value in register **B** to the given value and stores the result in the comparison flag
|  CMPX  | Word                 | 0x07       | Compares the value in register **X** to the given value and stores the result in the comparison flag
|  CMPY  | Word                 | 0x08       | Compares the value in register **Y** to the given value and stores the result in the comparison flag
|  CMPD  | Word                 | 0x09       | Compares the value in register **D** to the given value and stores the result in the comparison flag
|  JMP   | Label                | 0x0A       | Jumps to the given label in the program
|  JEQ   | Label                | 0x0B       | Jumps to the given label if the compare flag has equality set
|  JNE   | Label                | 0x0C       | Jumps to the given label if the compare flag has the not equality flag set
|  JGT   | Label                | 0x0D       | Jumps to the given label if the compare flag has the greater than flag set
|  JLT   | Label                | 0x0E       | Jumps to the given label if the compare flag has the less than flag set
|  LDB   | Byte                 | 0x0F       | Loads a literal value into the **B** register
|  LDY   | Word                 | 0x10       | Loads a literal value into the **Y** register
|  VCL   |                      | 0x11       | Informs the main display to clear itself to it's default color
|  INCA  |                      | 0x12       | Increments the **A** register, setting the overflow flag if required
|  INCB  |                      | 0x13       | Increments the **B** register, setting the overflow flag if required
|  INCX  |                      | 0x14       | Increments the **X** register, setting the overflow flag if required
|  INCY  |                      | 0x15       | Increments the **Y** register, setting the overflow flag if required
|  INCD  |                      | 0x16       | Increments the **D** register, setting the overflow flag if required
|  DECA  |                      | 0x17       | Decrements the **A** register
|  DECB  |                      | 0x18       | Decrements the **B** register
|  DECX  |                      | 0x19       | Decrements the **X** register
|  DECY  |                      | 0x1A       | Decrements the **Y** register
|  DECD  |                      | 0x1B       | Decrements the **D** register
|  ROLA  |                      | 0x1C       | Bitshifts the **A** register to the left, and carries the 1 to the right if required
|  ROLB  |                      | 0x1D       | Bitshifts the **B** register to the left, and carries the 1 to the right if required
|  RORA  |                      | 0x1E       | Bitshifts the **A** register to the right, and carries the 1 to the left if required
|  RORB  |                      | 0x1F       | Bitshifts the **B** register to the right, and carries the 1 to the left if required
|  ADDA  | Byte                 | 0x20       | Adds the given literal to the **A** register, and sets the overflow flag if required
|  ADDB  | Byte                 | 0x21       | Adds the given literal to the **B** register, and sets the overflow flag if required
|  ADCA  | Byte                 | 0x22       | Adds the given literal to the **A** register **only** if the carry flag is set
|  ADCB  | Byte                 | 0x23       | Adds the given literal to the **B** register **only** if the carry flag is set
|  ADDAB |                      | 0x24       | Adds the values of the **A** and **B** registers and stores the result in the **D** register. Note that this will also modify the *A* and *B* registers see [D Register](https://github.com/ShawnM427/VmDotNet/wiki/Registers#register-d)
|  VCP   |  Register            | 0x25       | Moves the value in register **A** to the location in video memory given by the provided register
|  STB   |  Register            | 0x26       | Stores the value in memory at the register location provided into register **B**. <br> *Ex* if **X** holds `0x000F`, then `STB ,X` will store the value at memory location `0x000F` into register **B**
|  NOT   | Register             | 0x27       | Performs an bitwise invert on the given register
|  STO   | Register, Word       | 0x28       | Stores the value in the given register at the location in application memory. Note that application memory is separate from program memory.
|  LOD   | Register, Word       | 0x29       | Loads the value from memory at the given location to the given register.
|  ADDXY |                      | 0x30       | Adds the **X** and **Y** registers together, and stores the result in register **X**, setting the overflow flag if required
|  ADDX  | Word                 | 0x31       | Adds the given literal to the **X** register
|  ADDY  | Word                 | 0x32       | Adds the given literal to the **Y** register

## See Also:
- [Registers](https://github.com/ShawnM427/VmDotNet/wiki/Registers)
- [Literals](https://github.com/ShawnM427/VmDotNet/wiki/Literals)
- [Labels](https://github.com/ShawnM427/VmDotNet/wiki/Labels)