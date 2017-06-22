# syscalls
[https://github.com/Harvard-PRINCESS/Guppy/wiki/Syscall-details](https://github.com/Harvard-PRINCESS/Guppy/wiki/Syscall-details)
* System call argument and Trapframe
* Machine-dependent system calls

# user modules
## init
* arch-specific name and path for monitor and mem_serve modules
* to make modules runnale: arch-specific methods to invoke dispatcher and capability
* initialize_monitor: monitor IO assignment, monitor system memory cap assignment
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
* only the vfs lib included at build time: 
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

