# Automated Testing in Barrelfish: Design

## Introduction

The emphasis on portability within the PRINCESS research project and Barrelfish OS requires that any changes we make work across many platforms; manually testing is infeasible, however, particularly with a large group and the breadth of architectures we plan to support.

The benefits of automating testing are:

* **Nobody has to ever build or run a kernel other than for debugging purposes ever again*. With a distributed automation infrastructure, the test pipeline can run on every commit against both virtual and on-premise multiple platforms, ensuring that any changes remain stable and portable.
* **All research group members can have identical development environments**, allowing for exact replicability of results and tests.
* **Streamline the development/research workflow**. Automating the building and testing allows for more time to do research and less time waiting for tests to finish. It lowers the risk of failure due to manual error and makes the process more consistent.

I am proposing that we use an automation cluster on AWS running [BuildBot](https://buildbot.net/) and [Docker](https://www.docker.com/), connected to the on-premise testing machines via an Ubuntu server in SEAS.

## Infrastructure

... infrastructure diagram ...

### Software

- Automation framework: [BuildBot](https://buildbot.net/) - distributed pipeline execution with good status reporting, very hackable with Python, used by Chromium, WebKit, Firefox, Python, and Twisted.
- Virtualization: [Docker](https://www.docker.com/) - packages application inside of minimal Linux containers using Linux resource isolation capabilities

### Computing Resources

- An EC2 cluster to run BuildBot/Docker
- A Linux server in SEAS (that is a worker in the EC2 BuildBot cluster) that can be accessed from EC2 that will build/test kernels on physical machines/Pandaboards

## Development Workflow

... flow diagram ...

1. Hack on Barrelfish on a feature branch, commit, and push.

-- Building --
2. BuildBot sees your commit, triggers build/test pipeline on EC2
3. Pipeline builds a Docker container with target kernel for each virtualizable platform (QEMU ARM7/8, QEMU x86, ARM FVP, etc.)
    - This will be really fast because Docker layers the image so we can have all the dependencies (qemu, gcc, etc.) baked in, it just needs to download the code and run hake
4. Pipeline also builds kernels for all the physical machines in SEAS and downloads compressed kernels to SEAS master server
5. SEAS master server puts kernels on appropriate physical machines and Pandaboard

-- Testing --
6. BuildBot in EC2 runs testlist for target architecture against kernel running in Docker container, parses test output for pass/fail and broadcasts
7. BuildBot in SEAS runs testlists for on-premise machines, parses test output for pass/fail and broadcasts

-- Notification --
8. BuildBot tells Github whether tests pass
   - Github won't let a pull request be merged that doesn't pass the CI tests
9. BuildBot tells you whether tests pass (either by Slack, e-mail, text, fax, bike messenger, telegraph, etc.)

## CI/Automation servers

- [BuildBot](https://buildbot.net/)
- [Jenkins in the embedded world](https://jenkins.io/solutions/embedded/)
- [Travis CI](https://travis-ci.org/)
- [Jenkins](https://jenkins.io/)
- [circleci](https://circleci.com/)

## Barrelfish Testing/Development Resources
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