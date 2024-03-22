## Multi-cycle data path

<img width="638" height="300" alt="r -type" src="https://github.com/Rakesh2916728272727/computer-/assets/115996964/ffaf30a6-8967-43e2-8ddc-319bbf9f13f4">



The data path includes key resources like memory, register file, and ALU, which are utilized to maximize utilization and store intermediate results in registers for maximum utilization of resources.

 For example,  Instructions are stored in the instruction register (IR) when they are brought out of memory (Mem), while data is stored in the data register (DR) when it is read out.

 Similarly, operands from register file(RF) are brought out into registers A and B, and the results of ALU operation are kept in register called Res. The task now requires the control of all these components.

 Each register has a signal indicating when to write something into it, as all registers may not change their states in every cycle.

The multiplexer and ALU register file and memory are controlled, but new components like registers may alter the size or organization of the multiplexer.

### Cycle-by-Cycle Breakdown of R-Type Instruction Execution

![r cy drawio](https://github.com/Rakesh2916728272727/computer-/assets/115996964/b3515f6f-2893-46f4-9e75-0b8dfc4b5b9c)


* The first cycle involves utilizing memory to retrieve the instruction and update the program counter.

* In the next cycle, operands from the register file are read and brought into A and B. The addresses of the register file are provided by the instruction, with relevant fields being bit 21-25 for the second operand and bit 16-20 for the second operand. Both operations are done simultaneously within clock cycle number two.

* The next instruction clock cycle will see the actual operation performed by the ALU, as described in a generic sense as A op B, guided by the function field of the instruction IR[5-0]. 

* The final cycle involves transferring the result to the register file, using the address from bits 11 to 15, which corresponds to the destination register.

### Cycle-by-Cycle Breakdown of SW Instruction Execution

<img width="398" alt="r -type" src="https://github.com/Rakesh2916728272727/computer-/assets/115996964/b2fb951b-1240-4847-adb7-1db624cc5e29">


* The first cycle involves utilizing memory to retrieve the instruction and update the program counter.

*  The second cycle involves accessing two registers, one for address calculation and the other for writing values into memory, bringing the values into A and B.
* In the next cycle , the address is calculated by adding the offset from bit 0 to 15 of the instruction with sign extension to A, temporarily stored in a register called result.
* In the final cycle, memory is accessed using Res' contents as an address, and the data to be written into memory is B, and memory write is performed.

### Cycle-by-Cycle Breakdown of LW Instruction Execution

![LW12 drawio](https://github.com/Rakesh2916728272727/computer-/assets/115996964/e113779e-7b49-4639-ba51-46683b7ba50e)

* The first cycle involves utilizing memory to retrieve the instruction and update the program counter.
* The second cycle involves reading one register from the register file, accessing only A, as the second address corresponds to the destination.
* In the next cycle, the address is calculated by adding the offset from bit 0 to 15 of the instruction with sign extension to A, temporarily stored in the result(Res) register.
* In the fourth cycle memory access is performed. The data is read from memory address is carried in Res and the data which is read is brought into DR.
* The DR value is stored in the register file during the final cycle, with the address originating from the RD.

### Cycle-by-Cycle Breakdown of BEQ Instruction Execution

![LW TY](https://github.com/Rakesh2916728272727/computer-/assets/115996964/63aba14a-ddb4-4cd4-aa51-701a354041fe)

* The first cycle involves utilizing memory to retrieve the instruction and update the program counter

* The second cycle compares operands A and B, keeping the result ready for the target address. The ALU is free in this cycle, so it's used for comparison in the next cycle. The address of sx(IR{15-11}) is calculated but not immediately transferred to the PC. The condition is yet to be checked, and after checking, the address is either transferred or not transferred.

* In last cycle , the ALU compares operands A and B from the register file, and if the condition is met, the new address is transferred to the PC.


### Cycle-by-Cycle Breakdown of J Instruction Execution

<img width="288" alt="J" src="https://github.com/Rakesh2916728272727/computer-/assets/115996964/9ce1cf46-fbae-4799-be07-2886da4821ca">


* The first cycle involves utilizing memory to retrieve the instruction and update the program counter.

* In the second cycle, the address of the next instruction is composed by concatenating bits from PC and IR with a two-bit shift, then transferred to PC.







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

* 0 -> not writing into Res

* 1 -> writing into Res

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


## Multicycle Operations and Control Signals - PC Group


![EIGHT](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109358747/b4d9b932-8a06-479f-970f-e24e6e9b21a0)



## Multicycle Operations and Control Signals - Mem Group


![ONE](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109358747/80e05b45-f562-4b3d-bff0-efb7d6d9efb0)


![TWO](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109358747/304a37a6-fd28-4c05-8257-e89561c9e680)


![THREE](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109358747/2183640c-9e79-40b4-864f-4115161b91cb)


![FOUR](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109358747/73437b37-fc0e-4d30-90ef-d76cbdbccb0f)


![FIVE](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109358747/9758f6f3-2e4f-4c79-a55b-adacb5769070)


![SEVEN](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109358747/c6814ce8-8919-4970-b074-25c44d552ed7)


<img width="638" height="300" alt="r -type" src="https://github.com/Rakesh2916728272727/computer-/assets/115996964/ffaf30a6-8967-43e2-8ddc-319bbf9f13f4">















