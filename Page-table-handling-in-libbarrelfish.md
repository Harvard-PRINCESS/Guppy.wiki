# Overview
Libbarrelfish is responsible for mediating most user interactions with virtual memory. A domain using libbarrelfish never need interact directly with VNode capabilities and invocations on them.

Libbarrelfish's memory model is predicated on four objects:
* VSpace - the overall virtual address space, containing a Pmap and a linked list of VRegions, as well as "layout information" like the size of the space and the page granularity.
* VRegion - contiguous blocks of virtual address space, which are cut out of memory objects (some base and size)
* Memory Object - manages tracts of memory---catches page faults and gets pmap to allocate memory to deal with them
* Pmap - keeps code and state that actually deals directly with the VNode caps

The Pmap contains most of the machine-dependent functionality in the system.

# Pmap functions and MD interface
This section summarizes the interface to the machine-dependent code, which has to do with pmap management.

Libbarrelfish's memory model leaves most machine dependency behind a well-defined function interface. This is given in struct pmap_funcs. The function interface consists of:
* determine_addr - looks for a place to put a memory object, i.e. a free tract of virtual memory of given size
* determine_addr_raw - takes size instead of memobj; in ARM, looks at the maintained vnode structure directly instead of considering the VRegion list
* map - induces a mapping from a virtual address to a location in a frame
* unmap - unmaps a tract of virtual memory
* modify_flags - change flags on a given piece of VM
* lookup - get a "base virtual address"---this isn't even implemented on ARM
* serialise - also not implemented, involves a void* buffer
* deserialise - also not implemented
This can be found in lib/barrelfish/arch/arm/pmap_arch.c and lib/barrelfish/target/x86_64/pmap_target.c, with some helpers in lib/barrelfish/target/x86/pmap_x86.c. Both the ARM and x86 pmaps choose to treat their underlying virtual memory implementation as some multi-level page table, and define a(n identical) utility "struct vnode" to provide this representation.

In order to properly initialize pmaps and other memory management structures, the machine-dependent portion also includes:
* pmap_init (include/arch/---/barrelfish/pmap_arch.h, defined elsewhere e.g. in pmap_arch.c)
* pmap_current_init (include/arch/---/barrelfish/pmap_arch.h)
* vspace_layout_init (defined in lib/barrelfish/vspace/arch/---/layout.c)

The final constraint I've identified is that "struct pmap" needs to be the first member of the architecture-specific pmap structs, since this generic portion is accessed via pointer casting. The architecture-specific pmap struct definitions live in include/target/---/barrelfish/pmap_target.h.

The pmap struct used by a given instantiation of libbarrelfish is jacked in with include magic: different versions of include/arch/---/barrelfish/core_state_arch.h define struct vspace_state and struct core_state_arch differently.

# Slot allocator
In both x86 and ARM, the pmap depends on the domain's "slot allocator" to obtain memory capabilities when it needs more memory. The slot allocator rests on a mass of data structures that provide some amount of storage during domain startup (slab allocator, for bookkeeping memory) and variously cache received memory capabilities for whatever reason (two-level slot allocator). Prising apart the tangled control flow leads the reader to the domain's "RAM allocator", which typically communicates with the memory server to obtain RAM caps when needed.

## TODO
* fault routing to appropriate memory objects
* RPC to the memory server
* elucidate slot allocator state post-initialization and typical control flow paths---not critical for port, since this portion is machine-independent