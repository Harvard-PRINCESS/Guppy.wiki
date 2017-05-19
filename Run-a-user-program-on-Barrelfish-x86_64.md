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
(location: **/barrelfish/build/platforms/x86/menu.lst.x86_64**)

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
The user programs run automatically

# Run a user program manually
$ oncore 0 x86_64/sbin/examples/xmpl-hello
