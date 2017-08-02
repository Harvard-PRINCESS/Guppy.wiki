The Barrelfish system call layer is extensively architecture-dependent but shares a common overall structure across all implemented architectures. The overall structure of the system call layer is as follows:
* invocations layer in libbarrelfish: this accepts arguments from the user and structures them (e.g. converting types or bitpacking) for the system call layer on the architecture in use.
* exception handling: first instructions post-trap; saves registers and branches to architecture-specific sys_syscall.
* sys_syscall: some setup (e.g. set dispatcher disabled bit), then switch to the appropriate handler by syscall number. argument marshaling for return.
* most cases are invocations (SYSCALL_INVOKE): these are switched by a large function table to individual "handle_" functions (e.g. handle_dispatcher_setup) which usually pull arguments out of the trapframe to call the generic method (most of which are found in kernel/syscall.c with names prefixed by "sys_", though many invocations involving the kernel capability are instead found in kernel/monitor.c with names prefixed by "monitor_"). some of these invocations are inherently architecture-dependent, e.g. ones dealing with page table cap invocations.

TODO:
* list generic syscall handlers, interfaces
* list generic and arch-dependent invocation interface
* list necessary architecture-dependent syscalls/invocations (SYSCALL_DEBUG, VM cap invocations)

The contents of the architecture-dependent portions are responsible primarily for routing arguments from the generic user portion to the generic system portion, and secondarily for implementing inherently architecture-dependent call functionality. SYSCALL_DEBUG is a typical architecture-dependent system call: the other ubiquitous set are the invocations involved in the VM system of the architecture in use.

For code synthesis: the common arch-dependent portions of the system call layer are mostly responsible for routing arguments between the side facing generic user code (libbarrelfish invocations) and the side facing generic system code: for instance, the argument marshaling can be left up to the synthesizer to decide. The VM portion, unanchored from generic system code, otherwise has to agree with the memory management end of libbarrelfish.

For a per-architecture call listing look [here](https://github.com/Harvard-PRINCESS/Guppy/wiki/Syscall-details).