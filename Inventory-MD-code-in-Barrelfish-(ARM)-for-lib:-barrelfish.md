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


# Functions defined in lib/barrelfish/arch/arm

* debug.c 

  * debug_dump() - dumps registers that represent dispatcher state.
  * debug_call_chain() - not used.
  * debug_print_save_area() - calls debug_dump.
  * **summary**: these three functions are only mentioned in lib/barrelfish/dispatch.c. Their definitions are selected by the Hake system choosing the correct lib/barrelfish/arch/[insert arch name] folder and not by gross arch ifdefs in lib/barrelfish/dispatch.c


* **entry.S**: This file contains four assembly functions, all of whose pointers are loaded into the dispatcher handle during MD dispatcher setup by disp_arch_init() in lib/barrelfish/arch/arm/dispatch.c. Grossly, the functions that are called are up in the lib/barrelfish/dispatch.c layer but do MD stuff.
  * run_entry() - sets up and calls disp_run()
  * pagefault_entry() - sets up and calls disp_pagefault()
  * disabled_pagefault_entry() -  sets up and calls disp_pagefault_disabled()
  * trap_entry() - sets up and calls disp_trap()

* dispatch.c

  * disp_resume_context_epilog()
  * disp_switch_epilog()
  * disp_save_epilog()
  * disp_save_rm_kcb_epilog()
  * disp_resume_context() - loaded as function pointer to dispatcher handle in disp_arch_init() in lib/barrelfish/arch/arm/dispatch.c
  * disp_save_context()
  * disp_resume()
  * disp_switch()
  * disp_save()
  * disp_save_rm_kcb()

  * disp_arch_init() - This function handles the MD dispatcher setup and is called by disp_init_disabled() in lib/barrelfish/dispatch.c, which also handles additional MI setup. MD dispatcher setup involves registering pointers in the dispatcher handle to several functions. Unfortunately [insert description of shared struct stuff later]. These include the four listed above in entry.S, as well as disp_resume_context() mentioned just above in this bullet list.
The definition of disp_arch_init() is resolved by lib/barrelfish/arch/[insert arch name]/dispatch.c.
-- 




* pmap_arch.c

  * vregion_flags_to_kpi_paging_flags()
  * is_overlapping()
  * has_vnode()
  * find_vnode()
  * inside_region()
  * remove_vnode()
  * remove_empty_vnodes()
  * alloc_vnode()
  * get_ptable()
  * find_ptable()
  * do_single_map()
  * do_map()
  * max_slabs_required()
  * max_slabs_required_large()
  * refill_slabs()
  * map()
  * do_single_unmmap()
  * unmap()
  * determine_addr()
  * determine_addr_raw()
  * do_single_modify_flags()
  * modify_flags()
  * lookup()
  * serialise()
  * deserialise()
  * pmap_init()
  * pmap_current_init()

* sys_debug.c

  * sys_debug_get_tsc_per_ms()
  * sys_debug_hardware_timer_read()
  * sys_debug_hardware_timer_hertz_read()
  * sys_debug_hardware_global_timer_read()
  * sys_debug_create_irq_src_cap()

* syscall.S

  * syscall()
  * swi_done()

* syscalls.c

  * sys_armv7_cache_clean_pou()
  * sys_armv7_cache_clean_poc()
  * sys_armv7_cache_invalidate()

# Functions defined in lib/barrelfish and used in /usr (modules)
  **ignore /usr/bench, /usr/tests, /usr/example modules**
### bulk_transfer.c
*  bulk_init():
   * module bcached/service.c: new_client_handler() init a new client handler and get remove_trigger_response
*  bulk_create():
   * module replay/master.c: slaves_connect() create new bulk and initialize bulk transfer for slave
*  bulk_alloc():
   * module replay/master.c: slave_push_work() allocate bulk and push work for slave
*  bulk_buf_copy():
   * module replay/master.c: slave_push_work() copy data to bulk buffer and push work for slave
*  bulk_free():
   * module replay/master.c: task_completed_handler() task done and free bulk; slave_push_work() free bulk before error return

### capabilities.c
*  cap_retype():
   * module acpi/acpi_allocators.c: acpi_allocators_init() initialize the acpi allocators
   * module init/init.c: main() create endpoint type to self
   * module init/mem_alloc.c: initialize_ram_alloc() setup local memory allocator for init module to use
   * module monitor/main.c: boot_app_core() create the self endpoint and retype dispatcher to self endpoint
   * module kaluga/start_pci.c: pci_change_event() create int_scr cap for irq
   * module drivers/cpuboot/common.c: create_or_get_kcp_cap() create kcp cap
*  cap_delete(): * error handle
   * module arrakismon/vmkitmon.c: spawn_with_caps_handler()
   * module monitor/capops/copy.c: request_copy__rx(); capops_copy()
   * module monitor/capops/capsend.c: find_cap__rx_handler() delete temporary cap
   * module monitor/capops/delete.c: send_new_ram_cap()
   * module monitor/capops/retrieve.c: retrieve_request__rx()
   * module mem_serv/mem_serv.c: allocate_response_done()
   * module kaluga/start_cpu.c: delete_inheritcn() delete associated inherit cnode
   * module mem_serv_dist/hybrid_support.c: allocate_reponse_done()
   * module mem_serv_dist/thc_support.c: percore_allocate_handler()
   * module drivers/e10k/e10k_qdriver.c: idc_terminate_queue()
   * module drivers/solarflare/sfn5122f_qdriver.c: terminate_queue_0()
   * module spawnd/service.c: spawn_with_caps_common()
*  cap_revoke():
   * module spawnd/service.c: cleanup_cap() revoke cap and then destroy it
*  cap_destroy():
   * module acpi/acpica_osglue.c: AcpiOsUnmapMemory()
   * module arrakismon/vmkitmon.c: spawn_arrakis()
   * module monitor/ump_support.c, boot.c, queue.c, inter.c, multihop_support.c, domain.c, monitor_server.c
   * module monitor/capops/copy.c: recv_copy_result__fwd(); recv_copy_result__src()
   * module monitor/capops/capsend.c: update_owner__rx_handler()
   * module monitor/capops/move.c: free_owner_recv_cap()
   * module ramfsd/main.c: multiboot_cap_reply() move cap into multiboot cnode and delete src
   * module ramfsd/service.c: ramfs_bulk_init() error handle
   * module mem_serv_dist/mem_serv.c: slab_refill() error handle
   * module bcached/main.c: create_cache_mem() error handle
   * module drivers: arch-specific boot_arch.c
   * module drivers/xeon_phi/interphi.c: error handle
   * module spawnd/service.c: error handle
*  cnode_create_l2():
   * module acpi/acpi_allocators.c: acpi_allocators_init() cnode create
   * kaluga/start_pci.c: pci_change_event()
   * drives/xeon_phi/main_card.c: boot_cores() create argument cnode to pass coreboot cap
*  cnode_create_raw():
   * module ramfsd/main.c: bootstrap() create the module cnode
*  vnode_create():
   * module acpi/inter_vtd.c: vtd_create_identity_domain()
   * module vnode_map_test/vnode_map_test.c: main() create vnode for each level
   * module vmkitmon/guest.c: spawn_guest_domain()
*  frame_create():
   * module arrakismon/guest.c: alloc_guest_mem(), guest_setup()
   * module mem_serv/mem_serv.c: mem_allocate_handler() create new frame and refill slab allocator
   * module mem_serv_dist/mem_serv.c: slab_refill()
   * module vmkitmon/guest.c: alloc_guest_mem(), guest_setup()
*  dispatcher_create():
   * module vmkitmon/guest.c: spawn_guest_domain()
*  endpoint_create():
   * module arrakismon/guest.c: spawn_guest_domain()
   * module vmkitmon/guest.c: spawn_guest_domain()
   * module monitor/boot.c: boot_core_request() allocate notification caps
   * module monitor/domain.c: domain_mgmt_init() register notification endpoint with kernel
   * module monitor: arch-specific boot.c
*  frame_alloc():
   * module skb/testapps/map.c: init_mem(), alloc_mem()
   * module acpi/inter_vtd.c
   * module arrakismon/guest.c
   * module monitor: arch-specific inter.c
   * module vnode_map_test/vnode_map_test.c: main() allocate frame cap
   * module vmkitmon/guest.c
   * module vnode_map_32/vnode_map_32.c: main() allocate frame cap
   * module drivers: driver-specific code
*  devframe_type():
   * module acpi/intel_vtd.c: vtd_map_registers()
   * module pci/pci.c: alloc_device_bar()

### coreset.c
*  coreset_new():
   * module boot_perfmon/connections.c: initialize the coreset
*  coreset_add():
   * module boot_perfmon/connections.c: add all coreids to coreset
*  coreset_get_next():
   * module boot_perfmon/tests.c: test the coretest
*  coreset_iterate():
   * module boot_perfmon/connections.c: iterate all cores in coreset
*  coreset_count():
   * module boot_perfmon/connections.c, main.c, tests.c: count the number of cores in coreset

### debug.c
*  debug_cap_identify():
   * module start_cpu.c: start_boot_driver() #ifdef DEBUG mode
   * module mem_serv_dist/mem_serv.c, steal.c
*  debug_my_cspace():
   * module fish/fish_common.c: print_cspace() dump the cspace from root
* debug_printf(), debug_print_cap(), debug_print_cap_at_capref(), debug_print_capref(), debug_print_cnoderef(), debug_err() - debug info

### deferred.c
*  deferred_event_init():
   * module monitor/main.c: mon_heartbeat() initialize the deferred event
*  deferred_event_register():
   * module monitor/main.c: mon_heartbeat() register the deferred event
*  barrelfish_usleep():
   * module acpi/acpica_osglue.c
   * module drivers: drive-specific code

### dispatcher.c
* disp_name(): - print info
* disp_xeon_phi_id():
  * module drivers/xeon_phi: return Xeon Phi ID

### domain.c (TODO)

### event_mutex.c
* event_mutex_enqueue_lock():
  * module monitor/bfscope_support.c: bfscope_intermon_flush_forward_handler() send msg to bfscope
  * module bfscope/bfscope.c: bfscope_send_flush_ack_to_monitor() msg communication
* event_mutex_unlock():
  * module monitor/bfscope_support.c: bfscope_send_flush_msg_to_bfscope() 
  * module bfscope/bfscope.c: bfscope_send_flush_ack_cont()
  