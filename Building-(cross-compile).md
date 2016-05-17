Table of contents
-----------------

* [Raspberry Pi 1](#raspberry-pi-1-armv6)
* [Orange Pi One](#orange-pi-one-armv7)
* [Ubuntu and Debian armhf](#ubuntu-and-debian-armhf-armv7)

Raspberry Pi 1 (armv6)
----------------------

You can use prebuilt `arm-bcm2708` toolchain from [`raspberry/tools`](https://github.com/raspberrypi/tools) repo. BCM-2709 is a chip family [used for](http://elinux.org/RPi_Hardware) Raspberry Pi Model A, B, A+, and B+.

```
# for Roc
$ apt-get install g++ scons gengetopt

# for 3rd-parties
$ apt-get install libtool autoconf automake make cmake

# for toolchain
$ dpkg --add-architecture i386
$ apt-get update
$ apt-get install -y libstdc++6:i386 libgcc1:i386 zlib1g:i386

# download toolchain
$ git clone https://github.com/raspberrypi/tools.git ${TOOLCHAIN_DIR}
$ export PATH="${TOOLCHAIN_DIR}/arm-bcm2708/arm-bcm2708hardfp-linux-gnueabi/bin:${PATH}"

# build Roc
$ 
```

*TODO*

Orange Pi (armv7)
-----------------

*TODO*

Ubuntu and Debian armhf (armv7)
-------------------------------

Ubuntu 16.04 and emdebian repo [for Debian](https://wiki.debian.org/CrossToolchains) both provide `crossbuild-essential-armhf` package which may be used to cross-compile binaries form ARMv7. Note that resulting binary will require recent Glibc and probably can't be run on Raspbian.

    # for Roc
    $ apt-get install g++ scons gengetopt

    # for 3rd-parties
    $ apt-get install libtool autoconf automake make cmake

    # toolchain
    $ apt-get install crossbuild-essential-armhf

    # build
    $ scons host=arm-linux-gnueabihf --with-3rdparty=uv,openfec,sox,cpputest