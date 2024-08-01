## Register File

![image](https://github.com/user-attachments/assets/78efd3e5-d70f-4d78-9812-0fe6a248d86c)

* For operations such as addition, subtraction, and similar functions, two operands are required from the register file, and the result must be stored back into the register file.
* The register file is essentially an array of flip-flops.
* This can be visualized as either a 2D array of flip-flops or a 1D array of registers, with each register being 32 bits in size.

* It supports the following:

**Input:**
* Two Read Registers, each 5 bits
* One Write Register, 5 bits
* One Write Data, 32 bits

**Output:**
* Two Read Data values, each 32 bits

