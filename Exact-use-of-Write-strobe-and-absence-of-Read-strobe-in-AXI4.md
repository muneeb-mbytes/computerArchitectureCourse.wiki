# What is the exact use of presence of Write strobe data in AXI4

   *  The presence of a write strobe helps save the energy and time of the master.

   *   To understand this, consider a scenario where the write strobe is not present and data needs to be transferred.

   *  The usual way of transferring happens from the LSB side of the bus (let's say a 32-bit bus).

   *  If the first transferred write data is FF and the second transferred write data is 00, the LSB byte lane of the bus should change from FF to 00, requiring a switching operation of transistors, which consumes more transient power. 

   *  Thus, to reduce this power consumption, write strobes are introduced.
   * When the master sends the data, it will check the bus for the nearest data and make the byte lane's write strobe data valid. By using this approach, energy consumption is reduced.

# Why Read strobe is not present in AXI4

  * the master itself knows on which byte lane of the slave the data is valid, and the responsibility of the master is to extract that data from the slave. 

  *  The reason behind this is that the addition of a read strobe would require extra energy, which, in turn, consumes more power.
  
  *  Since slaves are designed to consume less power and have minimal control, the master controls the entire transfer in reading.









