# Overview
The kernel maps pages into page tables at the command of the user. Orders are received via capability invocations. This is a brief map of the kernel machdep page table handling interface.

Page table handling in Barrelfish is very simple due to the multikernel structure: because each domain belongs to one core, and each core is running at most one domain at a time, page table mappings are only ever locally relevant. No complicated locking or TLB management has to be done when mappings are adjusted.

Machine dependent page table handling code may be found:
* in kernel/arch/armv7/paging.c for ARM
* in kernel/arch/x86_64/page_mappings_arch.c for x86_64

There's generic page table handling code at kernel/paging_generic.c.

Only four invocations have control flows leading to machine dependent page table handling code.
* DispatcherCmd_DumpPTables - on paging_dump_tables via generic sys_dispatcher_dump_ptables
* VNodeCmd_Map - on caps_copy_to_vnode via generic sys_map
* VNodeCmd_Unmap - on do_unmap via generic page_mappings_unmap (kernel/paging_generic.c) via sys_unmap
* MappingCmd_Modify

MappingCmd_Modify does not pass through generic system code: in ARM, the machine-dependent handler handle_mapping_modify calls paging_modify_flags directly; in x86_64, it calls page_mappings_modify_flags. So the generic kernel's interface to page table handling code consists more or less of only these three functions:
* paging_dump_tables
* caps_copy_to_vnode
* do_unmap

## TODO
* map the libbarrelfish end of memory handling
* map capability functions and their machine dependent portions