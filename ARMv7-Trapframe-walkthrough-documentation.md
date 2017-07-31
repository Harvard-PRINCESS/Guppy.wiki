Issue: [#93](https://github.com/Harvard-PRINCESS/Guppy/issues/93)

# BarrelfishOS ARM trapframe organization

- The equivalent of `struct trapframe` is `struct registers_arm` in [include/arch/arm/barrelfish_kpi/registers_arch.h](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/include/arch/arm/barrelfish_kpi/registers_arch.h). 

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

# Tracing C trapframe back to machine code

# Refactoring trapframe/making trapframes into capabilities
