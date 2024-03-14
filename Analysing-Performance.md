## Analyzing Delays

### Component delay and impact on clock period

PC has one register with delay as 0 which is the register delay(single register like PC)

Adder delay is the adder which does PC+4 and PC+4+offset 

tA = t + delay is the ALU delay

Delay of mux = 0

Register file -tR (array with collection of of resisters where according to the address one of them is selected) , Program memory ti , Data memory tM  
(these are the few component delays and which has got very minimal delays)

Even the interconnecting wires have got significant wire delay and can be ignored if the gates logic is very quick.

So in order to calculate the impact on clock period we need to consider each instructions or group of instructions separately.

Instructions like add, subtract, AND, OR follow 2 paths :

1. Computing the sum or difference of AND & OR which goes through instruction memory, register file, ALU and back to register file that is ti + tR + tA + tR.

2. through adder to compute PC + 4

DIAGRAMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM

Hence from the above diagram of the delay for {add, sub, AND, OR} the clock period is the maximum of { (ti + tR + tA + tR) , tt }


