Discussion on this topic should be preceded by a detailed read of dholland's inventory of machine dependent code in OS/161 and NetBSD found here: https://github.com/Harvard-PRINCESS/Guppy/blob/master/inventory.pdf

One should also familiarize yourself with the corresponding MD code from the OS/161 implementation, which is relatively neatly organized into the kernel/arch directory:

https://github.com/Harvard-PRINCESS/os161-princess/tree/master/os161-finch/src/kern/arch/mips
https://github.com/Harvard-PRINCESS/os161-princess/tree/master/os161-finch/src/kern/arch/sys161

1. Where are the functions traditionally associated with locore? We know that most of these code chunks are embedded in the CPU driver, but 
 * first, which are not, and where are they?
 * for the items that are in the CPU driver, where are they? 
 * how does their organization and implementation differ from OS/161?
Note that OS/161's concept of locore is substantially narrower than the traditional Unix one.
2. For the most part, OS/161 implements only MI syscalls. As per the inventory, call marshaling and trap frame handling are MD, but the syscalls themselves should be MI, particularly with the small number of OS/161 syscalls
 * does barrelfish have any fundamentally MD syscalls? 
 * Note that VM-related syscalls _shouldn't_ be MI. The following capability discussion _should_ correspond to the implementation and justify why: ie, while userlevel processes can access MMU objects, the retyping of capabilities in the syscall implementation _should_ ensure that the syscall itself is MI, relying only on a "baked in" description of the target MMU's structure via the capability type system (woah! that's a sentence..)
[question from dholland: what reason do we have to think this is true?]
 * Hence, we are specifically looking for MD syscalls such that the syscall itself is meaningful and invokable on one architecture but meaningless and not invokable on another.