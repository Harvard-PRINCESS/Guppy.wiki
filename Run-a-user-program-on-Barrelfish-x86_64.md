# create your example folder _test_
(location: **/barrelfish/usr/examples/xmpl-test**)

### create a file called _Hakefile_ containing:
    --------------------------------------------------------------------------
    -- Copyright (c) 2007-2010, ETH Zurich.
    -- All rights reserved.
    --
    -- This file is distributed under the terms in the attached LICENSE file.
    -- If you do not find this file, copies can be found by writing to:
    -- ETH Zurich D-INFK, Haldeneggsteig 4, CH-8092 Zurich. Attn: Systems Group.
    --
    -- Hakefile for /usr/example/xmpl-test
    --
    --------------------------------------------------------------------------

    [ build application { target = "examples/xmpl-test",
                          cFiles = [ "test.c" ]
                        }
    ]

### create a file called _menu.lst_ containing
    timeout 0
    
    # spawnd is used to control which cpus are booted
    #
    # "spawnd boot" will use the skb and pci to figure out and
    #  boot all cores in the machine
    #
    # "spawnd boot bootapic-x86_64=1-5" will not use the skb and
    # boot the list of cores passed as argument.
    # The APIC id of the cores to boot should be specified.
    # This list may not include the bsp core id.
    
    title	Barrelfish
    root	(nd)
    kernel	/x86_64/sbin/elver loglevel=3
    module	/x86_64/sbin/cpu loglevel=3
    module	/x86_64/sbin/init
    
    # Domains spawned by init
    module	/x86_64/sbin/mem_serv
    module	/x86_64/sbin/monitor
    
    # Special boot time domains spawned by monitor
    module  /x86_64/sbin/ramfsd boot
    module  /x86_64/sbin/skb boot
    modulenounzip /eclipseclp_ramfs.cpio.gz nospawn
    modulenounzip /skb_ramfs.cpio.gz nospawn
    module  /x86_64/sbin/kaluga boot
    module  /x86_64/sbin/acpi boot
    module  /x86_64/sbin/spawnd boot
    #bootapic-x86_64=1-15
    module  /x86_64/sbin/startd boot
    module /x86_64/sbin/routing_setup boot
    
    # General user domains
    module /x86_64/sbin/examples/xmpl-test

### create your own test file called _test.c_

# change the Hakefile 
(location: **/barrelfish/platforms/Hakefile**)

change:

    modules_common = [ "/sbin/" ++ f | f <- [
                          "init",
                          "skb",
                          "spawnd",
                          "startd",
                          "mem_serv",
                          "monitor",
                          "ramfsd",
                          "examples",
                          "examples/xmpl-hello",
                          "examples/xmpl-msg",
                          "examples/xmpl-call-response",
                          "examples/xmpl-rpc_rpc",
                          "examples/xmpl-rpc_msg",
                          "examples/xmpl-span",
                          "examples/xmpl-spawn",
                          "examples/xmpl-thc-binding",
                          "examples/xmpl-thread" ]]

# rerun hake
$ ../hake/hake.sh -s .. -a x86_64

# change the menu.lst 
(location: **/barrelfish/hake/menu.lst.x86_64**)

add:

    #examples

    module  /x86_64/sbin/examples/xmpl-hello

    module  /x86_64/sbin/examples/xmpl-thread core=0 10

    module  /x86_64/sbin/examples/xmpl-spawn core=0 10 2

    module  /x86_64/sbin/examples/xmpl-span core=0 1

    module  /x86_64/sbin/examples/xmpl-thc-binding core=0 server

    module  /x86_64/sbin/examples/xmpl-thc-binding core=1 client

    module  /x86_64/sbin/examples/xmpl-msg core=0 server

    module  /x86_64/sbin/examples/xmpl-msg core=1 client

    module  /x86_64/sbin/examples/xmpl-rpc_msg core=1 server

    module  /x86_64/sbin/examples/xmpl-rpc_msg core=0 client

    module  /x86_64/sbin/examples/xmpl-rpc_rpc core=1 server

    module  /x86_64/sbin/examples/xmpl-rpc_rpc core=0 client

    module  /x86_64/sbin/examples/xmpl-call-response core=1 server

    module  /x86_64/sbin/examples/xmpl-call-response core=0 client

# rebuild Barrelfish
$ make -j5 X86_64_Basic (OR make X86_64_Full)

$ make qemu_x86_64

The user programs run automatically

# Run a user program manually
$ oncore 0 x86_64/sbin/examples/xmpl-hello
