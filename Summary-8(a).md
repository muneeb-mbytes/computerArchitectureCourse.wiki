## Register File

* A register file is a collection of registers which are used to store data temporarily during the execution of instructions.
* They hold operands, intermediate results, and control information.

![image](https://github.com/user-attachments/assets/78efd3e5-d70f-4d78-9812-0fe6a248d86c)

* For operations such as addition, subtraction, and similar functions, two operands are required from the register file, and the result must be stored back into the register file.
* The register file is essentially an array of flip-flops.
* This can be visualized as either a 2D array of flip-flops or a 1D array of registers, with each register being 32 bits in size.

**MIPS**

Inputs:
* Two 5-bit read register addresses
* One 5-bit write register address
* One 32-bit write data input

Outputs:
* Two 32-bit read data outputs
* It provides storage for 32 registers, each 32 bits in size, and can simultaneously read two 32-bit values and write one 32-bit value

**RISCV**

Inputs:
* Two 5-bit read register addresses (Read register 1 & 2) to specify registers for reading.
* One 5-bit write register address to specify the register for writing.
* One 64-bit write data input to supply the data to be written.

Outputs:
* Two 64-bit read data outputs (Read data 1 & 2) for the data read from the specified registers
* The register file continuously outputs the contents of the registers specified by the Read register inputs
* Writing to a register is controlled by the Regwrite control signal, which must be asserted at the clock edge for the write to occur
* All inputs related to writing must be valid at the clock 
edge
* An Arithmetic Logic Unit operates on the values read from the registers

## Program Memory

![image](https://github.com/user-attachments/assets/cc737626-45bd-42cd-832c-1f2f9184f93f)

* Program Memory is a special type of memory used in a computer system to store the instructions of a program
* This memory is read-only, meaning we can only retrieve instructions from it, not modify or write new instructions to it
* Although memories are typically sequential elements, program memory behaves like a combinational circuit in this context. This is because its contents are fixed and not altered, allowing it to respond instantly to input without changing state
* The program memory receives an address as an input and outputs the instruction stored at that address. This process is like how a combinational circuit works, providing an immediate response based on the input.
* Program memory stores the instructions for a program and provides these instructions based on the given address.

## Data Memory

![image](https://github.com/user-attachments/assets/5a7eb49f-f7c7-4299-8ae2-f1f5b089fe90)

Data Memory in a computer system is used for storing and retrieving data. It works with two types of instructions:

**1. Load Instruction:** This reads data from the memory and transfers it to the processor.

**2. Store Instruction:** This writes data from the processor into the memory

* Data memory uses a single address input for both reading (load) and writing (store) operations. This means that you specify the location in memory where data should be read from or written to
* Load and store operations cannot happen at the same time; only one can be performed at any given moment
* External inputs, or control signals, determine whether the operation will be a read (load) or a write (store). These signals specify the type of operation to be performed on the data memory

## Instruction Cycle

* A program residing in the memory unit of a computer consists of a sequence of instructions. 
* These instructions are executed by the processor by going through a cycle for each instruction.
* In a basic computer, each instruction cycle consists of the following phases:

![image](https://github.com/user-attachments/assets/017d7336-ffd6-4338-8f95-07ab34d732c1)

## Addressing Register File

![image](https://github.com/user-attachments/assets/862a398e-c927-4703-bbd0-2df082609474)

* In computer architecture, accessing and modifying the CPU's registers is known as addressing the register file.
* The CPU keeps data necessary for computation and instruction execution in registers, which are gathered into a register file. An outline of how addressing functions using the register file is provided below:

**Passing Operands to ALU, Incrementing PC:**

![image](https://github.com/user-attachments/assets/09968d30-d7c8-470a-b70c-0f9f2323d0d4)

**Function of the ALU:**

* The CPU's essential ALU (Arithmetic Logic Unit) carries out arithmetic (such as addition and subtraction) and logic (such as AND and OR) operations on data.

**Operands:** 
* The data values that the ALU employs in its operations are known as operands. Registers and memory are usually where these values are read from.

**Method:**

**Operand Fetching:** 
* The operands are held in which registers or memory locations, as indicated by the instruction. 
* These operands are retrieved from memory or the register file.

**ALU Input:**

* The ALU receives the operands that have been fetched. These operands are used by the ALU to carry out the designated operation (such as addition).

**Handling of Results:** 

* Depending on the Instruction, the result of an operation performed by the ALU is either transferred to memory or saved back into a register.

**Incrementing the PC:**

* Incrementing the PC involves updating the Program Counter to point to the address of the next instruction to ensure sequential execution.

![image](https://github.com/user-attachments/assets/0f760c42-b59f-4128-9c97-99b576b64c8a)

**Incrementing Process:**

**Sequential Execution:** After obtaining an instruction, the PC is usually incremented to point to the location of the next instruction in memory. This ensures that commands are executed in the appropriate 
sequence.

**Address calculation:** The increment procedure usually involves multiplying the current value on the PC by the size of the instruction (four bytes, for example). The PC is updated to 
the location of the next instruction by performing this.

**Branching:** When a branch or jump instruction alters the sequence of execution, the PC may be configured to a different address supplied by the instruction, overriding the customary increment.

**Adding Load and Store Instruction**

**Load Instruction:**

* Load instruction loads the data stored at a specific memory address specified by the instruction into a register.

Example: lw $t0, 4($s0) which means load the word (4 bytes) at the address stored in register $s0 plus 4 and store it in register $t0.
* The PC provides the address to the instruction memory, which fetches the lw instruction.
* The registers file is accessed to read the base address and prepare for writing the loaded data.
* The ALU calculates the effective address by adding the base and offset addresses.
* This address is sent to the data memory, which reads the data and sends it back.
* The data is finally written into the specified register, completing the lw instruction cycle.

**Store Instruction:**

* Store instruction stores the data at a specific memory address specified by the instruction.

Example: sw $t0, 4($s0), which means store the word (4 bytes) in register $t0 to the address stored in register $s0 plus 4.
* The PC provides the address to the instruction memory, which fetches the sw instruction.
* The registers file is accessed to read the base address (from Read register 1) and the data to be stored (from Read register 2).
* The ALU calculates the effective address by adding the base address and the offset (from Sign Extension).
* This address and the data from Read Data 2 are sent to the data memory.
* The data memory writes the data to the calculated address, completing the sw instruction cycle.


