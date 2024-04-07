In Single cycle design,
 
If we start with an address in PC (Program Counter), the information flows through various stages within a cycle

* Stage 1: Fetch
* Stage 2: Decode
* Stage 3: Execute


The instruction ends at the end of the cycle




<p align=center> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/103250421/67c36e7c-a42d-425e-bafe-c7c5c3270caf" width=30% height=30%>

<p align=center> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/103250421/1b0ef1e8-693f-48c1-b454-86ec3738cdf4" width=75% height=75%>

```If Tf=5ns Td=5ns Te=5ns```

```Total time T = Tf + Td + Te =15ns```

[Clock period of a single cycle design](https://github.com/muneeb-mbytes/computerArchitectureCourse/wiki/Processor-Design-%E2%80%904)

**TO ENHANCE YOUR KNOWLEDGE:**

**Why Instruction Memory is external to the Processor?**

<p align=center> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/103250421/848bd5c9-3ee8-4b7e-99c7-88ce5624269f" width=50% height=50%>

Processor is "HARDWARE"

Let's say you want to use FACEBOOK,

* You'll download FACEBOOK, which will have ```.exe``` file which will be in binary(0s and 1s)
* Later when you install and use facebook, these will be dumped into instruction memory.

Later sometime, you get bored using FACEBOOK and you delete it and download INSTAGRAM
* Later when you install and use instagram, the instruction memory will be dumped with the 0s and 1s of instagram

Now if Instruction Memory is inside the processor, Everytime you install the new application, you need to change the hardware

But now, instruction memory is outside the processor, So you can run any application with the same hardware

**Processor** will go out and **FETCH** the instruction from **Instruction Memory** and then **DECODEs** and **EXECUTEs** it.

So FETCHing takes more time

To increase the processor speed: [Amdahl's Law](https://www.geeksforgeeks.org/computer-organization-amdahls-law-and-its-proof/)

### Multicycle Design:

* All stages operate concurrently

<p align=center> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/103250421/222e83c8-12c6-4c37-8565-d73cd3785880" width=20% height=20%>

```If Tf=5ns Td=3ns Te=4ns```

```Total time T= MAX(Tf,Td,Te) = 5ns```


<p align=center> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/103250421/514db42a-6e09-4dac-8245-78df8fe3c2f9" width=50% height=50%>

For example, in **Multi Cycle design**

To manufacture a CAR, there are 3 units

Unit 1: Door

Unit 2: Seat

Unit 3: Wheel

Let's say each stage takes 1 hour, 

So in 6 hours, 4 cars will be manufactured

<p align=center> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/103250421/9af5840a-1c2b-49f9-bcc8-c124520e7b44" width=50% height=50%>



For the same example, If we consider **Single cycle design**

In 6 hours, only 2 cars will be manufactured

<p align=center> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/103250421/8a2dc62b-a83f-43d7-8fe1-5017b83c8862" width=50% height=50%>


In Multi cycle design, each stage data has to be stored somewhere, before taking it into the next stage

<p align=center> <img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/103250421/e45db296-c3fb-4b71-a80b-83ae5b65729e" width=50% height=50%>

Here in the above diagram, we can see that some buffers are used.

Which means contents of each stage is stored before giving it into the next stage

Basically these buffers are also registers, which is called as **IR (Instruction Register)**.

**How does this IR help?**

Let's say out PC(Program Counter) is incrementing.

* While decoding the first instruction, the PC will be fetching the next instruction (PC=PC+4)
* So to avoid the confusion, we will store the instruction which is fetched first into the IR.
* Now to decode the first instruction, we will give the data in the IR.
* So my PC can keep on incrementing without any problem.
* To develop an IR, We just need a storage element (Flip Flop)


**All the processors that you see today are Pipelined Processors**






