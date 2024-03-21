## ALU group

The signals involved include **'opc'** which is a 2-bit signal derived from the opcode. 

The ALU receives a 3-bit signal after considering opc and the function bits. 

Additionally, we have control signals for the multiplexer: Asrc 1, Asrc2, and the signal governing the writing process into the result register (ReW).

So a micro operation which we saw earlier is appearing here also because doing PC gets PC plus 4 influences the PC group of signals as well as the ALU group of signals.

Asrc1 offers a selection between PC and A, while Asrc2 provides a choice between B, 4, and the offset for load/store or the offset for branch operations.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/4cedce25-7dfd-4624-8e2a-d090841f0d25)

**Asrc1 has 2 possibilities:**

* 0 -> for PC

* 1 -> A

**Asrc2 has 4 possibilities:**

* 0 -> B

* 1 -> Store

* 2 -> load store offset

* 3 -> branch offset

**ReW indicates whether we are writing into Res or not.**

* 0 -> not writing into ReW

* 1 -> writing into ReW

**opc has 3 possibilities**

* 0 -> ALU controller ensures that ALU performs addition

* 1 -> Performs subtraction unconditionally

* 2 -> We look at function bits

The last case is the default case where there are don’t care terms where it does not matter what ALU does as long as the result is not written anywhere so we ensure that ReW is 0 and ALU may do Some operation which is considered as don’t care.

These micro operations can be represented as follows:
PC increment, arithmetic, memory address, PC address, branch and no operation.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/8d913544-93ed-4a6a-8c86-21f7313ea659)

So all these micro operations have been put into appropriate states. Also, these states could be numbered: cs0 to cs9.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/862f56bd-0720-4c85-ae6b-c3dfc0e16191)


## Relationship Between Control states and Control signals

![sig drawio](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126649753/09934994-1053-4418-b677-9db48db6288f)

•	PC group ,MEM group, RF group, ALU group are the micro operations.

•	cs0,cs1,cs2………………..cs9 are the control states.

•	Cs0 performs following operations from each group.

•	PC inc-PC increment in PC group.

•	Fetch- fetching data from the Memory group.

•	Nop-No operation in RF group.

•	PC inc- PC increment in ALU group.

•	In cs1 fetching the operands and calculating branch address.

•	In cs2 state we are performing arithmetic operation.

•	In cs3 the result value gets written in to the register file.

•	Wherever we are not performing any operation that field is kept as nop.
   
•	cs4 is the common state for load and store. Memory address is calculated in this state.

•	By writing in to the memory group, cs5 completes the store operation.

•	cs6 performs memory read operation. 

•	cs7 state performs the transfer of data from memory to register file.

•	cs8 performs the branch operations In ALU group for comparison and PC group to change the state of pc.

•	cs9 complete the jump instructions.

•	All operations which perform in each state are the control signals, which go from controller to the data path.

## Control state transitions

![ctste transitions drawio](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126649753/4174ee6f-1c90-4b98-b999-5b7a539018f9)

•	For each state there is a next state. The next state is different depending upon the opcode value.

•	From state cs0 it goes to cs1.

•	R-class goes through cs0, cs1, cs3 and black to cs0.

•	Store instruction starts with cs0 and go through cs1, cs4, cs5 and back to cs0.  

•	Load instruction goes through cs0, cs1, cs4,cs6,cs7and then cs0.

•	Branch instruction goes through cs0,cs1 and cs8.

•	Jump instruction goes through cs0,cs1,cs9 and back to cs0.







