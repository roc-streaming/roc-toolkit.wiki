Table of contents
-----------------

* [Raspberry Pi A](#raspberry-pi-a-armv6)
* [Orange Pi One](#orange-pi-one-armv7)

Raspberry Pi A (armv6)
----------------------

*TODO*

Orange Pi One (armv7)
---------------------

**Ubuntu 16.04 and later**

    # for Roc
    $ apt-get install g++ scons gengetopt

    # for 3rd-parties
    $ apt-get install libtool autoconf automake make cmake

    # toolchain
    $ apt-get install crossbuild-essential-armhf

    # build
    $ scons host=arm-linux-gnueabihf --with-3rdparty=uv,openfec,sox,cpputest