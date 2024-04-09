# Memory access with 2 level Page Table

![2 level page table](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/118187955/b00239a8-ac11-4801-8c39-f5fa3c5f1640)

The segment register contains the address of starting point of the segment table and this tells which particular entry you want in that table. By adding with the appropriate weight age will leads you to the location of segment table which you want to refer to. We are assuming that segment table would be in the physical memory, it is comparatively much smaller. 

So when you make an access to this entry it will either tell you that the corresponding page table is not present. That is a page fault or it will tell you where it is present. So now in case of a hit this address will be the starting address of the relevant page table and to that we can add the page number again with appropriate weight age to get the exact location of the page table entry.


Let's imagine we have some i th page table. In this case, We could identify a page fault or succeed. If it's successful then we will obtain the actual page number or byte of the term which we are looking for.  