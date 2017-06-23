# syscalls
[https://github.com/Harvard-PRINCESS/Guppy/wiki/Syscall-details](https://github.com/Harvard-PRINCESS/Guppy/wiki/Syscall-details)
* System call argument and Trapframe
* Machine-dependent system calls

# user modules
## init
Init domain code itself is almost totally constant across machines.

Machine-dependent segments:
* arch-specific paths for monitor and mem_serve modules - `MONITOR_NAME` and `MEM_SERV_NAME` preprocessor `#define`s in [init.c](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/usr/init/init.c#L24)

Machine-dependent dependencies:
init does many things whose implementations are **machdep** or rely on low level _libraries_
* in [init.c main](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/usr/init/init.c#L253) method: to make modules runnable: arch-specific methods to invoke dispatcher and capability
  * **invoke_kernel_get_code_id** is a system-dependent kernel cap invocation
  * disp_set_core_id from _libbarrelfish_ uses **curdispatcher()** which is machine-dependent - generally, passing to _libbarrelfish_ means you're getting close to machdep stuff
* in [bootstrap](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/usr/init/init.c#L114) method: spawning mem serv and monitor are done with lib _spawndomain_, which is also very low level
  * [cleaning up](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/usr/init/init.c#L160) the multiboot mapping: [manipulates](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/lib/spawndomain/multiboot.c#L151) **vspaces**, which are machine dependent as heck
  * the initialize fxns live in [spawn.c](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/usr/init/spawn.c) and both rely on _libbarrelfish_
    * initialize_mem_serv
    * initialize_monitor: monitor IO assignment, monitor system memory cap assignment are also controlled by `#define`s
  * _LMP_ is used extensively via `lmp_chan.h`

brief direct machdep index: capability invocations

brief dependency index: lib/barrelfish, lib/mm, lib/spawndomain, LMP

## mem_serv
* arch-specific MAXSIZEBITS (the max size of memory in allocator)
* guess_physicall_addr_start(): find the smallest physical address (Pandaboard is different)
## monitor
**arch directory is totally MD**
* the way to initialize monitor running on app core (not bsp core)
* the way to connect and bind monitor to request handler
* monitor server setup
* invoke_monitor_get_arch_id(): get local arch-specific core ID
## ramfsd: MI
## skb: MI
## kaluga
**octopus: propagate the events; kaluga: respond to those events**
* arch_startup(): find all the cores, init the octopus, create octopus record for each core
* omap44xx_startup(): find modules for pandaboard and start functions
* vfs lib included at build time: 
  * vfs - x86
  * vfs_noblockdev - k1om
  * vfs_ramfs - arm
* int_route_client lib: armv7 blocks driver_start function
## spawnd
* only the vfs lib included at build time: 
  * vfs - x86
  * vfs_noblockdev - k1om
  * vfs_ramfs - arm
## startd
* the vfs lib included at build time: 
  * vfs - x86
  * vfs_noblockdev - k1om
  * vfs_ramfs - arm
* init_environ(): get specific cpu type 
## drivers
### serial_kernel: MI
### usb_manager
* omap44xx.c includes the USB functionality of the pandaboard
### usb_keyboard: MI
## angler: MI
## fish
* acpi setup for x86 (used to poweroff and reset the system)

