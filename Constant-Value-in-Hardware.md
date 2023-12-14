## What happens when a constant is declared ?
Ever wondered what is the hardware implementation for the constant values in verilog/systemVerilog
```verilog
    module top(clk,d);
    input clk;
    output reg d;
    parameter reg a = 0;
    always@(posedge clk)
    begin
      d<=a;
    end
    endmodule


```
Here a is hardwired to zero.
In terms of hardware a is grounded.
![image (1)](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/107136628/4f35cb65-4af0-461e-b81a-7393332cf16c)

