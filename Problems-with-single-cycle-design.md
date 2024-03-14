## Problems with single cycle design

Although the single-cycle design works, it's not efficient enough for modern use.

### WHY?
<img src="https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/103250421/c32236ab-4629-4da0-aba4-00480f7c21bd" width=25% height=25%>



To understand why this happens, 

* In the single-cycle design, each instruction must take the same amount of time.
* Certainly, the lengthiest route within the processor establishes the duration of the clock cycle.
* This path is most likely a load instruction

Load instruction uses five functional units in series: 
* The instruction memory 
* The register file 
* The ALU 
* The data memory 
* The register file