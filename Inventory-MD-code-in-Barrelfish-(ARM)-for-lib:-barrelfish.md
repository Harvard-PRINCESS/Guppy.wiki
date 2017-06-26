# library functions

# arch specific
**(lib/barrelfish has an arch directory)**
* domain.c 
  * x86 share LDT state between all dispatchers, but ARM doesn't have LDT 
  * spanning a domain fails in ARM
* dispatcher context switch (low level C code)
* vnode setup and page mappings
* system call wrappers
* debug stuff