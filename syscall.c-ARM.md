![](file:///Users/jingmeihu/Desktop/syscall%20in%20barrelfish.png)





# NYI syscall:
* handle_dispatcher_perfmon
* handle_mapping_destroy
* monitor_get_arch_id (ARM doesn't support multicore)

# maybe arch-specific syscall:
* handle_frame_identify: get _arg2_ and check
* handle_vnode_identify: get_address(vnode) -> arm-specific
* handle_unmap: caps_lookup_slot() + page_mapping_unmap() -> generic
* handle_mapping_modify: paging_modify_flags() -> arm_specific
* monitor_handle_has_descendants: mdb_find_greater() -> generic
* monitor_get_core_id: return my_core_id
* monitor_create_cap: caps_create_from_existing() -> generic
* monitor_get_platform: platform_get_info() -> arm_omap44xx-specific
* handle_irq_table_set: irq function -> arm-specific
* handle_irq_table_delete: irq function -> arm-specific
* dispather_dump_ptables: paging_dump_tables() -> arm-specific
* handle_kcb_clone: clone everthing in KCB
* handle_invoke: invoke syscall
* handle_debug_syscall: some are arm-specific and some are generic
* sys_syscall: call handle_invoke to invoke syscall