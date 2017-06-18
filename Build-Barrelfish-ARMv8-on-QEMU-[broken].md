### overview
ARMv8 boot requires the Hagfish bootloader. I have built _a_ `Hagfish.efi`, but it may be malformed. Whether it is good or not, it doesn't cause the QEMU a57 boot to happen properly. The boot script still `chmod`s a file in the wrong place---`startup.nsh`, which it creates the line before the `chmod`. So I'm wondering if they actually bring this up regularly.

### more details
Numbered are the things that must be done. These are interleaved with explanations.

The Makefile generated for ARMv8 contains platform build option `QEMU` and boot instruction `qemu_a57v`. Evidently QEMU uses UEFI for boot, so it's necessary to use `Hagfish`, a second-stage bootloader they've written for Barrelfish/ARMv8. The `qemu_a57v` recipe looks for `Hagfish.efi` in a directory you indicate to Hake, so:

1. Invoke hake as: `hake.sh -s .. -a armv8 --hagfish /home/you/where/is/your/hagfish`

The qemu startup script `tools/qemu-wrapper.sh` places this and a few other files---`startup.nsh`, `Hagfish.cfg` into a build subdirectory, then directs QEMU to treat this as a FAT partition or some such for boot.

So, you will also want to build Hagfish. I will summarize what I did; hopefully there is nothing here that would obviously break things---if there is, it might be worth to remake Hagfish.

2. The Hagfish repo is to be found here: `git://git.barrelfish.org/git/Hagfish`. There are build instructions in plaintext file README, which are slightly wrong... they are reproduced below:

  * Set up a UEFI build environment:
    $ git clone git://git.barrelfish.org/git/uefi-edk.git
    $ cd uefi-edk
    $ make -C BaseTools/
    $ export EDK_TOOLS_PATH=$(pwd)/BaseTools
    $ . edksetup.sh BaseTools
    $ export CROSS_COMPILE=/opt/gcc-linaro-4.9-2014.11-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu-
  * Checkout/extract/copy Hagfish into a subdirectory of uefi-edk, then:
    $ build -a AARCH64 -t ARMGCC -p Hagfish/Hagfish.dsc -m Hagfish/Application/Hagfish/Hagfish.inf -b DEBUG
  * The image is at Build/Hagfish/DEBUG_ARMGCC/AARCH64/Hagfish.efi

3. `git://git.barrelfish.org/git/uefi-edk.git` doesn't exist: instead clone `git://git.barrelfish.org/git/uefi-sdk`.

4. For the make to go through, you will want package uuid-dev.

5. There is not a / missing, it's `. edksetup.sh`. This sources the script rather than executing it.

6. I executed `find / -name "*aarch64-linux-gnu*" to find the appropriate compiler for the ensuing CROSS_COMPILE line, and the resulting values lead me to run `export CROSS_COMPILE=/usr/bin/aarch64-linux-gnu-`: I think I got these off of one of the packages installed in the course of getting ARMv7 build to happen, so you should have it too. If not, dunno where they can be found; `apt-cache search` doesn't get me anything.

7. The build breaks in various locations, to do with inability to find .h files.
  * There's a missing `native-elf-format.h`---I'm not really sure why it's looking for Linux headers given that it's building for AARCH64, and in fact if you supply a native-elf-format.h, the build will break on a redefinition, so I removed this section wholesale.
  * A file elftc.h will also fail to find endian.h because the build searches a custom includes directory instead of the system includes, so I modified it to look at the sys/endian.h in its build directory (is this the right endian.h?).
  * The value ELFTC_HAVE_MMAP I set to 0. The .h files it ends up catching don't define the appropriate interface, so you do this to turn off `#ifdef`'d sections of code that would otherwise raise issues...

These are all strange insofar as it seems to be doing things based on building (for? under?) Linux... so I'm not sure if I have set some configuration incorrectly.