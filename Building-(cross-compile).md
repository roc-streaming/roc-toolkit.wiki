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

If you're using Gentoo, you can also use `crossdev`, see [Using crossdev to build toolchains in Gentoo](https://github.com/roc-project/roc/wiki/Using-crossdev-to-build-toolchains-in-Gentoo).

If you don't want Roc to build its dependencies automatically, don't use `--with-3rdparty` option. Use `CXXFLAGS` and `LDFLAGS` instead and provide paths to externally built dependencies. See [INSTALL](https://github.com/roc-project/roc/blob/master/INSTALL.md) for details.

If you want to run compiled tests or tools locally, see also [Emulating ARM in QEMU](https://github.com/roc-project/roc/wiki/Emulating-ARM-in-QEMU).

Raspberry Pi 1 (armv6)
----------------------

You can use prebuilt `arm-bcm2708` toolchain from [github.com/raspberry/tools](https://github.com/raspberrypi/tools) repo. BCM-2708 is a chip family used in Raspberry Pi Model A, B, A+, and B+. See [RPi Hardware](http://elinux.org/RPi_Hardware).

**Option 1: build manually**

```
# setup directories
$ my_toolchain_dir=~/work/toolchain
$ my_roc_dir=~/work/roc

# for Roc
$ apt-get install g++ scons gengetopt

# for 3rd-parties
$ apt-get install libtool autoconf automake make cmake

# for toolchain
$ dpkg --add-architecture i386
$ apt-get update
$ apt-get install -y libstdc++6:i386 libgcc1:i386 zlib1g:i386

# download toolchain
$ git clone https://github.com/raspberrypi/tools.git ${my_toolchain_dir}
$ export PATH="${my_toolchain_dir}/arm-bcm2708/arm-bcm2708hardfp-linux-gnueabi/bin:${PATH}"

# build Roc
$ cd "${my_roc_dir}"
$ scons host=arm-bcm2708hardfp-linux-gnueabi --with-3rdparty=uv,openfec,sox,cpputest
```

**Option 2: build using Docker image**

Alternatively, you can use [`rocproject/cross-raspberry`](https://hub.docker.com/r/rocproject/cross-raspberry/) Docker image, which contains the same toolchain already installed into `/opt/toolchains`.

```
$ cd ~/work/roc
$ docker run -ti --rm -u "${UID}" -v "${PWD}:${PWD}" -w "${PWD}" \
  rocproject/cross-raspberry \
  bash -c '
    TOOLCHAIN="arm-bcm2708hardfp-linux-gnueabi"; \
    PATH="/opt/toolchains/${TOOLCHAIN}/bin:${PATH}"
      scons -Q --enable-werror --with-3rdparty=uv,openfec,sox,cpputest \
        host=${TOOLCHAIN}'
```

Raspberry Pi 2, Banana Pi, Orange Pi (armv7)
--------------------------------------------

You can use prebuilt `linaro` toolchain from [Linaro project](http://www.linaro.org/downloads/). It provides toolchain for ARMv7, which is used in Raspberry Pi 2 and modern clones. See [RPi Hardware](http://elinux.org/RPi_Hardware) and [sunxi toolchains](http://linux-sunxi.org/Toolchain).

**Option 1: build manually**

```
# setup directories
$ my_toolchain_dir=~/work/toolchain
$ my_roc_dir=~/work/roc

# for Roc
$ apt-get install g++ scons gengetopt

# for 3rd-parties
$ apt-get install libtool autoconf automake make cmake

# download toolchain
$ wget http://releases.linaro.org/components/toolchain/binaries/4.9-2016.02/arm-linux-gnueabihf/gcc-linaro-4.9-2016.02-x86_64_arm-linux-gnueabihf.tar.xz
$ tar -C ${my_toolchain_dir} -Jf gcc-linaro-4.9-2016.02-x86_64_arm-linux-gnueabihf.tar.xz
$ export PATH="${my_toolchain_dir}/gcc-linaro-4.9-2016.02-x86_64_arm-linux-gnueabihf/bin:${PATH}"

# build Roc
$ cd "${my_roc_dir}"
$ scons host=arm-linux-gnueabihf --with-3rdparty=uv,openfec,sox,cpputest
```

**Option 2: build using Docker image**

Alternatively, you can use [`rocproject/cross-linaro`](https://hub.docker.com/r/rocproject/cross-linaro/) Docker image, which contains the same toolchain already installed into `/opt/toolchains`.

```
$ cd ~/work/roc
$ docker run -ti --rm -u "${UID}" -v "${PWD}:${PWD}" -w "${PWD}" \
  rocproject/cross-linaro \
  bash -c '
    TOOLCHAIN="arm-linux-gnueabihf"; \
    PATH="/opt/toolchains/${TOOLCHAIN}/bin:${PATH}"
      scons -Q --enable-werror --with-3rdparty=uv,openfec,sox,cpputest \
        host=${TOOLCHAIN}'
```

**Compatibility with RPi 1**

You could use `arm-bcm2708` (used for RPi 1) to build programs for RPi 2, since ARMv7 is backward-compatible with ARMv6. However, `linaro` toolchain is preferred since it's optimized for ARMv7.

On the contrary, you can't use `linaro` toolchain for RPi 1, since since ARMv6 is not forward-compatible compatible with ARMv7.

Ubuntu and Debian armhf (armv7)
-------------------------------

Ubuntu 16.04 and emdebian repo [for Debian](https://wiki.debian.org/CrossToolchains) both provide `crossbuild-essential-armhf` package which may be used to cross-compile binaries form ARMv7. Note that resulting binary will require recent Glibc and probably can't be run on Raspbian.

Here is an example for Ubuntu 14.04 (trusty):

    # enable armhf architecture
    $ dpkg --add-architecture armhf

    # add armhf sources (replace "trusty" with your distro release name)
    $ cat >> /etc/apt/sources.list
    deb [arch=armhf] http://ports.ubuntu.com/ubuntu-ports trusty-updates main restricted universe multiverse
    deb [arch=armhf] http://ports.ubuntu.com/ubuntu-ports trusty-security main restricted universe multiverse
    ^D

    # fetch armhf sources
    $ apt-get update

    # for Roc
    $ apt-get install g++ scons gengetopt

    # for 3rd-parties
    $ apt-get install libtool autoconf automake make cmake

    # toolchain
    $ apt-get install crossbuild-essential-armhf

    # build
    $ cd ~/work/roc
    $ scons host=arm-linux-gnueabihf --with-3rdparty=uv,openfec,sox,cpputest