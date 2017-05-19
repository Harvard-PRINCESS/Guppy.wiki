Please check:

[http://wiki.barrelfish.org/PandaBoard](http://wiki.barrelfish.org/PandaBoard)

# clone the repo
$ git clone git://git.barrelfish.org/git/barrelfish

# create a build directory and enter it
$ cd barrelfish

$ mkdir build

$ cd build

# get a full build environment on Ubuntu
$ sudo apt-get install build-essential bison flex cmake qemu-system-x86 qemu-system-arm ghc libghc-src-exts-dev libghc-ghc-paths-dev libghc-parsec3-dev libghc-random-dev libghc-ghc-mtl-dev libghc-src-exts-dev libghc-async-dev gcc-arm-linux-gnueabi g++-arm-linux-gnueabi libgmp3-dev cabal-install curl freebsd-glue libelf-freebsd-dev libusb-1.0-0-dev qemu-utils gcc-aarch64-linux-gnu g++-aarch64-linux-gnu

$ cabal install bytestring-trie

# create the required makefile:
$ ../hake/hake.sh -s ../ -a armv7

# build Barrelfish
$ make -j5 PandaboardES
		
# run Barrelfish on Pandaboard
$ sudo picocom -b 115200 /dev/ttyUSB0

$ sudo make usbboot_panda (in different terminal)

