# What is the exact use of presence of Write strobe data in AXI4

   > The presence of a write strobe helps in saving energy and time of the master.

   >  To understand this, consider a scenario where the write strobe is not present and need to transfer data.

   > The usual way of transferring happens from the LSB side of the bus(let's say 32-bit bus).

   >  If 1st transfer write data is FF and 2nd transfer write data is 00,
   Now the LSB byte lane of the bus should change from FF to 00, which requires switching operation of transistors, which consumes more transient power.

   > Thus to reduce this power consumption , Write Strobes are introduced where in when master send the data , it will check the bus for the nearest data and makes the byte lane write strobe data as valid. So by using this energy consumption is reduced.

# Why Read strobe is not present in AXI4

  > Master itself knows on which byte lane of the slave is valid and the responsibility of master is to extract those data from the slave.

  > The reason behind this is addition of read strobe will requires extra energy which interms consumes more energy.
  
  > Since slaves are designed to consume less power and minimal control , hence master controls the whole transfer in read.   



