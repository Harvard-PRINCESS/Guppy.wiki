Minutes from q&a session with Mothy, Simon Gerber, Reto Achermann and [name forgotten, but not gerd].

Skype meeting Friday, June 2 at 11:00am EST.

> We want their list of hardware setup.

> General advice they just gave: Do not trust any existing docs about capabilities

## DOCUMENTATION
- Is there documentation for hamlet? If not, is there someone we could talk to so we could help develop that documentation?

> ANSWER: There is no documentation for hamlet. Concrete layout of caps in memory. How can you retype? We are welcome to develop docs. 

> NOTE: All capability retyping is dynamic and involves destructing and constructing old and new capabilities resp. Retyping constraints are expressed as retyping code within monitor implementations.

- Is there complete documentation for the Virtual Memory design? The existing pdf doc seems to have predated the implementation.

> ANSWER: Very closely tied to capability system. They can send us the latest rejected virtual memory management paper.

- The Capability Management Docs seem to present many implementation options but do not clearly specify the working design (they might predate the implementation). We found some nice slides on Capabilities in the materials for the Barrelfish Workshop in Barcelona from 2010. Is this the actual implementation?  If not, are there any other such resources (visual things like slides to complement the documentation) that are more recent?

> ANSWER: As above, cap docs on their way

## TESTS and BENCHMARKS

> General note: There are tests in the tree that haven't run in 5 years or more. The regular tests are a subset of the usr/tests. They run some regular tests every night.

We understand that the test/benchmark suite has common parts and machine specific parts. Here are some assumptions we've made based on poking around (and would like to have confirmed or corrected):

- common tests should run on all supported platforms

> Answer: will wait on their test list

- things currently in the machine specific tests are things that are not universally implemented, but are expected to be some day.

> Answer: will wait on their test list

Depending on the response to the assumptions above, here are some behaviors we didn't quite understand:

- tests/SKB_CAP_STORAGE works on x86_84 but complains about too high an L1 index on ARMv7. 

> Answer: This is in their issue tracker

- 3 to 5 of the programs in usr/test and usr/bench don't work because of the same error: *vfs_bench.0 in alloc_mem() ..//lib/net_interfaces/interface_raw.c:102 Allocating memory region frame failed!* This happens when  a program 1) attempts to vfs_mount(NFS), as in usr/bench/vfs/vfs_bench.c or 2) calls tftp_client_connect(), as in usr/tests/tftpclient/main.c

> Answer: We are waiting for their list of working tests

Tests that are not able to run in x86_64:

1. module /x86_64/sbin/net-test

error msg: 

		net-test.0 in alloc_mem() ../lib/net_interfaces/interface_raw.c:102

		Allocating memory region frame failed!

		Aborted

2. module /x86_64/sbin/net_openport_test 50 100

error msg: 

		net_openport_tes.0 in alloc_mem() ../lib/net_interfaces/interface_raw.c:102

		Allocating memory region frame failed!

		Aborted

3. module /x86_64/sbin/tests/tftpclient

error msg:

		tftpclient.0 in alloc_mem() ../lib/net_interfaces/interface_raw.c:102

		Allocating memory region frame failed!

		Aborted

- on both x86_64 and ARMv7, test_create_l1l2_cnodes complains about potentially NYI functionality having to do with non-root cnode capability references

Finally, is there the expectation that there will also be machine specific tests that test functionality simply not available on all supported platforms?

## DSLS

- Is there a significant reason that flounder/mackerel aren't implemented in FoF? (or did they just significantly predate FoF)

> Answer: They did predate FoF. They could be rewritten in FoF. FoF makes unreadable C so maybe it is not a good idea. Except for Ming.

## OTHER

- It seems that some file systems are implemented as user level servers and others are compiled into the Monitor. How does one decide which file system belongs in which category?

> Answer: NFS client is compiled in and called directly from VFS, and sends messages to the network stack. The FAT filesystem makes a direct call, which was a student hack.

- What is the tool that translates XML files from vendors into mackerel files?

> Answer: Under no circumstances should you trust those files. It was just a 1-off thing. They manually add annotations.

- We have not experimented with ARM's FVP; before investing the time, we wanted to check if it is expected that the ARM (Fixed Virtual Platforms) FVP scripts work; is that the case? If not, what (if any) arm emulator have you used? (qemu vemm board emu, gem5, other)?

> Answer: They recommend ARM Fixed Virtual Platforms. Make debugging easy. They are accurate. Tests run automatically on those things. They like ARM FVP more thean QEMU. They used GEM5 in the past, but both QEMU and GEM5 were found to lack accuracy

- What is arch specific about the lua interpreter? (is it the loader?)

> Answer: Lua interpreter may have been a mistake. Nothing uses it except the Lua tests.

## CAPABILITIES

- Is there a list of capabilities that are not specific to the architecture, but that every architecture must support? We know that there is no Hamlet docs, but: is there some minimum set of caps that must be defined for an arch?

> Possible: build an ARM pagetable to be passed to an ARM core from x86. Pagetables are the only arch specific caps, that and x86's "IO spaces." Except them, all are implemented generically. Different levels of pagetable cap types within one arch exist to help with correctness assertions. We think the clear answer here is: **every cap is usable by every arch, but some caps are ABOUT some archs**


- It appears that every architecture also has its own set of capabilities -- is there a list of all those that an architecture must support.

> See above answer

- It appears that there are also capabilities that an architecture may support -- is it true that this list is unbounded (i.e., you can always define a new capability for a new architecture)?

> Skipped, but I think the answer is yes pursuant to above

- If we were to insert some capability definitions for a new architecture, it seems that they must meet some common higher level interface. What is that interface (or where do we find it)? The interface depends on some higher-level code that is necessarily still machine dependent (some architectures have pagetables for example, and some don't). After defining capabilities, how far up must we go until we hit the abstraction line of code that only makes reference to machine-independent capabilities.

> Answer: All phys mem referred to by caps. A cap type indicates how mem should be treated/viewed. Some caps refer to DRAM, some refer to devices. These get turned into kernel data structures. a RAM cap only refers to RAM, but can't do anything with it. Once you retype it to Frame, it can be mapped. But usually you retype to some kernel data structure. If there is a boundary between caps that described hardware properties of memory, and caps that describe RAM, it is there.

- The capability management doc mentions several implementation choices, e.g., how to handle double bookkeeping between per-dispatcher and per-core capability tables. Is the implementation of this management architecture-specific?

> ANSWER: As above, do not trust any cap docs.

- Does hamlet just define types (i.e., static semantics) or does it define types and actions (i.e., dynamic semantics)?

> ANSWER: just static, not dynamic. simple retyping constraints (in the definition of type A, i can specify the set of all types S that caps of type A can only be retyped into caps of type b in B. however, in system execution, a cap of type A can only be retyped into type b if it meets additional constraints expressed as code within the implementation of a monitor).
                                                                                                                             
## More general questions

We found the deck on how to port Barrelfish from the Barcelona workshop; are there other kinds of "howto" documents available that might not be on the Wiki or Barrelfish website? (We also welcome pointers to any documents that you think are particularly important for new fishermen?)

> Answer:No mention of one.

Our intended plan is to build a minimal Barrelfish kernel that we can begin to experiment with. Do you have any specific advice on what must go into such a system or what we should avoid putting into such a system?

> Answer: Order of porting difficulty. First, different board. Next, different SoC. Then, different version of processor. Then, different arch. This is not a hard and fast ordering. Porting to a "simple" arch such as AVR8 or RISCV32i might be easier than a very complex new SoC. Depends on complexity of target and similarity to existing targets.