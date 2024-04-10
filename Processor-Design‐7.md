# New control states

![new control state](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/118187955/888952c5-b87c-4c1c-92f0-f8a304b299ca)

The way we handle arithmetic overflow in CS10 is by setting the cause to 1 and using EPC to obtain the value of PC-4. The new value of PC is c followed by seven zeros. The cause register receives a different value, but other than that, Cs11 is the same. We must set values for the control inputs in order for this to occur.

Asrc1 is equal to zero which will select PC as the first operand, Asrc2 is equal to 01 will select 4 as the second operand and OPC is equal 01 which will perform subtraction. The result will load into exception registers. While writing into the PC, PWu(unconditional write) which will become 1 and PWc(conditional write) will become 0. The source is 11, which means new input to the multiplexer get selected and that value will get transferred to PC. 

# Exception handling in MIPS

* Exceptions and interrupts are unexpected events that disrupt the normal flow of instruction execution. An exception is an unexpected event from within the processor. An interrupt is an unexpected event from outside the processor. 

There are three events that will trigger an exception :
1. Arithmetic overflow occurs during the execution of an add, addi, or sub instruction. If the result of the computation is too large or too small to hold in the result register, the Overflow output of the ALU will become high during the execute state. This event triggers an exception.
2. Undefined instruction occurs when an unknown instruction is fetched. This exception is caused by an instruction in the IR that has an unknown opcode or an R-type instruction that has an unknown function code.
3. System call occurs when the processor executes a syscall instruction. Syscall instructions are used to implement operating system services(functions). 

When an exception occurs, the processor will perform the following actions: 
* move the current PC into another register, call the EPC
* record the reason for the exception in the Cause register
* automatically disable further interrupts or execptions from occuring, by left-shifting the Status register
* change control (jump) to a hardwired exception handler address

To return from a handler, the processor may perform the following actions:
* move the contents of the EPC register to the PC.
* re-enable interrupts and exceptions, by right-shifting the Status register



# Status Register

The status register is a hardware register that contains information about the state of the processor. Individual bits are implicitly or explicitly read and/or written by the machine code instructions executing on the processor.

![status_register drawio](https://github.com/Prasthuthi/RISC-V/assets/126679863/42e77efc-992d-42c6-9c38-f0fde9e4d978)

### Interrupt Masking:

Bits 8 to 15 of the status register are used as interrupt masks. Each bit corresponds to a different type of interrupt. This allows specific interrupts to be enabled or disabled individually.

### Mode and Enable Bits:

* The status register has six bits for mode and enable/disable information.

* Each set of two bits represents a specific mode and its enable/disable state:
    
     * Bit 0 and Bit 1: Current mode and enable/disable status.

     * Bit 2 and Bit 3: Previous mode and enable/disable status.

     * Bit 4 and Bit 5: Mode and enable/disable status before the previous state.

### Mode Information:

The mode bits (0, 2, and 4) indicate whether the processor is in kernel mode, user mode, or another mode (perhaps privilege or normal mode).

### Stack-Like Behavior:

* These six bits effectively form a stack with a depth of three. As exceptions or interrupts occur, the stack is pushed down to store the current state.

* When returning from an exception or interrupt, the processor can retrieve the mode and enable/disable status from the stack to resume execution correctly.

### Handling Exceptions:

When an exception occurs, the status register's stack is used to save the current state, including mode and interrupt enable/disable status.
Upon returning from the exception, the processor can restore the previous mode and interrupt settings from the stack.

# Cause Register

Cause register provides essential information about the type of exception or interrupt that has occurred, allowing the operating system to respond appropriately and ensure the system's stability and reliability.

![cause_register drawio](https://github.com/Prasthuthi/RISC-V/assets/126679863/a354c15a-7ea5-4245-a4bb-ca0661c75169)


### Exception Code:

* The Cause register contains an exception code that indicates the type of exception that occurred.

* Some of the mentioned exceptions include:
    * Overflow: Indicates an arithmetic overflow condition.

    * Undefined Instruction: Occurs when the processor encounters an instruction that it doesn't recognize or support.

    * Syscall: Represents a system call instruction, used for invoking OS services.

    * External Interrupt (IST): Indicates an interrupt triggered by an external device or hardware.

    * Memory Errors: These could include exceptions related to memory access violations or errors.

### Pending Interrupts:

* The Cause register may also include information about pending interrupts.

* Pending interrupts are interrupts that have occurred but have not yet been serviced by the processor.

### Complexity of Interrupt System:

* The overall interrupt system can be quite complex, with various types of exceptions and interrupts to handle.

* Operating system interrupt routines are typically responsible for handling these events, rather than the user directly writing these routines.

### Operating System Responsiveness:

* Operating system developers must carefully define responses to various events, including exceptions and interrupts.

* These responses are critical for maintaining system stability, handling errors, and ensuring proper operation of the system.