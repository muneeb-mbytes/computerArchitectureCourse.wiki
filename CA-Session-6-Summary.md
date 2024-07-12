## MOVE Instruction
* MOVE instruction is used to transfer data from one register to register
* Move instructions are supported by MIPS, RISC-V
* It is a pseudo instruction
* An instruction requires two operands
* The first operand is generally the destination, which contains data in a register or memory location and the second operand is the source
* Source contains either the data to be delivered (immediate addressing) or theaddress (in register or memory) of the data. Generally, the source data remains unaltered after the operation

**The MOV instruction may have one of the following five forms :**
* MOV register, register
* MOV register, immediate
* MOV memory, immediate
* MOV register, memory
* MOV memory, register

### MIPS Move Instruction:
**SYNTAX:**

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109401667/3b28aa32-296a-47de-b702-5b05f3ce1846)

**EXAMPLE:**

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109401667/a55e8353-e9de-4d5a-9333-5fabd1b06538)

### RISCV Move Instruction:
**SYNTAX:**

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109401667/40845e99-4fb9-41ee-893a-433b3d84210b)

**EXAMPLE:**

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109401667/0e6f907d-98c0-4298-85c6-50271eca4779)

## BRANCH Instruction

A branch instruction in a computer program makes the CPU switch to a different set of instructions, instead of just following the usual order. This is crucial for creating loops and conditionals, letting the program decide what to do based on certain conditions.
In computer architecture, a branch instruction changes the flow of the program by altering where the CPU should go next. This is important for making loops, if-else conditions, and function calls work properly.

### PSEUDO Instructions:
Pseudo instructions are simplified commands in assembly language that aren't real machine instructions. They make programming easier, and the assembler converts them into actual machine instructions.

### Branch if less than (blt):
![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109401667/2c9d9f3c-39d6-4a0f-a80b-ed47db75d2b6)

The `blt` (Branch if Less Than) pseudo instruction in assembly language makes the program jump to a different part if one number is less than another. It's not a real machine instruction, so the assembler changes it into real instructions that the computer can run.<br><br>
**Example:**<br>
**In MIPS Assembly: (Pseudo Instruction)**<br>
blt $t0, $t1, label (branch to label if $t0 < $t1)<br>
**This could be translated into: (Real Instruction)**<br>
slt $at, $t0, $t1 (Set on Less Than: Set $at to 1 if $t0 < $t1).<br>
bne $at, $zero, label (Branch if Not Equal: Branch to label if $at is not zero).<br><br>
**Explanation:**<br>
slt $at, $t0, $t1: This instruction sets the temporary register $at (which stands for "assembler temporary") to 1 if the value in register $t0 is less than the value in register $t1. Otherwise, it sets $at to 0. (Checks if $t0 is less than $t1 and sets $at to 1 if it is).
bne $at, $zero, label: If $at is not zero (meaning $t0 is less than $t1), it jumps to label.

### SOME OTHER COMMON PSEUDO INSTRUCTIONS:
* bgt (Branch if Greater Than): bgt $t0, $t1, Label<br>
• Jumps to label if $t0 is greater than $t1.
* ble (Branch if Less Than or Equal): ble $t0, $t1, Label<br>
• Jumps to label if $t0 is less than or equal to $t1.
* bge (Branch if Greater Than or Equal): bge $t0, $t1, Label<br>
• Jumps to label if $t0 is greater than or equal to $t1.
* beq (Branch if Equal): beq $t0, $t1, Label<br>
• Branches if two registers are equal.
## Sum of Array code in C, MIPS and RISCV 

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109401667/90ed1bd2-3ebd-4625-95b2-a0725fc2c4cf)

### Pictorial respresentation of C code:

![image](https://github.com/user-attachments/assets/48bc712e-b908-4e8d-b8ca-0bbd81782531)

This code calculates the sum of the elements in an array named Array_a. It starts by setting a sum variable to 0 and a count variable to 0. Then, it goes through each element in the array, adding them to the sum until it has processed all the elements in the array (up to n elements). The loop continues because of an if statement and a goto statement, which sends the program back to the  label Label_L as long as the condition (count < n) is true.

### Pictorial representation of MIPS Instructions:

![image](https://github.com/user-attachments/assets/085a219f-4017-4037-8fa9-0a3ca52b093e)

The code initializes a sum variable $s0 to 0 and a counter variable $tO to 0. It then enters a loop  labeled 'L'. Inside the loop, it multiplies the counter by 4, adds the result to the base address of array A ($s1), loads the value at that address into $t2, and adds this value to the sum. After that, the counter is incremented by 1. The loop continues as long as the counter remains less than n ($s2).

### Pictorial representation of RISCV Instructions:

![image](https://github.com/user-attachments/assets/a289e3ef-ca9a-41ce-b18c-e0340481a612)

The code initializes the sum ($s0) and iterator ($t0) to 0, and sets the count ($t1) to 0. Then, it enters a loop where it adds the result to the base address of array A ($s1), loads the value at that address into $t2, and adds it to the sum ($s0). The counter is incremented, and the loop continues until the counter is no longer less than n ($s2).