Table of contents
-----------------

* [Overview](#overview)
* [Raspberry Pi 1](#raspberry-pi-1-armv6)
* [Banana Pi, Orange Pi](#banana-pi-orange-pi-armv7)
* [Ubuntu and Debian armhf](#ubuntu-and-debian-armhf-armv7)

Overview
--------

Basically, all you need to cross-compile Roc is a proper toolchain.

You can build toolchain manually or using tools like [crosstool-ng](http://crosstool-ng.org/) and [buildroot](https://buildroot.org/), or you can download a prebuilt toolchain. This page describes several common cases.

If you're using Gentoo, you can also use `crossdev`, see details [here](https://github.com/roc-project/roc/wiki/Using-crossdev-to-build-toolchains-in-Gentoo).

If you don't want Roc to build its dependencies automatically, don't use `--with-3rdparty` option. Use `CXXFLAGS` and `LDFLAGS` instead and provide paths to externally built dependencies. See [INSTALL](https://github.com/roc-project/roc/blob/master/INSTALL.md) for details.

Raspberry Pi 1 (armv6)
----------------------

You can use prebuilt `arm-bcm2708` toolchain from [`raspberry/tools`](https://github.com/raspberrypi/tools) repo. BCM-2708 is a chip family [used in](http://elinux.org/RPi_Hardware) Raspberry Pi Model A, B, A+, and B+.

**Manually**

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
$ export \
  PATH="${TOOLCHAIN_DIR}/arm-bcm2708/arm-bcm2708hardfp-linux-gnueabi/bin:${PATH}"

# build Roc
$ scons host=arm-bcm2708hardfp-linux-gnueabi --with-3rdparty=uv,openfec,sox,cpputest
```

**Docker**

Alternatively, you can use [`rocproject/cross-raspberry`](https://hub.docker.com/r/rocproject/cross-raspberry/) Docker image, which contains [`raspberry/tools`](https://github.com/raspberrypi/tools) installed into `/opt/raspberry`.

```
$ docker run -ti --rm -u "${UID}" -v "${PWD}:${PWD}" -w "${PWD}" \
  rocproject/cross-raspberry \
  bash -c '
    PATH="/opt/raspberry/arm-bcm2708/arm-bcm2708hardfp-linux-gnueabi/bin:${PATH}"
      scons -Q --enable-werror --with-3rdparty=uv,openfec,sox,cpputest \
        host=arm-bcm2708hardfp-linux-gnueabi'
```

Banana Pi, Orange Pi (armv7)
----------------------------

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