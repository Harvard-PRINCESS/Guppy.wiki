# Overview
Libbarrelfish is responsible for mediating most user interactions with virtual memory. Recall that the kernel interface to virtual memory consists of RAM and VNode capabilities, which correspond to tracts of physical memory and page tables respectively.

Libbarrelfish's memory model is predicated on four objects:
* VSpace - the overall virtual address space, containing a Pmap and a linked list of VRegions
* VRegion - contiguous blocks of virtual address space, which are cut out of memory objects
* Memory Object - manages tracts of memory
* Pmap - deals with the VNode caps directly --- this is the machine-dependent portion of the system
TODO talk more about these

Libbarrelfish's memory model leaves machine-dependency behind a well-defined function interface. This is in struct pmap_funcs.
TODO talk more about those