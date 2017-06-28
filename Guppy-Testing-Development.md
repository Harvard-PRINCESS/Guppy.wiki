# Guppy Testing/Development

## Docker

- [What is Docker?](https://www.docker.com/what-container)
- [Why Docker?](https://blog.codeship.com/why-docker/)
- [10 Myths about Docker](https://dev.to/derickbailey/10-myths-about-docker-that-stop-developers-cold)
- Install Docker: [MacOS](https://docs.docker.com/docker-for-mac/install/), [Ubuntu](https://docs.docker.com/engine/installation/linux/ubuntu/)

For the Guppy project, Docker helps solve questions such as:

- How can I test Guppy on GNU/Linux without needing a full VM or having to ssh into another machine?
- I found a bug building somebody's branch: how do I know it's a problem with their code and not just that we have differently configured machines?
- How can others replicate my experiment exactly the way I ran it?
- How do I test my code without having to manually compile and run everything for every different supported platform?


### Getting Started with Guppy + Docker

The following will checkout a Guppy branch with a Docker configuration file (Dockerfile) for Barrelfish on it, and use `docker build` to use that configuration to build an Ubuntu 16.04 Docker *image* containing built Barrelfish (+ dependencies). `docker run` then takes the image and makes a running *container* that is executing Barrlefish OS on QEMU/x86_64.

The first time you run this it will take a long time because it has to install `apt` dependencies, etc. - however, because Docker uses a layering concept to build images, every time after that your builds will be faster because a good number of layers are unchanged and can be pulled from Docker's image cache.

```
git checkout ahp_docker_dev
git pull origin ahp_docker_dev
docker build -t bf_qemu_x86 -f tools/docker/Dockerfile .
docker run bf_qemu_x86
```

For the build/run to be successful, the following commands must run successfully

- `../hake/hake.sh -s .. -a x86_64 -a armv7`
- `make -j 5 X86_64_Basic`
- `make qemu_x86_64`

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