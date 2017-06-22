A *capability* is a permissions token that grants the possessor to access a data object. In Barrelfish, all memory-based resources are referred by capabilities.

> The Barrelfish memory system is based on exposing both physical
> resources and virtual memory mappings directly to application
> runtimes, rather than hiding them behind a kernel abstraction like
> Linux does.  This is a rather different tradeoff - to migrate a domain
> you would need to rebuild the page table mappings yourself, and this
>  would involve a certain amount of capability (pointer) swizzling at
>  the far end.
> 
>  The good news is that the capability system makes it straightforward
>  to virtualize the namespace of the process, and Barrelfish's
>  RBED-based per-core scheduler provides good performance isolation.
[Mothy](https://lists.inf.ethz.ch/pipermail/barrelfish-users/2015-August/001396.html)


### Things to read

- Levy, *[Capability-Based Computer Systems](http://homes.cs.washington.edu/~levy/capabook/)*, particularly [Chapter 1](http://homes.cs.washington.edu/~levy/capabook/Chapter1.pdf) about capabilities conceptually.
- [The sel4 capability system](https://www.cl.cam.ac.uk/research/security/ctsrd/cheri/workshops/pdfs/20160423-sel4-capabilities.pdf)

If I'm going to use capabilities for BF, what should I read?
- Mothy, "[Re: Capabilities in Barrelfish](https://lists.inf.ethz.ch/pipermail/barrelfish-users/2015-August/001396.html)"
- Mothy, "[Capabilities in Barrelfish](https://www.cl.cam.ac.uk/research/security/ctsrd/cheri/workshops/pdfs/20160423-cheri-barrelfish.pdf)" PPT
- [Capability Management Documentation](http://www.barrelfish.org/publications/TN-013-CapabilityManagement.pdf)

Code
- [barrelfish/capabilities/caps.hl](https://github.com/Harvard-PRINCESS/barrelfish/blob/master/capabilities/caps.hl) is the hamlet file that defines capabilities. Note that some are common across archs, while some are arch-specific.

### Questions about capabilities

- RE: capabilities and synthesizing new machine dependent code. If we were to insert some capability definitions for a new arch they must meet some common higher level interface. What is that interface? The interface depends on some higher-level code that is necessarily still machine dependent (some archs have pagetables for example, and some don't). After defining capabilities, how far up must we go until we hit the abstraction line of code that only makes reference to common-across-archs capabilities.

- Does memory object treatment differ across architectures? (does this have to do with the question above) -- how is shared memory coordinated across different cores? more generally do deletions and revocations require the monitor to be some kind of aware of what other archs have done with the things?

- There is no hamlet documentation. This point is mentioned already in the Harvard-Princess/Guppy Wiki page on Questions for the ETH Skype meeting

- The capability management doc mentions several implementation choices here and there, for example how to handle double bookkeeping between per-dispatcher and per-core capability tables. Did they go with one choice? Does it vary arch-to-arch? 

### 5/26 group meeting notes

- capability management document was hard to understand for mark and crystal
- barrelfish documentation > 20 pdfs > capability management
- will tie into understanding hamlet - basically a bunch of types that are
  records that are append only, couple of special operators, 2 kinds of
  inheritance
- the management stuff that is tricky is that capabilities stored in two palces
  local for dispatcher and in table across core 
- in document they suggest ways to manage capabilities
- the docs predate hamlet
- one question: if u can read filet of fish documents, is this stuff
  implemented in hamlet - some of the kerywords are they operational? the types
  are really just header generators, but it seems odd that they would write
  hamlet in filet of fish if there are no dynamic sematnics - ming wonders if
  there is no updated documentation because hamlet encodes this stuff
  automatically now so that you don't have to write a bunch of capability
  handling code 
- they didn't make too clear in what they were mentioned what you have to do
- when you're writing user programs and what is kernel functionality
- also read communication one, talks about flounder
- also read barrelfish, a practical guide     

### Answers

From http://www.barrelfish.org/publications/gerber-master-vm.pdf

"The solution we have come up with is to store the physical address of the first page
table entry of the mapping in the capability as well as the number of pages belonging to
the mapping and the offset in the physical range identified by the capability. However,
storing three more 64 bit values in the capabilities means that we have to increase the
capability size to 128 bytes. On the other hand, we only need one capability per mapping
and thus the overhead of storing 128 byte sized capabilities is much smaller than for
shadow page tables. The reason why the mapping state has to be inside the capabilities
themselves is because capabilities are the only place in-kernel where state can be stored."

### Derivation Hierarchy
https://github.com/Harvard-PRINCESS/Guppy/blob/dev/capabilities/caps.png