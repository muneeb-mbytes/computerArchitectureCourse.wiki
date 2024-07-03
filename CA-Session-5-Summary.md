## System Call
A system call is a way for programs to interact with the operating system. A computer program makes a system call when it makes a request to the operating system's kernel. System call provides the services of the operating system to the user programs via Application Program Interface(API)

<p align="center"> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109401667/e240a096-7f60-471d-89ba-afb365728b0d" width="50%" height="50%">

### Why System Call
1. While CPUs can handle basic tasks like arithmetic and memory access, more sophisticated functions like printing or reading keyboard inputs require additional software, including libraries and the operating system. 
2. CPUs enable interaction with the operating system through system calls.
3. In the context of MIPS architecture, the system call instruction is employed to initiate these calls
4. It is must require when a file system wants to create or delete a file.
5. Network connections require the system calls to sending and receiving data packets
6. If you want to read or write a file, you need system calls.
7. If you want to access hardware devices, including a printer, scanner, you need a system call
8. System calls are used to create and manage new processes.

<p align="center"> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109401667/70d46ea6-50c3-4e69-bac0-b96799389972" width="50%" height="50%">

### Following are some of the available System Calls
<p align="center"> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109401667/92071b03-27bf-4d8f-a7b3-334a3fd56436" width="40%" height="40%">

## Pseudorandomization:
It is a method for producing computer-generated random numbers that are identical to real random numbers. 

### What is pseudo random generator?

<p align="center"> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109401667/33fd75d8-2229-44b5-8f62-89d910addeba" width="50%" height="50%">

* The term "pseudo random number generator" (PRNG) describes an algorithm that generates random number sequences using mathematical formulas 
* We can’t generate truly random numbers from deterministic thing like computer. So pseudorandom generator is required
* The initial value of ff when power is given and clock is zero is x (unknown)
* In this world nothing is random. pseudo means imaginary or false
* It requires an initial assumption which is known as seed

### Difference between the random and pseudorandom numbers:

<p align="center"> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109401667/45b447c5-a03a-4aec-b35d-eddeeae997c5" width="50%" height="50%">

### Types of pseudorandomization:
* $urandom() generates a 32-bit unsigned pseudorandom number each time it is called
* $random() generates a 32-bit signed pseudorandom number each time it is called
* $urandom_range(min, max) returns an unsigned pseudorandom number within the specified range
* std::randomize() allows for the randomization of multiple variables that are not class members within a specified scope

## Pseudo Instructions:
<p align="center"> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109401667/6870c541-2238-4db3-acbc-b78fd63c60d3" width="50%" height="50%">

* Pseudo-instructions are not real instructions which means that returns to make our life easy
* Every pseudo instruction translate into real instructions
* Assembler converts pseudo instruction to real instruction then to binary
* Pseudo instructions does not have corresponding hardware code the decoded instructions are converted into hardware

### More about Pseudo Instructions
* **Symbolic Representations** Pseudo instructions are symbolic representations used in assembly language programming.
* **Enhanced Readability** They are employed to simplify coding and improve the readability of assembly language programs.
* **Translation** Pseudo instructions are not directly executed by the processor; instead, they are translated into one or more actual machine instructions by the assembler or compiler.
* **Common Operations** They often represent common operations or sequences of instructions that occur frequently in programming tasks.
* **Streamlining Programming** Pseudo instructions streamline programming tasks by providing shortcuts or higher-level abstractions for complex operations.
* **Placeholder Functions** Sometimes, pseudo instructions act as placeholders or markers for specific actions that need to be performed during the assembly or compilation process.
* **Examples** Pseudo instructions include "LOAD," "STORE,"
"MOVE," and "JUMP," which represent common
memory access and control flow operations.
<p align="center"> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109401667/dd99ed4c-1915-437c-bce8-8b5300d310e9" width="50%" height="50%">
