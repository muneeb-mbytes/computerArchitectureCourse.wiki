**1.** Classes can be empty but struct cannot be empty.

![stct_empty_code](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/9e9edd1e-12c8-46ab-9fe4-f79ab01d3cbe)

**output:**

![output_struct_empty](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/8aec9b6f-0b2e-4932-ba98-ebc8a47e78e9)

**2.** We must use the keyword ‘new’ while creating objects of a class. This is not required when creating objects of Structs.

``
Struct creation = class with new()
``

**3.** Classes can be inherited but structures cannot.

**4.** The struct size is the sum of all the elements in struct.

 
   ```systemverilog
   struct{
   bit[15:0] salary;
    byte id;
    int abc;
    }employee_s;
    module struct1;
    initial begin 
    employee_s = '{123,25,23};
    $display("size is %d",$bits(employee_s));
    end
    endmodule 
  ```


Here if we display the $bits of struct then it will display as 56 because “salary” is 16 bits, id is 8 bits, abc is 32 bits. So the sum is 16+8+32=56.  

**Output:**

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/05ca1019-3c9b-4ffc-923c-71d2e6b63070)

**for class:**

```systemverilog
class exam;
    int a=10;
   bit[3:0]b=4'b0001;
   byte c=25;
endclass

exam ex;

module clss;
  initial begin
    ex=new();
    $display("class size is %0d",$bits(ex));
  end
endmodule
```

**Output:**

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/a446790c-1eb9-486e-8ec4-f6296022b662)

**5.** Structures have contiguous memory allocation and classes have random memory allocation.