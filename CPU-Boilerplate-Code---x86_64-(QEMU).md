This code occurs after the GRUB Bootloader (and potentially some linking stuff), up to where barrelfish starts spawning user modules. Most of it just sets up communication between the kernel and the CPU.

in _kernel/arch/x86_64/boot.S_:

* assembly code start point for kernel that runs directly after the bootloader. You can directly send assembly instructions to the CPU at this point, but you don't have any interest kernel functionality. Calls arch_init

in _kernel/arch/x86_64/init.c_:

* arch_init:
    * paging_init *TODO: READ THIS FUNCTION*
    * relocation of data structures and kernel bookkeeping
    * calls reloc_text_init (aliased as text_init)

* text_init:
    * paging_x86_64_reset
    * gdt_reset
    * setup_default_idt
    * apic_init
    * rtc_init (real-time clock)
    * ipi_notify_init (inter-processor interrupts)
    * amd64_cr4_pge_wrf
    * tlb stuff
    * amd64_cr4_pge_wrf
    * configure_page_attribute_table
    * calls kernel_startup

in _kernel/arch/x86/startup_x86.c_:

* kernel_startup():
    * initializes KCB (kernel control block?)
    * starts spawing user modules like INIT, which in turn starts the monitor, memory server, etc...