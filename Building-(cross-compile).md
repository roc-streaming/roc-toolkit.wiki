Table of contents
-----------------

* [Raspberry Pi A](#raspberry-pi-a-armv6)
* [Orange Pi One](#orange-pi-one-armv7)
* [Ubuntu 16.04 and Debian armhf](#ubuntu-1604-and-debian-armhf-armv7-recent-glibc)

Raspberry Pi A (armv6)
----------------------

*TODO*

Orange Pi One (armv7)
---------------------

*TODO*

Ubuntu 16.04 and Debian armhf (armv7, recent glibc)
--------------------------------------------

Ubuntu 16.04 and emdebian repo [for Debian](https://wiki.debian.org/CrossToolchains) both provide `crossbuild-essential-armhf` package which may be used to cross-compile binaries form ARMv7. Note that resulting binary will require recent Glibc and probably can't be run on Raspbian.

    # for Roc
    $ apt-get install g++ scons gengetopt

    # for 3rd-parties
    $ apt-get install libtool autoconf automake make cmake

    # toolchain
    $ apt-get install crossbuild-essential-armhf

    # build
    $ scons host=arm-linux-gnueabihf --with-3rdparty=uv,openfec,sox,cpputest