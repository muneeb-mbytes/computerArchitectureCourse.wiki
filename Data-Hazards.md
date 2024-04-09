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

Stall Insertion: Inserting no-op instructions (stalls) into the pipeline to delay execution until required operands are available.

Note: this method reduces pipeline efficiency and throughput.

### MODIFIED EXAMPLE 1

I1:   ADD **R1** <- R2 + R3

I2:   No-op

I3:   No-op

I4:   SUB R4 <- **R1** - R5

I5:   AND R6 <- **R1** AND R7

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126143349/bcd77052-234f-42de-8f74-751661173e7e)








