# Adding "lw" instruction
![swpd](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/105665434/30ebf1dd-ede2-4063-a169-629549ac038c)

The additional thing that is needed to do for load word is to take the data from data memory and put it back in register file at appropriate address. First of all, line going to wd write data of the register file will be broken and made as output of a multiplexer. 

![Screenshot 2024-03-14 232937](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/105665434/9282c7b8-0b74-4afc-bf5e-2e009afd29af)


Here the two options which one will be coming from input ad and the output rd which are given as inputs to a multiplexer. So this multiplexer when you give control as 1 then it will send this to the register file and when the control is 0 it sends this to the register file so it will resemble  that for add, subtract, AND, OR instructions the control has to be 0 and for load instruction control has to be 1. 

![Screenshot 2024-03-14 233029](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/105665434/b5736264-7586-48c0-86b5-d418008b8660)


The second part of the picture is to give the correct write address. See, for add/subtract instruction write address is coming from the bit number 11 to 15 and for this it will come from bit number 16 to 20, for load instruction it is rt which is to be used here. For add subtract it is the rd which decides the right destination now it is rt which will do it. 

So again changes have to me made here by introducing a multiplexer because it is either bit 11 to 15 which goes there or bit number 16 to 20 which goes there. The choice from bit 16 t0 20 which will be taken for load instruction, and the choice from 11 to 15 which is taken for add, subtract, AND, OR, slt instructions. 



























# adding sw - nikitha