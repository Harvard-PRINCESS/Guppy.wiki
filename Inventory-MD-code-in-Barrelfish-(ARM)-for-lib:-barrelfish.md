# Functions defined in lib/barrelfish/arch/arm

* **debug.c**

  * debug_dump() - dumps registers that represent dispatcher state.
  * debug_call_chain() - not used.
  * debug_print_save_area() - calls debug_dump.
  * **summary**: these three functions are only mentioned in lib/barrelfish/dispatch.c. Their definitions are selected by the Hake system choosing the correct lib/barrelfish/arch/[insert arch name] folder and not by gross arch ifdefs in lib/barrelfish/dispatch.c


* **entry.S**: This file contains four assembly functions, all of whose pointers are loaded into the dispatcher handle during MD dispatcher setup by disp_arch_init() in lib/barrelfish/arch/arm/dispatch.c. Grossly, the functions that are called (disp_run,disp_pagefault,etc...) are up in the lib/barrelfish/dispatch.c layer but do MD stuff.
  * run_entry() - sets up and calls disp_run()
  * pagefault_entry() - sets up and calls disp_pagefault()
  * disabled_pagefault_entry() -  sets up and calls disp_pagefault_disabled()
  * trap_entry() - sets up and calls disp_trap()

* **dispatch.c**

NOTE: I don't know how these first four functions work or where they are defined, but they are used to change, for example, the dispatcher.state.pc register at the end of a function. 
  * disp_resume_context_epilog()
  * disp_switch_epilog()
  * disp_save_epilog()
  * disp_save_rm_kcb_epilog()

Dispatcher state saving, resuming, switching code

  * disp_save() - wrapper for disp_save_context() that ensures that dispatcher is disabled, calls disp_save_context(), and sets the program counter to "disp_save_epilog". Is usually only caleld by disp_switch, but as a special case when a thread is yielding to itself (next thread is cur thread), disp_save() is called on its own, outside of disp_switch() by *thread_block_and_release_spinlock_disabled() in lib/barrelfish/thread.c

  * disp_save_context() - saves dispatcher register state

  * disp_resume() - Sommetimes used wrapper for disp_resume_context(). disp_resume_context() used directly in disp_switch(). disp_resume() wrapper used in thread_init_disabled(), thread_init_remote(), exception_handler_wrapper(), thread_deliver_exception_disabled(), thread_run_disabled(), thread_exit(), and thread_yield() in lib/barrelfish/thread.c **LOOK AT THREAD YIELD. WHY DO TWO ELSE'S FOLLOW AN IF???**

  * disp_resume_context() - loaded as function pointer to dispatcher handle in disp_arch_init() in the same file, but also called by other functions in this file, such as disp_switch(). This makes sense as switching is higher level and requires saving an resuming

  * disp_switch(): switches execution between two register states. Calls disp_save_context() on the current state and disp_resume_context() on a new state. Is called by thread_yield() and by 
thread_block_and_release_spinlock_disabled() in lib/barrelfish/thread.c

  * disp_save_rm_kcb()

  * **disp_arch_init()** - This function handles the MD dispatcher setup and is called by disp_init_disabled() in lib/barrelfish/dispatch.c, which also handles additional MI setup. MD dispatcher setup involves registering pointers in the dispatcher handle to several functions. Unfortunately [insert description of shared struct stuff later]. These include the four listed above in entry.S, as well as disp_resume_context() mentioned just above in this bullet list.
The definition of disp_arch_init() is resolved by lib/barrelfish/arch/[insert arch name]/dispatch.c.
-- 




* **pmap_arch.c**

NOTE: MORE PMAP/VSPACE ARCH CODE IN LIB/BARRELFISH/VSPACE/ARCH/ARM

NOTE: WHILE THIS IS A WALKTHROUGH OF THE LAYOUT FOR ARM, IT'S WORTH NOTING THAT THE EQUIVALENT FOR X86 IS NOT ONLY IN LIB/BARRELFISH/ARCH/x86_64/, BUT IS ALSO IN LIB/BARRELFISH/TARGET/x86_64.


  * vregion_flags_to_kpi_paging_flags() - Called by do_single_map(), do_single_modify_flags()
  * is_overlapping() - check whether two regions overlaps. Called by has_vnode(), find_vnode()
  * has_vnode() - check whether vnode root has entries in the given region. Called by remove_empty_vnodes(), do_single_map()
  * find_vnode() - call is_overlapping() to check whether there is a vnode with the given entry. Called by find_ptable(), do_single_unmmap(), do_single_modify_flags()
  * inside_region() - check whether region is a child of the given root. Called by do_single_modify_flags()
  * remove_vnode() - walk through the linked list from root and remove all the given vnode. Called by remove_empty_vnodes(), do_single_unmmap()
  * remove_empty_vnodes() - call has_vnode() to check the region is empty as precondition, call vnode_unmap() (/include/barrelfish/capabilities.h) to unmap all vnodes in this region, call remove_vnode() to remove those vnodes. Called by do_single_map()
  * alloc_vnode() - call vnode_create() (/lib/barrelfish/capabilities.c) to create a new vnode, call vnode_map() (/include/barrelfish/capabilities.h) to add it to pagetable. Called by get_ptable()
  * get_ptable() - call find_vnode() to check whether the entry is null, call alloc_vnode() to allocate L2 table for L1 entry. Called by do_single_map()
  * find_ptable() - call ARM_L1_OFFSET() to find index and call find_vnode to find the pagetable for that index. Called by do_single_modify_flags(), do_single_unmap()
  * do_single_map() - call get_ptable() to get specific pagetable. call vregion_flags_to_kpi_paging_flags() to convert flags. call has_vnode() to check if there is an overlapping mapping. call remove_empty_vnodes() to clean out empty pagetables. call vnode_map() to map entry into pagetable. Called by do_map()
  * do_map() - call do_single_map() to map each pagetable
  * max_slabs_required() - this function just calculates the size of allocation needed. Called by map()
  * max_slabs_required_large() - always returns 1. Called by map()
  * refill_slabs() - fills up space allocated for pmap metadata with metadata. call do_map() to perform mapping. Called by map().

  * map() - does a mapping of physical to virtual address. call max_slabs_required(), max_slabs_required_large() and refill_slabs()

Mentioned in
memobj_one_frame_lazy.c
mmu_aware.c
pinned.c
memobj_one_frame.c
vspace.c
memobj_fixed.c
vregion.c
utils.c
memobj_numa.c
memobj_one_frame_one_map.c
memobj_anon.c
memobj_pinned.c


  * do_single_unmmap() - call find_ptable() to find the specific pagemap, call find_vnode() to find the vnode page, call vnode_unmap() to unmap it, call remove_vnode() to remove the vnode from the pagetable. Called by unmap()
  * unmap() - call do_single_unmap() to unmap each pagetable
  * determine_addr() - return address for a given memory object.
  * determine_addr_raw() - retrieve the address that can be used for mapping
  * do_single_modify_flags() - call find_ptable() to find pagetable for vnode and call find_vnode() to find it. call vregion_flags_to_kpi_paging_flags() to change the flag. Called by modify_flags()
  * modify_flags() - call do_single_modify_flags() to modify each flags
  * lookup() - NYI!
  * serialise() - NYI!
  * deserialise() - NYI!
  * pmap_init() - initialize the pmap object for arm
  * pmap_current_init() - call get_current_pmap() and do initialization

        *During pmap_init(), the following functions are installed in pmap->f, which is a struct of type pmap_funcs: determine_addr, determine_addr_raw, map, unmap, modify_flags, lookup, serialise, deserialise.






* **sys_debug.c**

  * sys_debug_get_tsc_per_ms()
  * sys_debug_hardware_timer_read()
  * sys_debug_hardware_timer_hertz_read()
  * sys_debug_hardware_global_timer_read()
  * sys_debug_create_irq_src_cap()

* **syscall.S**

  * syscall()
  * swi_done()

* **syscalls.c**

  * sys_armv7_cache_clean_pou()
  * sys_armv7_cache_clean_poc()
  * sys_armv7_cache_invalidate()

# Functions defined in lib/barrelfish/vspace

## /vspace/arch/arm - **arm-specific**
### layout.c
* vspace_layout_init(): initialize the ARM layout (vspace offset, granularity, size)

## /vspace/
### vspace.c
* vspace_current_init(): initialize the current vspace structure
  * call vspace_layout_init() to setup the layout (arch-specific)
  * call pmap_init() to initialize current map (arch-specific, under /arch directory)
  * call vsapce_pinned_init() to initialize pinned memory (generic, in pinned.c)
* vspace_init(): initialize a vspace
  * call vspace_layout_init() to setup the layout (arch-specific)

(**NOTE: vspace_destroy(): Not yet implement?**)

# Functions defined in lib/barrelfish/include/arch/arm/arch
### registers.h
* curgotbase(): set current GOT base (assembly code)
* registers_set_initial(): initialize arm registers (trapframe)

(**NOTE: for x86, they defined /target directory which contains pmap_x86.h and registers_target.h. They defined registers_set_initial() functions for x86_32 and x86_64 separately in /target directory**)

### threads.h
* thread_check_syscall_succeeded(): check the thread with given save area has a successful syscall


## MISC. NOTES

library functions
arch specific
**(lib/barrelfish has an arch directory)**
* domain.c 
  * x86 share LDT state between all dispatchers, but ARM doesn't have LDT 
  * spanning a domain fails in ARM
* dispatcher context switch (low level C code)
* vnode setup and page mappings
* system call wrappers
* debug stuff



