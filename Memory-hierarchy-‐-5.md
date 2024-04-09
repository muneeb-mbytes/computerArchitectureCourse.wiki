# Memory access with 2 level Page Table

![2 level page table](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/118187955/b00239a8-ac11-4801-8c39-f5fa3c5f1640)

The segment register contains the address of starting point of the segment table and this tells which particular entry you want in that table. By adding with the appropriate weight age will leads you to the location of segment table which you want to refer to. We are assuming that segment table would be in the physical memory, it is comparatively much smaller. 

So when you make an access to this entry it will either tell you that the corresponding page table is not present. That is a page fault or it will tell you where it is present. So now in case of a hit this address will be the starting address of the relevant page table and to that we can add the page number again with appropriate weight age to get the exact location of the page table entry.


Let's imagine we have some i th page table. In this case, We could identify a page fault or succeed. If it's successful then we will obtain the actual page number or byte of the term which we are looking for.  

# Memory access with paged Page Table

![paged table](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/118187955/01bf706d-4fcf-450d-bf48-a2a535489cbe)

Here we have 2 fields in the virtual address. (u) stands for user's virtual space , (s) stands for system's virtual space, (p) is for physical space.

The starting point is virtual address which is in user’s virtual space and it consists of page part, page number and the byte number. The base address will be available in the register User Page Table (UPT). It is not a physical address. Since it is a virtual address in system virtual space. So the starting address plus page offset will give another virtual address in the system space which will again look up on page part and byte part.

The page number indicates that it is a page in the system's virtual space. The base of the System Page Table (SPT) is a physical address. A physical address with a memory access will be obtained by adding the physical address present in the SPT and page number offset. This location will indicate whether there is a page fault or provide a physical page number. The obtained physical page number with the byte number will give the address of user's page table.

We shall obtain a physical page number or a page fault from the user's page table. This physical page number and byte number can be used to obtain another physical address, which is a translated portion of the virtual address. 


![Untitled-2024-02-08-1902](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/118187955/e1ab7eff-dba5-4f90-b0b1-d68121f59fd3)

