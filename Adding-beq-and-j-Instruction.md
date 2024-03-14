# format of beq instruction,adding beq- srikala





## Adding "j" instruction

Recall that the jump instruction j has the following format. This gives 26 bits to say where we are jumping to.
![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/118187955/a9f85ee0-7cce-445e-b04b-3bcd2fc4a771)
* We have 6 bits for the opcode.
* We have 26 bits for the target address.

We do not have enough space in the instruction to specify a full target address. Since it is not a full 32-bit address we need to retain some bits of PC as it is. Branching solves this problem by specifying an offset in words. 
* Take the 26-bit target address field of the instruction, left-shift by two to get 28 (instructions are word-aligned).
* Pick 4 bits from PC+4 (namely, bits 28-31).
* concatenate 4 bits and 28 bits together to form a jump address which is a 32-bit value and this will go back to the program counters.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/118187955/87167c03-7e74-4977-93d1-e6b3976d48d8)

