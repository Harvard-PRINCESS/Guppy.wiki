## init

### code

Init domain code itself is almost totally constant across machines.

Machine-dependent segments:
* arch-specific paths for monitor and mem_serve modules - `MONITOR_NAME` and `MEM_SERV_NAME` preprocessor #defines in [init.c](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/usr/init/init.c#L24)
* initialize_monitor: monitor IO assignment, monitor system memory cap assignment are also controlled by #defines

Machine-dependent dependencies:
init does many things whose implementations are **machdep** or rely on low level _libraries_
* in [init.c main](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/usr/init/init.c#L253) method: to make modules runnable: arch-specific methods to invoke dispatcher and capability
  * **invoke_kernel_get_code_id** is a system-dependent kernel cap invocation
  * disp_set_core_id from _libbarrelfish_ uses **curdispatcher()** which is machine-dependent - generally, passing to _libbarrelfish_ means you're getting close to machdep stuff
* in [bootstrap](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/usr/init/init.c#L114) method: spawning mem serv and monitor are done with lib _spawndomain_, which is also very low level
  * [cleaning up](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/usr/init/init.c#L160) the multiboot mapping: [manipulates](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/lib/spawndomain/multiboot.c#L151) **vspaces**, which are machine dependent as heck
  * the initialize fxns live in [spawn.c](https://github.com/Harvard-PRINCESS/Guppy/blob/dev/usr/init/spawn.c) and both rely on _libbarrelfish_
  * _LMP_ is used extensively via `lmp_chan.h`

brief direct machdep index: capability invocations

brief dependency index: lib/barrelfish, lib/mm, lib/spawndomain, LMP

### functionality

The startup process is as follows:
1. memory server spins off via a call to spawn_load_with_bootinfo, part of lib/spawndomain
2. memory server is initialized by spawn.c method initialize_mem_serv, which copies over a cap of nature unknown to me
3. monitor spins off by call to same function---after this, bootinfo is no longer used, so it’s unmapped from init's virtual memory
4. a variety of caps are copied over to the monitor
5. LMP receive channels are opened and receive handlers are registered; the relevant caps are handed off to the monitor and memory server
6. finally the memory server and monitor are _started_ (spawn library has a distinct domain start sequence)
7. the main thread proceeds to the event handler copies we’ve registered, init_recv_handler
8. this waits for caps to come in (how do caps come in through LMP?) and then sends them off to each other, so the monitor and memory server can establish mutual communications