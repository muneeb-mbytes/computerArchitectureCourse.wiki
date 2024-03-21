Next one is the ALU group. 
The signals involved include 'opc,' which is a 2-bit signal derived from the opcode. 
The ALU receives a 3-bit signal after considering opc and the function bits. 
Additionally, we have control signals for the multiplexer: Asrc 1, Asrc2, and the signal governing the writing process into the result register (ReW).

So a micro operation which we saw earlier is appearing here also because doing PC gets
PC plus 4 influences the PC group of signals as well as the ALU group of signals.

Asrc1 offers a selection between PC and A, while Asrc2 provides a choice between B, 4, and the offset for load/store or the offset for branch operations.
