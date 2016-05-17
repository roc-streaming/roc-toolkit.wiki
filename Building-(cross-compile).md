Table of contents
-----------------

* [Raspberry Pi A](#raspberry-pi-a-armv6)
* [Orange Pi One](#orange-pi-one-armv7)
* [Ubuntu 16.04 armhf](#ubuntu-16.04-armhf)

Raspberry Pi A (armv6)
----------------------

*TODO*

Orange Pi One (armv7)
---------------------

*TODO*

Ubuntu 16.04 armhf (armv7, recent glibc)
----------------------------------------

    # for Roc
    $ apt-get install g++ scons gengetopt

    # for 3rd-parties
    $ apt-get install libtool autoconf automake make cmake

    # toolchain
    $ apt-get install crossbuild-essential-armhf

    # build
    $ scons host=arm-linux-gnueabihf --with-3rdparty=uv,openfec,sox,cpputest