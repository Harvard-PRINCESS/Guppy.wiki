This is where we keep questions for the Barrelfish team at ETH Zurich

Skype meeting Friday, June 2 at 11:00am EST.

## DOCUMENTATION
- Is there documentation for hamlet? If not, is there someone we could talk to so we could help develop that documentation?

- Is there complete documentation for the VM design? The existing pdf doc seems to have predated the implementation.

- The Capability Management Docs seem to present many implementation options but do not clearly specify the working design (they might predate the implementation). We found some nice slides on Capabilities in the materials for the Barrelfish Workshop in Barcelona from 2010. Is this the actual implementation?  If not, are there any other such resources (visual things like slides to complement the documentation) that are more recent?

## TESTS and BENCHMARKS

We understand that the benchmark suite has common parts and machine specific parts. Here are some assumptions we've made based on poking around (and would like to have confirmed or corrected):

- common tests should run on all supported platforms

- things currently in the machine specific tests are things that are not universally implemented, but are expected to be some day.

Depending on the response to the assumptions above, here are some behaviors we didn't quite understand:

- tests/SKB_CAP_STORAGE works on x86_84 but complains about too high an L1 index on ARMv7. 

- 3 to 5 of the programs in usr/test and usr/bench don't work because of the same error: *vfs_bench.0 in alloc_mem() ..//lib/net_interfaces/interface_raw.c:102 Allocating memory region frame failed!* This happens when  a program 1) attempts to vfs_mount(NFS), as in usr/bench/vfs/vfs_bench.c or 2) calls tftp_client_connect(), as in usr/tests/tftpclient/main.c

- on both x86_64 and ARMv7, schedtest complains about potentially NYI functionality having to do with non-root cnode capability references

Finally, is there the expectation that there will also be machine specific tests that test functionality simply not available on all supported platforms?

## DSLS

- is there a significant reason that flounder/mackerel aren't implemented in FoF? (or did they just significantly predate FoF)

## OTHER

- machine dependence of VFS implementation -- what other normally machine independent layers are incompletely implemented?

- code composer/RDF translation tool from targetDB XML to mackerel?

- do any of the ARM/KEIL FVP scripts actually work? if not, what is the primary arm emulator? (qemu vemm board emu, gem5 -- which we have had issues with, ??)

- quick summary of what is arch specific about lua interpreter? (is it the loader?)

## CAPABILITIES


- RE: capabilities and synthesizing new machine dependent code. If we were to insert some capability definitions for a new arch they must meet some common higher level interface. What is that interface? The interface depends on some higher-level code that is necessarily still machine dependent (some archs have pagetables for example, and some don't). After defining capabilities, how far up must we go until we hit the abstraction line of code that only makes reference to common-across-archs capabilities.

- The capability management doc mentions several implementation choices here and there, for example how to handle double bookkeeping between per-dispatcher and per-core capability tables. Did they go with one choice? Does it vary arch-to-arch? 

- one question: if u can read filet of fish documents, is this stuff
  implemented in hamlet - some of the kerywords are they operational? the types
  are really just header generators, but it seems odd that they would write
  hamlet in filet of fish if there are no dynamic sematnics - ming wonders if
  there is no updated documentation because hamlet encodes this stuff
  automatically now so that you don't have to write a bunch of capability
  handling code                                                                                                                                                                                             

