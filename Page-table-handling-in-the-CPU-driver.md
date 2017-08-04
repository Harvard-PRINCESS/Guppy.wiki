# Overview
This is a brief map of the CPU driver machdep page table handling interface. The CPU driver maps pages into page tables at the command of the user. Orders are received via invocations on RAM, Frame, and VNode capabilities.

Page table handling in the CPU driver is very simple due to the multikernel structure: because physical memory is explicitly managed with capabilities, page table mappings are only ever locally relevant. No complicated locking or TLB management has to be done when mappings are adjusted.

Which capabilities are available is machine-dependent. The userland libbarrelfish is responsible for abstracting over these machine-dependent interfaces to present a generic interface to user programs. So my advice for building this part is to adhere as closely as possible to whichever virtual memory/page table system that is provided by the architecture, or that one wishes to use.

Machine dependent page table handling code may be found:
* in kernel/arch/armv7/paging.c for ARM
* in kernel/arch/x86_64/page_mappings_arch.c for x86_64

There's generic page table handling code at kernel/paging_generic.c. It's responsible for things such as:
* calculating slot numbers and virtual addresses for page table access
* shared TLB flushing logic
* looking up mappings in the mdb (mapping database)

## TODO
* TLB logic and interfaces

# Machine dependency/interface
Only four invocations have control flows leading to machine dependent page table handling code.
* DispatcherCmd_DumpPTables - on paging_dump_tables via generic sys_dispatcher_dump_ptables
* VNodeCmd_Map - on caps_copy_to_vnode via generic sys_map
* VNodeCmd_Unmap - on do_unmap via generic page_mappings_unmap (kernel/paging_generic.c) via sys_unmap
* MappingCmd_Modify

MappingCmd_Modify does not pass through generic system code: in ARM, the machine-dependent handler handle_mapping_modify calls paging_modify_flags directly; in x86_64, it calls page_mappings_modify_flags. So the generic kernel's interface to page table handling code consists more or less of only these three functions:
* paging_dump_tables
* caps_copy_to_vnode
* do_unmap