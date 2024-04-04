# what is Cache memory?
A faster and smaller segment of memory whose access time is as close as registers are known as Cache memory. In a hierarchy of memory, cache memory has access time lesser than primary memory. Generally, cache memory is very small and hence is used as a buffer.

Data in primary memory can be accessed faster than secondary memory but still, access times of primary memory are generally in a few microseconds, whereas the CPU is capable of performing operations in nanoseconds. Due to the time lag between accessing data and acting on data performance of the system decreases as the CPU is not utilized properly, it may remain idle for some time. In order to minimize this time gap new segment of memory is Introduced known as Cache Memory. and the same can be seeb in below diagram

<img width="674" alt="Screenshot 2024-04-03 125639" src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126808524/a0ce4fa6-be6e-4ea1-852d-2ab0b3247b1e">

## Why cache is faster than main memory?

consider the below two diagrams shown:
* Cache memory uses SRAM technology , example SRAM diagram is shown below.
* Primary memory uses DRAM technology, example DRAM diagram is shown below.



The reason why cache memory is faster because main memory(DRAM) has capacitor which requires time for charging and discharging, but SRAM technology does not have capacitors and is faster tham DRAM and thus cache is faster.

### Cache memory (SRAM)

<img width="293" alt="Screenshot 2024-04-03 130236" src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126808524/27c1a868-2413-43db-a97a-f07dcf712e1d">



### primary memory

<img width="212" alt="Screenshot 2024-04-03 130208" src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126808524/48c96b7a-4747-43aa-84f9-f0875e60c67d">


## Principle of locality
principle of locality  means that references to
memory are localized in sense of time or the temporal sense as well as in spatial sense or
in terms of space.

### Temporal Locality:
 Memory location that is referenced once will be referenced again multiple times in the near future.

References repeated in time.
### Spatial Locality: 
If a memory location is referenced once, then the program is likely to reference a nearby memory location in the near future.

References repeated in space.



