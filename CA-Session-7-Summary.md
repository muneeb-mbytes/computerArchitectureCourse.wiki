## Arithmetic and Logic Instructions in MIPS Processor Design
### add 
**Syntax:** `add $d, $s, $t`<br>
**Description:** Adds the contents of registers $s and $t and stores the result in register $d.<br>
**Operation:** $d = $s + $t<br>
**Example:** add $t0, $t1, $t2 // If $t1 contains 5 and $t2 contains 10, $t0 will be set to 15.

![image](https://github.com/user-attachments/assets/6d0605d8-302e-4cab-a9eb-dc94422bf0f4)

***
### sub
**Syntax:** `sub $d, $s, $t`<br>
**Description:** Subtracts the contents of register $t from register $s and stores the result in register $d.<br>
**Operation:** $d = $s - $t<br>
**Example:** sub $t0, $t1, $t2 // If $t1 contains 15 and $t2 contains 5, $t0 will be set to 10.

![image](https://github.com/user-attachments/assets/35596af7-7f03-448d-a951-0fdf1e05b720)

***
### and
**Syntax:** `and $d, $s, $t`<br>
**Description:** Performs a bitwise AND operation between the contents of registers $s and $t and stores the result in register $d.<br>
**Operation:** $d = $s & $t<br>
**Example:** and $t0, $t1, $t2 // If $t1 contains 1010 and $t2 contains 1100, $t0 will be set to 1000

![image](https://github.com/user-attachments/assets/064ce498-affb-4e03-87d0-61cee40e36a6)

***

### or
**Syntax:** `or $d, $s, $t`<br>
**Description:** Performs a bitwise OR operation between the contents of registers $s and $t and stores the result in register $d.<br>
**Operation:** $d = $s | $t<br>
**Example:** or $t0, $t1, $t2 // If $t1 contains 0b1010 and $t2 contains 0b1100, $t0 will be set to 0b1110.<br>

![image](https://github.com/user-attachments/assets/9ed2a067-d7b0-4151-8104-f0d1d709e72d)

***
### slt
**Syntax:** `slt $d, $s, $t`<br>
**Description:** Sets register $d to 1 if the contents of register $s is less than the contents of register $t, otherwise sets $d to 0.<br>
**Operation:** $d = ($s < $t) ? 1 : 0<br>
**Example:** slt $t0, $t1, $t2 // If $t1 contains 5 and $t2 contains 10, $t0 will be set to 1.

![image](https://github.com/user-attachments/assets/3af5825c-262a-49f8-a010-7c7ef149cfcf)

## Memory Reference Instructions in MIPS Processor Design:
### lw
**Syntax:** `lw $t, offset($s)`<br>
**Description:** Loads a word from memory at the address formed by adding the offset to the contents of register $s and stores it in register $t.<br>
**Operation:** $t = Memory[$s + offset]<br>
**Example:** lw $t0, 4($t1) // Loads the word from the memory address [$t1 + 4] into $t0.<br>

![image](https://github.com/user-attachments/assets/a240ed53-9b72-4ecf-869c-209dcce5f65a)

***
### sw
**Syntax:** `sw $t, offset($s)`<br>
**Description:** Stores the contents of register $t into memory at the address formed by adding the offset to the contents of register $s.<br>
**Operation:** Memory[$s + offset] = $t<br>
**Example:** sw $t0, 4($t1) // Stores the contents of $t0 into the memory address [$t1 + 4]<br>

![image](https://github.com/user-attachments/assets/31a2341e-f6de-4abe-8b56-799a575c4629)

***

## Control Flow Instruction in MIPS Processor Design
### beq
**Syntax:** `beq $s, $t, label`<br>
**Description:** Compares the contents of registers $s and $t. If they are equal, the program counter is set to the address specified by the label (branching to that label)<br>
**Operation:** if ($s == $t) PC = label<br>
**Example:** beq $t0, $t1, Loop // If $t0 is equal to $t1, the program will jump to the instruction at the label Loop.

![image](https://github.com/user-attachments/assets/8bdb4d20-d0ce-4718-8913-042eadb761d2)

***

## Processor design Implementation
1. **Fetch (Collect):**The processor looks up the next instruction in memory using a special register called the Program Counter (PC).<br>
For example fetched machine code is `001000 10011 01010 0000000000000100`

![image](https://github.com/user-attachments/assets/a5e50dbd-45a1-45f9-9e76-5c600441b0e4)

**Flow Diagram for Fetch:**

![image](https://github.com/user-attachments/assets/6a5b9431-c132-457a-b440-bae28d8ce79b)

***

2. **Decode (Analyze):** Once the instruction is fetched, the processor figures out what operation needs to be done and what data is involved:
      1.  Opcode (001000): This identifies the operation as addi (add immediate).
      1. rs (10011): This represents the source register
      1. rt (01010): This represents the destination register,
      1. immediate (0000000000000100): This is the constant value 4 in signed extension format.

![image](https://github.com/user-attachments/assets/77476c93-cfaf-40c6-842b-95febdb5dbf5)

**Flow Diagram for Decode:**

![image](https://github.com/user-attachments/assets/4ad2a6b1-547e-4f0b-98f9-48ae51419bab)

***

3. **Read Operands (Read the Opcode):** The processor retrieves the data it needs to perform the operation, either from other registers or from memory
      1. The processor reads the value from the source register let it be $s3.
      1. The immediate value 4 is readily available from the instruction itself.

![image](https://github.com/user-attachments/assets/bf5492d4-9bad-4185-beef-dcd696d5f6c3)

**Flow Diagram for Read Operands:**

![image](https://github.com/user-attachments/assets/af9d8ea4-239f-471e-a920-10ebf83dd83c)

***
4. **Execute (Run Operation):** The processor performs the actual operation based on theinstruction. This could be adding numbers, comparing values, or moving data around. Here it is add immediate.
    1. The processor sends the value from $s3 and the immediate value 4 to the Arithmetic Logic Unit(ALU).
    2. The ALU performs the addition: value in $s3 + 4.

**Flow Diagram for Execute:**

![image](https://github.com/user-attachments/assets/ed6176ea-945e-405a-9e66-92aa75a96042)

***
## Datapath and Controller

<img src="https://github.com/user-attachments/assets/f1dd961d-4020-4358-b685-f7bedb8098ae" width="50%" height="50%">

### Datapath: 
* This is the hardware responsible for performing all the required operations.
* It includes components such as the Arithmetic Logic Unit (ALU), registers, and internal buses. 
* The datapath executes the actual data processing tasks, performing computations and data transfers.

### Controller: 
This component manages the operations of the datapath by providing necessary instructions based on the executing program. 
It handles tasks such as switching, operation selection, and coordinating data movement between ALU components and other parts of the datapath.

### Communication Between Datapath and Controller
The interaction between the datapath and the controller involves two types of signals:

**Control Signals:**<br>
* These are sent from the controller to the datapath. They direct the datapath on what operations to perform, which operations to select, and how to move data between different components.<br>

**Status Signals:** 
* These are sent from the datapath back to the controller. Status signals provide feedback to the controller about the current state of the datapath. This information helps the controller make informed decisions about subsequent actions.

## Building Blocks in Processor Design:

The fundamental units work together to execute instructions, manage data flow, and control the operation of the processor.<br>
These building blocks can be broadly categorized into two types:
* Combinational elements 
* Sequential elements.

### Combinational Circuits:
A combinational circuit is an electronic circuit in which the output depends on the present combination of inputs. Combinational circuits are used in digital electronics, such as computers, to perform operations on data. Examples are all the gates, multiplexers, decoders, ALU, array multipliers, Half adder, Full Adder, Parallel binary adder, Subtractor.

<img src="https://github.com/user-attachments/assets/5cc5b9a0-db6c-4366-a29d-3b5c7fa7e616" width="50%" height="50%">

### Sequential Circuits:

Sequential circuits are digital circuits that store and use the previous state information to determine their next state. Sequential circuits depend on the current inputs as well as the prior state that is stored in memory components, in contrast to combinational circuits, which solely depend on the current input values to produce outputs. Examples are flip flops, counters, registers, register files, memories.

<img src="https://github.com/user-attachments/assets/b1e0a91e-3bb9-49cb-bdfb-a29174fd6bee" width="50%" height="50%">

### Clocked vs Unclocked Sequential Circuits:
**Synchronous(Clocked) circuits:**<br>
* Digital circuits that use clock signals to determine operation timing.
* State changes only on the rising or falling edge of the clock signal.
* Output determined by current inputs and previous state stored in flip-flops.
* Essential component in digital systems design.

![image](https://github.com/user-attachments/assets/579347f9-8ca7-4b1c-ae5e-d7ed1d751903)

A synchronous D flip-flop stores the data input (D) only when the clock signal (CLK) changes. This makes the output (Q) change in sync with the clock, 
providing stable and predictable operation. It is commonly used in digital systems for data storage, shift registers, and counters because it ensures data changes happen in a controlled way.

<img src="https://github.com/user-attachments/assets/9d451a60-24d0-4e93-8e61-e43901a9ff5f" width="40%" height="40%">

<img src="https://github.com/user-attachments/assets/6e02fc5c-d36f-4e31-987f-442ac4226f06" width="40%" height="40%">

**Asynchronous(Unclocked) circuits:**<br>

Asynchronous circuits, also known as un-clocked circuits, are digital circuits that do not depend on a clock signal to coordinate or synchronize the timing of their operations.

* An asynchronous D flip-flop can change its state anytime, not just with the clock signal. It has additional inputs like preset (PRE) and clear (CLR) to set or reset the output (Q) immediately.
* This is useful for instant responses, such as resetting a circuit, because it can change unpredictably, it requires careful design to avoid timing issues.

<img src="https://github.com/user-attachments/assets/fbec74a9-04c5-4cad-8ef3-5f55773d9f30" width="40%" height="40%">

<img src="https://github.com/user-attachments/assets/afaa7fad-7c95-44b7-b43b-9f811bfccea0" width="40%" height="40%">

### Clock and Timings 
Consider two flip flops connected in series. There is combinational logic between two flip flops, which is consisting of some delay. Ideally data is read by first flipflop at first positive edge, then transferred to second at second edge. Now depending upon what delay the combinational circuit have the output at the second edge is determined. So, depending upon the delay we can have faster clock or slower clock or given a clock we can have a constraint on combinational circuit delay. Therefore, this is the clock and timing relationship

![image](https://github.com/user-attachments/assets/6adadbbb-2bb9-46d2-bd66-ea29e73451ef)

<img src="https://github.com/user-attachments/assets/0bc1a0ca-cd59-41f0-94ca-18cf1bfafef1" width="40%" height="40%">


* D signal should be stable some time before active edge of the clock this time is called the set up time .
* D signal should be stable some time after active edge of the clock this time is called the hold time .
* If this requirement are violated it can take previous or next value this may lead to metastablity condition.

## Components in Processor Design:

![image](https://github.com/user-attachments/assets/20843bba-ef73-4124-874f-1146bd338694)


### Program Counter (PC):
* **Role:** The Program Counter keeps track of the address of the next instruction tobe executed.
* **Action:** It sends the address to the Instruction Memory.

### Instruction Memory:
* **Role:** This memory holds the instructions that the CPU needs to execute.
* **Action:** Once it receives the address from the Program Counter, it fetches the instruction stored at that address and sends it to the Register (Reg).

### Reg (Registers):
* **Role:** Registers are small storage locations within the CPU used to quickly access data and instructions.
* **Action:** It receives the instruction from the Instruction Memory. Depending on the instruction, it either sends data to the Arithmetic Logic Unit (ALU) or directly to the Data Memory.

### ALU (Arithmetic Logic Unit):
* **Role:** The ALU performs arithmetic and logical operations.
* **Action:** When it receives data from the Registers, it processes the data (e.g.,performs a calculation) and then sends the result back to the Registers.

### Data Memory:
* **Role:** This memory holds the data that the CPU needs to process or has processed.
* **Action:** Data can be sent to and from the Registers. For example, an instructionmight tell the CPU to load data from Data Memory to a Register or store data from a Register into Data Memory

![image](https://github.com/user-attachments/assets/ade129b4-14c3-4712-ba1d-a3c84c5904c9)
