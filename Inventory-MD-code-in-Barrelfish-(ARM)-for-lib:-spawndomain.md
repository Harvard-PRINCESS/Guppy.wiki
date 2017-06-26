# spawndomain

spawndomain is a library for:
* spawning domains
* manipulating arguments
* copying capabilities

The primary interactions with spawndomain proceed via a `spawninfo` struct.

To outline the init workflow for spawning:
1. call `spawn_load_with_bootinfo` --- to be clear, this is a special-case usage: this is not intended to be used outside init. in a more typical case, what's called seems to be `spawn_load_image` or `spawn_load_with_args`.
2. by inspecting the produced spawninfo object, copy capabilities (`cap_copy`, in [lib/barrelfish](https://github.com/Harvard-PRINCESS/Guppy/wiki/Inventory-MD-code-in-Barrelfish-(ARM)-for-lib:-barrelfish) not spawndomain) over to the spawned dispatcher---for instance the root cnode cap, in the case of the memory server, or the kernel cap + a number of task-related caps, in the case of the monitor. in both cases endpoint caps are also passed along by modifying the spawninfo object.
3. finally, `spawn_run` and `spawn_free` are called. `spawn_run` just makes a call to `invoke_dispatcher`; `spawn_free` destroys certain caps---these were used in the generation of the DCB and are no longer needed locally.

## arch-specific
**spawndomain has an arch directory**
* the way to load elf image
  * different binary loaded
  * different section header type
* the way to setup dispatcher registers
* use spawn_setup_vspace() to call vspace_create() to setup vspace, different VNode type to create in memory
* use spawn_determine_cputype() to return cpu type of the image 