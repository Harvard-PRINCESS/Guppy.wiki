# syscalls
[https://github.com/Harvard-PRINCESS/Guppy/wiki/Syscall-details](https://github.com/Harvard-PRINCESS/Guppy/wiki/Syscall-details)
* System call argument and Trapframe
* Machine-dependent system calls

# user modules

(ideally the pages will also contain: high-level functionality, list of arch-dependent portions, their high-level functionality, and links to lib descriptions)

## factored out

* [init](https://github.com/Harvard-PRINCESS/Guppy/wiki/Inventory-MD-code-in-Barrelfish-(ARM):-init)
* [mem_serv](https://github.com/Harvard-PRINCESS/Guppy/wiki/Inventory-MD-code-in-Barrelfish-(ARM):-mem_serv)
* [monitor](https://github.com/Harvard-PRINCESS/Guppy/wiki/Inventory-MD-code-in-Barrelfish-(ARM):-monitor)
* ramfsd is MI
* skb is MI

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

