lect 31
# Virtual Memory
![Memory_Hierarchy drawio](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126596915/ed9c7758-4f59-48ea-a6fe-c89023bd0ffd)

Virtual memory is a memory management technique where the operating system uses a portion of the secondary(backup) memory to simulate additional RAM. The virtual address space and the physical address space, both are divided into sums of equal sizes as with cache; we had blocks so here we have what is called
pages.

It's objectives are-
* To overcome the limitation of the physical memory size, with least inconvinience to the programmer so that the programmer does not have to bother about moving the data or instruction between virtual memory or the disk and the main memory. 
* To allow multiple programs to share memory without interference.
* To simplify program relocation

Virtual memory is simply an illusion of a memory which is much larger than the physical
memory or the main memory.
The virtual address space and the physical address space, both are divided into sums of
equal sizes called pages and the mapping takes place at the level of page.
Virtual memory is implemented using hard disk drive which is non-volatile medium and has larger capacity at lower cost. Each virtual page has a place on the disk while some of these may also be  in the main memory memory and it is this subset which is in the main memory can be made to change overtime as the need arises.
The implementation of virtual memory relies on utilizing the hard disk drive (HDD) due to its larger capacity and non-volatile nature. In this setup, all virtual pages initially reside on the hard disk, with a subset stored in main memory, subject to change as needed. Both hardware within the processor and software, including the operating system, manage the complexities of virtual memory. However, significant differences exist due to the substantial speed gap between the hard disk and main memory. While hardware efficiently handles cache misses by quickly retrieving data from main memory, software manages the response to virtual memory misses, taking advantage of available time for retrieval. Additionally, terminology differs between virtual memory and caching systems, reflecting historical and design nuances. Effective management of miss rates is crucial in virtual memory systems to optimize performance.


Virtual memory implementation offers a distinct advantage over cache memory with its inherently lower miss rate, primarily due to the larger physical memory size compared to cache size. To keep miss rates low, strategic choices in page size and mapping are essential. Unlike cache memory, which limits block size to balance miss penalties, virtual memory benefits from larger page sizes, typically 4 to 16 kilobytes, enabling better data locality capture. Fully associative mapping is favored over set associative mapping in virtual memory to minimize conflicts and misses. Additionally, virtual memory systems prefer write back over write through strategies to optimize efficiency, despite longer write times.

Choosing an effective replacement policy is crucial in virtual memory management, with the least recently used (LRU) policy widely adopted for its effectiveness, albeit challenging to implement. While time-based tagging proves impractical for tracking usage, alternative approaches such as ordered lists of recently accessed pages or cache blocks are considered. However, the complexity of maintaining such lists poses practical challenges, especially in hardware implementation. Despite the difficulties, virtual memory systems aim to achieve LRU-like behavior to enhance performance.

![Copy of  Mapping_page_table](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126596915/23ac2c14-be16-4c6d-b5ac-3f1ce79fdf8f)

The above figure which shows virtual memory on one side and physical memory on the other side. Each is divided into pages, each page of virtual memory each virtual page is either mapped to physical memory or to a disk. Each page must have its residence in on disk, some of
them will also have residence on the physical memory. A mechanism is necessary to determine given a page where we place it in the physical memory and once we have placed it how it can be found later on. This process is referred to as translation of address.

![Addressdrawio](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126596915/fd357686-d9a8-415c-9299-440cd7d82c23)

Consider a virtual address with 32 bits, which can be divided into a page offset and a virtual page number. Assuming a page size of 4 kilobytes, 12 bits would specify the byte within a page, while the remaining 20 bits would represent the page number. With physical memory totaling 2^30 bytes, equivalent to 4 gigabytes, and virtual memory comprising 2^32 bytes, or 1 gigabyte, the physical memory address can also be divided into a page number and offset. The challenge lies in translating the virtual page number into a physical page number, a process requiring careful consideration and planning.









![page_table](https://github.com/muneeb-mbytes/computerArchitectureCourse/assets/126596915/9e220469-9f06-43c7-9653-59d6bf0d20cd)


