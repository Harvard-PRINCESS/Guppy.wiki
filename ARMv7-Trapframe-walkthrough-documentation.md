https://github.com/Harvard-PRINCESS/Guppy/issues/93


1. understand the organization of arm trapframe in barrelfish
   - `struct registers_arm_syscall_args`/`struct register_arg`: in [include/arch/arm/barrelfish_kpi/registers_arch.h](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/include/arch/arm/barrelfish_kpi/registers_arch.h), there is defined a union type `register_arg` which either contains a named set of register names (r0, r1, r2, etc.) or syscall arguments (arg0, arg1, stack, pc, etc.). An instance of this struct is passed around the ARM/ARMv7 specific system calls in [kern/arch/armv7/syscall.c](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/kernel/arch/armv7/syscall.c).
    - where is it populated?
    - where is it otherwise manipulated?

2. understand those assembly code that is relevant to syscall and trapframe (especially those registers)
3. try to refactor the structure of trapframe, change it into capability
