# Move Instructions:
    * This is Pseudo instruction 
    * when Pseuso instructions are used, Assembler converts Pseudo instructions into real instructions
    * Both MIPS and RISC-V supports MOVE instructions

## MIPS move instructions
 The syntax is `move $<destinition register address> $<source register address>`

 This is converted to real instruction `add $<destination register address> $< first source register address> $<second source register address>`

Here second source register value will be zero

ex: `move $at,$v0`

   The above code is converted to real code instruction as `add $at,$v0,$zero`
<img width="460" alt="Screenshot 2023-11-23 230417" src="https://github.com/01sharanshetty/RISCV5-Arch_Lec4/assets/126808524/3a5c24e1-01fb-4c96-9a65-4f7d47f6eb61">



## RISC-V move instructions
 The syntax is `mv <destinition register address> <source register address>`

This is converted to real instruction `addi <destination register address> 0`

ex: `mv at v0`

 The above code is converted to real code instruction as `addi at v0 0`
<img width="446" alt="Screenshot 2023-11-23 230444" src="https://github.com/01sharanshetty/RISCV5-Arch_Lec4/assets/126808524/5ddd8753-ec5e-4635-ad35-37e39018458f">

## ARM move instructions
The syntax is `MOV <destinition register address> <source register address>`

This is converted to real instruction `add <destination register address> < first source register address> <second source register address>`

Here second source register value will be zero<br>
ex: `MOV x0,x1`

The above code is converted to real code instruction as `ADD X0, X1, #0`

There are several MOV instruction available in ARMv8 that performs different functions

MOV | MOV<c>{<q>} <Rd>, #<imm8> | Move (immediate). Move (immediate) writes an immediate value to the destination register
-- | -- | --
MOV{<c>}{<q>} <Rd>, <Rm> | Move (register). Move (register) copies a value from a register to the destination register.
MOVS | MOV<c>{<q>} <Rdm>, <Rdm>, ASR <Rs> | Arithmetic shift right variant
MOV<c>{<q>} <Rdm>, <Rdm>, LSL <Rs> | Logical shift left variant
MOV<c>{<q>} <Rdm>, <Rdm>, LSR <Rs> | Logical shift right variant
MOV<c>{<q>} <Rdm>, <Rdm>, ROR <Rs> | Rotate right variant
MOVT | MOVT{<c>}{<q>} <Rd>, #<imm16> | Move Top. Move Top writes an immediate value to the top halfword of the destination register.
