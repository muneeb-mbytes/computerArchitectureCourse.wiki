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