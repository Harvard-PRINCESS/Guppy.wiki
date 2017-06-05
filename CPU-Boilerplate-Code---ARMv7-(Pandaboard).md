# /kernel/arch/armv7/boot.S 
call boot_bsp_core()

# boot_bsp_core() in /kernel/arch/armv7/boot_driver.c
* grab the multiboot header and find the command line
* connect to console port
* initialize the serial port driver
* get the memory map
* fill in the boot date structure for the CPU driver (initialize KCB here)
* paging_init()
* **switch_and_jump()**, turn to arch_init()

# /kernel/arch/armv7/bsp_start.S
call arch_init()

# arch_init() in /kernel/arch/armv7/init.c
* paging_load_pointers()
* reinitialize the serial port
* paging mmu check (_something wrong here_)
* relocate the KCB
* initialize GIC
* call arm_kernel_startup()

# arm_kernel_startup() in /kernel/arch/armv7/startup_arch.c
* call spawn_bsp_init()
* Ming said this is a hack (if cpu_is_bsp() do something, else do something else)
* try to enable interrupts (_something wrong here_)

# spawn_bsp_init() in /kernel/arch/armv7/startup_arch.c
* spawn_init_common()
* call load_init_image()
* * call multiboot_find_module() to find the init module
* * 