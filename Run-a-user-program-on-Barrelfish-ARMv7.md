### create a directory for your example (e.g. _xmpl-test_)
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

### create your own test file called _test.c_

# change the Hakefile 
(location: **/barrelfish/platforms/Hakefile**)

change:

    pandaModules = [ "/sbin/" ++ f | f <- [
                        "cpu_omap44xx",
                        "init",
                        "mem_serv",
                        "monitor",
                        "ramfsd",
                        "spawnd",
                        "startd",
                        "skb",
                        "memtest",
                        "kaluga",
                        "fish",
                        "sdma",
                        "sdmatest",
                        "sdma_bench",
                        "bulk_sdma",
                        "usb_manager",
                        "usb_keyboard",
                        "serial_omap44xx",
                        "serial_kernel",
                        "angler",
                        "corectrl",
                        "examples",
                        "examples/xmpl-hello",
                        "examples/xmpl-test",
                        "examples/xmpl-msg",
                        "examples/xmpl-call-response",
                        "examples/xmpl-rpc_rpc",
                        "examples/xmpl-rpc_msg",
                        "examples/xmpl-span",
                        "examples/xmpl-spawn",
                        "examples/xmpl-thc-binding",
                        "examples/xmpl-thread"
                        ] ]

# rerun hake
$ ../hake/hake.sh -s .. -a armv7

# change the menu.lst 
(location: **/barrelfish/hake/menu.lst.armv7_omap44xx**)

add:

    #examples

    module  /armv7/sbin/examples/xmpl-hello

    module  /armv7/sbin/examples/xmpl-test

    module  /armv7/sbin/examples/xmpl-thread core=0 10

    module  /armv7/sbin/examples/xmpl-spawn core=0 10 2

    module  /armv7/sbin/examples/xmpl-span core=0 1

    module  /armv7/sbin/examples/xmpl-thc-binding core=0 server

    module  /armv7/sbin/examples/xmpl-thc-binding core=1 client

    module  /armv7/sbin/examples/xmpl-msg core=0 server

    module  /armv7/sbin/examples/xmpl-msg core=1 client

    module  /armv7/sbin/examples/xmpl-rpc_msg core=1 server

    module  /armv7/sbin/examples/xmpl-rpc_msg core=0 client

    module  /armv7/sbin/examples/xmpl-rpc_rpc core=1 server

    module  /armv7/sbin/examples/xmpl-rpc_rpc core=0 client

    module  /armv7/sbin/examples/xmpl-call-response core=1 server

    module  /armv7/sbin/examples/xmpl-call-response core=0 client

# rebuild Barrelfish
$ make -j5 PandaboardES

$ sudo picocom -b 115200 /dev/ttyUSB0

$ sudo make usbboot_panda (in different terminal)

The user programs run automatically

# Run a user program manually (from the Fish shell after startup)
$ oncore 0 armv7/sbin/examples/xmpl-hello

**NOTE**: no typo allowed in ARMv7
