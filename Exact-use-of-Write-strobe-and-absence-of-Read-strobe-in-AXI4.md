# What is the exact use of presence of Write strobe data in AXI4

   > The presence of write strobe helps is saving energy and time of master.

   >  To understand this, Consider a scenario where write strobe is not present and need to transfer data.

   > The usual way of transfer happens from LSB side of bus(lets say 32bit bus)

   >  If 1st transfer write data is FF and 2nd transfer write data is 00.
   > now the LSB byte lane of bus should change from FF to 00, which requires switching operation of transistors which in terms consumes more transient power.

   > Thus to reduce this power consumption , Write Strobes and introduced where in when master send the data , it will check the bus for the nearest data and makes the byte lane write strobe data has valid and this by using this energy consumption is reduced

# Why Read strobe is not present in AXI4

  > Master itself knows on which byte lane of the slave the valid and its the responsiblity of master to extract those data from slave

  > The reason behind this is addition on read strobe will requrires extra energy which interms consumes more energy
  
  > Since slaves are designed to consume less power and minimal control , hence master controles the whole transfer in read   



