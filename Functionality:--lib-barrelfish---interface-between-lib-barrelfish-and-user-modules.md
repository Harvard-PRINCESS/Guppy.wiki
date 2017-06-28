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

**NOTE: I think it may have some MD part here, it checks whether the type is VNode_ARM_l1 and then do the allocation**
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

### domain.c
* domain_new_dispatcher():
  * module skb/testapps/threadalloc.c: main()
  * mem_serv_disk/mem_bench_2.c
* domain_thread_create_on():
  * module skb/testapps/threadalloc.c
* disp_set_core_id():
  * module init/init.c: main() set core id
  * module monitor/main.c: main() set core id
* disp_get_core_id():
  * used in many modules to get running core id
* disp_get_current_core_id():
  * module monitor/main(): get current running core id
* disp_get_domain_id():
  * module mem_serv_dist/steal.c, mem_serv.c
* get_default_waitset():
  * used in many modules to get default waitset
* set_monitor_binding():
  * module monitor/monitor_server.c
  * module mem_serv/mem_serv.c
* get_monitor_binding():
  * module mem_serv/mem_serv.c
  * module ramfsd/service.c, main.c
  * module bfscope/bfscope.c
  * module vmkitmon/pc16550d.c
  * module routing_setup/rts.c
  * module drivers/cpuboot/main.c
* set_monitor_blocking_binding():
  * module acpi/acpi_allocators.c
  * module arrakismon/vmkitmon.c
  * module ramfsd/main.c
  * module kaluga
  * module pci/pcimain.c
  * module spawnd/service.c
  * module drivers
* get_mem_client():
  * module monitor/domain.c
  * module mem_serv_dist/mem_serv.c
  * module fish/fish_common.c
* get_current_vspace():
  * module acpi/acpica_osglue.c
  * module arrakismon/guest.c
  * module vmkitmon/guest.c
* get_current_pmap():
  * module vnode_map_test/vnode_map_test.c
  * module vnode_map_32/vnode_map_32.c
* get_morecore_state():
  * module drivers/megaraid/megaraid.c
* get_ram_alloc_state():
  * module monitor/capops/delete.c
  * module monitor/domain.c
* get_ram_alloc_state():
  * module monitor/capops/delete.c
  * module monitor/domain.c
* get_octopus_binding():
  * module monitor/octopus_client.c
  * module fish/fish_common.c: nproc() binding octopus and get amount of cores
  * module drivers/xeon_phi/domain.c
* get_terminal_state():
  * module fish/fish_common.c: main()

### event_mutex.c
* event_mutex_enqueue_lock():
  * module monitor/bfscope_support.c: bfscope_intermon_flush_forward_handler() send msg to bfscope
  * module bfscope/bfscope.c: bfscope_send_flush_ack_to_monitor() msg communication
* event_mutex_unlock():
  * module monitor/bfscope_support.c: bfscope_send_flush_msg_to_bfscope()
  * module bfscope/bfscope.c: bfscope_send_flush_ack_cont()

### event_queue.c
* event_queue_init():
  * module monitor/capops/deletestep.c: delete_steps_init()
  * module monitor/capops/capqueue.c: capqueue_init()
* event_queue_add)_:
  * module monitor/capops/deletestep.c
  * module monitor/include/capqueue.h: capqueue_wait()

### flounder_glue_binding.c
* messages_wait_and_handle_next()
  * module block_server/network_client.c, block_server.c, local_server.c, network+server.c
  * module device_managers/dma, xeon_phi
  * module vmkitmon/vmkitmon.c
  * module drivers: driver-specific code
  * module fbdemo/main.c: fb_client_connect()
* messages_handler_loop()
  * module slideshow/main.c: main() start the show and loop the handler
  * module skb/skb_simple/main.c, skb_main.c, testapps/map.c
  * module acpi/acpi_main.c
  * module arrakismon/vmkitmon.c
  * module ramfsd/main.c: loop the handler after bootstrap()
  * module boot_perfmon/main.c
  * module pci/pcimain.c
  * module device_managers/xeon_phi/service.c
  * module vmkitmon/vmkitmon.c
  * module drivers
  * module spawnd/main.c: loop the handler after construct inital environment
  * module pixels/pixels.c: loop the handler after listen pixels

### flounder_txqueue.c
* txq_init():
  * module device_managers/dma_dma_mgr_svc.c: svc_connect_cb()
  * module drivers/xeon_phi
* txq_msg_st_alloc():
  * module device_managers/dma_dma_mgr_svc.c
  * module drivers/xeon_phi
* txq_msg_st_free():
  * module drivers/xeon_phi
* txq_send()
  * module device_managers/dma_dma_mgr_svc.c
  * module drivers/xeon_phi

### idc.c
* idc_init():
  * module monitor/monitor_server.c: monitor_client_setup_monitor()
  * module mem_serv/mem_serv.c: main()

### idc_export.c
* alloc_iref_reply_handler():
  * module monitor/monitor_server.c
* idc_export_service():
  * module monitor/monitor_rpc_server.c: monitor_rpc_init()

### init.c
* trace_my_setup():
  * module init/init.c: bootstrap()
  * monitor/main.c: main()
  * mem_serv/mem_serv.c: main()

### inthandler.c
** NOTE: generic barrelfish library, but arm-specific interrupt handler setup included**
* inthandler_setup_arm():
  * module drivers: arm-related drivers: serial, omap44xx, usb
* inthandler_setup():
  * module acpi/acpica_osglue.c
  * module drivers: serial, omap44xx, usb

### lmp_chan.c
* lmp_chan_accept():
  * module init/init.c: bootstrap() allocate an incoming LMP endpoint for each spawned domain
* lmp_chan_alloc_recv_slot():
  * module init/init.c: bootstrap()

### lmp_endpoints.c
* lmp_endpoint_register():
  * module arrakismon/guest.c
  * module monitor/domain.c
  * module vmkitmon/guest.c
* lmp_endpoint_recv():
  * module arrakismon/guest.c
  * module monitor/domain.c
  * module vmkitmon/guest.c

### monitor_client.c
* monitor_client_lmp_accept():
  * module monitor/monitor_rpc_server.c
  * module monitor/monitor_server.c
  * module mem_serv/mem_serv.c
* monitor_cap_set_remote():
  * module mem_serv_dist/mem_serv.c: fill_mm() mark this core as local
  * module mem_serv_dist/steal.c: steal_and_alloc() mark this core as local
* get_monitor_rpc_iref_reply():
  * module monitor/monitor_server.c: get_monitor_rpc_iref_request() get reply from monitor rpc
* monitor_client_blocking_rpc_init():
  * module mem_serv/mem_serv.c: main() bind with monitor's blocking rpc channel

### nameservice.c
* nameservice_lookup():
  * module vmkitmon/pc16550d.c
* nameservice_blocking_lookup():
  * module slideshow/main.c
  * module block_server_user/bs_connector.c
  * module skb/testapps/threadalloc.c
  * module acpi/pcilnk_controller_client.c
  * module boot_perfmon/connections.c
  * module fish/fish_common.c
  * module replay/master.c
  * module routing_setup/rts.c
  * module lshw/lshw.c
  * module drivers
  * module fbdemo/main.c
* nameservice_register():
  * module skb/measurement/datagatherer.c
  * module acpo/acpo_service.c
  * module arrakismon/vmkitmon.c
  * module boot_perfmon/connections.c
  * module bulk_transfer_passthrough/passthrough.c
  * module bfscope/bfscope.c
  * module pci/pcimain.c, pci_service.c
  * module block_server/local_server.c
  * module device_managers
  * module drivers
  * module replay/slave.c
  * module bcached/service.c
  * module routing_setup/rts.c
  * module spawnd/service.c
* get_name_iref_reply():
  * module monitor/monitor_server.c: migrate_dispatcher_request() get name reply

### ram_alloc.c
* ram_set_affinity():
  * module netd/main.c
  * module echoserver/main.c
  * module mem_serv_dist/mem_serv.c: set_affinity() set core affinity range as the default for ram_alloc
  * module drivers
* ram_get_affinity():
  * module drivers
* ram_alloc():
  * module monitor/ram_alloc.c
  * module mem_serv_dist/mem_serv.c
  * module drivers
* ram_available():
  * module fish/fish_common.c: freecmd() check available ram
* get_mem_iref_reply():
  * module monitor/monitor_server.c: get_mem_iref_request() get reply for mem serv
* ram_alloc_set():
  * module init/mem_alloc.c
  * module monitor/main.c: boot_bsp_core() connect and use mem_serv
  * module monitor/ram_alloc.c: mon_ram_alloc_init()
  * module mem_serv/mem_serv.c: main() initialize memory allocator
  * module mem_serv_dist/mem_serv.c: initialize_percore_mem_serv() setup own memory
  * module startd/spawn.c: set_local_bindings()
  * module spawnd/service.c: use_local_memserv_handler()

### slab.c
* slab_grow():
  * module init/mem_alloc.c
  * module mem_serv/mem_serv.c
  * module mem_serv_dist/mem_serv.c
* slab_alloc():
  * module mem_serv_dist/mem_serv.c
* slab_freecount():
  * module mem_serv/mem_serv.c
  * module mem_serv_dist/mem_serv.c
* slab_default_refill():
  * module acpi/acpi_allocators.c
  * module kaluga/decive_caps.c
  * module mem_serv/mem_serv.c
  * module mem_serv_dist/mem_serv.c
  * module drivers

### spawn_client.c
* spawn_program_with_caps():
  * module openssh/src/session.c
  * module kaluga/armv7_startup.c: default_start_function()
  * module kaluga/driver_startup.c: default_start_function()
  * module kaluga/start_cpu.c: spawn_program()
  * module fish/fish_common.c: execute_program()
  * module angler/angler.c: start_shell()
  * module drivers
* spawn_arrakis_program():
  * module startd/spawn.c: spawn_arrakis_domains()
* spawn_program():
  * module kaluga/driver_startup.c
  * module kaluga/start_int_ctrl.c
  * module mem_serv_dist/mem_serv.c, mem_bench.c, mem_bench_3.c, mem_bench_4.c, mem_bench_5.c, mem_serv_6.c
  * module startd/spawn.c
  * module drivers/usb/usb_manager/usb_driver.c
* spawn_program_on_all_cores():
  * module skb/measurement/datagatherer.c
  * boot_perfmon/spawn.c
  * module fish/fish_common.c
* spawn_binding():
  * module mem_serv_dist/mem_serv.c
  * module spawnd/service.c
* spawn_kill():
  * module drivers/xeon_phi/interphi.c
* spawn_wait():
  * module fish/fish_common.c: wait_domain_id()
* spawn_get_domain_list():
  * module fish/fish_common.c: ps()
* spawn_get_status:
  * module fish/fish_common.c: ps()
* spawn_dump_capabilities():
  * module fish/fish_common.c: dump_caps()
* alloc_inheritcn_with_caps():
  * module openssh/src/session.c
  * module kaluga/start_cpu.c: start_boot_driver()
  * module fish/fish_common.c: main()
  * module angler/angler.c: start_shell()

### sys_debug.c
* sys_reboot():
  * module acpi_acpi_service.c
* sys_debug_timeslice_counter_read():
 * module monitor/resource_ctrl.c
* sys_debug_flush_cache():
  * module acpi/inter_vtd.c
  * module drivers/megaraid/megaraid.c
* sys_debug_send_ipi():
  * module drivers/cpuboot/main.c

### syscalls.c
* sys_print():
  * module drivers/serial/serial_kernel.c, drivers/usb/usb_keyboard/usb_keyboard_driver.c
* sys_getchar:
  * module drivers/serial/serial_kernel.c

### terminal.c
* terminal_write():
  * module arrakismon/console.c
  * module arrakismon/pc16550d.c
  * module vmkitmon/console.c
* terminal_read():
  * module arrakismon/keyboard.c
  * module vmkitmon/keyboard.c

### thread_sync.c
* thread_cond_init():
  * module skb/testapps/threadalloc.c
* thread_cond_wait():
  * module skb/testapps/threadalloc.c
* thread_cond_signal():
  * module skb/testapps/threadalloc.c
* thread_mutex_init():
  * module skb/testapps/threadalloc.c
* thread_mutex_lock():
  * module skb/testapps/threadalloc.c
  * module monitor/capops/delete.c
  * module monitor/domain.c
* thread_mutex_unlock():
  * module skb/testapps/threadalloc.c
  * module monitor/capops/delete.c
  * module monitor/domain.c
  * module drivers/solarflare/mcdi_rpc.c
* thread_sem_init():
  * module acpi/acpica_osglue.c
* thread_sem_wait():
  * module acpi/acpica_osglue.c
* thread_sem_trywait():
  * module acpi/acpica_osglue.c
* thread_sem_post():
  * module acpi/acpica_osglue.c

### threads.c
* thread_create():
  * module acpi/acpica_osglue.c
  * module openssh/src/sshd.c
  * module vmkitmon/guest.c
* thread_detach():
  * module acpi/acpica_osglue.c
  * module vmkitmon/guest.c
* thread_self():
  * module acpi/acpica_osglue.c
* thread_yield():
  * module skb/measurement/datagatherer.c
  * module skb/testapps/map.c
  * module mem_serv_dist/mem_bench_2.c
  * module block_server/net_benchmark.c
  * module block_server/network_server.c
  * module drivers
* thread_yield_dispatcher():
  * module arrakismon/guest.c
  * module mem_serv_dist/sleep.c
  * module bfscope/bfscope.c
  * module vmkitmon/guest.c
  * module tracectrl/tracectrl.c
* thread_exit():
  * module drivers
  
### waitset.c
* waitset_init():
  * module block_server_user/bs_connector.c
  * module bulk_transfer_passthrough/passthrough.c
  * module drivers
* check_for_event():
  * module replay/master.c: check if there is an pending event
* event_dispatch():
  * used in many modules to wait and dispatch next event on given waitset
* event_dispatch_debug():
  * module netd/main.c: netd_event_polling_loop
  * module drivers
* event_dispatch_non_block():
  * module webserver/main.c
  * module bfscope/bfscope.c
  * module block_server/net_benchmark.c
  * module tracectrl/tracectrl.c
  * module drivers
* waitset_chanstate_init():
  * module drivers/ahcid/ahcid.c: do_ahci_init()
* waitset_chan_register():
  * module drivers/ahcid/ahcid.c: do_ahci_init(), interrupt_handler()
* waitset_chan_trigger():
  * module drivers/ahcid/ahcid.c: do_ahci_init(), interrupt_handler()
