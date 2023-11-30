# C code for sum of array

```C
s=0;               
i=0;               
L:s=s+A[i];        
i++;
if(i<n) goto L;
```
# MIPS code for sum of array

```C
move $s0,$zero       # Initialize s0 to 0
move $t0,$zero       # Initialize t0 to 0
L:muli $t1,$t0,4     # multiplying the value in $t1 with constant 4 and storing it in $t1 
add $t1,$t1,$s1      # here $s1=&A[0], addition of values in $t1 and $s1 and storing it in $t1  
lw $t2,0($t1)        # Load the value at the address stored in $t1 into $t2
add $s0,$s0,$t2      # Add the value in $t2 to the sum in $s0
add $t0,$t0,1        # Increment t0 by 1
blt $t0,$s2,L        #here $s2=n, Branch back to L if t0 is less than s2
```

# RISC-V code for sum of array

```C
mv s0,zero         # Initialize s0 to 0
mv t0,zero         # Initialize t0 to 0
L:muli t1,t0,4     # multiplying the value in $t1 with constant 4 and storing it in t1 (refer figure below)
add t1,t1,s1       # here s1=&A[0], addition of values in t1 and s1 and storing it in t1  
lw t2,0(t1)        # Load the value at the address stored in t1 into t2
add s0,s0,t2       # Add the value in t2 to the sum in s0
add t0,t0,1        # Increment t0 by 1
blt t0,s2,L        #here s2=n, Branch back to L if t0 is less than s2
```
<img width="249" alt="Screenshot 2023-11-23 220632" src="https://github.com/01sharanshetty/RISCV5-Arch_Lec4/assets/126808524/10195043-4573-4f42-9de3-2cec37e9c132">


****Figure by considering &A[0] = 64'h0,A[0] = 2 and A[1]=3****


