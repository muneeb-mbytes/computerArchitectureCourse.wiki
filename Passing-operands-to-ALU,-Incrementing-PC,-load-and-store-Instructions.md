### Passing Operands to ALU:

![passing_operands_ALU drawio](https://github.com/Prasthuthi/RISC-V/assets/126679863/76301e74-e88d-492c-b1c6-22e3e29b8981)

**Instruction Execution Cycle:**

The cycle involves fetching instructions from memory, decoding them, executing them, and storing results back in memory or registers.

**ALU Operations:**

Two inputs (operands) are sent to the Arithmetic Logic Unit (ALU) for processing, resulting in an output.
The ALU performs operations based on instructions, which are determined by opcode (bits 26 to 31) and function fields (bits 0 to 5).

**Register File:**

Outputs from the ALU are stored back into the register file.
The register file has read and write ports. The output of the ALU goes back to the appropriate write port.
The destination address (bits 11 to 15) specifies where the result should be written in the register file.


**Incrementing PC:**

PC (Program Counter) holds the address of the next instruction.
After each instruction, PC needs to be updated to point to the next instruction.
Incrementing PC typically involves adding a fixed value (e.g., 4) to its contents.

**Clock Edge Triggering:**

Transitions in the state of the register file are edge-triggered by the clock.
At the edge of each clock cycle, new values are either read from or written to the register file.

**Sequential Execution:**

Instructions are executed sequentially, with the result of one instruction becoming input for the next.
The cycle repeats for each instruction, ensuring the orderly execution of the program.

### Incrementing PC:

![incrementing_pc drawio](https://github.com/Prasthuthi/RISC-V/assets/126679863/78ceaa57-afc4-4f77-b1dd-79a6cdea4293)

**Single-Cycle Instruction Execution:**

In this design, each instruction is executed within a single clock cycle.
The instruction fetch, decode, execute, and store phases all occur within this one cycle.

**Adder for PC Increment:**

An adder is used to increment the Program Counter (PC) by a fixed value (in this case, 4).
The incremented value is then fed back into the PC, preparing it for the next instruction fetch.

**Clock Cycle Timing:**

Time is measured in terms of clock cycles rather than in nanoseconds.
At each clock cycle, the processor performs one complete instruction execution.

**Instruction Completion and PC Update:**

At time t, the current instruction completes execution, storing its result in the register file.
Simultaneously, the PC is updated with the address of the next instruction, ready for the next cycle.

**Sequential Execution:**

Instructions are executed sequentially, one after another, without any overlap in their execution phases.
Each instruction is completed before the next one begins, maintaining the order of instruction execution.

**CPI (Cycles Per Instruction):**

In this design, the CPI is 1, meaning that each instruction takes exactly one clock cycle to execute.
Unlike designs with higher CPI values, where instructions may take multiple cycles to execute, this design aims for simplicity and efficiency by completing instructions in a single cycle.

### Load and Store Instructions:

This instruction has I format:

![i_format drawio](https://github.com/Prasthuthi/RISC-V/assets/126679863/e2b2a231-85ef-4bc5-b8e6-c55a7920f087)

The op field is used to identify the type of instruction.

• The rs field is the source register.

• The rt field is either the source or destination register, depending on the instruction.

• The immed field is zero-extended if it is a logical operation. Otherwise, it is signextended.

**Load Instruction:**

In a load instruction, data is retrieved from memory and stored in a register specified by the instruction.
The calculated memory address is used to fetch data from memory. 

> lw $rt, immed($rs)

**Store Instruction:**
 
In a store instruction, data from a register specified by the instruction is stored in memory.
The calculated memory address is used to determine where the data should be stored in memory.

> sw $rt, immed($rs)

> **Example**: lw $s0, 24($t3)

* The memory address is computed by sign-extending the 16-bit immediate to 32-bits,
which is added to the contents of $rs.

* In **lw**, $rt represents the register that will be assigned the memory value. In **sw**, $rt
represents the register whose value will be stored in memory.







