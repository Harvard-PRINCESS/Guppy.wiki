Please check:

[http://wiki.barrelfish.org/Getting_Started](http://wiki.barrelfish.org/Getting_Started)

git clone git://git.barrelfish.org/git/barrelfish


cd barrelfish

mkdir build

cd build


apt-get install gcc-arm-linux-gnueabi

apt-get install g++-arm-linux-gnueabi

apt-get install gcc-aarch64-linux-gnu

apt-get install g++-aarch64-linux-gnu

apt-get install binutils

apt-get install make

apt-get install libghc-mtl-dev

apt-get install libghc-ghc-mtl-dev

apt-get install cabal-install

apt-get install libghc-src-exts-dev

apt-get install libghc-async-dev

apt-get install libghc-ghc-paths-dev

apt-get install libghc-parsec3-dev

apt-get install libghc-src-exts-dev

apt-get install libghc-random-dev

apt-get install freebsd-glue

apt-get install libelf-freebsd-dev

apt-get install libusb-1.0.0-dev

cabal install bytestring-trie

../hake/hake.sh -s ../ -a x86_64

make X86_64_Basic (OR make X86_64_Full)
		
make qemu_x86_64
