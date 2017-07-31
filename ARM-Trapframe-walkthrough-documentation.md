Issue: [#93](https://github.com/Harvard-PRINCESS/Guppy/issues/93)

If you are confused about anything conceptual regarding threads/dispatching in
BarrelfishOS, read: ["Thread Dispatching in
Barrelfish"](http://www.diva-portal.org/smash/get/diva2:731492/FULLTEXT01.pdf) -
I found this much more clear than the documentation.

# BarrelfishOS ARM trapframe organization

- The equivalent of `struct trapframe` is `struct registers_arm`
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
            - the function `sys_sysall` on [L1287](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/kernel/arch/armv7/syscall.c#L1287) is the system call dispatch routine - it disables the current DCB, loads `syscall_args` from `arch_registers_state_t` argument, runs the system call, then re-enables the DCB.
- `arch_registers_state_t` - this is just an opaque reference for `registers_arm` - see [registers_arch.h#L94](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/include/arch/arm/barrelfish_kpi/registers_arch.h#L94)

- `struct dispatcher_shared_arm` - MD ARM kernel/user shared dispatcher struct - this is the scheduling unit of an ARM thread's domain of execution
    - This is defined in [include/target/arm/barrelfish_kpi/dispatcher_shared_target.h](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/include/arch/arm/barrelfish_kpi/dispatcher_shared_target.h)
    - Recall (from "Thread Dispatching in Barrelfish"):
> The dispatcher module resides in both kernel and user space.  Part of it is accessible only to the CPU driver and part of it is shared between kernel and user space and part of it resides only in user space. Since the kernel is the one that schedules the dispatchers, it is responsible for restoring its state and resuming execution. This is the reason that the part of the dispatcher that is shared, contains fields like its entry points, its save areas, the time scheduled to execute and so on. On the other hand, the part of it that handles threads can is restricted to operate in user space since the CPU driver is not at all involved in that functionality.

    - it has fields for three instances of `registers_arm` that are used by the kernel during scheduling of dispatchers. Recall that the kernel schedules dispatchers (not userspace), so these fields are used by the *kernel* for saving/restoring thread frame:
        - *disabled mode* - dispatcher is not running the thread code, it is handling scheduling issues, managing thread queues and Thread Control Blocks and running dispatchercode in general 
        - *enabled mode* - dispatcher is running program code
        - `dispatcher_shared_arm->enable_saved_area` - where state is stored during enabled mode
        - `dispatcher_shared_arm->disable_saved_area` - where state is stored during disabled mode
        - `dispatcher_shared_arm->trap_saved_area`  - still unclear



# Tracing C trapframe back to machine code

# Refactoring trapframe/making trapframes into capabilities
