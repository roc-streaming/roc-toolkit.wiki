Table of contents
-----------------

* [Overview](#overview)
* [Raspberry Pi 1](#raspberry-pi-1-armv6)
* [Raspberry Pi 2, Banana Pi, Orange Pi](#raspberry-pi-2-banana-pi-orange-pi-armv7)
* [Ubuntu and Debian armhf](#ubuntu-and-debian-armhf-armv7)

Overview
--------

Basically, all you need to cross-compile Roc is a proper toolchain.

You can build toolchain manually or using tools like [crosstool-ng](http://crosstool-ng.org/) and [buildroot](https://buildroot.org/), or you can download a prebuilt toolchain. This page describes several common cases.

If you're using Gentoo, you can also use `crossdev`, see details on our [crossdev page](https://github.com/roc-project/roc/wiki/Using-crossdev-to-build-toolchains-in-Gentoo).

If you don't want Roc to build its dependencies automatically, don't use `--with-3rdparty` option. Use `CXXFLAGS` and `LDFLAGS` instead and provide paths to externally built dependencies. See [INSTALL](https://github.com/roc-project/roc/blob/master/INSTALL.md) for details.

Raspberry Pi 1 (armv6)
----------------------

You can use prebuilt `arm-bcm2708` toolchain from [github.com/raspberry/tools](https://github.com/raspberrypi/tools) repo. BCM-2708 is a chip family used in Raspberry Pi Model A, B, A+, and B+. See [RPi Hardware](http://elinux.org/RPi_Hardware).

**Building manually**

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

**Building in Docker**

Alternatively, you can use [`rocproject/cross-raspberry`](https://hub.docker.com/r/rocproject/cross-raspberry/) Docker image, which contains the same toolchain already installed into `/opt/raspberry`.

```
$ docker run -ti --rm -u "${UID}" -v "${PWD}:${PWD}" -w "${PWD}" \
  rocproject/cross-raspberry \
  bash -c '
    PATH="/opt/raspberry/arm-bcm2708/arm-bcm2708hardfp-linux-gnueabi/bin:${PATH}"
      scons -Q --enable-werror --with-3rdparty=uv,openfec,sox,cpputest \
        host=arm-bcm2708hardfp-linux-gnueabi'
```

**Running in QEMU**

You can also run compiled tools and tests in QEMU (use `arm1176` cpu to emulate armv6), e.g.:

```
$ export LIBS="${TOOLCHAIN_DIR}/arm-bcm2708/arm-bcm2708-linux-gnueabi/arm-bcm2708-linux-gnueabi/sysroot/lib"
$ LD_LIBRARY_PATH="${LIBS}" qemu-arm -L "${LIBS}" -cpu arm1176 \
    ./bin/arm-bcm2708hardfp-linux-gnueabi/roc-test-core
```

Raspberry Pi 2, Banana Pi, Orange Pi (armv7)
--------------------------------------------

You can use prebuilt `linaro` toolchain from [Linaro project](http://www.linaro.org/downloads/). It provides toolchain for ARMv7, which is used in Raspberry Pi 2 and modern clones. See [RPi Hardware](http://elinux.org/RPi_Hardware) and [sunxi toolchains](http://linux-sunxi.org/Toolchain).

**Building manually**

```
# for Roc
$ apt-get install g++ scons gengetopt

# for 3rd-parties
$ apt-get install libtool autoconf automake make cmake

# download toolchain
$ wget http://releases.linaro.org/components/toolchain/binaries/4.9-2016.02/arm-linux-gnueabihf/gcc-linaro-4.9-2016.02-x86_64_arm-linux-gnueabihf.tar.xz
$ tar -C ${TOOLCHAIN_DIR} -Jf gcc-linaro-4.9-2016.02-x86_64_arm-linux-gnueabihf.tar.xz
$ export PATH="${TOOLCHAIN_DIR}/gcc-linaro-4.9-2016.02-x86_64_arm-linux-gnueabihf/bin:${PATH}"

# build Roc
$ scons host=arm-linux-gnueabihf --with-3rdparty=uv,openfec,sox,cpputest
```

**Building in Docker**

Alternatively, you can use [`rocproject/cross-linaro`](https://hub.docker.com/r/rocproject/cross-linaro/) Docker image, which contains the same toolchain already installed into `/opt/linaro`.

```
$ docker run -ti --rm -u "${UID}" -v "${PWD}:${PWD}" -w "${PWD}" \
  rocproject/cross-linaro \
  bash -c '
    PATH="/opt/linaro/bin/bin:${PATH}"
      scons -Q --enable-werror --with-3rdparty=uv,openfec,sox,cpputest \
        host=arm-linux-gnueabihf'
```

**Running in QEMU**

You can also run compiled tools and tests in QEMU (use `cortex-a15` cpu to emulate armv7), e.g.:

```
$ export LIBS="${TOOLCHAIN_DIR}/arm-linux-gnueabihf/libc/lib"
$ LD_LIBRARY_PATH="${LIBS}" qemu-arm -L "${LIBS}" -cpu cortex-a15 \
    ./bin/arm-linux-gnueabihf/roc-test-core
```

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