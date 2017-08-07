# ARM register state management (trap frames) in BarrelfishOS

**Issue**: [#93](https://github.com/Harvard-PRINCESS/Guppy/issues/93)

This is a code walkthrough of the dispatcher "trap frame" handling for the ARM
architecture in BarrelfishOS. It covers:
* what the important data structures for ARM register state management are,
* how they are used by the CPU driver in an exception handler
* how they are used in the lib/barrelfish thread subsystem
* some thoughts on whether we can "capability-ize" these data structures

(Note: I found ["Thread Dispatching in
Barrelfish"](http://www.diva-portal.org/smash/get/diva2:731492/FULLTEXT01.pdf)
to be very helpful in my understanding of the conceptual entities in the
thread/dispatcher subsystems).

# Data Structures

- The equivalent of what we would call `struct trapframe` for ARM architectures is `struct registers_arm`
    - This is defined in [include/arch/arm/barrelfish_kpi/registers_arch.h](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/include/arch/arm/barrelfish_kpi/registers_arch.h). 
    - `registers_arm` is a union type which either contains data that can be referenced through either:
       - a field of type `struct registers_arm_named`, which identifies the data as a set of ARM register names (r0, r1, r2, etc.) 
       - a field of type `registers_arm_syscall_args` which identifies the data as syscall arguments (arg0, arg1, stack, pc, etc.)
    - So the union maps r0 -> arg0, r1 -> arg1, etc. (it partially defines the mapping from MD arch trapframe to MI trapframe because you end up accessing the same data whether by `syscall_args` or `register_arm_syscall_args`).
    - How is this struct used in Barrelfish kernel ARM arch code?
        - In [kern/arch/armv7/syscall.c](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/kernel/arch/armv7/syscall.c):
            - many of the MI capability system calls (sys_*) are wrapped around
            by routines (`handle_*()` in this file) that pull the MD arguments
            from the `registers_arm_syscall_args`
            - the MD system calls (wrappers) are mapped into MI
            capabilities/capability operations in the map `invocations` on
            [L989](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/kernel/arch/armv7/syscall.c#L989)
                - for example, `handle_copy` ARM-MD system call is mapped to
                `CNodeCmd_Copy` system call on the `ObjType_L1CNode` capability.
            - the function `sys_syscall` on [L1287](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/kernel/arch/armv7/syscall.c#L1287) is the system call dispatch routine - it disables the current DCB, loads `syscall_args` from `arch_registers_state_t` argument, runs the system call, then re-enables the DCB.
- `arch_registers_state_t` - this is just an opaque reference for `registers_arm` - see [registers_arch.h#L94](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/include/arch/arm/barrelfish_kpi/registers_arch.h#L94)

- `struct dispatcher_shared_arm` is the MD ARM kernel/user shared dispatcher struct - this is the scheduling unit of an ARM thread's domain of execution, and contains the `registers_arm` instances that are used to load/save the trapframe on a context switch.
    - This is defined in [include/target/arm/barrelfish_kpi/dispatcher_shared_target.h](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/include/arch/arm/barrelfish_kpi/dispatcher_shared_target.h)
    - it has fields for three instances of `registers_arm` that are used by the kernel during scheduling of dispatchers. Recall that the kernel schedules dispatchers (not userspace), so these fields are used by the *kernel* for saving/restoring thread frame:
        - *disabled mode* - dispatcher is not running the thread code, it is handling scheduling issues, managing thread queues and Thread Control Blocks and running dispatchercode in general 
        - *enabled mode* - dispatcher is running program code
        - `dispatcher_shared_arm->enable_saved_area` - where state is stored during enabled mode
        - `dispatcher_shared_arm->disable_saved_area` - where state is stored during disabled mode
        - `dispatcher_shared_arm->trap_saved_area`  - where state is stored during trap
    - Recall (from ["Thread Dispatching in Barrelfish"](http://www.diva-portal.org/smash/get/diva2:731492/FULLTEXT01.pdf)):
> The dispatcher module resides in both kernel and user space.  Part of it
> is accessible only to the CPU driver and part of it is shared between kernel
> and user space and part of it resides only in user space. Since the kernel is                                                                                                                             
> the one that schedules the dispatchers, it is responsible for restoring its
> state and resuming execution. This is the reason that the part of the 
> dispatcher that is shared, contains fields like its entry points, its save 
> areas, the time scheduled to execute and so on. On the other hand, the part of
> it that handles threads can is restricted to operate in user space since the 
> CPU driver is not at all involved in that functionality. 

# ARM register state management - Userland
- [lib/barrelfish/include/threads_priv.h](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/lib/barrelfish/include/threads_priv.h) - the MI thread struct
        - the thread struct has references to its register state (type `arch_registers_state_t`) the exception handler function to call on a system call (type `exception_handler_fn`)
- [lib/barrelfish/arch/arm/dispatch.c](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/lib/barrelfish/arch/arm/dispatch.c)
    - this is what I would equate with the thread switch code in OS/161. It is okay for this to be in userland because all of the thread code is there (see `lib/barrelfish/include/thread*`)
        - `disp_save_context` - unload trap frame
        - `disp_resume_context` - restore trap frame
        - `disp_resume` - resume execution of dispatcher and certain registers state
        - `disp_switch` - switch between two registers states
        - `disp_save` - save current registers state and yield CPU
- [lib/barrelfish/arch/arm/syscall.S](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/lib/barrelfish/arch/arm/dispatch.c)
        - this is the assembly code run **by the dispatcher** before it enters/when it leaves a system call
        - it just enforces the ARM calling convention

# ARM register state management - Microkernel
- The assembly code that does the trapframe loading/saving is [kernel/arch/armv7/exceptions.S](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/kernel/arch/armv7/exceptions.S)
    - `save_context` is a macro which saves the CPU register state into a ARM shared dispatcher struct
        - Addendum: ARM has a ["Saved Program Status Register"](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0473c/Babiahfb.html), which is a register storing a pointer to the location to unload the frame contents into. This status bits of this register are updated on a context switch to save information about the context that is being saved.
            > The SPSR is used to store the current value of the CPSR when an exception is taken so that it can be restored after handling the exception. Each exception handling mode can access its own SPSR. User mode and System mode do not have an SPSR because they are not exception handling modes.
    -  exception.S primarily holds the routine `exception_vectors`, which switches on system calls, prefetch aborts, data aborts, hypervisor traps, IRQ and FIQ interrupts.
        - In the exception handlers that need to context switch, there is a call to (the ASM version of) `get_dispatcher_shared_arm` and then a call to `save_context` to save the register contents to the dispatcher `registers_arm` instances.
    - The `exception_vectors' routine is installed in RAM in `paging_map_vectors` at [kernel/arch/armv7/paging.c#L139](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/kernel/arch/armv7/paging.c#L139)
    - `paging_map_vectors` is called in the ARM BSP initialization routine at [kernel/arch/armv7/init.c#L244](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/kernel/arch/armv7/init.c#L244)

# Refactoring trapframe/making trapframes into capabilities

- From the BarrelfishOS documentation it is claimed that dispatchers are already encapsulated as capabilities.
    - Because the ARM trapframe is entirely encompassed within the shared ARM dispatcher, unless we want to have the trapframe be a *different* capability than the dispatcher, it seems to me that our bases are convered by the dispatcher capability.
- I can't think of any use cases for the user to be able to access the kernel trapframe - the dispatcher cannot be running while the trap frame is factually representative of its state (because it is in an exception being handled by the CPU driver). However I may just not be thinking big enough... any ideas?
- I think we should wait to see what Ming invents re: trapframe loading/saving to see how the refactoring should go - there isn't that much code that would need to be changed (just that which is enumerated above), but I am hesitant because the refactor ought to be done to accomodate Alewife, it seems a little funky if its the other way around.
