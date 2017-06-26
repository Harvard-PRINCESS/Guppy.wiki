* [spawndomain](https://github.com/Harvard-PRINCESS/Guppy/wiki/Inventory-MD-code-in-Barrelfish-(ARM)-for-lib:-spawndomain)
* [barrelfish](https://github.com/Harvard-PRINCESS/Guppy/wiki/Inventory-MD-code-in-Barrelfish-(ARM)-for-lib:-barrelfish)

# acpica 
* not designed for armv7
# pci 
* not designed for armv7
# acpi_client 
* not designed for armv7
# octopus
* 32-bit arch needs (uint32_t) constraint
# pager
* VSPACE_BEGIN definition: hardcoded for ARM pmap
# thc
* stack allocation
* execution on an alternative stack (assembly code included)
* AWE execution (assembly code included)
* per-thread state
# bench 
**(it has arch directory)**
* the way to initialize benchmark library
# openssl
* sha512 - encoding method
# newlib (to be continued)
* libgloss: code specific to particular platforms on which library will be used
* newlib:
  * libc
  * libm
# numa
* different page size
# posixcompat
* CURRENT_CPU_TYPE defination
* the vfs lib included at build time:
  * vfs - x86_64
  * vfs_noblockdev - k1om x86_32 armv7 armv8
* call sys_debug_hardware_timer_hertz_read() in /lib/barrelfish/arch/arm/sys_debug.c

(TO DO: in /include/arch/arm/barrelfish/syscall_arch.h, the "actual" system call function?)
# cxx
(to be continued)


