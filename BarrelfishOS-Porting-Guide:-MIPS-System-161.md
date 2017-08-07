# Porting notes: MIPS/sys161

* **Branch**: [port-mips-sys161](https://github.com/Harvard-PRINCESS/Guppy/tree/port-mips-sys161) (based on jhu-mini-boot)
* **Master Ticket**: https://github.com/Harvard-PRINCESS/Guppy/issues/99

## Project Tasks

* create docker image for running sys161
* read OS161 build/config process, to steal the image creation procedure
* read sys161, for familiarity w/ simulator, devices, and image load process
* stub code for MIPS port (arch directories in kernel, include, lib/barrelfish)
* make tools for building sys161 images (multiboot? elf?)
* make Hakefile + menu.lst for new machine/platform

## Reading

* [Porting Barrelfish to the Tilera TILEPro64 Architecture](https://www.diva-portal.org/smash/get/diva2:635212/FULLTEXT01.pdf)

### Code

* [tools/arm_boot](https://github.com/Harvard-PRINCESS/Guppy/tree/dev/tools/arm_boot) - static 'bootloader' for ARMv7

### ETH Email List

* https://lists.inf.ethz.ch/pipermail/barrelfish-users/2012-March/000529.html
* https://lists.inf.ethz.ch/pipermail/barrelfish-users/2013-August/001123.html
* https://lists.inf.ethz.ch/pipermail/barrelfish-users/2012-November/000829.html