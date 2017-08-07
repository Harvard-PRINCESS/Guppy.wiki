# Overview
The Barrelfish system call layer is extensively architecture-dependent but shares a common overall structure across all implemented architectures. The overall structure of the system call layer is as follows:
* invocations layer in libbarrelfish: this accepts arguments from the user and structures them (e.g. converting types or bitpacking) for the system call layer on the architecture in use.
    * include/barrelfish/invocations.h for generic ones
    * include/arch/---/barrelfish/invocations_arch.h for specific ones (overriding the generic one in some cases)
      * generic invocations.h typically depends on invocations_arch.h via *cap_invoke* calls: the invocation itself wraps a system call and is therefore necessarily architecture-specific
* exception handling: first instructions post-trap; saves registers and branches to architecture-specific sys_syscall.
    * kernel/arch/armv7/exceptions.S (which goes to sys_syscall via global object table, which I don't understand)
    * kernel/arch/armv8/exceptions.S
    * kernel/arch/x86_64/entry.S
    * kernel/arch/x86_32/entry.S
* sys_syscall: some setup (e.g. set dispatcher disabled bit), then switch to the appropriate handler by syscall number. argument marshaling for return.
    * kernel/arch/---/syscall.c
* most cases are invocations (SYSCALL_INVOKE): these are switched by a large function table to individual "handle_" functions (e.g. handle_dispatcher_setup) which usually pull arguments out of the trapframe to call the generic method (most of which have names prefixed by "sys_" and are found in kernel/syscall.c, though many invocations involving the kernel capability are instead found in kernel/monitor.c). some of these invocations are inherently architecture-dependent, e.g. ones dealing with page table cap invocations.
    * kernel/syscall.c
    * kernel/monitor.c

The contents of the architecture-dependent portions are responsible primarily for routing arguments from the generic user portion to the generic system portion, and secondarily for implementing inherently architecture-dependent call functionality. SYSCALL_DEBUG is a typical architecture-dependent system call: the other ubiquitous set are the invocations involved in the VM system of the architecture in use.

For code synthesis: the common arch-dependent portions of the system call layer are mostly responsible for routing arguments between the side facing generic user code (libbarrelfish invocations) and the side facing generic system code: for instance, the argument marshaling can be left up to the synthesizer to decide. The VM portion, unanchored from generic system code, otherwise has to agree with the memory management end of libbarrelfish.

## TODO
* exception and trap routing
* subsystem exegeses: debug, printf (kputchar)
* map capability handling functions and their machine dependent portions

# Listings
These look at ARM and x86_64 specifically. These lists are long and tedious but necessary to ferret out the core structure of Barrelfish. Don't pay so much attention to the ones that aren't common between the two architectures.

I've labeled some calls where the system call layer interacts with major machine-dependent subsystems:
* **VM subsystem.** The virtual memory management interface exposed by the kernel consists of RAM, Frame, and VNode capability invocations. These allow domains to map memory in their page tables. Calls marked "VM-involved" are routed by their machdep handlers to machdep pagetable code. Note that calls involved with VNode identification actually don't invoke machine dependent code: they simply read information off the capability.

For a per-architecture call listing look [here](https://github.com/Harvard-PRINCESS/Guppy/wiki/Syscall-details).

## System calls
### Commonly supported
* SYSCALL_DEBUG
* SYSCALL_INVOKE
* SYSCALL_NOP
* SYSCALL_PRINT - depends via printf.c on architecture-dependent kputchar
* SYSCALL_YIELD

### Supported by ARM only
* SYSCALL_ARMv7_CACHE_CLEAN
* SYSCALL_ARMv7_CACHE_INVAL
* SYSCALL_GETCHAR

### Supported by x86_64 only
* SYSCALL_GET_ABS_TIME
* SYSCALL_REBOOT
* SYSCALL_SUSPEND
* SYSCALL_X86_FPU_TRAP_ON
* SYSCALL_X86_RELOAD_LDT

## Barrelfish invocations
### Generically available
* invoke_cnode_copy
* invoke_cnode_create
* invoke_cnode_delete
* invoke_cnode_get_size
* invoke_cnode_get_state
* invoke_cnode_mint
* invoke_cnode_resize
* invoke_cnode_revoke
* invoke_dispatcher
* invoke_dispatcher_dump_capabilities
* invoke_dispatcher_dump_ptables - **VM-involved**
* invoke_dispatcher_properties
* invoke_frame_identify
* invoke_kernel_get_core_id
* invoke_mapping_modify_flags - **VM-involved**
* invoke_vnode_identify
* invoke_vnode_unmap - **VM-involved**

### Arch-specific but present in both ARMv7 and x86
The ones that are actually implemented seem to be due to difference in argument count. (Their presence here doesn't immediately suggest that their handlers have architecture-specific implementations: in particular, invoke_cnode_retype seems to go directly to generic kernel/capabilities.c.)
* invoke_cnode_retype
* invoke_get_global_paddr
* invoke_idcap_identify
* invoke_vnode_map - **VM-involved**

### x86 messiness
IRQ invocations are only supported by x86 CPU driver but were in the generic invocations.h file.
* invoke_irqdest_connect
* invoke_irqdest_get_cpu
* invoke_irqdest_get_vector
* invoke_irqsrc_get_vec_end
* invoke_irqsrc_get_vec_start
* invoke_irqtable_alloc_dest_cap
* invoke_irqtable_alloc_vector
* invoke_irqtable_delete
* invoke_irqtable_set

These exist in the ARMv7 invocations_arch.h file but are not implemented in ARM: presumably they were included as a compilation measure.
* invoke_dispatcher_setup_guest
* invoke_iocap_in
* invoke_iocap_out

## Generic handlers
These are the ones called by both ARMv7 and x86_64. Some subset of these are the necessary/important ones. All but sys_trace_setup appear in x86_64.
* sys_print
* sys_yield
* sys_monitor_handle_has_descendants
* sys_dispatcher_dump_ptables - **VM-involved**
* sys_dispatcher_dump_capabilities
* sys_monitor_get_core_id
* sys_handle_vnode_identify
* sys_handle_frame_identify
* sys_delete
* sys_revoke
* sys_get_state
* sys_get_size_l1cnode
* sys_idcap_identify
* sys_handle_kcb_identify
* sys_monitor_register
* sys_monitor_domain_id
* sys_monitor_nullify_cap
* sys_cap_has_relations
* sys_monitor_delete_foreigns
* sys_monitor_revoke_mark_rels

### x86_64 only
This lists handlers found in the generic portion of the system call code that are only called by x86_64.
* sys_suspend
* sys_monitor_get_arch_id
* sys_kernel_add_kcb
* sys_kernel_remove_kcb
* sys_kernel_suspend_kcb_sched
* sys_get_absolute_time

sys_trace_setup is not used by either x86_64 or ARMv7.

## Capability invocations
### Common to both ARMv7 and x86_64
These might be considered the core functionality of Barrelfish.
* CNodeCmd_Copy
* CNodeCmd_Create
* CNodeCmd_Delete
* CNodeCmd_GetSize
* CNodeCmd_GetState
* CNodeCmd_Mint
* CNodeCmd_Resize
* CNodeCmd_Retype
* CNodeCmd_Revoke
* DispatcherCmd_DumpCapabilities
* DispatcherCmd_DumpPTables - **VM-involved**
* DispatcherCmd_Properties
* DispatcherCmd_Setup
* FrameCmd_Identify
* IDCmd_Identify
* IPICmd_Send_Start
* IRQTableCmd_Delete
* IRQTableCmd_Set
* KernelCmd_Cap_has_relations
* KernelCmd_Clear_step
* KernelCmd_Copy_existing
* KernelCmd_Create_cap
* KernelCmd_Delete_foreigns
* KernelCmd_Delete_last
* KernelCmd_Delete_step
* KernelCmd_Domain_Id
* KernelCmd_Get_arch_id
* KernelCmd_Get_cap_owner
* KernelCmd_Get_core_id
* KernelCmd_Get_platform
* KernelCmd_Has_descendants
* KernelCmd_Identify_cap
* KernelCmd_Identify_domains_cap
* KernelCmd_Is_retypeable
* KernelCmd_Lock_cap
* KernelCmd_Nullify_cap
* KernelCmd_Register
* KernelCmd_Remote_relations
* KernelCmd_Retype
* KernelCmd_Revoke_mark_relations
* KernelCmd_Revoke_mark_target
* KernelCmd_Set_cap_owner
* KernelCmd_Unlock_cap
* MappingCmd_Destroy - handler NYI on any architecture
* MappingCmd_Modify - **VM-involved**
* VNodeCmd_Identify
* VNodeCmd_Map - **VM-involved**
* VNodeCmd_Unmap - **VM-involved**

### Peculiar to ARM
* DispatcherCmd_PerfMon (though this isn't even implemented...)
* KCBCmd_Clone
* KernelCmd_Spawn_core

### Peculiar to x86_64
Many are VM-related.
* DispatcherCmd_SetupGuest
* DispatcherCmd_Vmclear
* DispatcherCmd_Vmptrld
* DispatcherCmd_Vmread
* DispatcherCmd_Vmwrite
* IOCmd_Inb
* IOCmd_Ind
* IOCmd_Inw
* IOCmd_Outb
* IOCmd_Outd
* IOCmd_Outw
* IPICmd_Send_Init
* IRQDestCmd_Connect
* IRQDestCmd_GetCpu
* IRQDestCmd_GetVector
* IRQSrcCmd_GetVecEnd
* IRQSrcCmd_GetVecStart
* IRQTableCmd_Alloc
* IRQTableCmd_AllocDestCap
* KernelCmd_Add_kcb
* KernelCmd_GetGlobalPhys
* KernelCmd_IPI_Delete
* KernelCmd_IPI_Register
* KernelCmd_Remove_kcb
* KernelCmd_Setup_trace
* KernelCmd_Suspend_kcb_sched
* KernelCmd_Sync_timer
* NotifyCmd_Send
* PerfmonCmd_Activate
* PerfmonCmd_Deactivate
* PerfmonCmd_Write
* RAMCmd_Identify