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

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126483491/1a0b9bf1-b9fc-4bdd-8e75-f319eb936cbc)

