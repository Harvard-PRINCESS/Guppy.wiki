# Overview
The Barrelfish system call layer is extensively architecture-dependent but shares a common overall structure across all implemented architectures. The overall structure of the system call layer is as follows:
* invocations layer in libbarrelfish: this accepts arguments from the user and structures them (e.g. converting types or bitpacking) for the system call layer on the architecture in use.
* exception handling: first instructions post-trap; saves registers and branches to architecture-specific sys_syscall.
* sys_syscall: some setup (e.g. set dispatcher disabled bit), then switch to the appropriate handler by syscall number. argument marshaling for return.
* most cases are invocations (SYSCALL_INVOKE): these are switched by a large function table to individual "handle_" functions (e.g. handle_dispatcher_setup) which usually pull arguments out of the trapframe to call the generic method (most of which are found in kernel/syscall.c with names prefixed by "sys_", though many invocations involving the kernel capability are instead found in kernel/monitor.c with names prefixed by "monitor_"). some of these invocations are inherently architecture-dependent, e.g. ones dealing with page table cap invocations.

The contents of the architecture-dependent portions are responsible primarily for routing arguments from the generic user portion to the generic system portion, and secondarily for implementing inherently architecture-dependent call functionality. SYSCALL_DEBUG is a typical architecture-dependent system call: the other ubiquitous set are the invocations involved in the VM system of the architecture in use.

For code synthesis: the common arch-dependent portions of the system call layer are mostly responsible for routing arguments between the side facing generic user code (libbarrelfish invocations) and the side facing generic system code: for instance, the argument marshaling can be left up to the synthesizer to decide. The VM portion, unanchored from generic system code, otherwise has to agree with the memory management end of libbarrelfish.

## TODO
* list generic and arch-dependent invocation interface
* list necessary architecture-dependent syscalls/invocations (SYSCALL_DEBUG, VM cap invocations)

# Listings
For a per-architecture call listing look [here](https://github.com/Harvard-PRINCESS/Guppy/wiki/Syscall-details).
## Generic system call handlers
It's a good bet that these are the necessary/important ones. Look to the ones supported by ARM. All but sys_trace_setup appear in x86_64.
* [ARM] sys_print
* [ARM] sys_yield
* sys_suspend
* [ARM] sys_monitor_handle_has_descendants
* [ARM] sys_dispatcher_dump_ptables
* [ARM] sys_dispatcher_dump_capabilities
* [ARM] sys_monitor_get_core_id
* sys_monitor_get_arch_id
* [ARM] sys_handle_vnode_identify
* [ARM] sys_handle_frame_identify
* [ARM] sys_delete
* [ARM] sys_revoke
* [ARM] sys_get_state
* [ARM] sys_get_size_l1cnode
* sys_trace_setup (unused...)
* [ARM] sys_idcap_identify
* sys_kernel_add_kcb
* sys_kernel_remove_kcb
* sys_kernel_suspend_kcb_sched
* [ARM] sys_handle_kcb_identify
* sys_get_absolute_time
* [ARM] sys_monitor_register
* [ARM] sys_monitor_domain_id
* [ARM] sys_monitor_nullify_cap
* [ARM] sys_cap_has_relations
* [ARM] sys_monitor_delete_foreigns
* [ARM] sys_monitor_revoke_mark_rels