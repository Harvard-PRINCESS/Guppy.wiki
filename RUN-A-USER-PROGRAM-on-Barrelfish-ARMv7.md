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
                        "corectrl"
                        ] ] ++ modules_common

# rerun hake
$ ../hake/hake.sh -s .. -a armv7

# change the menu.lst 
(location: **/barrelfish/build/platforms/arm/menu.lst.armv7_omap44xx**)

add:

    #examples

    module  /armv7/sbin/examples/xmpl-hello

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
The user programs run automatically

# Run a user program manually
$ oncore 0 armv7/sbin/examples/xmpl-hello

**NOTE**: no typo allowed in ARMv7
