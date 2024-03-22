# Control signals


![_of Datapath2](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126596915/fd994824-f5fb-4f1d-a92a-613c219fc01b)


* Control signals for first multiplexer is Rdsd or Register File Destination. It will select the destination address in the register file which comes from ins[20:16] or ins[25:21].
* Then register file needs a control signal (RW)to tell it whether it has to write or not. Since not all of the instructions write into register file but only first five instructions write and load instruction; these six instructions out of the nine write into the register file hence it has to be made 0 or 1 accordingly.
*ALU source (A source) is the control signal for next multiplexer and it will distinguish whether ALU is being used for address calculation or for normal arithmetic logical operations. 

* ALU requires 3 bits to control it. The third bit is 'op' control signal which is for operation.
* Status output from ALU which is labeled as 'z' standing for 0, is a comparison of the two operands from the point of view beq instruction. Comparison was done by doing subtraction and checking of the result is 0 . This is status and others are control.
* Data memory (DM) requires control for read or write.MR stands for memory read, MW stands for memory write. Memory does only one operation at a time, either read or write. 
* Next multiplexer here distinguishes between what goes to register file whether it is from memory or from ALU so memory to register file M2R. 
* Other signals and 'P source' or PC source and 'jump' instruction.


# Datapath and control 


![1](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126596915/870fe0b2-2d84-46ba-a4dd-086edfe913ed)


* The control signals require some circuit which will produce the inputs and outputs.
* The job of controller is based on instruction we are executing to produce the appropriate control signals.
