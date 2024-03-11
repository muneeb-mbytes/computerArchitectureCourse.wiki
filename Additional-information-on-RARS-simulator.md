Instruction in RISC V : (I format)
```sv 
                                                      addi t1, t2, 5    
```


<p align=center> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/103250421/21f105cc-803a-4f7e-b0b9-9df133103883" width=65% height=50%>


<p align=center> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/103250421/5dbde625-e00b-43e5-a15d-08967de6512e" width=65% height=50%>


**Output: 0x00538313**

```sv
Hexadecimal: 0x00538313

Binary: 0000_0000_0101_0011_1000_0011_0001_0011
```


We know, I format in RISC V

<p align=center> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/103250421/ea9133c2-3ba9-4d08-869a-217e14ff034f" width=65% height=50%>

```sv
Hexadecimal: 0x00538313

Binary: 000000000101_00111_000_00110_0010011

i format : immediate-value_rs1_funct3_rd_opcode
```

Opcode (7 bits): The opcode for the "addi" operation in RISC-V is 0010011. In binary, this is represented as 0010011.

rd (5 bits): For rd = t1 (x6), in binary, this is represented as 00110.

Funct3 (3 bits): For the "addi" operation, the funct3 field is 000. In binary, this is represented as 000.

rs1 (5 bits): For rs1 = t2 (x7), in binary, this is represented as 00111.

Immediate value (12 bits): The immediate value 5 in binary is represented as 000000000101.

Combining all these components into a 32-bit representation:

**Opcode: 0010011**

**rd: 00101**

**Funct3: 000**

**rs1: 00110**

**Immediate value: 000000000101**


<p align=center> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/103250421/3132fdbc-0251-4bd8-9e6e-a66b7b64706e" width=65% height=50%>


In computer architecture, the program counter (PC) is a register that keeps track of the memory address of the next instruction to be executed
