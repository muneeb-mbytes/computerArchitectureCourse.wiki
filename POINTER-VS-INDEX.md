# Pointer

The pointer in C language is a variable which stores the address of another variable. This variable can be of type int, char, array, function, or any other pointer. 

#include <stdio.h>

#define CACHE_SIZE 16

int main() {
    int cache[CACHE_SIZE];
    for (int i = 0; i < CACHE_SIZE; i++) {
        cache[i] = -1; // Initialize cache with -1 indicating empty slots
    }

    int hits = 0;
    int misses = 0;
    int total_accesses = 0;

    // Sequence of memory addresses
    int memory_addresses[] = {1, 4, 8, 5, 20, 17, 19, 56, 9, 11, 4, 43, 5, 6, 9, 17};
    int num_addresses = sizeof(memory_addresses) / sizeof(memory_addresses[0]);

    for (int i = 0; i < num_addresses; i++) {
        int address = memory_addresses[i];
        int cache_index = address % CACHE_SIZE;

        if (cache[cache_index] == address) {
            hits++;
        } else {
            misses++;
            cache[cache_index] = address;
        }
        total_accesses++;
    }

    printf("Total accesses: %d\n", total_accesses);
    printf("Hits: %d\n", hits);
    printf("Misses: %d\n", misses);

    return 0;
}

As you can see in the above figure, pointer variable stores the address of number variable, i.e., fff4. The value of number variable is 50. But the address of pointer variable p is aaa3.

By the help of _* (indirection operator)_, we can print the value of pointer variable p.
![pointer_address drawio (1)](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/73732585/f1bd7437-92de-41fd-86e7-3f8d264b9426)



# IMPROVED CODE :

  ## C CODE  
``` C                                           
    s=0;
    i=0;
    p=&A[0];
L : s= s + *p;
    p++;
    i++;
    if(i<n) goto L;
 
``` 
 ## MIPS CODE 
``` C                                           
    move $s0, $zero          # Initialize s0 to 0
    move $to, $zero          # Initialize t0 to 0
    la $t1, A                # Load the address of array A into $t1

L:  lw $t2, 0($t1)           # Load the value at the address stored in $t1 into $t2
    add $s0, $s0, $t2        # Add the value in $t2 to the sum in $s0
    addi $t1, $t1, 4         # Increment the address in $t1 by 4 (assuming 4-byte elements in array A)
    addi $t0, $t0, 1         # Increment t0 by 1

    blt $t0, $s2, L          # Branch back to L if t0 is less than s2
 
``` 

## RISC-V CODE 
``` C                                           
    mv s0, zero            # Initialize s0 to 0
    mv to, zero            # Initialize t0 to 0
    la t1, A               # Load the address of array A into $t1

L:  lw t2, 0(t1)           # Load the value at the address stored in $t1 into $t2
    add s0, s0, t2         # Add the value in $t2 to the sum in $s0
    addi t1, t1, 4         # Increment the address in $t1 by 4 (assuming 4-byte elements in array A)
    addi t0, t0, 1         # Increment t0 by 1
    blt t0, s2, L          # Branch back to L if t0 is less than s2
 
``` 

![pointer drawio](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/73732585/468b2caf-ad9d-40c4-8628-7bda22e6bde3)


  ## C CODE  
``` C                                           
    s=0;
    p=&A[0];
    q=p+100;
L : s = s + *p;
    p++;
    if(p<q) goto L;
 
``` 

 ## MIPS CODE
``` C                                           
   move $s0, $zero          # Initialize so to 0
   la $t1, A                # Load the address of array A into $t1
   addi $s2,$t1,400         # Assuming each element in A is 4 bytes, so 100 elements * 4 bytes = 400

L: lw $t2, 0($t1)           # Load the value at the address stored in $t1 into $t2
   add $s0, $s0, $t2        # Add the value in $t2 to the sum in $s0
   addi $t1, $t1, 4         # Increment the address in $t1 by 4 (assuming 4-byte elements in array A)

    blt $t1, $s2, L         # Branch back to L if $t1 is less than $s2
``` 

## RISC-V CODE:
``` C 
    mv s0, zero         # Initialize s0 to 0
    la t1, A            # Load the address of array A into t1
    addi s2, t1, 400    # Assuming each element in A is 4 bytes, so 100 elements * 4 bytes = 400

L:
    lw t2, 0(t1)        # Load the value at the address stored in t1 into t2
    add s0, s0, t2      # Add the value in t2 to the sum in s0
    addi t1, t1, 4      # Increment the address in t1 by 4 (assuming 4-byte elements in array A)

    blt t1, s2, L       # Branch back to L if t1 is less than s2
``` 




