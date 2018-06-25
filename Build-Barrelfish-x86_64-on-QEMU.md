Please check:

[http://wiki.barrelfish.org/Getting_Started](http://wiki.barrelfish.org/Getting_Started)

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

$ stack install ghc-mtl ghc-paths haskell-src-exts 

$ cabal install ghc-mtl ghc-paths haskell-src-exts 

# create the required makefile:
$ ../hake/hake.sh -s ../ -a x86_64

# build Barrelfish (basic binaries for X86 or full binaries for X86)
$ make -j5 X86_64_Basic (OR make X86_64_Full)
		
# run Barrelfish on QEMU
$ make qemu_x86_64
