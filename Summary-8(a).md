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