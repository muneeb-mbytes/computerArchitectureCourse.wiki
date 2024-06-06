# MIPS Instruction Formats

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/572bb49c-cf70-443e-b1af-4799c581991b)

## Opcode

It specifies the operation to be performed

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/69b9da24-2250-413b-8dd7-751c26eac31d)

## MIPS Register Set

MIPS Register Set consists of 32 general purpose registers($0-$31). The width of each register is 32 bits

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/7ae373f7-a4c0-4c52-b042-8dd3dc6498b7)

**Data Access and Storage:** Registers coupled to the processor allow faster access to data because fetching data from main memory is slower. Registers are used as temporary storage elements that store data during operation performed by CPU.

**Efficient Communication:** Fetching repetitive code from the main is time consuming and less efficient. The register set can be used to store the temporary code and allow faster and efficient communication between the memory and CPU.

**CPU Control and Status:** The register set includes special purpose registers such as program counter (PC). Thess are used to store data which controls the process and aids the CPU. The PC for example is used to store the address of next instruction to be executed.

**Optimization and pipelining:** MIPS architecture supports instruction pipelining which is dividing an instruction into many stages. The data flow during these stages are effectively managed by these registers. The design of these registers helps complier to automatically create an optimised code and enhance the overall performance.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/04c77948-1b6b-48b8-b27f-9237b0fa7394)

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/77803e9d-f67a-43da-95ef-941f6dbf7ef1)

### Why MIPS has 32 registers?
In MIPS instructions, three registers (two sources and one destination) are specified within the 32-bit instruction length.
MIPS architecture allocates 5 bits per register, allowing a maximum of 32 registers (2^5=32).
If 32 registers require 5 bits, it consumes 15 bits of the 32-bit MIPS instruction (when using 3 registers).
Opting for 6 bits per register would allow up to 64 registers, but it would impact space for other constants or opcodes in instructions

### Why MIPS instructions are 32-bit wide?

*  **Speed of operation:** Smaller registers were faster and easier to access at the time of MIPS development

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/577393a2-e644-4cfb-b13c-91b55a306981)

*** Instruction Length:** The 32-bit register size aligns with MIPS instruction length, limiting the number of
registers that can be accessed in a single instruction.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/a2614efe-1415-4c75-a897-c83734d4c45e)

* **Efficient Data Access:** The 32-bit register size facilitates efficient and fast access to registers, contributing to
overall processor performance.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/c9f98205-e364-459f-ba70-0fd30b425641)

* **Compatibility and Design Simplicity:** The consistent 32-bit register size across different MIPS architecture versions contributes
to compatibility and design simplicity.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/5aecc1de-2f16-48b7-b0de-647364d8454b)


![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/1a0b9bf1-b9fc-4bdd-8e75-f319eb936cbc)

## 1. I format:

Have 2 registers and a constant value immediately present in the instruction.
* opcode (6 bits)
* rs: source register (5 bits)
* rt: destination register (5 bits)
* immediate value (16 bits)

Range of the n bit integer:
-2^(n-1) to 2^(n-1)-1
For 16 bit signed integer range is: -2^(15) to 2^(15)-1
-322768 to 32767

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/40ef1161-1386-4fad-a718-abf2e562390b)

**Case (1)**
Adding the content of register with constant value and put into a temporary register:
Eg: addi $21,$22,50
Opcode=8
rs=s3(register contain operand)
rt=t0(target register )
immediate=50
similarly:
opcode=addi;
rs=s3=10
Immediate =124
rt=t2=134

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/27c203f5-1637-4310-9c33-8a633edec4d0)

**Case (2)**
For load operation :
Lw $10

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/287e7216-bf46-431d-9f73-e182d27f3859)

**Case (3)**
To store the values
Sw $t0 4($s1)

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/d8a5e8ac-12ae-40fa-a5a6-b6857fa31919)

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/9d69eaf7-40a9-4fcf-a876-89f2bfe104e6)



## 2. J format:
● Have an address (part of one, actually) in the instruction.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/b6e299a3-d183-4abf-9bfe-d4ed561c732d)

The J format is used for jump or branch instructions, which involve changing the program counter to
jump to a different instruction
Pointer points where to go next
The address in J format is larger than the I-format
The address is 26 bits
Range is
-2(^25) to 2^(25)-1

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/3e09e851-3942-4e9c-af63-d5f29dd31930)

### Steps to represent the address in J format and the reconstruction:

Consider the example : J 400

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/8d70b484-978d-4e4a-a2a5-d3e027aaca61)

### Reason behind reducing the last two binary digits :

Since the last two bits are always 00, they do not need to be stored in the instruction. This reduces the memory space from 32 bits to 30 bits.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/6ddea7ef-742e-4b9b-bb23-6d667f7b098c)

Example 2: J 2000

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/1c3dd288-1132-4b24-8628-618c2af2ae34)

To represent an address in J format, follow these steps:
Convert the address to an 8-digit hex value.

Drop the first hex digit.
Convert to binary.
Drop the last 2 binary digits.
For address 2000:
Convert to hex: 0000_07D0
Drop the first digit: 00007D0
Convert to binary: 0000_0000_0000_0000_0111_1101_0000
Drop the last 2 bits: 00000000000000000111110100
This results in 26 bits: 00000000000000000111110100 = 500 in decimal.
Alternatively, divide the address by 4: 2000 / 4 = 500.
To form the 32-bit jump target:
Append two zeros to get a 28-bit address: 500>>2=4000
Add the first 4 bits of the PC to the beginning
Or simply multiply by 4.
J format supports 2^(26+2) = 268435456 = 256MB range of addresses.
26 bit signed integer value should fall within range of:
-2^(25) to 2^(25)-1 = -33554432 to +33554431.

## 3. R – format

* The R format instruction is used when the input values to the ALU comes fromtwo
registers.
* 3 register operands are used (2 source registers rs1,rs2 , 1 destination
register rd).

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/e5d99655-57de-4280-bbdf-2789c884961c)

* rs: 1st register operand (register source) (5 bits).
* rt: 2nd register operand (5 bits).
* rd: register destination (5 bits).
* shamt: shift amount (0 when not applicable) (5 bits).
* funct: function code (identifies the specific R-format instruction) (6 bits).


Example: 

* Registers(16,17,18)=Registers($s0,$s1,$s2).

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/4c4738ef-6720-4b97-89db-f74b919da897)

# RISC-V Instruction Sets

* RISC- V is an open source instruction set architecture used to develop custom processors for a variety of applications.
* RISC-V has 32, 64 and 128 bit variants. It has 31 general purpose registers (x1 –x31) and two special registers x0 and pc in its base variant.

### Levels Of Representation:
Below diagram represents transforming Higher-Level Language Programs into Machine Language, includes stages of:
• Compilation, assembly, machine interpretation.
• Hardware architecture description and implementation.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/ec95a56e-ecf1-4e5d-b085-c04fbe95509a)

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/8413bae5-59cc-4777-8cc1-1698c9426af6)

### REGISTERS IN RISC-V

There are 32 general purpose registers which are 32 bits wide.


![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/7c11bbd3-ed58-4881-a3f5-a7ef6f4e9b55)

### Base Instruction Format

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/af57d1c9-05dc-47ed-9bc2-a0b3047eac46)

In RISC-V architecture base instruction sets are differentiated into several instruction
formats. These formats dictate how the fields of an instruction are arranged in a 32-bit
word. These formats are of 4 types:

### 1. R-type:

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/23be5f07-fe83-439b-b8bf-6ed4ae6f2413)

● R type refers to register type, utilized in arithmetic and logical operations.
● It includes a 7-bit opcode that determines the specific operation.
● The destination register (rd) is a 5-bit field that indicates the result location.
● Funct3 is a 3-bit field providing additional information.
● This type involves 3 register operands: 2 source registers (rs1 and rs2) indicating
the input sources.
● Funct7 is a 7-bit field offering further details.
Example: ADD rd, rs1, rs2
This instruction adds the contents of rs1 and rs2 registers and stores the result in the rd
register.

### 2. I-type:

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/c6ce30d7-7a54-48d9-ada2-d8b816982c21)

● I type, or immediate type, is used for operations involving immediate values.
● It has a 7-bit opcode to define the operation.
● The 5-bit rd field specifies the destination register.
● Funct3 is a 3-bit field that gives extra operation details.
● Rs1 is a 5-bit field that identifies the source register.
● The imm[11:0] field is 12 bits and holds the immediate value.
Example: ADDI rd, rs1, imm12
This instruction adds the sign-extended immediate value (imm12) to the contents of
register rs1 and stores the result in register rd.

### 3. S-type:

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/d644c02d-64fa-4e94-84f1-9c6c38ac7b23)

● S in S-type stands for Store instructions, specifically used for storing data.
● The opcode, stored in a 7-bit field, defines the operation.
● The immediate (imm) field is split into two parts: imm[11:5] (bits 31 to 25) and
imm[4:0] (bits 11 to 7).
● Funct3 is a 3-bit field that holds additional information.
● Rs1 and Rs2 are 5-bit fields, with Rs1 being the base address register and Rs2
being the source register.
Example: SW X14, 8(X2)
This instruction stores the contents of register X14 into memory at the address formed by
adding the immediate offset value 8 to the contents of register X2. It belongs to the
S-Type format, where 8 is the immediate offset.

### 4. U-type:

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/6c375e35-182f-4f80-b392-8ddfe04d8224)

● U-type stands for Upper Immediate instruction set, used for instructions with a
20-bit immediate value.
● The opcode, in a 7-bit field, specifies the type of operation.
● Rd is a 5-bit field for the destination register.
● Imm is a 20-bit field for the immediate value.
● U-type instructions are used when immediate values are larger than 12 bits and
I-type can't accommodate them.
Example: LUI rd, imm20.This instruction loads the 20-bit immediate value (imm20) into
the upper 20 bits of register rd, filling the lower 12 bits with zeros.