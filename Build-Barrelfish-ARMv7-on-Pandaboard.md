Please check:

[http://wiki.barrelfish.org/PandaBoard](http://wiki.barrelfish.org/PandaBoard)

# Get a copy of an Ubuntu image. We use Ubuntu 64-bit Server 16.04.2
VMWare gives 1GB of RAM by default, but this may cause QEMU boot problems.
Increase RAM if you get a warning from QEMU that it cannot allocate guest memory.

# clone the repo
$ git clone git://git.barrelfish.org/git/barrelfish

# create a build directory and enter it
$ cd barrelfish

$ mkdir build

$ cd build

# get a full build environment on Ubuntu
$ sudo apt-get install build-essential bison flex cmake qemu-system-x86 qemu-system-arm ghc libghc-src-exts-dev libghc-ghc-paths-dev libghc-parsec3-dev libghc-random-dev libghc-ghc-mtl-dev libghc-src-exts-dev libghc-async-dev gcc-arm-linux-gnueabi g++-arm-linux-gnueabi libgmp3-dev cabal-install curl freebsd-glue libelf-freebsd-dev libusb-1.0-0-dev qemu-utils gcc-aarch64-linux-gnu g++-aarch64-linux-gnu

$ cabal install bytestring-trie  
(this may ask you to do "cabal update" and try again)

# create the required makefile:
$ ../hake/hake.sh -s ../ -a armv7

# build Barrelfish (one of the following)
$ make -j5 PandaboardES  
$ make -j5 PandaboardES_Min
		
# run Barrelfish on Pandaboard
$ sudo picocom -b 115200 /dev/ttyUSB0

# in a different terminal (one of the following)
$ sudo make usbboot_panda  
$ sudo make usbboot_panda_Min


