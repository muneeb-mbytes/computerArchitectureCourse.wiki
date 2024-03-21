## ALU group

The signals involved include **'opc'** which is a 2-bit signal derived from the opcode. 

The ALU receives a 3-bit signal after considering opc and the function bits. 

Additionally, we have control signals for the multiplexer: Asrc 1, Asrc2, and the signal governing the writing process into the result register (ReW).

So a micro operation which we saw earlier is appearing here also because doing PC gets

PC plus 4 influences the PC group of signals as well as the ALU group of signals.

Asrc1 offers a selection between PC and A, while Asrc2 provides a choice between B, 4, and the offset for load/store or the offset for branch operations.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/4cedce25-7dfd-4624-8e2a-d090841f0d25)

A**src1 has 2 possibilities:**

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


