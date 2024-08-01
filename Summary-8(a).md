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
* Example: lw $t0, 4($s0) which means load the word (4 bytes) at the address stored in register $s0 plus 4 and store it in register $t0.
* The PC provides the address to the instruction memory, which fetches the lw instruction.
* The registers file is accessed to read the base address and prepare for writing the loaded data.
* The ALU calculates the effective address by adding the base and offset addresses.
* This address is sent to the data memory, which reads the data and sends it back.
* The data is finally written into the specified register, completing the lw instruction cycle.

**Store Instruction:**

* Store instruction stores the data at a specific memory address specified by the instruction.
* Example: sw $t0, 4($s0), which means store the word (4 bytes) in register $t0 to the address stored in register $s0 plus 4.
* The PC provides the address to the instruction memory, which fetches the sw instruction.
* The registers file is accessed to read the base address (from Read register 1) and the data to be stored (from Read register 2).
* The ALU calculates the effective address by adding the base address and the offset (from Sign Extension).
* This address and the data from Read Data 2 are sent to the data memory.
* The data memory writes the data to the calculated address, completing the sw instruction cycle.

**Adding beq and j instruction:**
Format of “beq” instruction: I-format:

![image](https://github.com/user-attachments/assets/227b3408-bbcb-47c6-900d-4f37859138bd)

* The branch instruction uses an I-format opcode like load/store instructions. It compares two registers, rs and rt, and adds a word offset to the PC. 
* Normally, PC + 4 is used to keep things consistent. Instead of sending PC + 4 back directly to the PC, we can add an offset to it, 
allowing for more flexible branching.

**Adding “j” instruction:**

* The instruction has a 6-bit opcode and a 26-bit target address
* We can't specify a full 32-bit address, so we retain some bits from the PC
* Branching uses an offset in words
* Left-shift the 26-bit target address by 2 to make 28 bits
* Take the top 4 bits from PC+4 (bits 28-31)
* Combine these 4 bits with the 28-bit target address
* This forms a 32-bit jump address
* The program counter uses this 32-bit jump address

## Datapath and Control 

**Datapath:**
The datapath in a computer system is the part that handles the actual movement and processing of data. A data path is a collection of functional units such as arithmetic logic units or multipliers that perform data processing operations, registers, and buses. Along
with the control unit, it composes the central processing unit (CPU).

**Control Signal:**
Control is the hardware that tells the datapath what to do, in terms of switching, operation selection, data movement between ALU components, etc.

![image](https://github.com/user-attachments/assets/0c23f1b8-58db-4c65-8f5a-715096ebc8fc)

* The Program Counter (PC) provides an address to the Instruction Memory to fetch the current instruction.
* The instruction is decoded to determine the necessary actions.
* Data is fetched from registers or extended from immediate values within the instruction.
* A control signal called "Rdsd" selects the destination register, choosing the address from two possible parts of the instruction.
* The Register File receives a control signal (RW) to decide whether it should write data, as not all instructions require writing. Only specific instructions, such as the first five and the load instruction, write data.
* The ALU source control signal determines whether the ALU is used for address calculations or regular operations.
* The ALU's status output 'z' indicates whether two values are equal, which is useful for instructions like beq (branch if equal). This status aids in control decisions.
* The ALU uses a control signal called “op" to determine the operation it should perform, such as arithmetic or logical functions.
* The result from the ALU can be stored in registers or Data Memory.
* For instructions that change the program flow, such as branches or jumps, the next PC address is calculated based on the current instruction and specific conditions.

**Control Inputs For Different Instructions**

**1. Branch-if-equal Instruction Type**

![image](https://github.com/user-attachments/assets/871dd944-d956-46a6-bd49-c4ec29f7cca6)

* Branching is a mechanism to alter the normal sequential execution of instructions.
* A branch instruction causes a jump to a different part of the code.
* The Program Counter (PC) holds the address of the next instruction to be executed.
* Branch-if-Equal (BEQ) is a type of branch instruction.
* It checks if two values are equal.
* If the condition is true (values are equal), the program jumps to a specified address.
* If the condition is false (values are not equal), the program continues to the next instruction.
* The offset to the jump target is typically encoded within the instruction itself.
* The PC is modified by adding the offset to determine the new address.
* Control logic determines whether to take the branch based on the comparison result.

**2. R Instruction Type** 

![image](https://github.com/user-attachments/assets/92b70621-4c49-4fc6-b065-1830cb767be8)

R-type instruction "add x1, x2, x3" involves four key steps:
* Instruction Fetch and PC Incrementation:
* Processor retrieves the instruction from memory.
* Program Counter (PC) holds the address of the next instruction and is incremented after the fetch.

 **Register Read:** 
* Values of source registers (x2, x3) are read from the register file. 
* Main control unit generates control signals for reading the registers.

**ALU Operation:**
* ALU performs addition on the values from registers x2 and x3.
* Control signals specify the ALU operation.

**Register Write:**
* Result of the addition is written to the destination register (x1).
* Control unit generates signals for the write operation.
* Each step occurs within a single clock cycle, allowing efficient pipelined instruction processing, characteristic of RISC architectures.

**Load Instruction Type**

![image](https://github.com/user-attachments/assets/b8ab632b-ca0e-4a46-8377-b6d75b311878)

Load Instruction Type "ld x1, offset(x2)" involves four key steps:
* Instruction Fetch and PC Incrementation:
* Instruction fetched from memory using the Program Counter (PC).
* PC incremented to prepare for the next instruction.

 **Register Read:**
* Value of base register (x2) read from the register file.
* Control signals generated for reading the register.

 **ALU Computation:**
* ALU calculates the effective memory address by adding the sign-extended 12-bit offset to the value from register x2.
* Sign extension ensures correct interpretation of the offset as a signed value.

 **Memory Access:**
* Processor accesses data memory using the effective memory address.
* Control signals activate the memory read operation.

 **Register Write:**
* Data from memory written into the destination register (x1).
* Control signals generated for the write operation.
