# spawndomain

spawndomain is a library for:
* spawning domains
* manipulating arguments
* copying capabilities

The primary interactions with spawndomain proceed via a `spawninfo` struct. This retains referencess to a number of capabilities and capability nodes associated with the incipient dispatcher as it is being constructed.

To outline the workflow for spawning seen in `init`:
1. call `spawn_load_with_bootinfo` --- to be clear, this is a special-case usage: this is not intended to be used outside init. in a more typical case, what's called seems to be `spawn_load_image` or `spawn_load_with_args`.
2. by inspecting the produced spawninfo object, copy capabilities (`cap_copy`, in [lib/barrelfish](https://github.com/Harvard-PRINCESS/Guppy/wiki/Inventory-MD-code-in-Barrelfish-(ARM)-for-lib:-barrelfish) not spawndomain) over to the spawned dispatcher---for instance the root cnode cap, in the case of the memory server, or the kernel cap + a number of task-related caps, in the case of the monitor. in both cases endpoint caps are also passed along by modifying the spawninfo object.
3. finally, `spawn_run` and `spawn_free` are called. `spawn_run` just makes a call to `invoke_dispatcher`; `spawn_free` destroys certain caps---these were used in the generation of the DCB and are no longer needed locally.

## spawninfo struct exegesis
The top few entries---rootcn, taskcn, segcn, and pagecn---are used to store references to critical CNodes used by the dispatcher (details to follow). These are set up by a sequence of method calls or cap copies.

* rootcn is the root L1 CNode of the new dispatcher's cspace.
* taskcn is an L2 CNode holding a diverse variety of caps---see [here](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/include/barrelfish_kpi/init.h#L80) for enum listing. In the spawninfo struct, taskcn serves as a quick reference to the CNode referred to by the first slot of rootcn.
* rootcn_cap is a capability to the L1 CNode.
* dispframe is a capability to the piece of memory used by the dispatcher.

## functions
spawndomain exposes four endpoints for spawning new domains:
  * `spawn_load_image` - loads an ELF image _from binary_ with particular arguments, also sets up environment, *MD*
  * `spawn_load_with_args` - loads an ELF image _from module_ with particular arguments
  * `spawn_load_with_bootinfo` - used by `init`
  * `spawn_span_domain` - "copies" a domain, creating a dispatcher with the same vspace root and dispatcher frame contents

Given a module/binary image, these methods prepare a dispatcher control block and dispatcher to a state that supports the rest of lib/barrelfish. The general procedure followed by each one is:
* `spawn_setup_cspace` is used by all four endpoints to set up the initial cspace layout
* `spawn_setup_vspace` - creates vm pagetables, *MD*
* `spawn_setup_dispatcher` initializes the dispatcher state, *MI*

Methods for handling CLI arguments (all *MI*):

* `spawn_setup_env`, `spawn_setup_argcn`

Methods for copying capabilities (all *MI*):

* `spawn_setup_inherited_cap`,  `spawn_setup_inherited_caps`

**use cases of each one?**

### spawn_setup_cspace
One of the first things to happen in a domain spawn, after module mapping and finding the CPU type (when they occur). Following is an overview of the sequence of events:
1. root CNode rootcn is created
2. task CNode taskcn is created
3. slot_alloc CNode (?) is created under root
4. slot_alloc is called to allocate memory for DCB (producing a memory cap)
5. `dispatcher_create` is invoked to retype this memory cap to a dispatcher control block cap---this cap may be invoked to start off the dispatcher but the dispatcher itself _is not initialized_; this occurs later in the spawn process
6. the DCB cap is also installed into a slot in taskcn
7. the dispatcher receives an endpoint to itself by retyping the DCB cap into a slot in taskcn
8. child tracing (?) is set up
9. RAM is allocated, and basecn (?) becomes populated by one large retyped RAM type
Note that none of this has initialized the dispatcher itself: we are populating the spawninfo struct, maintaining pointers to a number of caps and cnodes. Dispatcher initialization occurs in `spawn_setup_dispatcher`.

### spawn_setup_vspace

This builds VM page tables, is machine dependent because it switches on arch to figure out what kinds of vnodes to create. See [spawn.c#L191](https://github.com/Harvard-PRINCESS/Guppy/blob/master/lib/spawndomain/spawn.c#L191)

### spawn_setup_dispatcher
This initializes the dispatcher itself.
1. the frame (chunk of memory) for the dispatcher is created and mapped into taskcn. dispframe retains a pointer to the capability.
2. the frame is mapped into a vspace (?)
3. the initial register state is set, core ID added, "eh information" (?), dispatcher state like disabled

## arch-specific functions
**spawndomain has an arch directory!**

* the way to load elf image
  * different binary loaded
  * different section header type
* the way to setup dispatcher registers
* use spawn_setup_vspace() to call vspace_create() to setup vspace, different VNode type to create in memory
* use spawn_determine_cputype() to return cpu type of the image 