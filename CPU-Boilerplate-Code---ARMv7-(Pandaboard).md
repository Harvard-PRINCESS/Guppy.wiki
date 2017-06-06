# /kernel/arch/armv7/boot.S 
call boot_bsp_core()

# boot_bsp_core() in /kernel/arch/armv7/boot_driver.c
* assign pointer/cpu_driver_entry/cpu_driver_base
* grab the multiboot header and find the cmdline
* initialize the serial port driver
* initialize the spinlock
* get the memory map and assign RAM region
* fill in the boot date structure for the CPU driver (initialize KCB here)
* start bsp core and execute cmdline
* paging_init()
  * l1 entry: l1_low, l1_high
  * l2 entry: l2_vec
  * memset to 0
  * pass the address to boot_core_data structure (CPU driver)
  * map the first 2GB 1-1 mapping
  * map the next 1GB 1-1 mapping (RAM)

* **switch_and_jump()** switch page tables and turn to arch_init()
  * target: cpu_driver_entry

# /kernel/arch/armv7/bsp_start.S
call arch_init()

# arch_init() in /kernel/arch/armv7/init.c
execute inside the kernel 

pointer relocate to their virtual address, and low mapping enabled but no longer be accessed
* paging_load_pointers() knows where the kernel page tables are
* reinitialize the serial port - move to high memory
* get global lock address
* paging mmu check (_something wrong here, always returns true_)
* get build ID
* initialize cmdline (the command in menu.lst)
* initialize exception stack pointers
* relocate the KCB to new address (high memory)
* initialize GIC
* call arm_kernel_startup()

# arm_kernel_startup() in /kernel/arch/armv7/startup_arch.c
* check whether cpu is bsp or not
* if yes, check kcb initialized, call spawn_bsp_init()
* if no, call spawn_app_init()
* Ming said this is a hack (if cpu_is_bsp() do something, else do something else)
* try to enable interrupts (_they did nothing_)

# spawn_bsp_init() in /kernel/arch/armv7/startup_arch.c
* spawn_init_common()
* call load_init_image()
  * call multiboot_find_module() to find the init module