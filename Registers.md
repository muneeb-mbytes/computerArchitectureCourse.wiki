**RISC characteristics:**

* Less no.of addressing modes (either 1 or 2)
* Register addressing
* Memory addressing (load and store instructions)
* Fixed length instructions which helps in scheduling while pipelining
* Large no.of registers
* Itanium processor uses 128 registers
* Register to register operations
* Some processors use register to memory operations also
* In RISC instructions are simple so that they can be implemented directly with help of hardware

RISC-V has address space of 2^32 bytes for all memory accesses. Address space is circular,so that the byte at address 2^(32−1) is adjacent to the byte at address zero. Memory is byte-addressable.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/108125369/32d62953-f13e-4630-bdfd-2fb945660851)




### Each register is 32 bit wide.


### Register x0 is hardwired to 0.
x0 is used as target register when the result is to discarded or if 0 is required as the source.

 x1-x31 are general purpose registers.The 32bit integers they hold are interpreted,depending on the instruction that access the registers. (Examples:Boolean values,two’scomplement signed binary integer so run signed binary integers,stack pointer or return address).

RISC-V does not define a specific subroutine return address link register, but it does suggest that the standard software calling convention should use register x1 to store the return address on a call.

There is a Program Counter (PC) that holds the address of the current instruction. The PC cannot directly be written or read using load/store instructions.

**Register usage conventions**

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/108125369/6eb988a7-405e-4cc2-81a5-5fc357f1b582)
