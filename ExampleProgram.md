# Example Code for Multiplication of 3 Registers

### **Code:**

```assembly
main: li $t0,23
li $t1,35
li $t2,47
mul $t3,$t0,$t1
mul $t3,$t3,$t2
move $a0,$t3
li $v0,1
syscall
li $v0,10
syscall

```







## **Steps to run it in Qtspim:**
**1. Copy the code in notepad and save it  ->C Drive > Program Files (x86) >Qtspim> Code(program 1)**

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/7011a438-bb7b-442c-9ca1-38b957f1993a)


**2.  Open Qtspim and load the program 1 file from the same previous path.**

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/77bde64c-8274-4f21-bbd1-b75a85f45261)


**3. Once the program is loaded, go to the simulator -> Run/continue to run the program.**

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/0bac5980-b053-4883-878c-8df3b4ecff79)


**4. We can check the Output in the console.**

![image](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/109354926/ea201813-61c8-4491-a715-ac144008f5cc)


