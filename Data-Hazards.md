## WHAT IS DATA HAZARD
* Data hazards occur when instructions depend on the results of previous instructions, but those results have not yet been computed.
* These hazards arise when different instructions use the same storage location and must appear as if they execute in sequential order.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126143349/fe97ee9d-5c58-4c8d-9a7a-6069a794cfb8)



### EXAMPLE 1

I1:   ADD **R1** <- R2 + R3

I2:   SUB R4 <- **R1** - R5

I3:   AND R6 <- **R1** AND R7

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126143349/c145567e-9749-42df-9fef-4452ac5fd9d2)

## Handling Data Hazards


### 1) Stall Insertion: 

Inserting no-op instructions (stalls) into the pipeline to delay execution until required operands are available.

Note: this method reduces pipeline efficiency and throughput.

**MODIFIED EXAMPLE 1**

I1:   ADD **R1** <- R2 + R3

I2:   No-op

I3:   No-op

I4:   SUB R4 <- **R1** - R5

I5:   AND R6 <- **R1** AND R7

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126143349/bcd77052-234f-42de-8f74-751661173e7e)



### 2) Data Forwarding:

Forwarding of Data – Data forwarding is the process of sending a result straight to that functional unit which needs it: a result is transferred from one unit’s output to another’s input. The goal is to have the solution ready for the next instruction as soon as possible.

In this case, the ADD result can be found at the ALU output in ADD –IE, that is the t3 end. In case the control unit can control and forward this to the SUB-IE stage at t4 just before writing to the output register X3, the pipeline will proceed without halting. This necessitates additional processing to detect and respond to this data hazard. It’s worth noting that, though Operand Fetch normally occurs in the ID stage, it’s only utilised in the IE stage. As a result, the IE stage receives forwarding as an input. OR and AND instructions can also be used to forward data in a similar way.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126799964/2e5f0ff1-04f0-4b72-b4b0-6dc295a753a7)






