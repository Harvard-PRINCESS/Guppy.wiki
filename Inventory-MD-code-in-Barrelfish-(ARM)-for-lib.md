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
# spawndomain 
**(it has arch directory)**
* the way to load elf image
  * different binary loaded
  * different section header type
* the way to setup dispatcher registers
* use spawn_setup_vspace() to call vspace_create() to setup vspace, different VNode type to create in memory\
* use spawn_determine_cputype() to return cpu type of the image 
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
# barrelfish 
**(it has arch directory)**
* domain.c 
  * x86 share LDT state between all dispatchers, but ARM doesn't have LDT 
  * spanning a domain fails in ARM
* dispatcher context switch (low level C code)
* vnode setup and page mappings
* system call wrappers
* debug stuff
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


