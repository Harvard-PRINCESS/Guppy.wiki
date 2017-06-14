(wip.. AHP)

## Barrelfish Testing/Development Resources
- [Barrelfish Practical Guide](http://www.barrelfish.org/publications/TN-018-PracticalGuide.pdf)
- [Getting started with Barrelfish wiki page](http://wiki.barrelfish.org/Getting_Started)
- [Programming for Barrelfish wiki page](http://wiki.barrelfish.org/Programming_for_Barrelfish)
- [`harness`: Barrelfish Test Harness wiki page](http://wiki.barrelfish.org/Harness) ([code](https://github.com/Harvard-PRINCESS/barrelfish/tree/master/tools/harness))
- [QEMU serial port system console](http://nairobi-embedded.org/qemu_serial_port_system_console.html)

## List of PRINCESS tests
## Test harness walk-through
## List of tests ETH runs

> The test suites periodically reboot them overnight with a recent
> diskless Ubuntu image and automatically extract the following files; I
> can send you any/all of these for a given machine, but I can't figure
> out how to export an entire subtree of our MoinMoin internal wiki...
>
> - cpufreq_info.txt
> - cpuid.txt
> - cpuid_raw.txt
> - likwid.txt
> - lscpu.txt
> - lscpu_parse.txt
> - proc_cpuinfo.txt
> - dmidecode.txt
> - lshw.html
> - lshw.txt
> - lshw_businfo.txt
> - lspci.txt
> - lspci_extended.txt
> - lspci_verbose.txt
> - serial.txt
> - dmesg.txt
> - dmesg_debug.txt
> - hdparm.txt

## Test harness completeness (x86_64 QEMU)
	Tests: [P] passed; [?] don't terminate; __ not passed
		BarnesHut            SPLASH2 Barnes Hut
		BompCG               NAS OpenMP Compute gradient
		BompFT               NAS OpenMP FFT
		BompIS               NAS OpenMP Integer sort
		GreenMarl_PageRank   Green Marl: Page Rank Test
		GreenMarl_TriangleCounting Green Marl: Triangle Counting Test
		Radiosity            SPLASH2 Radiosity
		blk_read_test        AHCI Driver Write Bandwidth Test
		blk_verify_test      AHCI Driver Correctness test
		blk_write_test       AHCI Driver Read Bandwidth Test
		bomp_sidebyside      BOMP side-by-side app execution benchmark
	[P]	buildall             Simple test that everything in the default targets builds cleanly
	[P]	bulk                 Bulk transport throughput microbenchmark
	[P]	bulk_memcpy          Bulk transport throughput microbenchmark with memcpy on receiver
	[P]	capops_retype        test new retype code
	[P]	capops_retype_multi  test new retype code
	[P]	capops_rootcn_resize test root cnode resizing
		channel_cost         Cost of incrementally more channels
	[?]	clockdrift_apic      APIC clock drift test
		compiler-rt-fp1      
		compiler-rt-fp2      
		compiler-rt-fp3      
		compiler-rt-fp4      
	[P]	compiler-rt-vfp      
		devif_debug          Devif Debug Backend Test
		devif_idc_test       Devif IDC Test
		devif_netrx_e10k     Devif Net RX Test
		devif_netrx_sf       Devif Net RX Test
		devif_nettx_e10k     Devif Net TX Test
		devif_nettx_sf       Devif Net TX Test
	[P]	distops_delete       
	[P]	distops_retype       
	[P]	distops_revoke       
	[P]	flounder_stubs_buffer Buffer flounder stubs
	[P]	flounder_stubs_empty Empty flounder stubs
		flounder_stubs_empty_glue Empty_Glue flounder stubs
	[P]	flounder_stubs_payload Payload flounder stubs
	[P]	flounder_stubs_payload1 Payload1 flounder stubs
	[P]	flounder_stubs_payload16 Payload16 flounder stubs
		flounder_stubs_payload16_glue Payload_Glue16 flounder stubs
		flounder_stubs_payload1_glue Payload_Glue1 flounder stubs
	[P]	flounder_stubs_payload2 Payload2 flounder stubs
		flounder_stubs_payload2_glue Payload_Glue2 flounder stubs
	[P]	flounder_stubs_payload8 Payload8 flounder stubs
		flounder_stubs_payload8_glue Payload_Glue8 flounder stubs
		flounder_stubs_payload_glue Payload_Glue flounder stubs
	[P]	fputest              FPU context switching
	[P]	freemem              prints out free and total memory after system boot up
		httperf              httperf webserver performance benchmark
	[P]	idc_cross            Execute IDC test. Client/server on different core
	[P]	idc_local            Execute IDC test. Client/server on same core
	[P]	irqtest              PCI IRQ test
	[P]	list_kcb_cores       List all KCBs.
	[?]	listfacts            Lists facts in the SKB
	[P]	lrpc                 LRPC microbenchmark
	[P]	lrpc_fpu             LRPC FPU microbenchmark
	[?]	mdbbench             mdbbench
	[P]	memtest              basic memory allocation functionality on a single core
	[P]	memtest_multicore    memory allocation functionality on all cores
	[P]	monitorboottest      Very simple test of ability to start the monitor
		mt_waitset           multithreaded waitset functionality
	[P]	multihop_test        Test whether multi-hop messaging is working
		multihop_throughput_latency Multihop Transport Throughput microbenchmark
		netdTrace            tests netd and generates tracing output
		nfscat               NFS benchmark
	[P]	nkmtest              memory kernel interface tests
	[P]	nkmtest_map_offset   test that kernel map interface does check source frame size
	[P]	park_boot            Park OSNode and move it back.
	[P]	park_osnode          Park an OSNode on a core.
	------------------------------haven't run the test below------------------------------	
		perfmontest          Sanity check for performance counter support
		phasechange          Scheduler phase change latency benchmark
		phasechange_scale    Scheduler phase change scalability benchmark
		rcce_lu              RCCE LU Benchmark
		route_bench          routing microbenchmark
		rpc_cap_cross        test cap transfer using RPC. Cross-core
		rpc_cap_local        test cap transfer using RPC. Client/server on same core
		shmc_test            Measure cost of shared memory clock
		skb_cap_test         Test capability storage in SKB
		skew_test            Skew characterization test
		spantest             Span a program on the twice each on the first and second core
		spantest_exit        Span a program then exit and see if other dispatchers cleanup
		spantest_interleaved Interleave span and thread create
		spawntest            Spawn a program on the twice each on the first and second core
		stop_core            Stop a core.
		tcp_echo             TCP echo throughput
		tftpclient           Barrelfish TFTP client test
		timer                Timer test
		tommath-mont         runs compiler-rt1 builins unit tests
		tracing              Tracing.
		transport_latency    Transport Latency microbenchmark
		tsc_test             Test to measure the cost of reading from the timestamp counter
		udp_echo             UDP echo throughput
		ump_exchange         UMP exchange microbenchmark
		ump_latency          UMP latency microbenchmark
		ump_latency_cache    UMP cache utilisation microbenchmark
		ump_receive          UMP receive microbenchmark
		ump_send             UMP send microbenchmark
		ump_throughput       UMP throughput microbenchmark
		update_kernel        Update a kernel on a core.
		vmkit                VMKit test
		webserver            tests webserver functionality
		xeon_phi_boot        Xeon Phi Spawn test

# Automation design