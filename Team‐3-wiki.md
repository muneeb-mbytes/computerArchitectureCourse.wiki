# Welcome to the RISC-V_Processor wiki!


Design of a RISC V based processor to implement the below operations : 
1. Addition
2. Subtraction
3. Logical operations (OR, AND, XOR etc)
4. Comparision


# RISC V PROCESSOR



<img width="1000" alt="Screenshot 2024-03-22 100125" src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126808524/e5bf7712-90ff-4f56-a020-96e406dbc2d9">






















## PROCESSOR.v

It is the top module of RISC 5 processor 
Here  Instantiating the CONTROL ,DATAPATH, IFU module is done
















## IFU.v:(Instruction fetch unit)



<img width="290" alt="Screenshot 2024-03-21 202728" src="https://github.com/sumanthbs17/RISC-V_Processor/assets/126808524/99b8a0a2-907a-4bee-9c74-977142cda8d3">


* The instruction fetch unit has clock and reset pins as input and 32-bit instruction code as output.
* Internally the block has Instruction Memory, Program Counter(P.C) and an adder to increment counter by 4, on every positive clock edge.
                

## Instruction Memory:

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/0f42d357-07ae-449e-899e-b4eb76a552c2)

**It has 2 inputs** 

* 32-bit Program Counter (PC)

* Reset

**Output**
 
* 32-bit instruction code

It also has a Byte addressable memory with 32 locations used to assign to the instruction code

**If reset = 1 => memory is initialized to a 32-bit value**

For each of the operation (like add, sub etc.) we have to set the opcode and function bits

**Setting 32-bit instruction: add t1, s0,s1 => 0x00940333**
           
         
            Memory [3] = 8'h00;
            Memory [2] = 8'h94;
            Memory [1] = 8'h03;
            Memory [0] = 8'h33;   
         


This Memory will hold the 32-bit instruction values of all the operation.
If we decode the above initialization which is in hexadecimal format to binary we will get the corresponding field values 

            Memory [3] = 8'h00    = 8'b0000_0000
            Memory [2] = 8'h94    = 8'b1001_0100
            Memory [1] = 8'h03    = 8'b0000_0011
            Memory [0] = 8'h33    = 8'b0011_0011



**R-format:**



![Untitled Diagram drawio](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/6dbfb9fa-585c-45a0-aaa5-9e2ba566678e)

 ![states_signals-Page-9 drawio (1)](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126649753/04a20245-2770-4ad3-9a1d-9bead0d189c0)


If reset = 0 => based on PC value, 32-bit instruction code is output


## Register File:


![image](https://github.com/Soujanyasalonkar/svv_codes/assets/109354926/7f70a0d4-c891-4953-a394-5bf7621e0d05)

It can read 2 registers and write to one register
This register file has total 32 registers each of 32-bit size
5-bits are used to specify the register numbers that needs to be read or written

**Inputs:**

* 5-bit read reg1

* 5-bit read reg2

* 5-bit write reg

* 32-bit write data

* 1 bit regwite

* 1-bit clock

* 1-bit reset


**Output:**

* 32-bit read data1

* 32-bit read data2


In addition, it has 32 memory location each of 32-bit wide

**Register Read:**

* Register file always outputs the contents of the register corresponding to read register numbers specified. 

* Reading a register is not dependent on any other signals.

**Register Write:**

* Register writes are controlled by a control signal RegWrite.  

* Additionally, the register file has a clock signal. 

* The write should happen if RegWrite signal is made 1 and if there is positive edge of clock.

* When reset is triggered reg memory is initialized with some value.



## ALU.v

<img width="463" alt="Screenshot 2024-03-21 202807" src="https://github.com/sumanthbs17/RISC-V_Processor/assets/126808524/5f390cd1-1784-452e-a082-16f4cbc91f68">

 * ALU module takes two operands of size 32-bits each and a 4-bit ALU_control as input.

 * Operation is performed on the basis of ALU_control value.

         000 Add(A+B)

         001 Subtract (A-B)

         010 Bitwise-AND

         011 Bitwise-OR

         101 comparision

         100 Bitwise-XOR


* output is 32-bit ALU_result.

        
* If the ALU_result is zero, a ZERO FLAG is set.







## CONTROL.v


<img width="494" alt="Screenshot 2024-03-21 202858" src="https://github.com/sumanthbs17/RISC-V_Processor/assets/126808524/8f8c4510-5bfe-469e-9703-2e8aca722147">



Here we are designing a control module for the processor using Verilog. It takes opcode, funct3, and funct7 inputs and produces ALU control signals and a register write control signal as outputs.
Where 
Alu_control : This output port provides a 3-bit control signal to the ALU 
Regwrite_control : This output port indicates whether the instruction being executed requires writing to a register i.e ‘1’ for write , ’0’ for no write


We are executing whenever any of the input changes and, 
If the opcode is equal to 7’b0110011 then  regwrite_control is set to 1 , indicating that the result of the operation should be written back to register


Depending upon values of funct3 and funct7 function codes, we are setting the alu_control signal to perform different operations like ADD, SUB, OR, AND, XOR, Comp.
















## DATAPATH.v
*  Instantiating the register file , ALU module




## Testbench.sv file

* This is the testbench code for ALU Processor.

* Firstly will initialize the Processor name say here it is "PROCESSOR.v", then inside the module clock, reset are declared as reg and zero as flag variable declared as wire.

* Instantiating the processor where all the input, output, reg, wire are specified.

* Next the simulation data are dumped,reset is set for 1 initially , later to 0.

*  Clock is initialized to zero, then generation of clock where for every 20 time units clock is inverted.

* Then  termination of the simulation takes place, so, after 300 time units have passed, the simulation will end.

 


### github code link:

https://github.com/sumanthbs17/RISC-V_Processor

### EDA Playground link

https://edaplayground.com/x/DHHP


## output waveform 
<img width="782" alt="Screenshot 2024-03-21 235938" src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126808524/ec8163a2-8254-4f56-b7f3-ec209cc8f7b5">


### addition
<img width="500" alt="Screenshot 2024-03-21 210036" src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126808524/410ae049-b80e-4a4e-8cd9-e7a0f12368cf">

* adding 8 and 9 , getting result as 17.

###  Subtraction

<img width="500" alt="Screenshot 2024-03-21 210409" src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126808524/2f6662b5-041f-42bb-ad66-4ff965632c55">

* Subtraction 25 with 24 , getting result as 1.

### XOR Operation
<img width="590" alt="Screenshot 2024-03-21 232213" src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126808524/61fe68a6-1cb5-4549-b816-8f3fbdc170b1">

XOR of 100010, 100011 is 1

### OR Operation

<img width="440" alt="Screenshot 2024-03-21 233152" src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126808524/26809964-fdd2-44ab-8b49-e3d40b7b3330">

OR of 10100, 10101 is 10101

### And Operation

<img width="718" alt="Screenshot 2024-03-21 231322" src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126808524/09cc1eb6-733b-4c9f-8836-e56765f95da7">

AND of 10100, 10101 is 10100

### Comparision Operation

<img width="791" alt="Screenshot 2024-03-21 234720" src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126808524/527aac11-03ab-4ff3-adb5-0d09ead015b9">

comparing 38 and 39, 

38 is lesser than 39























