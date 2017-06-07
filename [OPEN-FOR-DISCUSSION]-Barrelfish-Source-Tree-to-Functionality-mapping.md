Discussion on this topic should be preceded by a detailed read of dholland's inventory of machine dependent code in OS161 and netBSD found here: https://github.com/Harvard-PRINCESS/Guppy/blob/master/inventory.pdf

One should also familiarize yourself with the corresponding MD code from the OS161 implementation, which is relatively neatly organized into the kernel/arch directory:

https://github.com/Harvard-PRINCESS/os161-princess/tree/master/os161-finch/src/kern/arch/mips

1. Where are the functions traditionally associated with locore? We know that most of these code chunks are embedded in the CPU driver, but 
 i. first, which are not, and where are they?
 ii. for the items that are in the CPU driver, where are they? 
 iii. how does their organization and implementation differ from OS161?
2. For the most part, OS161 implements only MI syscalls. As per the inventory, call marshaling and trap frame handling are MD, but the syscalls themselves should be MI, particularly with the small number of OS161 syscalls
 i. does barrelfish have any fundamentally MD syscalls? 
 ii. Note that VM-related syscalls _shouldn't_ be MI. The following capability discussion _should_ correspond to the implementation and justify why: ie, while userlevel processes can access MMU objects, the retyping of capabilities in the syscall implementation _should_ ensure that the syscall itself is MI, relying only on a "baked in" description of the target MMU's structure via the capability type system (woah! that's a sentence..)
 ii. Hence, we are specifically looking for MD syscalls such that the syscall itself is meaningful and invokable on one architecture but meaningless and not invokable on another.