## init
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