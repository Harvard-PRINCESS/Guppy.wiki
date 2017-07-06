# Guppy Testing/Development

## Existing Guppy testing infrastructure

- `tools/harness/runtests.py` - run an architecture-specific list of tests against a kernel, build if necessary
- docker - build/run barrelfish in an isolated virtual container (instead of ssh'ing into a physical machine) 
- Circle CI - continuous integration for build and test harness, runs on every commit to any branch and e-mails result to author
- `tools/princess_nightly` - nightly build script that will verify compilation of master/dev HEADs, running on nomnomnom.seas.harvard.edu

## Barrelfish Testing Resources
- [Barrelfish Practical Guide](http://www.barrelfish.org/publications/TN-018-PracticalGuide.pdf)
- [Getting started with Barrelfish wiki page](http://wiki.barrelfish.org/Getting_Started)
- [Programming for Barrelfish wiki page](http://wiki.barrelfish.org/Programming_for_Barrelfish)
- [`harness`: Barrelfish Test Harness wiki page](http://wiki.barrelfish.org/Harness) ([code](https://github.com/Harvard-PRINCESS/barrelfish/tree/master/tools/harness))
- [QEMU serial port system console](http://nairobi-embedded.org/qemu_serial_port_system_console.html)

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