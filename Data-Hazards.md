## WHAT IS DATA HAZARD
* Data hazards occur when instructions depend on the results of previous instructions, but those results have not yet been computed.
* These hazards arise when different instructions use the same storage location and must appear as if they execute in sequential order.

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126143349/81ac2fbf-4e53-4616-a27f-6ca7a6de44f5)


### EXAMPLE

I1:   ADD **R1** <- R2 + R3

I2:   SUB R4 <- **R1** - R5

I3:   AND R6 <- **R1** AND R7

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126143349/c145567e-9749-42df-9fef-4452ac5fd9d2)





