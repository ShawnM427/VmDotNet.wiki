# Labels
Labels are mnemonics with a special purpose. These labels are used to tell the assembler where it can jump to. Think of them like functions. Labels can be anything that does not start with a number or a special character, for instance:

|  Label       | Valid? |
| -------------|--------|
| StartProgram | Yes    |
| Loop_7       | Yes    |
| L19sf#4s     | Yes    |
| 1234         | No     |
| #foobar      | No     | 

Labels need to be followed with the label delimiter (`:`). This tells the assembler where to stop reading label characters.

### Sample
    Start:
     LDA  #10
     LDB  #15
     CMPD #0x0010
     JLT #EndProgram
    Store:
     STO ,D #0x0002
    EndProgram:
      END Start

This sample will load `10` into the **A** register, `15` into the **B**, then compares the **D** register against 0x0010 hexidecimal. If it is greater, the program will store the value at position 0x0002 in application data, otherwise it will end the program. 