## Building blocks in processor design.

Building blocks refer to the fundamental components or functional units that collectively enable the processing of instructions and data. These building blocks work together to execute instructions, manage data flow, and control the operation of the processor.

There are two types: 
 
1. combinational elements  
2. sequential elements.

## Circuits 

**Combinational circuits** have output function of a current input with zero delay ideally.

Examples are all the gates, multiplexers, decoders, ALU, array multipliers (collection of adders and other logics put together).

**Sequential circuits** are those circuits where the output function depends on the present state and the next state inputs and uses memory elements to store the information with the respective delays.

Examples include flip flops, counters, registers, register files, memories (register files and memories are extension of flip-flops in two dimensions.) etc. 



## Clocked vs Unclocked circuit:

Sequential circuits are categorized into two main types: synchronous (clocked) and asynchronous (unclocked). 

The main difference between the two is the timing of their signals:

### **1)Synchronous (clocked) circuits**

Digital circuits that use clock signals to determine the timing of their operations. 
They are commonly used in digital systems to implement timers, counters, and memory elements.

![image](https://github.com/Shreyast27/command/assets/126799964/96a4adff-53ff-4068-b9eb-8a0391b6ad37)


**Example of synchronous circuit:**

**_D flip flop_**

![image](https://github.com/Shreyast27/command/assets/126799964/10c29149-343e-45ae-9bc9-a0a95e22e431)

A D flip-flop stores one bit of data. It captures the input (D) at the rising or falling edge of the clock signal (CLK), 
synchronizing data with the clock. Widely used in digital systems for storage, synchronization, and sequential logic operations.

_**Timing diagram:**_

![image](https://github.com/Shreyast27/command/assets/126799964/b5b77958-7652-466b-a018-fba7d254ed6d)



### **2)Asynchronous (unclocked) circuits**

Asynchronous circuits, also known as unclocked circuits, are digital circuits that do not depend on a clock signal to 
coordinate or synchronize the timing of their operations. 


**Example of Asynchronous circuit :**

_**SR latch:**_

![image](https://github.com/Shreyast27/command/assets/126799964/56197eb0-399d-473c-9816-de6d6a2d8d20)

One of the simplest examples of an asynchronous circuit is the SR latch. An SR latch is a fundamental building block in digital electronics, often used for memory storage or basic control applications. It consists of two cross-coupled NAND gates or NOR gates, forming a feedback loop that allows the circuit to latch into one of two stable states: SET (S = 1, R = 0) or RESET (S = 0, R = 1). When both inputs are set to 0 (S = 0, R = 0), the circuit maintains its current state. Asynchronous here implies that the transition between states can occur at any time, depending solely on the input signals, without the need for a clock signal to coordinate the timing of operations.



_**Timing diagram:**_

![image](https://github.com/Shreyast27/command/assets/126799964/a9c6dc43-2900-4db5-ad37-1a70276e84b6)











## Edge triggerred 
[clocked state elements](https://github.com/muneeb-mbytes/computerArchitectureCourse/wiki/Clocked-State-Elements)



## Clock and Timings
sdgsgg